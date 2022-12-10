### 動作環境とコマンド概要

```markdown
・ WSL2やMacOSなどUNIX環境で動作します
・ PowershellなどWindows環境では動作しません。

# 使い方
./heat [対象のフォルダ名]

# 生成先パス、ホームフォルダ
~/[対象のフォルダ名]
```

※ .gitを消して生成します。

#### 使用例

```markdown
# ホームフォルダへ移動
cd $HOME

# GitHubからクローン
git@github.com:takkii/nyasocom_frame.git

# クローン先
cd nyasocom_frame

# 自動生成コマンド
./heat example

# 展開先へ移動
cd

# にゃそこん初号機フォルダ構成先
cd example
ls
```

#### 用途
※ Sinatraを書くためにひな形として使えると想います。