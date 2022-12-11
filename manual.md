### 動作環境

```markdown
# 動作環境
⭕ WSL2やMacOSなどUNIX環境で動作します
❎ PowershellなどWindows環境では動作しません。

# GitHubの設定
⭕ 公開鍵をGitHubに登録、クローンできます。
❎ 公開鍵登録無しのhttpsからはクローンできません。
```

### v1.0.1

> gem install nyasocom_frame

```markdown
# ライセンス情報
heat

# バージョン表記
heat -v

# ひな形自動生成
heat new [フォルダ名]
heat new example
※ ~/ 先に指定のフォルダ名で展開されます。

# ヘルプ、ドキュメント
heat -h
```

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

#### 使用例 (v1.0.1 ~ )

```markdown
# 自動生成
heat new example

# 展開先へ移動(~/)
cd

# フォルダ構成先
cd example

# 依存ライブラリ解消
bundle update

# ローカルサーバ起動
rackup
```

[ローカルホスト](http://localhost:9292)、要確認！

#### 用途
※ RubyでWebフレームワークSinatraを書くためにひな形として使えます。RSSアンテナとして初期構成はあります。

_これからRSSアンテナを書きたい人がデフォルトで使うコマンドになることを想定してます_

> 私は、Sinatraで1からWebサイトを作る時にドキュメントを見ながら時間をかけて書きました。

> これからRubyでWebサイトを作る人が同じ苦労をしてほしいとは想いません。時短で行きましょう。
