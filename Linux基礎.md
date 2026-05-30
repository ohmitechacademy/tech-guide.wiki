# Linux 基礎

## Linux とは

**サーバーで最もよく使われる OS（オペレーティングシステム）** です。

あなたが普段使う PC は Windows や macOS ですが、Web サービスのサーバー・クラウド環境はほぼ Linux で動いています。Docker のコンテナも中身は Linux です。

> **Windows ユーザーへ：**  
> Windows のコマンドプロンプト・PowerShell とは文法が異なります。Docker を使う場合はコンテナ内が Linux 環境になるため、このページのコマンドはコンテナ内でそのまま使えます。ローカルで Linux コマンドを試したい場合は **WSL 2**（Windows Subsystem for Linux）が便利です。

> **Mac ユーザーへ：**  
> macOS は Linux と同じ UNIX 系 OS のため、ターミナルコマンドの多くが共通です。このページの内容はほぼそのまま Mac でも使えます。

---

## ファイルシステムの構造

Linux のファイル構造は Windows と異なります。すべてが `/`（ルート）から始まります。

```
/                    ← ルート（最上位）
├── home/            ← ユーザーのホームディレクトリ
│   └── yamada/      ← ユーザー yamada のホーム（~ と同じ）
├── etc/             ← 設定ファイル
├── var/             ← ログ・データなど変動するファイル
│   └── log/         ← ログファイル
├── usr/             ← アプリケーション・コマンド
├── tmp/             ← 一時ファイル（再起動で消える）
└── root/            ← root ユーザーのホーム
```

---

## ファイル権限

<details>
<summary>情報工学メモ：Unix のユーザー・グループモデルとは</summary>

Linux（Unix 系 OS）では、すべてのファイルに「所有者（owner）」「グループ（group）」「その他（others）」の3層の権限が設定されています。1台のコンピューターを複数人で共有することを前提に設計されたため、ユーザーごとにアクセスできるファイルを細かく制御できます。`root`（スーパーユーザー）はすべての権限を持つ特別なユーザーで、OSの設定変更などに使います。`sudo` コマンドは「一時的に root として実行する」という意味です。

</details>

Linux ではファイルやフォルダに **誰が何をできるか** の権限が設定されています。

```bash
ls -l
```

```
-rw-r--r-- 1 yamada staff  1234 Mar  1 10:00 README.md
drwxr-xr-x 3 yamada staff    96 Mar  1 10:00 src/
```

### 権限の読み方

```
-rw-r--r--
│ │││ │││ │└ others（その他のユーザー）: r-- = 読み取りのみ
│ │││ └┘└ group（グループ）: r-- = 読み取りのみ
│ └┘└ owner（所有者）: rw- = 読み取り・書き込み
└ ファイル種別（- = ファイル、d = ディレクトリ）
```

| 記号 | 意味 | 数値 |
|------|------|------|
| `r` | 読み取り（read） | 4 |
| `w` | 書き込み（write） | 2 |
| `x` | 実行（execute） | 1 |
| `-` | 権限なし | 0 |

### chmod で権限を変更する

```bash
# 実行権限を追加
chmod +x script.sh

# 数値で指定（755 = rwxr-xr-x）
chmod 755 script.sh

# 全員に読み書き実行を付与
chmod 777 file.txt   # ← セキュリティ上、本番環境では使わない

# 所有者のみ読み書き
chmod 600 .env        # ← 秘密情報ファイルはこれが安全
```

### chown で所有者を変更する

```bash
# ファイルの所有者を yamada に変更
chown yamada README.md

# 再帰的に変更（フォルダごと）
chown -R yamada:staff /var/www/html
```

---

## よく使うコマンド

### プロセス管理

<details>
<summary>情報工学メモ：プロセスとシグナルとは</summary>

プログラムとは、ディスクに保存されたコードファイル（命令の塊）のことです。それに対して **プロセス** は、そのプログラムを実際にメモリに読み込んで「実行中の状態」にしたものです。各プロセスには **PID（プロセスID）** という固有の番号が割り当てられます。 **シグナル** はOSがプロセスに送る通知で、`kill 1234` が送る `SIGTERM` は「終了してください」という丁寧なお願い、`kill -9` の `SIGKILL` はOSが強制終了させるもので拒否できません。プロセスは「フォアグラウンド」（ターミナルを占有）か「バックグラウンド」（裏で動く）のどちらかで実行されます。

</details>

```bash
# 動いているプロセスを確認
ps aux

# 特定のプロセスを検索
ps aux | grep node

# リアルタイムでプロセス・CPU・メモリを確認
top
# （終了は q キー）

# プロセスを強制終了
kill 1234         # プロセスID を指定
kill -9 1234      # 強制終了（-9 = SIGKILL）

# プロセス名で終了
pkill node
```

### ディスク・メモリの確認

```bash
# ディスク使用量
df -h

# フォルダのサイズ
du -sh /var/log

# メモリ使用量
free -h
```

### ファイル操作

```bash
# ファイルを検索
find /var/log -name "*.log"

# ファイルの中身を検索
grep "error" /var/log/nginx/error.log
grep -r "TODO" ./src/     # 再帰的に検索

# ファイルの末尾をリアルタイム表示（ログ監視）
tail -f /var/log/nginx/access.log

# ファイルのコピー・移動・削除
cp source.txt dest.txt
mv old.txt new.txt
rm unwanted.txt
rm -rf directory/   # フォルダごと削除（注意：元に戻せない）
```

### パッケージ管理（Ubuntu/Debian）

```bash
sudo apt update          # パッケージリストを更新
sudo apt install nginx   # nginx をインストール
sudo apt remove nginx    # アンインストール
```

---

## SSH（リモートサーバーへの接続）

<details>
<summary>情報工学メモ：SSH の暗号化の仕組み（公開鍵・秘密鍵）</summary>

SSH は通信を暗号化してリモートサーバーを安全に操作するプロトコルです。鍵認証では「公開鍵」と「秘密鍵」のペアを使います。公開鍵は南京錠、秘密鍵はその鍵と考えてください。サーバーに公開鍵（南京錠）を預けておくと、対応する秘密鍵を持つ人だけが解錠してログインできます。公開鍵は誰に見られても構いませんが、秘密鍵は絶対に他人に渡してはいけません。パスワード認証と違い、通信を傍受されても秘密鍵がなければ侵入できないため、より安全です。

</details>

**SSH** （Secure Shell）を使って、ネットワーク越しにサーバーを操作します。

```bash
# 基本的な接続（パスワード認証）
ssh username@192.168.1.100

# 鍵認証で接続
ssh -i ~/.ssh/id_rsa username@192.168.1.100

# 接続を切断
exit
```

### SSH 鍵の生成

パスワードより安全な鍵認証を使うには鍵ペアを生成します。

```bash
ssh-keygen -t ed25519 -C "your@email.com"
# → ~/.ssh/id_ed25519（秘密鍵）と ~/.ssh/id_ed25519.pub（公開鍵）が生成される
```

公開鍵（`.pub`）をサーバーに登録し、秘密鍵は絶対に他人に渡さないでください。

---

## シェルスクリプト

**シェルスクリプト** とは、ターミナルのコマンドをファイルにまとめて自動実行できるようにしたものです。複数のコマンドを順番に実行したり、条件分岐させたりできます。

```bash
#!/bin/bash
# ↑ 「これはbashスクリプト」と宣言する1行目（shebang）

# 変数
DATE=$(date +%Y%m%d)   # 今日の日付（例：20240301）
BACKUP_DIR="/var/backups"

# echoでメッセージを表示
echo "バックアップを開始します: $DATE"

# 条件分岐
if [ -d "$BACKUP_DIR" ]; then
    echo "バックアップフォルダが存在します"
else
    mkdir -p "$BACKUP_DIR"
    echo "バックアップフォルダを作成しました"
fi

# 実際のバックアップ処理
tar -czf "$BACKUP_DIR/backup_$DATE.tar.gz" /var/www/html
echo "完了しました"
```

### スクリプトを実行する

```bash
# 実行権限を付与
chmod +x backup.sh

# 実行
./backup.sh
```

---

## cron（定期実行）

<details>
<summary>情報工学メモ：デーモン（常駐プロセス）とは何か</summary>

**デーモン（daemon）** とは、バックグラウンドで常に起動し続けて特定の役割を担うプロセスのことです。Web サーバー（nginx）・データベース（PostgreSQL）・cron などがこれにあたります。ユーザーがログインしていなくても動き続け、特定のイベント（時刻の到来・ネットワーク接続など）に反応して処理を行います。名前の末尾に `d` がつくことが多く（例：`sshd`・`crond`）、これは daemon の略です。

</details>

**cron** は、指定した時刻にコマンドやスクリプトを自動実行する仕組みです。バックアップ・ログの掃除・データ取得などの自動化に使います。

### crontab の書き方

```bash
# crontab を編集（エディタが開く）
crontab -e

# 現在の設定を確認
crontab -l
```

```
# 書式：分 時 日 月 曜日 コマンド
# *(アスタリスク) = 「毎」を意味する

# 毎日 2:30 にバックアップ
30 2 * * * /home/yamada/backup.sh

# 毎時 0 分に実行（毎時）
0 * * * * /home/yamada/hourly.sh

# 毎週月曜 0:00 に実行
0 0 * * 1 /home/yamada/weekly.sh

# 毎月 1 日の 3:00 に実行
0 3 1 * * /home/yamada/monthly.sh
```

### cron のログを確認する

```bash
# Ubuntu の場合
grep CRON /var/log/syslog | tail -20
```

---

## Docker との関係

Docker コンテナの中身は Linux です。コンテナ内でシェルを使うと Linux コマンドが使えます。

```bash
# コンテナ内のシェルに入る
docker compose exec web sh

# コンテナ内でコマンドを実行
ls -la          # ファイル一覧
cat /etc/os-release  # OS 情報を確認
```

---

## よくある疑問

**Q. `sudo` って何？**  
A. **S** uper **U** ser **DO** の略で、管理者権限でコマンドを実行します。インストールやシステム設定の変更に必要です。むやみに使うと危険な操作もできてしまうため注意してください。

**Q. `Permission denied` と表示される**  
A. 権限がないファイル・フォルダを操作しようとしています。`chmod` で権限を確認・変更するか、`sudo` を付けて実行してください。

**Q. `rm -rf /` は絶対にダメ？**  
A. はい。ルートディレクトリ以下の全ファイルを削除するコマンドで、OS が壊れます。スクリプト内で変数が空の場合などに意図せず実行されることがあるため、`rm -rf` を使うときは対象パスを必ず確認してください。

---

## 関連ページ

- [ターミナル](ターミナル) — コマンドの基本操作
- [Docker](Docker) — Linux コンテナの仕組み
- [セキュリティ](セキュリティ) — SSH 鍵・権限管理
- [CI/CD](CI-CD) — サーバーを使った自動化

---

[← STEP 2: 環境構築](環境構築) ／ [STEP 4: Git →](Git)
