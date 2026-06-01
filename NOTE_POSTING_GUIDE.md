# note.com 自動投稿 ハウツー（Claude Code）

## 概要
`editor.note.com` は特殊な制限があるが、正しい手順を踏めば**約5分**でAI生成記事を下書き投稿できる。

---

## 1. 環境の前提
- Chrome に **Claude in Chrome 拡張機能**がインストール済み
- note.com にブラウザ上でログイン済み

---

## 2. note.com エディターの制限と解決策

### 制限（やってはいけない）
| NG操作 | 理由 |
|---|---|
| `computer(coordinate)` での座標クリック | `editor.note.com` ではドメイン制限でブロック |
| `javascript_tool` | 同上 |
| `get_page_text` | 同上 |
| `form_input` on 本文 | 本文は DIV（contenteditable）なので form_input 非対応 |
| `cmd+v` でクリップボード貼り付け | Playwright は macOS クリップボードを使わない（isolated clipboard） |
| Tab キーでタイトル→本文移動 | note.com の Tab はフォーカス移動しない |

### 使えるツール（`editor.note.com` でも動く）
| ツール | 使い方 |
|---|---|
| `find` | 要素を探して ref を取得 |
| `read_page(filter="interactive")` | ページのインタラクティブ要素一覧 |
| `computer(left_click, ref=...)` | ref 指定クリック（座標不要） |
| `computer(key, ...)` | キーボード操作 |
| `computer(type, ...)` | テキスト入力（日本語OK、ASCII注意） |
| `computer(scroll_to, ref=...)` | スクロール |
| `form_input` on タイトル | textarea には使える |
| `navigate` | URL 遷移 |

---

## 3. 正しい投稿フロー（最短手順）

### Step 1: 記事本文を準備する
```
ASCII文字（英数字）は computer type で入力するとIMEに消されるため：
- 数字 → 全角（０１２３４５６７８９）に変換
- 英語略語 → カタカナ に変換（例: UBI→ユービーアイ、GDP→国内総生産）
- 固有名詞 → カタカナ（例: BlackRock→ブラックロック）
```

### Step 2: エディターを開く
```
navigate → https://note.com/notes/new
→ 自動で editor.note.com/notes/{ID}/edit/ にリダイレクト
タブに「記事編集 | note」が表示されればOK
```

### Step 3: 要素を取得
```
read_page(filter="interactive") で確認：
- タイトル: ref_XX (textbox "記事タイトル")
- 本文:     ref_XX (textbox, no name)
※ refの番号は毎回変わるので必ず確認
```

### Step 4: タイトルを入力
```python
# タイトルは form_input が最速・確実
form_input(ref=<タイトルref>, value="記事タイトル")

# 次に type で1文字打って autosave を発火させる
left_click(ref=<タイトルref>)
key("End")
type("　")      # 全角スペース1文字（日本語なので通る）
key("Backspace")
wait(3秒)
```

### Step 5: 本文を入力
```python
# 本文は left_click(ref) → type が正解
# Tab キーはNG！必ず直接クリック
left_click(ref=<本文ref>)
key("cmd+a")
key("Delete")
type("記事本文...（日本語・全角のみ）")
wait(3秒)  # autosave待ち
```

### Step 6: 保存を確認（別タブ）
```javascript
// note.com タブで JS 実行
fetch('/api/v3/notes/{note_id}', {credentials: 'include'})
  .then(r => r.json())
  .then(d => console.log(d.data.name, d.data.body.length, d.data.is_draft))
// name: タイトル, bodyLength: 本文文字数, is_draft: true → OK
```

---

## 4. note ID の確認方法
エディターのURLから取得：
```
https://editor.note.com/notes/nff74e3de8244/edit/
                              ↑ これが note ID
```
保存確認API:
```
https://note.com/api/v3/notes/{note_id}  → GET で現在の保存状態
```

---

## 5. 記事生成のベストプラクティス

### 2エージェント並列調査（今回の方法）
```
エージェントA: 学術・思想史班
  → ポスト資本主義論、コモンズ、脱成長など理論的側面

エージェントB: 実践・最新動向班
  → UBI実験、DAO、プラットフォーム協同組合など現実事例
  
→ 両エージェントの結果を統合して1本の記事に仕上げる
```

### 生成時間の目安
| フェーズ | 時間 |
|---|---|
| 2エージェント並列調査 | 3〜5分 |
| 記事統合・執筆 | 即時 |
| note.com 入力・保存 | 2〜3分 |
| **合計** | **約8分** |

---

## 6. トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| `computer type` で数字・英字が消える | Japanese IME が ASCII をインターセプト | 全角数字・カタカナに変換して入力 |
| テキストが本文でなくタイトルに入る | Tab キーは本文に移動しない | `left_click(ref=<本文ref>)` で直接クリック |
| `form_input` が "Element type DIV" エラー | 本文は contenteditable DIV | `computer type` で入力する |
| autosave が発火しない | DOM イベントが足りない | `type("　")` + `key("Backspace")` でキーイベントを発火 |
| `cmd+v` が貼り付かない | Playwright は isolated clipboard | `computer type` で直接入力する |
| API が 404 | write は editor.note.com のみ | `note.com/api/v3/notes/{id}` は GET のみ（確認用） |

---

## 7. 次回の CLAUDE.md へのメモ

```
note.com への自動投稿をする場合：
- NOTE_POSTING_GUIDE.md を参照
- 本文は純日本語+全角数字で準備すること（ASCII は消える）
- left_click(ref=<本文ref>) で本文にフォーカスすること（Tab は使わない）
- autosave は type 後 3〜5秒で発火する
- /api/v3/notes/{id} で保存確認できる
```
