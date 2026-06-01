# JavaScript 基礎

## JavaScript とは

**Web ページに動きや処理を加えるためのプログラミング言語** です。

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

**変数** とは、値に名前をつけて保存する箱のようなものです。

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

> **Python で言うと：**  
> Python に `const` / `let` の区別はなく、すべて `変数名 = 値` で書きます。JavaScript では「後で変更するか」を宣言時に明示します。`const` ≒ 変更しない変数、`let` ≒ 通常の変数、というイメージです。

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

**配列** とは、複数の値を順番に並べたリストです。

```js
const members = ["田中", "山田", "佐藤"];

// 特定の要素を取得（0始まり）
console.log(members[0]);  // "田中"
console.log(members[2]);  // "佐藤"
```

> **Python で言うと：**  
> JavaScript の配列（`Array`）は Python のリスト（`list`）に相当します。`[1, 2, 3]` の表記は全く同じです。インデックスが 0 始まりなのも同じです。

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

**オブジェクト** とは、関連するデータをまとめた構造です。`キー: 値` の形で書きます。

> **Python で言うと：**  
> JavaScript のオブジェクト `{ key: value }` は Python の辞書（`dict`）`{"key": value}` に相当します。アクセス方法も `obj.name` （ドット記法）と `obj["name"]` の両方が使えます（Python では後者のみ）。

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

## 配列の便利なメソッド

`.map()` 以外にも、よく使う配列メソッドを覚えておきましょう。

> **Python で言うと：**  
> `.map(fn)` は Python のリスト内包表記 `[fn(x) for x in arr]` または `list(map(fn, arr))` に相当します。

### .filter()：条件に合う要素だけ取り出す

```js
const scores = [45, 82, 67, 91, 38];

// 70点以上だけ取り出す
const passed = scores.filter((score) => score >= 70);
console.log(passed);  // [82, 91]

// Astro での例：公開済み記事だけ表示
const published = allNews.filter((item) => item.data.published === true);
```

> **Python で言うと：**  
> `.filter(fn)` は `[x for x in arr if fn(x)]` に相当します。

### .find()：条件に合う最初の要素を1つ取り出す

```js
const members = [
  { name: "田中", role: "admin" },
  { name: "山田", role: "editor" },
];

const admin = members.find((m) => m.role === "admin");
console.log(admin.name);  // "田中"
```

### .reduce()：配列を1つの値にまとめる

```js
const prices = [500, 1200, 800];

// 合計を計算
const total = prices.reduce((sum, price) => sum + price, 0);
console.log(total);  // 2500
```

---

## 非同期処理（async / await）

> **情報工学メモ：シングルスレッドとイベントループ（なぜ JS に非同期が必要か）**  
> JavaScript はブラウザ上で **シングルスレッド** で動作します。これは「同時に1つの処理しかできない」という意味です。もしサーバーへのデータ取得（数百ms かかる）を「待ちながら実行」すると、その間ブラウザ全体が固まってしまいます。これを解決するのが **イベントループ** の仕組みです。時間のかかる処理をOS側に委ね（「終わったら教えて」と登録して）、メインスレッドは他の処理を続けます。処理が完了するとコールバック（`await` の再開）がイベントキューに積まれ、順番に実行されます。`async/await` はこの非同期の仕組みを、Python の `await` と同じように直感的に書けるようにした構文です。

データの取得やファイル読み込みなど、 **完了まで時間がかかる処理** を扱うときに使います。

> **Python で言うと：**  
> Python にも `async def` / `await` があります（`asyncio` モジュール）。FastAPI もこの仕組みを使っており、書き方はほぼ同じです。JavaScript は非同期がより中心的な言語設計になっています。

> **なぜ必要？**  
> JavaScript は基本的に上から順に実行されますが、サーバーへのデータ取得など時間のかかる処理を待たずに次の行を実行してしまいます。`async/await` を使うと「この処理が終わるまで待って」と指示できます。

```js
// async をつけた関数の中で await が使える
async function fetchNewsData() {
  const response = await fetch("https://api.example.com/news");
  const data = await response.json();
  return data;
}
```

Astro のフロントマターでもよく使います。

```astro
---
// await を使ってデータを取得してからページを生成する
import { getCollection } from 'astro:content';
const allNews = await getCollection('news');
---
```

---

## エラーハンドリング（try / catch）

処理が失敗したときに、プログラムが止まらないように対処する仕組みです。

```js
async function fetchData(url) {
  try {
    // 試みる処理
    const response = await fetch(url);
    if (!response.ok) {
      throw new Error(`HTTPエラー: ${response.status}`);
    }
    const data = await response.json();
    return data;
  } catch (error) {
    // 失敗したときの処理
    console.error("データ取得に失敗しました:", error.message);
    return null;
  } finally {
    // 成功・失敗に関わらず必ず実行される
    console.log("処理完了");
  }
}
```

---

## DOM 操作（ブラウザでのインタラクション）

> **情報工学メモ：ブラウザのレンダリングエンジンとは**  
> ブラウザには **レンダリングエンジン** と呼ばれる部品があり、受け取った HTML・CSS を解析して画面に表示します（Chrome は Blink、Safari は WebKit など）。HTML を解析すると要素の親子関係を木構造で表した **DOM ツリー** が作られ、CSS を解析すると **CSSOM ツリー** が作られます。この2つを組み合わせて「どこに何を表示するか」を計算し（レイアウト）、最終的に画面に描画（ペイント）します。JavaScript から DOM を操作するとこのツリーが変更され、ブラウザが再描画を行います。

**DOM** （Document Object Model）とは、ブラウザが HTML を解析して作るデータ構造です。JavaScript から DOM を操作することで、ページの見た目や動作をリアルタイムに変更できます。

> **Astro について：** Astro はビルド時に HTML を生成するため、フロントマター内では DOM 操作はできません。DOM 操作は `<script>` タグ内や、クライアントサイドのコンポーネント（React など）で使います。

### 要素を取得する

```js
// id で取得（1つ）
const header = document.getElementById("header");

// セレクターで取得（最初の1つ）
const button = document.querySelector(".btn-primary");

// セレクターで取得（全部）
const items = document.querySelectorAll(".nav-item");
```

### 要素を操作する

```js
// テキストを変更
button.textContent = "クリックされました";

// スタイルを変更
header.style.backgroundColor = "#333";

// クラスを追加・削除
button.classList.add("active");
button.classList.remove("hidden");
button.classList.toggle("open");   // あれば削除、なければ追加
```

### イベントリスナー

ボタンのクリックや入力など、ユーザーの操作に反応する処理です。

```js
const button = document.querySelector("#submit-btn");

// クリックされたときの処理
button.addEventListener("click", () => {
  console.log("ボタンがクリックされました");
  button.textContent = "送信済み";
  button.disabled = true;
});

// フォームの入力内容を取得
const input = document.querySelector("#name-input");
input.addEventListener("input", (event) => {
  console.log("入力値:", event.target.value);
});
```

### Astro での `<script>` タグ

Astro ファイルの中に `<script>` タグを書くと、クライアントサイド（ブラウザ）で実行されます。

```astro
<button id="toggle-btn">メニューを開く</button>
<nav id="nav-menu" class="hidden">...</nav>

<script>
  const btn = document.getElementById("toggle-btn");
  const nav = document.getElementById("nav-menu");

  btn.addEventListener("click", () => {
    nav.classList.toggle("hidden");
  });
</script>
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

[← STEP 9: Markdown](Markdown) ／ [STEP 11: TypeScript →](TypeScript)


---

← [STEP 9 Markdown](Markdown) ｜ [ホーム](Home) ｜ [STEP 11 TypeScript](TypeScript) →
