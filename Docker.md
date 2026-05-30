# Docker

## Dockerとは

アプリケーションとその実行環境を**コンテナ**としてパッケージ化するツールです。「自分のPCでは動くのに…」という環境差異の問題を解消できます。

---

## なぜDockerを使うか

| 課題 | Dockerでの解決 |
|------|---------------|
| Node.jsのバージョンがメンバーごとに違う | コンテナ内のバージョンで統一 |
| 環境構築手順が複雑 | `docker compose up` 一発で起動 |
| 本番環境との差異 | 同じコンテナイメージを使用 |

---

## 基本的な用語

| 用語 | 意味 |
|------|------|
| イメージ | コンテナの設計図（読み取り専用） |
| コンテナ | イメージから起動した実行環境 |
| Dockerfile | イメージのビルド手順を書いたファイル |
| Docker Compose | 複数コンテナをまとめて管理するツール |

---

## よく使うコマンド

### Docker Compose（このプロジェクトではこちらを使用）

```bash
docker compose up        # コンテナを起動
docker compose up -d     # バックグラウンドで起動
docker compose down      # コンテナを停止・削除
docker compose logs -f   # ログをリアルタイムで確認
```

### コンテナ内での操作

```bash
docker compose exec web sh   # コンテナ内のシェルに入る
docker compose exec web npm install  # コンテナ内でコマンドを実行
```

---

## このプロジェクトでの使い方

### 開発環境の起動

```bash
# リポジトリをクローン
git clone https://github.com/ohmitechacademy/ota_hp.git
cd ota_hp

# コンテナを起動
docker compose up

# ブラウザで http://localhost:4321 を開く
```

### 停止する

```bash
# 起動中のターミナルで Ctrl + C を押す

# または別のターミナルで
docker compose down
```

---

## docker-compose.yml の読み方

```yaml
services:
  web:                        # サービス名
    image: node:20-alpine     # 使用するイメージ
    working_dir: /app         # 作業ディレクトリ
    volumes:
      - .:/app                # ホストのファイルをコンテナにマウント
    ports:
      - "4321:4321"           # ホスト:コンテナ のポートマッピング
    command: npm run dev      # 起動時に実行するコマンド
```

---

## トラブルシューティング

### ポートが使用中のエラー

```
Error: address already in use
```

→ 他のプロセスが同じポートを使っています。`docker compose down` してから再起動してください。

### 変更が反映されない

→ ボリュームマウントが効いていれば自動反映されます。反映されない場合は `docker compose restart` を試してください。

### パッケージを追加した後

```bash
# コンテナ内でインストール
docker compose exec web npm install <パッケージ名>
```

---

## 関連ページ

- [Astro](Astro) — ローカルで起動するフレームワーク
