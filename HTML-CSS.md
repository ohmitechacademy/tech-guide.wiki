# HTML / CSS

## HTML とは

Webページの**構造**を定義するマークアップ言語です。タグを使って見出し・段落・画像・リンクなどを表現します。

---

## よく使うHTMLタグ

### テキスト

```html
<h1>大見出し</h1>
<h2>中見出し</h2>
<h3>小見出し</h3>
<p>段落テキスト</p>
<strong>太字</strong>
<em>斜体（強調）</em>
```

### リンク・画像

```html
<a href="https://example.com">リンクテキスト</a>
<a href="/about">内部リンク</a>

<img src="/images/logo.png" alt="ロゴ画像" width="200">
```

### リスト

```html
<!-- 番号なし -->
<ul>
  <li>項目1</li>
  <li>項目2</li>
</ul>

<!-- 番号あり -->
<ol>
  <li>手順1</li>
  <li>手順2</li>
</ol>
```

### レイアウト用タグ

```html
<header>ヘッダー</header>
<nav>ナビゲーション</nav>
<main>メインコンテンツ</main>
<section>セクション</section>
<article>記事</article>
<footer>フッター</footer>
<div>汎用ブロック要素</div>
<span>汎用インライン要素</span>
```

---

## CSS とは

HTMLに**見た目（スタイル）**を適用する言語です。色・サイズ・レイアウトなどを指定します。

---

## CSSの基本構文

```css
セレクター {
  プロパティ: 値;
}

/* 例 */
h1 {
  color: #333333;
  font-size: 2rem;
}
```

### セレクターの種類

```css
p { }           /* タグ名 */
.card { }       /* クラス名（.で始まる） */
#header { }     /* ID名（#で始まる） */
a:hover { }     /* 疑似クラス（マウスオーバー時） */
```

---

## よく使うCSSプロパティ

### テキスト

```css
color: #333;               /* 文字色 */
font-size: 16px;           /* 文字サイズ */
font-weight: bold;         /* 太さ */
line-height: 1.6;          /* 行間 */
text-align: center;        /* 整列 */
```

### ボックス

```css
width: 100%;               /* 幅 */
max-width: 1200px;         /* 最大幅 */
height: 200px;             /* 高さ */
padding: 16px;             /* 内側の余白 */
margin: 0 auto;            /* 外側の余白（中央寄せ） */
border: 1px solid #ccc;   /* 枠線 */
border-radius: 8px;        /* 角丸 */
background-color: #fff;   /* 背景色 */
```

### Flexbox（横並びレイアウト）

```css
.container {
  display: flex;
  justify-content: space-between;  /* 横方向の配置 */
  align-items: center;             /* 縦方向の配置 */
  gap: 16px;                       /* 要素間の隙間 */
}
```

---

## Astroでの使い方

Astroファイル内では `<style>` タグを使ってコンポーネントスコープのCSSを書けます。

```astro
<h1>タイトル</h1>
<p>本文</p>

<style>
  h1 {
    color: navy;
    font-size: 2rem;
  }
</style>
```

このスタイルは**そのコンポーネント内だけ**に適用されます。

---

## 関連ページ

- [Astro](Astro) — HTML/CSSを使うフレームワーク
