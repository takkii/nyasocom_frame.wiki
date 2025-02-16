#### 必須

```markdown
# windows use scoop
scoop install git

# MacOS use homebrew
brew install git

# Ubuntu use apt
apt install git
```

※ どの環境でもgitが必要です。

> 使い方(heat -h)

```markdown
# nyasocom framework information
heat

# version notation
heat -v

# nyasocom_oss project template generated
heat ichi

# nyasocom2 project template generated
heat ni

# nyasocom_sun_pg_win project template generated
heat sun

# nyasocom_sun_app project template generated
heat app

# template generation for nyasocom_oss
heat new [Folder_Name]
heat new example

# template generation for nyasocom2
heat cook [Folder_Name]
heat cook example

# template generation for nyasocom_sun_pg_win
heat create [Folder_Name]
heat create example

# nyasocom_pg project template generated
heat db postgresql
heat db --pg

# HELP
heat -h
```

#### 仕様

- RubyでSinatraを書くためにひな形として使えます。RSSアンテナとして初期構成を複製します。

##### v1.2.1 ~

- Railsアプリケーションをひな形として使えます。nyasocom2, nyasocom_sun_pg_winを初期構成として複製します。

#### 変更履歴

- [x] GitHub sponsorボタンの設置、スポンサーとしてOSS活動を支えてください。

- [x] Minitestでテストを書きました。GitHubActionのテスト対象にしました。

- [x] 初期フォルダの設置場所確認。nyasocom_ossの中身が展開されたことを確認しました。

- [x] heat newで生成したフォルダが依存ライブラリ解消後、ローカルサーバが起動するかを確認しました。

- [x] フォルダの作成場所変更、実行先PATH直下を確認しました。

- [x] heat init、.gitフォルダと.githubフォルダを消したあと、nyasocom_ossを直下に複製します。

- [x] vscodeデバッグファイルを消しました。Rubygems → GitHub Packageに登録を変更しました。

- [x] heat db postgresql/heat db --pgを追加しました。[nyasocom_pg](https://github.com/takkii/nyasocom_pg/tree/main/wiki)を複製します。

- [x] nyasocom2, nyasocom_sun_pg_win, nyasocom_appを生成対象にしました。

- [x] nyasocom2, nyasocom_sun_pg_winをフォルダ名を変えて生成可能にしました。

- [x] heatコマンドをリファクタリングしました。壱、弐、参の単語を英文にしました。

_更新 : 2025/02/15_