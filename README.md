# orbnow.app

GitHub Pages で公開しているサイト。**main に push すると公開される。**

- `index.html` トップ
- `invite/index.html` 招待と投稿のリンクのページ(`/invite/` と `/invite/?code=投稿ID`)
- `404.html` `/invite/コード` の形など、ほかの道で来た人
- `assets/` 絵はアプリのリポジトリの `tools/brand` で書き出す(`card.swift` = リンクのプレビュー orbnow-share.jpg とページの上の絵 orbnow-earth.jpg / `site.swift` = 小さいアイコンと Orbnow の字)
- `.well-known/apple-app-site-association` `/invite/*` をアプリで開く

`styles.css` を変えたら、3つの HTML の `?v=` も変える。
