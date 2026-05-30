# Astro

## Astroとは

**Webサイトを効率よく作るためのフレームワーク** です。

> **フレームワークとは？**  
> ゼロから家を建てる代わりに、あらかじめ柱や壁の仕組みが用意されたキットを使う、というイメージです。  
> よく使う機能がすでに用意されているので、一から作るよりも速く・安全に開発できます。

Astro はブログやコーポレートサイトなど「コンテンツ重視のサイト」に特化しており、最終的には **通常の HTML/CSS ファイルとして出力されるため、表示が非常に高速** です。

---

## プロジェクト構造

`ota_hp` を開くと、以下のようなフォルダ構成になっています。

```
ota_hp/
├── public/          # 画像・フォント・favicon など「そのまま使うファイル」
├── src/
│   ├── components/  # ヘッダー・フッターなど、繰り返し使うパーツ
│   ├── layouts/     # ページ全体の枠組み（共通レイアウト）
│   ├── pages/       # 各ページのファイル（URLと対応する）
│   └── content/     # お知らせ・ブログ記事などのコンテンツ
├── astro.config.mjs # Astroの設定ファイル（基本的に触らない）
└── package.json     # 使用しているパッケージの一覧（基本的に触らない）
```

### どこを主に触るか

| やりたいこと | 触るフォルダ |
|-------------|------------|
| ページの内容を変える | `src/pages/` |
| ヘッダー・フッターを変える | `src/components/` |
| お知らせを追加する | `src/content/` |
| 画像を追加する | `public/` |

---

## URL とファイルの対応

`src/pages/` に置いたファイルが、そのままサイトの URL になります。

| ファイルのパス | サイトのURL |
|----------------|------------|
| `src/pages/index.astro` | `/`（トップページ） |
| `src/pages/about.astro` | `/about` |
| `src/pages/news/index.astro` | `/news` |

---

## 開発サーバーを起動する

コードを編集しながらブラウザでリアルタイムに確認する方法です。

```bash
# ota_hp フォルダに移動してから
npm run dev
```

ターミナルに `http://localhost:4321` と表示されたら、ブラウザでそのアドレスを開いてください。  
ファイルを保存するたびに、ブラウザが自動で更新されます。

> **localhost とは？**  
> 自分の PC の中だけで動いているサーバーのことです。インターネットには公開されていないので、安心して変更を確認できます。

終了するときは、ターミナルで `Ctrl + C` を押してください。

---

## .astro ファイルの基本構造

Astro のページファイルは `.astro` という拡張子で、大きく 2 つの部分に分かれています。

```astro
---
// ① フロントマター（JavaScript を書く場所）
const title = "会社概要";
const year = new Date().getFullYear();
---

<!-- ② HTML テンプレート（ページの見た目を書く場所） -->
<html lang="ja">
  <head>
    <title>{title}</title>
  </head>
  <body>
    <h1>{title}</h1>
    <p>© {year} 近江テック・アカデミー</p>
  </body>
</html>
```

`---` で囲まれた上の部分に JavaScript を書き、下の HTML テンプレートの中で `{変数名}` として使えます。

---

## コンポーネントを使う

ヘッダーやフッターなど **複数のページで共通して使うパーツ** は、コンポーネントとして切り出します。  
一箇所を修正するだけで、すべてのページに反映されるので便利です。

```astro
---
// 他のファイルからコンポーネントを読み込む
import Header from '../components/Header.astro';
import Footer from '../components/Footer.astro';
---

<Header />

<main>
  <h1>ページの内容</h1>
</main>

<Footer />
```

---

## コンテンツを管理する（お知らせ・ブログなど）

`src/content/` フォルダに Markdown ファイルを置くことで、お知らせや記事を管理できます。

> **Markdown とは？**  
> `#` で見出し、`**` で太字など、シンプルな記号で文章を装飾できる書き方のルールです。  
> この Wiki も Markdown で書かれています。

```
src/content/
└── news/
    ├── 2024-01-15.md   ← お知らせ記事
    └── 2024-02-01.md   ← お知らせ記事
```

各ファイルの先頭に、タイトルや日付などの情報を書きます。

```md
---
title: "春のオープンキャンパスのお知らせ"
date: 2024-03-01
---

本文をここに書きます。**太字**や[リンク](https://example.com)も使えます。
```

---

## よく使うコマンド

```bash
npm install        # パッケージをインストール（初回・package.json が変わったとき）
npm run dev        # 開発サーバーを起動
npm run build      # 本番用にビルド（Cloudflare Pages が自動で実行）
npm run preview    # ビルド結果をローカルでプレビュー
```

---

## よくある疑問

**Q. `.astro` ファイルと `.html` ファイルの違いは？**  
A. `.astro` ファイルはビルド時に `.html` に変換されます。JavaScript で動的な処理を書けたり、コンポーネントを使えたりするのが利点です。

**Q. 画像はどこに置く？**  
A. `public/images/` フォルダに置くのが一般的です。`public/` に置いたファイルは `src` 属性でそのまま参照できます（例：`<img src="/images/photo.jpg">`）。

---

## 関連ページ

- [HTML / CSS](HTML-CSS) — テンプレート内で使う基礎知識
- [Docker](Docker) — ローカル開発環境の構築
- [Cloudflare](Cloudflare) — ビルド・デプロイの仕組み

---

[← STEP 8: JavaScript 基礎](JavaScript) ／ [STEP 10: Docker →](Docker)
