### 動作環境

```markdown
# windows use scoop
scoop install git

# MacOS use homebrew
brew install git

# Ubuntu use apt
apt install git
```

※ 一例です。どの環境でもgitが必要です。

> 使い方

```markdown
# ライセンス情報
heat

# バージョン表記
heat -v

# nyasocom生成
heat init

# nyasocom2生成
heat two

# nyasocom_sun_pg_win生成
heat sun

# nyasocom_sun_app生成
heat app

# nyasocom_pg生成
heat db postgresql
heat db --pg

# ひな形自動生成
heat new [フォルダ名]
heat new example

# ヘルプ、ドキュメント
heat -h
```

#### 環境構築、デフォルト

```markdown
# にゃそこん生成
heat init

# にゃそこん設置場所
cd nyasocom_oss

# 依存ライブラリ解消
bundle update

# localhost:9292にアクセス
rackup

# gem build nyasocom_oss.gemspec && gem install nyasocom-*.gem
nyasocom
```

#### 環境構築、カスタム

```markdown
# 使い方
heat new [フォルダ名]

# 仮で進めていく
heat new example

# フォルダ生成先
cd example

# 依存ライブラリ解消
bundle update

# localhost:9292にアクセス
rackup
```

[ローカルサーバ](http://localhost:9292/) : rackupなど使用時

※ デフォルトでRSSアンテナとして起動します。

#### 用途

- RubyでSinatraを書くためにひな形として使えます。RSSアンテナとして初期構成を複製します。

- これからSinatraを書きたい人がテンプレートで使うことを想定しています。

- 私は、Sinatraで1からWebサイトを作る時にドキュメントを見ながら時間をかけて書きました。

- これからRubyでWebサイトを作る人が同じ苦労をしてほしいとは想いません。時短で行きましょう。

#### 仕様

- [x] GitHub sponsorボタンの設置、スポンサーとしてOSS活動を支えてください。

- [x] Minitestでテストを書きました。GitHubActionのテスト対象にしました。

- [x] 初期フォルダの設置場所確認。nyasocom_ossの中身が展開されたことを確認しました。

- [x] heat newで生成したフォルダが依存ライブラリ解消後、ローカルサーバが起動するかを確認しました。

- [x] フォルダの作成場所変更、実行先PATH直下を確認しました。

- [x] heat init、.gitフォルダと.githubフォルダを消したあと、nyasocom_ossを直下に複製します。

- [x] vscodeデバッグファイルを消しました。Rubygems → GitHub Packageに登録を変更しました。

- [x] heat db postgresql/heat db --pgを追加しました。[nyasocom_pg](https://github.com/takkii/nyasocom_pg/tree/main/wiki)を複製します。

- [x] nyasocom2, nyasocom_sun_pg_win, nyasocom_appを生成対象にしました。

_履歴 : 2025/02/12_