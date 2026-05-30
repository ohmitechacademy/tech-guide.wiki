# Docker

## Docker とは

**アプリケーションとその実行環境をまるごとパッケージ化して、どこでも同じように動かせるようにするツール** です。

---

## なぜ Docker が必要か

プログラムを動かすには「環境」が必要です。たとえば Node.js のバージョン、インストールされているパッケージ、OS の設定など、様々なものが揃っていないと動きません。

Docker を使わない場合、こんな問題が起きます：

> 「自分の PC では動いたのに、別のメンバーの PC では動かない…」  
> 「先輩の環境構築手順が長すぎて、どこかでミスった…」

Docker を使うと：

```
Aさんの Mac でも
Bさんの Windows でも
本番サーバーの Linux でも
→ まったく同じ環境で動く
```

---

## 基本的な用語

最初はイメージとコンテナだけ覚えておけば大丈夫です。

| 用語 | 意味 | 例え |
|------|------|------|
| **イメージ** | 環境の設計図（テンプレート） | 料理のレシピ |
| **コンテナ** | イメージから起動した実際の環境 | レシピ通りに作った料理 |
| **Dockerfile** | イメージを作る手順を書いたファイル | レシピの書き方 |
| **Docker Compose** | 複数のコンテナをまとめて管理するツール | コース料理のセット |

---

## このプロジェクトでの使い方

### 開発環境を起動する

> リポジトリのクローン（初回のダウンロード）は [環境構築](環境構築) ページで済んでいるはずです。  
> `ota_hp` フォルダに移動してから、以下のコマンドを実行してください。

```bash
# ota_hp フォルダに移動
cd ota_hp

# コンテナを起動
docker compose up
```

ターミナルに `http://localhost:4321` と表示されたら、ブラウザでそのアドレスを開いてください。

> **初回は時間がかかることがあります。**  
> Docker がイメージをダウンロードしているためです。2回目以降は速くなります。

### 停止する

```bash
# ターミナルで Ctrl + C を押す
# または別のターミナルウィンドウで
docker compose down
```

### バックグラウンドで起動する

ターミナルを占有したくない場合は `-d` オプションをつけます。

```bash
docker compose up -d
# → ターミナルを使いながら開発できる

docker compose down
# → 止めるときはこちら
```

---

## よく使うコマンド

```bash
docker compose up          # コンテナを起動（ログをターミナルに表示）
docker compose up -d       # バックグラウンドで起動
docker compose down        # コンテナを停止・削除
docker compose logs -f     # ログをリアルタイムで確認（-d で起動中に使う）
docker compose restart     # コンテナを再起動
```

### コンテナの中に入る

何かのコマンドをコンテナ内で直接実行したい場合：

```bash
docker compose exec web sh
```

`/app #` のような表示になったらコンテナの中に入れています。  
`exit` で抜けられます。

---

## docker-compose.yml の読み方

プロジェクトのルートにある `docker-compose.yml` ファイルが、コンテナの設定を定義しています。

```yaml
services:
  web:                         # ← サービス（コンテナ）の名前
    image: node:20-alpine      # ← 使用するイメージ（Node.js 20 の軽量版）
    working_dir: /app          # ← コンテナ内の作業ディレクトリ
    volumes:
      - .:/app                 # ← ローカルのファイルをコンテナと共有
    ports:
      - "4321:4321"            # ← ホスト:コンテナ のポートマッピング
    command: npm run dev       # ← 起動時に実行するコマンド
```

> **volumes の意味：**  
> ローカルでファイルを編集すると、コンテナの中にも即座に反映されます。  
> これによって、コンテナを再起動しなくても変更がブラウザに反映されます。

---

## トラブルシューティング

### ポートが使用中というエラーが出る

```
Error: listen EADDRINUSE: address already in use :::4321
```

→ 別のプロセスが同じポートを使っています。  
まず `docker compose down` してから、もう一度 `docker compose up` してみてください。

### 変更がブラウザに反映されない

→ `docker compose restart` を試してください。  
それでも解決しない場合は `docker compose down` してから `docker compose up` で再起動します。

### パッケージを追加した場合

`package.json` に変更があった場合は、コンテナを再ビルドする必要があります。

```bash
docker compose down
docker compose up --build
```

---

## Docker をインストールする

まだインストールしていない場合は **Docker Desktop** を使うのが簡単です。

1. [Docker Desktop の公式サイト](https://www.docker.com/products/docker-desktop/) にアクセス
2. 自分の OS（Mac / Windows）に合ったものをダウンロード
3. インストールして起動する
4. インストール確認：

```bash
docker --version
docker compose version
```

バージョンが表示されれば OK です。

---

## よくある疑問

**Q. Docker を使わずに直接 `npm run dev` ではダメ？**  
A. Node.js が PC にインストールされていれば動きます。ただし、Node.js のバージョンや環境の違いで動かないことがあるため、チームでは Docker を使うことを推奨しています。

**Q. コンテナを消したらファイルも消える？**  
A. `volumes` の設定により、ローカルのファイルとコンテナが同期されています。コンテナを削除してもローカルのファイルは消えません。

---

## 関連ページ

- [Astro](Astro) — ローカルで起動するフレームワーク

---

[← STEP 13: Astro](Astro) ／ [STEP 15: Cloudflare →](Cloudflare)
