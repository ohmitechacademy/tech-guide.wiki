# JavaScript 基礎

## JavaScript とは

**Web ページに動きや処理を加えるためのプログラミング言語**です。

HTML が「構造」、CSS が「見た目」を担当するのに対して、JavaScript は「動き・処理」を担当します。

Astro では、ページファイル（`.astro`）の上部に JavaScript を書きます。この部分を **フロントマター** と呼びます。

> **フロントマターとは？**  
> `.astro` ファイルの冒頭を `---`（ハイフン3つ）で囲んだ領域のことです。  
> ここに書いた JavaScript はビルド時に実行され、結果を下の HTML テンプレートで使えます。

```astro
---
// ← ここがフロントマター（JavaScript を書く場所）
const title = "会社概要";
---

<!-- ← ここが HTML テンプレート -->
<h1>{title}</h1>
```

データの取得・変数定義・繰り返し処理などをフロントマターで行い、HTML テンプレートに渡します。詳しくは [Astro](Astro) ページで解説します。

このページでは、Astro でよく使う JavaScript の書き方に絞って説明します。

---

## 変数

**変数**とは、値に名前をつけて保存する箱のようなものです。

```js
const name = "近江テック・アカデミー";  // 変更しない値
let count = 0;                          // 後で変更する値
```

| キーワード | 意味 | 使うとき |
|-----------|------|---------|
| `const` | 定数（変更不可） | ほとんどの場面 |
| `let` | 変数（変更可能） | カウンターなど値が変わる場合 |

> **Astro での慣習：**  
> フロントマター内では基本的に `const` を使います。

---

## 文字列

文字列は引用符で囲みます。

```js
const message = "こんにちは";
const name = '近江テック';   // シングルクォートでも OK
```

### テンプレートリテラル（文字列の中に変数を埋め込む）

バッククォート（`` ` ``）を使うと、文字列の中に変数を `${}` で埋め込めます。

```js
const name = "太郎";
const greeting = `こんにちは、${name}さん！`;
// → "こんにちは、太郎さん！"

const year = new Date().getFullYear();
const copyright = `© ${year} 近江テック・アカデミー`;
// → "© 2025 近江テック・アカデミー"
```

---

## 配列

**配列**とは、複数の値を順番に並べたリストです。

```js
const members = ["田中", "山田", "佐藤"];

// 特定の要素を取得（0始まり）
console.log(members[0]);  // "田中"
console.log(members[2]);  // "佐藤"
```

### .map() で繰り返し処理

配列の各要素に同じ処理を行い、新しい配列を作ります。Astro で一覧表示するときによく使います。

```astro
---
const items = ["Git", "GitHub", "Astro"];
---

<ul>
  {items.map((item) => (
    <li>{item}</li>
  ))}
</ul>
```

表示結果：
```
• Git
• GitHub
• Astro
```

---

## オブジェクト

**オブジェクト**とは、関連するデータをまとめた構造です。`キー: 値` の形で書きます。

```js
const person = {
  name: "山田 太郎",
  role: "エンジニア",
  age: 25,
};

// 値の取り出し方
console.log(person.name);   // "山田 太郎"
console.log(person["role"]); // "エンジニア"
```

### Astro でのよくある使い方

お知らせ記事のデータをオブジェクトで管理する例：

```astro
---
const news = {
  title: "春のオープンキャンパスのお知らせ",
  date: "2024-03-01",
  category: "イベント",
};
---

<article>
  <h2>{news.title}</h2>
  <time>{news.date}</time>
</article>
```

---

## 条件分岐

ある条件が成立するときだけ処理を実行します。

```js
const isOpen = true;

if (isOpen) {
  console.log("営業中です");
} else {
  console.log("準備中です");
}
```

### Astro での条件レンダリング

`&&` を使って、条件が true のときだけ HTML を表示できます。

```astro
---
const isNew = true;
---

<div>
  {isNew && <span class="badge">NEW</span>}
  <h2>記事タイトル</h2>
</div>
```

三項演算子（条件 ? 真のとき : 偽のとき）を使う場合：

```astro
---
const role = "admin";
---

<p>{role === "admin" ? "管理者" : "一般ユーザー"}</p>
```

---

## Astro でよく使う処理パターン

### 現在の年を取得（コピーライト表示）

```astro
---
const year = new Date().getFullYear();
---

<footer>© {year} 近江テック・アカデミー</footer>
```

### コンテンツ一覧を取得して表示

```astro
---
import { getCollection } from 'astro:content';
const allNews = await getCollection('news');
// date の新しい順に並べ替え
allNews.sort((a, b) => b.data.date.valueOf() - a.data.date.valueOf());
---

<ul>
  {allNews.map((item) => (
    <li>
      <a href={`/news/${item.slug}`}>{item.data.title}</a>
    </li>
  ))}
</ul>
```

---

## よくある疑問

**Q. `console.log()` って何？**  
A. 値をブラウザの開発者ツール（コンソール）に出力する命令です。動作確認のデバッグによく使います。Astro のフロントマターで使うと、ターミナルに出力されます。

**Q. セミコロン（`;`）は必要？**  
A. JavaScript では行末のセミコロンは省略可能ですが、書く方が安全です。このプロジェクトでは書くことを推奨します。

**Q. `const` で宣言した変数を変えようとするとどうなる？**  
A. エラーになります。値を後で変える可能性がある場合は `let` を使ってください。

---

## 関連ページ

- [Astro](Astro) — JavaScript を使うフレームワーク
- [HTML / CSS](HTML-CSS) — Web ページの基本構造

---

[← STEP 6: Markdown](Markdown) ／ [STEP 8: ネットワーク基礎 →](ネットワーク基礎)
