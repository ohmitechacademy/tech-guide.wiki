# npm / Node.js

## Node.js とは

**JavaScript をブラウザの外（自分の PC 上）で動かすための実行環境**です。

本来、JavaScript はブラウザ内でのみ動く言語でした。Node.js の登場によって、PC 上でも JavaScript が実行できるようになり、Web 開発ツールの多くが JavaScript で作られるようになりました。

Astro もその一つです。`npm run dev` や `npm run build` といったコマンドは、Node.js を使って実行されています。

---

## npm とは

**npm**（Node Package Manager）は、**Node.js のパッケージ（ライブラリ・ツール）を管理するツール**です。

Node.js をインストールすると、npm も一緒にインストールされます。

> **パッケージとは？**  
> 他の人が作った便利な機能のまとまりです。「車輪の再発明をしない」ために、世界中の開発者が公開しているコードを自分のプロジェクトで使えます。  
> たとえば Astro 自体も、npm でインストールされるパッケージです。

---

## package.json とは

プロジェクトのルートフォルダにある `package.json` は、**このプロジェクトで使うパッケージの一覧と設定を記録したファイル**です。

```json
{
  "name": "ota_hp",
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview"
  },
  "dependencies": {
    "astro": "^4.0.0"
  }
}
```

| 項目 | 意味 |
|------|------|
| `name` | プロジェクト名 |
| `scripts` | `npm run xxx` で実行できるコマンドの定義 |
| `dependencies` | このプロジェクトが必要とするパッケージの一覧 |

---

## node_modules フォルダとは

`npm install` を実行すると、`node_modules/` フォルダが自動的に作られます。これは **`package.json` に書かれたパッケージの実体（コード本体）が入るフォルダ**です。

```
ota_hp/
├── node_modules/    ← npm install で自動生成される（巨大）
├── src/
├── package.json
└── package-lock.json
```

> **node_modules は Git で管理しない**  
> `node_modules/` は何千ものファイルを含む巨大なフォルダです。  
> `.gitignore` ファイルに `node_modules/` と書くことで、Git の管理対象から除外されています。  
> `package.json` さえあれば `npm install` で誰でも再現できるため、除外しても問題ありません。

---

## よく使うコマンド

### パッケージをインストールする

```bash
npm install
```

> `package.json` に書かれたすべてのパッケージを `node_modules/` にダウンロードします。  
> リポジトリをクローンした直後や、`package.json` が変更されたときに実行します。

### 開発サーバーを起動する

```bash
npm run dev
```

> `package.json` の `scripts.dev` に書かれたコマンド（`astro dev`）を実行します。  
> ブラウザで `http://localhost:4321` を開くとサイトを確認できます。

### 本番用にビルドする

```bash
npm run build
```

> サイトを HTML/CSS ファイルに変換して `dist/` フォルダに出力します。  
> Cloudflare Pages がデプロイ時に自動で実行します。

### 特定のパッケージを追加する

```bash
npm install パッケージ名
```

> 新しいパッケージを追加します。`package.json` に自動で記録されます。

---

## Docker を使っている場合

Docker 環境では、`npm` コマンドはコンテナ内で実行する必要があります。

```bash
# コンテナ内で npm install を実行
docker compose exec web npm install

# または、コンテナを再ビルドする
docker compose up --build
```

通常の `npm run dev` は Docker が自動で実行してくれるので、手動で実行する必要はほとんどありません。

---

## よくある疑問

**Q. `npm install` と `npm i` は同じ？**  
A. はい、`i` は `install` の省略形です。どちらも同じ動作をします。

**Q. `node_modules` を誤って削除してしまった場合は？**  
A. `npm install` を実行すれば再作成されます。問題ありません。

**Q. `package-lock.json` って何？**  
A. パッケージの正確なバージョンを記録したファイルです。チームで全員が同じバージョンを使えるよう、Git で管理します。基本的に手動で編集しないでください。

---

## 関連ページ

- [環境構築](環境構築) — Node.js のインストール方法
- [Astro](Astro) — npm を使って動かすフレームワーク
- [Docker](Docker) — コンテナ内での npm 実行

---

[← STEP 6: Markdown](Markdown) ／ [STEP 8: JavaScript 基礎 →](JavaScript)
