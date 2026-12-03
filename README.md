# orbnow.app

GitHub Pages で公開しているサイト。**main に push すると公開される。**

- `index.html` トップ
- `invite/index.html` 招待と投稿のリンクのページ(`/invite/` と `/invite/?code=投稿ID`)
- `404.html` `/invite/コード` の形など、ほかの道で来た人
- `assets/` 絵はアプリのリポジトリの `tools/brand/site.swift` で書き出す
- `.well-known/apple-app-site-association` `/invite/*` をアプリで開く

`styles.css` を変えたら、3つの HTML の `?v=` も変える。
