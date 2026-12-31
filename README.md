# ブログ

## 仕組み
- jekyllを使ってGithubPagesにブログをホストする

## ディレクトリ構成
- _drafts: 下書き
- _includes: ページの枠
- _layouts: 汎用コンポーネント
- _posts: 記事
- assets: 画像ファイルなど

## 開発

- Rubyはrbenvで入れる。バージョンは`.ruby-version`が正で、GitHub Pages本番（[Dependency versions](https://pages.github.com/versions/)）に合わせる
- macOS標準のRuby（`/usr/bin/ruby`）は使わない
- `Gemfile`は`github-pages`でJekyll本体のバージョンを決める。`jekyll`を個別に指定しない

```
# 初回セットアップ
brew install rbenv ruby-build
echo 'eval "$(rbenv init - zsh)"' >> ~/.zshrc   # 追記後にターミナルを開き直す
rbenv install    # .ruby-versionのバージョンが入る
bundle install

# localhostで動作確認（http://127.0.0.1:4000/）
bundle exec jekyll server

# ライブラリのアップデート
bundle update
```

- 本番のRubyが上がったら、`.ruby-version`を書き換えて`rbenv install`、`bundle update`の順に実行する

## 便利なツール
- [ブログに外部コンテンツを埋め込むIframely](https://iframely.com/try)
- [OGPで表示されるTwitterCard](https://cards-dev.twitter.com/validator)
- [GoogleAnalytics](https://analytics.google.com/analytics/web/#/p258156148/reports/intelligenthome)
