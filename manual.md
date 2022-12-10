### 動作環境とコマンド概要

```markdown
# 動作環境
・ WSL2やMacOSなどUNIX環境で動作します
・ PowershellなどWindows環境では動作しません。

# GitHubからクローン
cd [Windows側ユーザ名フォルダ内]
git clone git@github.com:takkii/nyasocom_frame.git

# WSL2 (.zshrcに追加)
export PATH="/mnt/c/Users/ユーザ名/nyasocom_frame:$PATH"

# コマンド概要
heat [対象のフォルダ名]

# 生成先パス、ホームフォルダ
~/[対象のフォルダ名]
```

※ .gitを消して生成します。

#### 使用例

```markdown
# 自動生成コマンド
heat example

# 展開先へ移動
cd

# にゃそこん初号機フォルダ構成先
cd example
ls
```

#### 用途
※ Sinatraを書くためにひな形として使えます。

_これからRSSアンテナを書きたい人がデフォルトで使うコマンドです_