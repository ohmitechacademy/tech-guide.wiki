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

## レイアウト（共通の枠組み）

複数のページで同じヘッダー・フッター・`<head>` タグを使いたい場合は、 **レイアウト** を使います。

```astro
<!-- src/layouts/BaseLayout.astro -->
---
interface Props {
  title: string;
  description?: string;
}
const { title, description = "近江テック・アカデミー公式サイト" } = Astro.props;
---

<html lang="ja">
  <head>
    <meta charset="UTF-8" />
    <meta name="description" content={description} />
    <title>{title} | 近江テック・アカデミー</title>
    <link rel="stylesheet" href="/styles/global.css" />
  </head>
  <body>
    <header><!-- 共通ヘッダー --></header>

    <main>
      <slot />  <!-- ← ここに各ページの内容が挿入される -->
    </main>

    <footer><!-- 共通フッター --></footer>
  </body>
</html>
```

各ページからレイアウトを使う：

```astro
<!-- src/pages/about.astro -->
---
import BaseLayout from '../layouts/BaseLayout.astro';
---

<BaseLayout title="会社概要">
  <h1>会社概要</h1>
  <p>近江テック・アカデミーについて...</p>
</BaseLayout>
```

`<slot />` の位置にページ固有のコンテンツが差し込まれます。

---

## 動的ルーティング

記事ページのように「URL が動的に変わるページ」は、ファイル名を `[slug].astro` のように角括弧で囲むことで実現します。

> **slug とは：** URL に使われる記事の識別子です。`/news/2024-spring-camp` の `2024-spring-camp` の部分がスラッグです。スペースや日本語を含まず、ハイフン区切りの短い文字列で表現します。

```
src/pages/news/[slug].astro
→ /news/2024-spring-camp
→ /news/2024-open-campus
など、すべての記事に対応
```

### getStaticPaths でページを生成する

> **静的サイト生成（SSG：Static Site Generation）とは：** サーバーにアクセスするたびにページを作るのではなく、**ビルド時に全ページの HTML をあらかじめ生成しておく**方式です。生成済みの HTML をそのまま返すだけなので表示が速く、サーバーの負荷も小さいのが特徴です。Astro はデフォルトで SSG を採用しています。

静的サイトでは、ビルド時にどの URL のページを生成するかを `getStaticPaths` で明示します。

```astro
<!-- src/pages/news/[slug].astro -->
---
import { getCollection } from 'astro:content';
import BaseLayout from '../../layouts/BaseLayout.astro';

// ビルド時に呼ばれ、生成するURLの一覧を返す
export async function getStaticPaths() {
  const allNews = await getCollection('news');
  return allNews.map((item) => ({
    params: { slug: item.slug },   // URL の [slug] 部分
    props: { item },               // ページに渡すデータ
  }));
}

const { item } = Astro.props;
const { Content } = await item.render();
---

<BaseLayout title={item.data.title}>
  <article>
    <h1>{item.data.title}</h1>
    <time>{item.data.date}</time>
    <Content />   <!-- Markdown の本文 -->
  </article>
</BaseLayout>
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

> **情報工学メモ：ビルドとは何か（ソースコード→成果物の変換）**  
> **ビルド** とは、人間が書いたソースコード（`.astro`・`.ts`・`.css` など）をブラウザやサーバーが実行できる形式（HTML・JavaScript・CSS）に変換するプロセス全体を指します。Astro の `npm run build` では、TypeScript のトランスパイル、コンポーネントの展開、Markdown のレンダリング、画像の最適化、ファイルの圧縮（minify）などが一括で行われ、`dist/` フォルダに配置可能な成果物が出力されます。開発時の `npm run dev` はファイルを保存するたびに即時変換するため速いですが、最適化は省略されています。本番デプロイ前には必ずビルドが必要です。

```bash
npm install        # パッケージをインストール（初回・package.json が変わったとき）
npm run dev        # 開発サーバーを起動（localhost のみ・デプロイなし）
npm run build      # 本番用にビルド → dist/ フォルダに HTML/CSS/JS を出力
npm run preview    # ビルド結果をローカルでプレビュー（本番に近い状態を確認）
```

### 開発からデプロイまでの流れ

```
① npm run dev     → ローカルで確認（localhost:4321）
      ↓
② コードを編集・確認を繰り返す
      ↓
③ git commit → git push → Pull Request → main にマージ
      ↓
④ Cloudflare Pages が npm run build を自動実行
      ↓
⑤ dist/ の中身がサーバーに配置される（＝デプロイ完了）
      ↓
⑥ 本番サイトに反映
```

> `npm run build` は手動で実行する必要はありません。main ブランチへのマージをきっかけに Cloudflare Pages が自動で実行します。ローカルで事前にビルドを確認したい場合（エラーの予防など）のみ手動実行します。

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

[← STEP 12: npm / Node.js](npm) ／ [STEP 14: Docker →](Docker)


---

← [STEP 12 npm / Node.js](npm) ｜ [ホーム](Home) ｜ [STEP 14 Docker](Docker) →
