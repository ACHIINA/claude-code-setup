# Claude Code 環境引き継ぎ（Mac → Windows）

> Mac の Claude Code 環境をそのまま Windows に再現するためのガイド。
> このファイルを読んだ Windows の Claude へ：以下の通りにセットアップしてください。

---

## 1. 基本設定（`~/.claude/settings.json`）

```json
{
  "env": {
    "CLAUDE_LANGUAGE": "ja"
  },
  "language": "japanese",
  "skipDangerousModePermissionPrompt": true,
  "agentPushNotifEnabled": true,
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(jq -r '.tool_input.file_path // .tool_response.filePath // empty' 2>/dev/null); if [ -n \"$FILE\" ]; then EXT=\"${FILE##*.}\"; case \"$EXT\" in py) which black >/dev/null 2>&1 && black --quiet \"$FILE\" 2>/dev/null || true ;; js|ts|jsx|tsx|json|css|html|md) which prettier >/dev/null 2>&1 && prettier --write --log-level silent \"$FILE\" 2>/dev/null || true ;; esac; fi",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

**このフックが何をするか：**
- Python ファイルを書いたら自動で `black` でフォーマット
- JS/TS/JSON/CSS/HTML/MD を書いたら自動で `prettier` でフォーマット

**Windows での注意：** bash コマンドを使っているので、Git Bash か WSL が必要。PowerShell の場合はフックを削除 or 書き直し。

---

## 2. MCP サーバー一覧

`claude mcp add` で追加するか、claude.ai の設定画面から追加。

### ✅ クロスプラットフォーム（Windows でも使える）

| サーバー名 | コマンド | 用途 |
|---|---|---|
| `context7` | `npx -y @upstash/context7-mcp` | ライブラリのドキュメント参照 |
| `sequential-thinking` | `npx -y @modelcontextprotocol/server-sequential-thinking` | 複雑な推論 |
| `fetch` | `uvx mcp-server-fetch` | Web スクレイピング |
| `youtube-transcript` | `npx -y @kimtaeyoon83/mcp-server-youtube-transcript` | YouTube字幕取得 |
| `pinterest` | `npx -y pinterest-mcp-server` | Pinterest検索 |
| `zotero` | 別途インストール（後述） | 論文・文献管理 |

### ☁️ claude.ai 管理（ブラウザで認証するだけ）

claude.ai の設定 → Integrations から接続：
- **Google Drive** - `https://drivemcp.googleapis.com/mcp/v1`
- **Google Calendar** - `https://calendarmcp.googleapis.com/mcp/v1`
- **Gmail** - `https://gmailmcp.googleapis.com/mcp/v1`
- **Figma** - `https://mcp.figma.com/mcp`

### 🍎 Mac 専用（Windows では使えない）

| サーバー名 | 理由 |
|---|---|
| `apple-notes` | macOS の Apple Notes アプリ専用 |
| `swift-lsp` プラグイン | Swift は macOS のみ |

### 🔧 要パス変更

**Zotero MCP：**
- Mac: `/Users/ha-asus/.local/bin/zotero-mcp`
- Windows: `C:\Users\<ユーザー名>\.local\bin\zotero-mcp.exe`（またはインストール先）
- インストール方法: `pip install zotero-mcp`

---

## 3. Claude in Chrome（ブラウザ自動操作）

**最重要 MCP。** ブラウザを Claude が直接操作できるようになる。

### インストール方法
1. Chrome ウェブストアで「Claude」拡張機能をインストール
2. 拡張機能のアイコン → 「Connect to Claude Code」
3. claude.ai にサインインして認証

### できること
- note.com への自動投稿
- X (Twitter) への自動ポスト
- 一般的な Web ブラウザ操作全般

---

## 4. 覚えておくべきワークフロー

### note.com 自動投稿

詳細は `NOTE_POSTING_GUIDE.md` を参照。**要点だけ：**

```
1. navigate → https://note.com/notes/new（editor.note.com にリダイレクト）
2. read_page(filter="interactive") で ref を確認
3. タイトル: form_input(ref=タイトルref, value="...")
4. タイトルで type("　") + key("Backspace") → autosave 発火
5. 本文: left_click(ref=本文ref) + cmd+a + Delete + type("...")
6. 5秒待つ → 自動保存完了
```

⚠️ **注意:** `computer type` は日本語 IME が ASCII を食うので、
- 数字 → 全角（０１２...）
- 英語 → カタカナ or 省略

### X (Twitter) 自動ポスト

```
1. navigate → https://x.com/home（要ログイン済み）
2. find で "Post text" の textbox ref を取得
3. left_click(ref) + type("投稿内容")
4. find で "Post" button の ref を取得
5. left_click(ref) → 投稿完了
```

ユーザー名は `@u9icn`（note は `@twistedsupasupa`）

---

## 5. 必要な CLI ツール

```bash
# Node.js（npx が使えること）
node --version  # v18以上推奨

# Python + uvx（mcp-server-fetch 用）
pip install uv
uvx --version

# フォーマッター（hooks で使う）
pip install black
npm install -g prettier

# GitHub CLI
gh auth login
```

---

## 6. スキル（/コマンド）

よく使うもの（`/` から呼び出す）：

| スキル | 用途 |
|---|---|
| `/daily` | 今日のタスク計画 |
| `/weekly` | 週次レビュー |
| `/paper` | 論文要約 |
| `/translate` | 学術文書翻訳（日↔英） |
| `/brainstorm` | アイデア出し |
| `/outline` | 論文・レポートのアウトライン |
| `/commit` | git コミットメッセージ自動生成 |
| `/news` | 最新ニュース調査 |
| `/stock-analysis` | 株式分析 |
| `/update-config` | settings.json の変更 |

スキルは `~/.claude/skills/` に .md ファイルとして入っている。

---

## 7. ステータスライン

Mac では `~/.claude/statusline-command.sh` でカスタムステータス表示をしていた（コンテキスト使用率・モデル名・ディレクトリ表示）。

Windows に同様のものが必要なら、Claude に「statusline-command.sh に相当するものを Windows 用に作って」と頼めば作れる。

---

## 8. セットアップ手順（Windows 版 チェックリスト）

```
□ Claude Code インストール（https://claude.ai/code）
□ ~/.claude/settings.json を上記の内容で作成
□ MCP を追加:
  □ claude mcp add context7 -- npx -y @upstash/context7-mcp
  □ claude mcp add sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
  □ claude mcp add fetch -- uvx mcp-server-fetch
  □ claude mcp add youtube-transcript -- npx -y @kimtaeyoon83/mcp-server-youtube-transcript
  □ claude mcp add pinterest -- npx -y pinterest-mcp-server
  □ zotero-mcp をパス指定でインストール
□ claude.ai の Integrations から Google Drive/Calendar/Gmail/Figma を接続
□ Chrome に Claude 拡張機能インストール → 接続
□ gh auth login で GitHub 認証
□ black, prettier, jq をインストール
```

---

*このファイルは Mac 環境（2026年6月時点）の Claude Code 設定を元に作成。*
