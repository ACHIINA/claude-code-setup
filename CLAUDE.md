# Note 自動投稿プロジェクト

## このプロジェクトについて
お題を渡すと Claude が記事を自動生成し、note.com に下書き投稿する。

## 重要：note.com 投稿の手順
**必ず `NOTE_POSTING_GUIDE.md` を参照すること。**

### 超要約（次回はこれだけ覚えれば OK）

1. **記事本文は純日本語＋全角数字で準備**（ASCII 英数字は消えるため）
2. `navigate` で `note.com/notes/new` へ → `editor.note.com` にリダイレクト
3. `read_page(filter="interactive")` で ref を確認
4. タイトル: `form_input(ref=タイトルref, value="...")` → `type("　")` + `Backspace` で autosave 発火
5. 本文: `left_click(ref=本文ref)` + `cmd+a` + `Delete` + `type("本文...")` → 5秒待つ
6. `note.com` 別タブで `fetch('/api/v3/notes/{id}')` で保存確認

### やってはいけないこと
- `Tab` キーでタイトル→本文への移動（移動しない）
- `cmd+v` での貼り付け（Playwright は isolated clipboard）
- ASCII 文字の直接入力（Japanese IME に消される）
- `form_input` を本文 DIV に使う（型エラー）

## ファイル構成
- `NOTE_POSTING_GUIDE.md` → 詳細な投稿手順書
- `*.md` → 生成した記事のローカル保存
