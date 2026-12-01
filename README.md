# 魚図鑑サイト（Jekyllサンプル）

GitHub Pagesで公開するためのサンプル一式です。

## ファイル構成

- `_config.yml` — サイトのタイトルなどの設定
- `_layouts/default.html` — 全ページ共通のデザイン（レイアウト）
- `_data/episodes.yml` — 全話一覧のデータ（ここを編集すると一覧が更新されます）
- `index.md` — トップページ（全話一覧）
- `about.md` — チャンネル紹介ページ
- `assets/` — 各話の写真（ep01.jpg〜ep18.jpg）
- `_includes/ad.html` — 広告枠（全ページの上下に自動表示）。実際の広告タグはこのファイルに貼る
- `privacy.md` — プライバシーポリシー（AdSense審査に必要）

## 広告の入れ方

- 広告枠は「広告」という表示付きで、トップページの一覧の途中にも1枠入っている
- A8.netやAdSenseのタグが発行されたら、`_includes/ad.html` のコメント部分に貼り替えるだけで全ページに反映される
- AdSenseの審査には `privacy.html`（プライバシーポリシー）の公開がほぼ必須

## YouTubeリンクの付け方

`_data/episodes.yml` の各話に `youtube: https://www.youtube.com/shorts/（動画ID）` を書き足すと、カードに「YouTubeで見る」リンクが出ます。
動画IDが分かれば、サムネイルをYouTube側の画像に差し替えることもできます。

## GitHub Pagesでの公開手順

1. GitHubで新しいリポジトリを作る（例：`fish-site`）。公開範囲はPublicにする
2. このフォルダの中身をすべてアップロードする（Add file → Upload files）
3. リポジトリの Settings → Pages で、Sourceを「Deploy from a branch」、Branchを「main / (root)」にして Save
4. 数分後に `https://issei1560-eng.github.io/fish-site/` で公開される

## 更新の仕方

- 話を追加するとき： `_data/episodes.yml` に1話分を書き足すだけ
- 文章を直すとき： `index.md` や `about.md` をGitHubの画面で編集する
- 編集して保存（Commit）すると、1〜2分で自動的にサイトへ反映される

## 注意：公開先と baseurl

`_config.yml` の `baseurl` は、プロジェクトサイト（`issei1560-eng.github.io/fish-site/`）用に `/fish-site` を設定済み。
ユーザーサイト（`issei1560-eng.github.io/` 直下）や独自ドメインで公開する場合は、`baseurl: ""` に変えること。
