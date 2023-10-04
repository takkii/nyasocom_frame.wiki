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

### nyasocom_frame : 1.0.5、GitHub HEAD : 2023/10/03 ~_1

```markdown
・ 動作不良を解消しました。
・ 不要な文章を削除しました。
```

#### nyasocom_frame : 1.0.5、GitHub HEAD : 2023/10/02_1~5 4はなし

```markdown
・ テスト構成を変更
・ &&追加をrevertしました。
```

### nyasocom_frame : 1.0.5、GitHub HEAD : v1.0.5

```markdown
・ ひな形作成時、.githubフォルダを削除しました。
・ バージョンを上げました。
```

### nyasocom_frame : 1.0.4、GitHub HEAD : 2023/10/02

```markdown
・ 現在のフォルダ直下にひな形を作成するように変更しました。
```

※ 4という数字はなるべく、GitHubで登録しないようにしていきます。

#### HEAD(v1.0.4)

```markdown
・ バージョンを上げました。
・ Gemfile.lock、中身を空にしました。
```

#### v1.0.3

```markdown
・ クローン時の条件分岐を追加しました。
```

#### v1.0.2

```markdown
# heat newコマンド実行のためのGitHub設定
⭕ 公開鍵をGitHubに登録、クローンできます。
❎ 公開鍵登録無しのhttpsからはクローンできません。
```

#### 使い方

> gem install nyasocom_frame-1.0.5.gem

※ バージョン番号は適宜変更してください！

※ プロジェクトをクローン後、ビルド→インストールします。

```markdown
# ライセンス情報
heat

# バージョン表記
heat -v

# ひな形自動生成
heat new [フォルダ名]
heat new example

※ 古いバージョンではホームフォルダに、にゃそこんフォルダが移動しました。

現在のバージョンでは実行先PATH直下に、にゃそこんフォルダを作成します。

# ヘルプ、ドキュメント
heat -h
```

#### 使用例

```markdown
# 自動生成
heat new example

# 展開先へ移動
cd

# フォルダ構成先
cd example

# 依存ライブラリ解消
bundle update

# ローカルサーバ起動
rackup
```

[ローカルホスト](http://localhost:9292)、にゃそこん初号機の[設定](https://github.com/takkii/nyasocom_oss/wiki/manual)。

#### v1.0.0

> GitHubからクローン

```markdown
cd [Windows側ユーザ名フォルダ内]
git clone git@github.com:takkii/nyasocom_frame.git
```

> 例: WSL2 (クローン先PATH、.zshrcに追加)

```markdown
export PATH="/mnt/c/Users/ユーザ名/nyasocom_frame:$PATH"
```

> 使い方

```markdown
# ライセンス情報
heat

# バージョン表記
heat -v

# ひな形自動生成
heat -s [フォルダ名]
heat -s example

※ -sはstartの頭文字sを模しています。
```

#### 初期構成

```markdown
# コマンド概要
heat [対象のフォルダ名]

# 生成先パス、ホームフォルダ
~/[対象のフォルダ名]
```

※ .gitを消して生成します。

#### 用途
※ RubyでWebフレームワークSinatraを書くためにひな形として使えます。RSSアンテナとして初期構成はあります。

_これからSinatraを書きたい人がRSSアンテナのテンプレートを初期値で使うことを想定しています_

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

_履歴 : 2023/10/04_