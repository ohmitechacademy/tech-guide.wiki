# Astro

## Astroとは

コンテンツ重視のWebサイト構築に特化した**静的サイトジェネレーター**です。HTMLとして出力されるため高速で、ブログやコーポレートサイトに適しています。

---

## プロジェクト構造

```
ota_hp/
├── public/          # 画像・フォントなど静的ファイル
├── src/
│   ├── components/  # 再利用可能なUIパーツ
│   ├── layouts/     # ページ共通のレイアウト
│   ├── pages/       # ページファイル（ルーティングに対応）
│   └── content/     # MarkdownやJSONのコンテンツ
├── astro.config.mjs # Astro設定ファイル
└── package.json
```

### ルーティングのルール

`src/pages/` 内のファイルがそのままURLになります。

| ファイル | URL |
|----------|-----|
| `src/pages/index.astro` | `/` |
| `src/pages/about.astro` | `/about` |
| `src/pages/blog/index.astro` | `/blog` |

---

## よく使うコマンド

```bash
npm install          # 依存パッケージをインストール
npm run dev          # 開発サーバーを起動（http://localhost:4321）
npm run build        # 本番用にビルド（distフォルダに出力）
npm run preview      # ビルド結果をプレビュー
```

---

## .astro ファイルの基本構造

```astro
---
// フロントマター（JavaScriptを記述）
const title = "ページタイトル";
---

<!-- HTMLテンプレート -->
<html lang="ja">
  <head>
    <title>{title}</title>
  </head>
  <body>
    <h1>{title}</h1>
  </body>
</html>
```

`---` で囲まれた部分にJavaScriptを書き、その下にHTMLを書きます。

---

## コンポーネントの使い方

```astro
---
import Header from '../components/Header.astro';
import Footer from '../components/Footer.astro';
---

<Header />
<main>
  <p>コンテンツ</p>
</main>
<Footer />
```

---

## コンテンツ管理（Content Collections）

`src/content/` フォルダに Markdown ファイルを置いてコンテンツを管理できます。

```
src/content/
└── news/
    ├── 2024-01-15.md
    └── 2024-02-01.md
```

```md
---
title: "お知らせタイトル"
date: 2024-01-15
---

本文をここに書きます。
```

---

## 関連ページ

- [HTML / CSS](HTML-CSS) — Astroテンプレート内で使う基礎知識
- [Docker](Docker) — ローカル開発環境の構築
- [Cloudflare](Cloudflare) — ビルド・デプロイ
