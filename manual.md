### 動作環境

```markdown
# 動作環境
☑ Windows 11 Home 
⭕ PowerShell
⭕ WSL2

# 必要
・ git、Windows or MacOS or Linuxカーネル環境
・ github、公開鍵登録
```

> 使い方

```markdown
# ライセンス情報
heat

# バージョン表記
heat -v

# nyasocom生成
heat init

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
※ RubyでWebフレームワークSinatraを書くためにひな形として使えます。RSSアンテナとして初期構成はあります。

_これからSinatraを書きたい人がテンプレートを初期値で使うことを想定しています_

> 私は、Sinatraで1からWebサイトを作る時にドキュメントを見ながら時間をかけて書きました。

> これからRubyでWebサイトを作る人が同じ苦労をしてほしいとは想いません。時短で行きましょう。

#### 仕様

- [x] テスト、Minitestで書いた。GitHubActionのテスト対象にした。

- [x] vscode、デバッグ。frame.rb、nyasocom_frameプロジェクトの中核にセット。

- [x] RubyGemsに登録。動作チェック。

- [x] 初期フォルダの設置場所確認。nyasocom_ossの中身が展開されたことを確認。

- [x] heat newで生成したフォルダが依存ライブラリ解消後、ローカルサーバが起動するかを確認。

- [x] GitHub sponsorボタンの設置、スポンサーとしてOSS活動を支えてください。

- [x] フォルダの作成場所変更、実行先PATH直下を確認。

- [x] heat init、.gitフォルダと.githubフォルダを消したあと、nyasocom_ossを直下に複製。

- [x] heat init、フォルダ構成と処理を変更しました。

_履歴 : 2024/05/25_