---
marp: true
theme: gaia
paginate: true
header: "Marpについて"
footer: "2026/03/02"
---

title

# 「Marp」について

2026/03/02

---

# marpとは

- Markdown記法でスライドを作成できるツール
- marp for VS Codeのインストールだけで作成可能
- ファイル名は「.md」で保存する

---

# .mdの準備

```
---
<!-- ここに基本情報を記載 -->
marp: true
paginate: true
theme: [select]
header: [header text]
footer: [footer text]

<!-- 上から宣言、ページ番号、テーマ、ヘッダー、フッター -->

---
```

- []は任意の値を入れる

---

# テーマの選択

- デフォルトでいくつか用意されている
  - default
  - gaia
  - uncover
- 自作CSSでテーマの作成も可能
  - CSSファイルを作成し、`theme`にファイルパスを指定する

---

# スライドの作成

- スライドの区切りは`---`で行う
- Markdown記法については以下のサイトを参照
  - [【チートシート】Markdown記法一覧](https://zenn.dev/yadonn/articles/94f12b3c9dcbc6)
