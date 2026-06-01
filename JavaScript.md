# JavaScript 基礎

## JavaScript とは

**Web ページに動きや処理を加えるためのプログラミング言語** です。

HTML が「構造」、CSS が「見た目」を担当するのに対して、JavaScript は「動き・処理」を担当します。

現在では Web ブラウザの中だけでなく、サーバー（Node.js）やデスクトップアプリでも使われています。

---

## まず動かしてみる

JavaScript はブラウザだけあれば今すぐ試せます。インストール不要です。

**手順：**

1. Chrome または Safari を開く
2. `F12`（Mac は `Option + Command + I`）で開発者ツールを開く
3. 「Console」タブをクリック
4. 以下を入力して `Enter`

```js
console.log("Hello, World!");
```

`Hello, World!` と表示されれば成功です。このページのコード例はすべてコンソールで試せます。

> **`console.log()` とは？**  
> 値をコンソールに出力する命令です。プログラムの動作確認（デバッグ）に使います。

---

## 変数

**変数** とは、値に名前をつけて保存する箱です。

```js
const name = "田中 太郎";   // 変更しない値
let count = 0;              // 後で変更する値

console.log(name);   // "田中 太郎"
console.log(count);  // 0
```

| キーワード | 意味 | 使うとき |
|-----------|------|---------|
| `const` | 定数（変更不可） | ほとんどの場面 |
| `let` | 変数（変更可能） | カウンターなど値が変わる場合 |

```js
// const は再代入しようとするとエラーになる
const x = 10;
x = 20;  // TypeError: Assignment to constant variable.

// let は変更できる
let y = 10;
y = 20;  // OK
```

> **Python で言うと：**  
> Python に `const` / `let` の区別はなく、すべて `変数名 = 値` で書きます。JavaScript では「後で変更するか」を宣言時に明示します。

---

## データ型

JavaScript の主なデータ型です。

```js
// 数値（整数と小数を区別しない）
const age = 21;
const pi = 3.14;

// 文字列
const message = "こんにちは";

// 真偽値
const isOpen = true;
const isClosed = false;

// null（意図的に「値がない」を表す）
const result = null;

// undefined（まだ値が入っていない）
let score;
console.log(score);  // undefined

// typeof で型を確認できる
console.log(typeof age);      // "number"
console.log(typeof message);  // "string"
console.log(typeof isOpen);   // "boolean"
```

> **Python で言うと：**  
> Python の `int` / `float` が JS では両方 `number` 型です。Python の `None` が JS では `null` に相当します。

---

## 文字列

```js
const first = "田中";
const last = "太郎";

// 文字列の結合
const full = first + " " + last;
console.log(full);  // "田中 太郎"

// 長さ
console.log(full.length);  // 5
```

### テンプレートリテラル

バッククォート（`` ` ``）を使うと、文字列の中に変数を `${}` で埋め込めます。

```js
const name = "太郎";
const age = 21;

const greeting = `こんにちは、${name}さん！ ${age}歳ですね。`;
console.log(greeting);
// → "こんにちは、太郎さん！ 21歳ですね。"
```

> **Python で言うと：**  
> Python の f-string（`f"こんにちは{name}"`）とほぼ同じ書き方です。

---

## 演算子

```js
// 算術演算子
console.log(10 + 3);   // 13
console.log(10 - 3);   // 7
console.log(10 * 3);   // 30
console.log(10 / 3);   // 3.333...
console.log(10 % 3);   // 1  （余り）
console.log(2 ** 3);   // 8  （べき乗）

// 比較演算子（結果は true か false）
console.log(5 > 3);    // true
console.log(5 < 3);    // false
console.log(5 === 5);  // true  （値と型が等しい）
console.log(5 !== 3);  // true  （等しくない）

// 論理演算子
console.log(true && false);  // false （かつ）
console.log(true || false);  // true  （または）
console.log(!true);          // false （否定）
```

> **`===` と `==` の違い：**  
> `==` は型を無視して比較するため予期しない結果になることがあります（例：`"5" == 5` が `true`）。JavaScript では常に `===` を使う習慣をつけましょう。

---

## 条件分岐（if / else）

ある条件が成立するときだけ処理を実行します。

```js
const score = 75;

if (score >= 80) {
  console.log("優");
} else if (score >= 60) {
  console.log("良");  // ← これが実行される
} else {
  console.log("不可");
}
```

### 三項演算子

1行で条件分岐を書けます。

```js
const isAdult = age >= 18 ? "成人" : "未成年";
// 条件 ? 真のとき : 偽のとき
```

> **Python で言うと：**  
> Python の `"成人" if age >= 18 else "未成年"` と同じです。順番が違う点に注意。

---

## 繰り返し（for ループ）

```js
// 基本の for ループ
for (let i = 0; i < 5; i++) {
  console.log(i);  // 0, 1, 2, 3, 4
}

// 配列の要素を順番に処理する（for...of）
const fruits = ["りんご", "バナナ", "みかん"];

for (const fruit of fruits) {
  console.log(fruit);
}
// → "りんご"
// → "バナナ"
// → "みかん"
```

> **Python で言うと：**  
> `for fruit in fruits:` と全く同じ発想です。JavaScript では `for (const fruit of fruits)` と書きます。

---

## 配列

**配列** とは、複数の値を順番に並べたリストです。

```js
const members = ["田中", "山田", "佐藤"];

// 特定の要素を取得（0始まり）
console.log(members[0]);  // "田中"
console.log(members[2]);  // "佐藤"

// 長さ
console.log(members.length);  // 3

// 末尾に追加
members.push("鈴木");
console.log(members);  // ["田中", "山田", "佐藤", "鈴木"]
```

> **Python で言うと：**  
> JavaScript の配列（`Array`）は Python のリスト（`list`）に相当します。`.push()` は Python の `.append()` です。

### よく使う配列メソッド

**.map()：各要素を変換して新しい配列を作る**

```js
const scores = [50, 70, 90];
const doubled = scores.map((score) => score * 2);
console.log(doubled);  // [100, 140, 180]
```

**.filter()：条件に合う要素だけ取り出す**

```js
const scores = [45, 82, 67, 91, 38];
const passed = scores.filter((score) => score >= 70);
console.log(passed);  // [82, 91]
```

**.find()：条件に合う最初の要素を1つ取り出す**

```js
const members = [
  { name: "田中", role: "admin" },
  { name: "山田", role: "editor" },
];

const admin = members.find((m) => m.role === "admin");
console.log(admin.name);  // "田中"
```

**.reduce()：配列を1つの値にまとめる**

```js
const prices = [500, 1200, 800];
const total = prices.reduce((sum, price) => sum + price, 0);
console.log(total);  // 2500
```

> **Python で言うと：**  
> `.map(fn)` → リスト内包表記 `[fn(x) for x in arr]`  
> `.filter(fn)` → `[x for x in arr if fn(x)]`  
> `.reduce(fn, init)` → `functools.reduce(fn, arr, init)`

---

## 関数

**関数** とは、まとまった処理に名前をつけて繰り返し使えるようにしたものです。

```js
// 関数の定義
function greet(name) {
  return `こんにちは、${name}さん！`;
}

// 関数の呼び出し
console.log(greet("田中"));  // "こんにちは、田中さん！"
console.log(greet("山田"));  // "こんにちは、山田さん！"
```

### アロー関数（短く書く方法）

JavaScript ではよりコンパクトに関数を書ける「アロー関数」が使われます。

```js
// 通常の関数
function add(a, b) {
  return a + b;
}

// アロー関数（同じ意味）
const add = (a, b) => {
  return a + b;
};

// 処理が1行なら return と {} を省略できる
const add = (a, b) => a + b;

console.log(add(3, 5));  // 8
```

`.map()` などのメソッドでよく登場するのがこのアロー関数です。

```js
// scores.map((score) => score * 2) の (score) => score * 2 がアロー関数
const doubled = [1, 2, 3].map((n) => n * 2);  // [2, 4, 6]
```

> **Python で言うと：**  
> Python の `lambda x: x * 2` に相当します。ただし JavaScript のアロー関数は複数行の処理も書けます。

### デフォルト引数

引数が渡されなかったときのデフォルト値を設定できます。

```js
function greet(name, greeting = "こんにちは") {
  return `${greeting}、${name}さん！`;
}

console.log(greet("田中"));             // "こんにちは、田中さん！"
console.log(greet("田中", "おはよう")); // "おはよう、田中さん！"
```

---

## オブジェクト

**オブジェクト** とは、関連するデータをまとめた構造です。`キー: 値` の形で書きます。

```js
const person = {
  name: "山田 太郎",
  age: 21,
  isStudent: true,
};

// 値の取り出し方（2通り）
console.log(person.name);      // "山田 太郎"
console.log(person["age"]);    // 21

// 値の変更
person.age = 22;
console.log(person.age);  // 22
```

> **Python で言うと：**  
> JavaScript のオブジェクト `{ key: value }` は Python の辞書（`dict`）`{"key": value}` に相当します。

### オブジェクトの配列

実際のデータはこの形がよく登場します。

```js
const students = [
  { name: "田中", score: 85 },
  { name: "山田", score: 72 },
  { name: "佐藤", score: 91 },
];

// 全員の名前を表示
for (const student of students) {
  console.log(student.name);
}

// 80点以上の学生だけ取り出す
const highScorers = students.filter((s) => s.score >= 80);
console.log(highScorers);
// → [{ name: "田中", score: 85 }, { name: "佐藤", score: 91 }]
```

---

## 非同期処理（async / await）

データの取得やファイル読み込みなど、**完了まで時間がかかる処理** を扱うときに使います。

> **なぜ必要？**  
> JavaScript はブラウザ上で **シングルスレッド** で動作します（同時に1つの処理しかできません）。サーバーへのデータ取得（数百ms かかる）を「待ちながら実行」すると、その間ブラウザ全体が固まってしまいます。  
> `async/await` を使うと「この処理が終わるまで待って」と指示しつつ、待っている間に他の処理を進められます。

```js
// async をつけた関数の中で await が使える
async function fetchUserData(userId) {
  const response = await fetch(`https://api.example.com/users/${userId}`);
  const data = await response.json();
  return data;
}

// 呼び出し
fetchUserData(1).then((data) => {
  console.log(data);
});
```

> **Python で言うと：**  
> Python の `async def` / `await`（asyncio）とほぼ同じです。FastAPI もこの仕組みを使っています。

### エラーハンドリング（try / catch）

通信エラーなど、失敗する可能性がある処理をまとめて囲みます。

```js
async function fetchData(url) {
  try {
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

**DOM**（Document Object Model）とは、ブラウザが HTML を解析して作るデータ構造です。JavaScript から DOM を操作することで、ページの見た目や動作をリアルタイムに変更できます。

> **仕組み：** ブラウザは HTML を読み込むと、要素の親子関係を木構造（DOM ツリー）として内部に持ちます。JavaScript はこのツリーを書き換えることで、再読み込みなしにページを更新できます。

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

---

## Astro での JavaScript の使い方

> このセクションは [Astro](Astro) を使う場合に読んでください。

Astro では、ページファイル（`.astro`）の上部に **フロントマター** という領域があり、ここに JavaScript を書きます。

```astro
---
// フロントマター（ビルド時に実行される JavaScript）
const title = "会社概要";
const members = ["田中", "山田", "佐藤"];
---

<!-- HTML テンプレート -->
<h1>{title}</h1>

<ul>
  {members.map((name) => <li>{name}</li>)}
</ul>
```

フロントマターはサーバー側（ビルド時）で実行されるため、DOM 操作はできません。DOM 操作は `<script>` タグの中に書きます。

```astro
<button id="toggle-btn">メニューを開く</button>
<nav id="nav-menu" class="hidden">...</nav>

<script>
  // ここはブラウザで実行される
  const btn = document.getElementById("toggle-btn");
  const nav = document.getElementById("nav-menu");

  btn.addEventListener("click", () => {
    nav.classList.toggle("hidden");
  });
</script>
```

---

## よくある疑問

**Q. セミコロン（`;`）は必要？**  
A. 省略可能ですが、書く方が安全です。このプロジェクトでは書くことを推奨します。

**Q. `==` と `===` はどう違う？**  
A. `===` は値と型の両方が一致するときだけ `true`。`==` は型を変換してから比較するため予期しない結果になることがあります。常に `===` を使いましょう。

**Q. `var` というキーワードも見たけど？**  
A. 古い書き方です。スコープの扱いに落とし穴があるため、現在は `const` と `let` を使います。

---

## 関連ページ

- [HTML / CSS](HTML-CSS) — Web ページの基本構造
- [TypeScript](TypeScript) — JavaScript に型をつけた言語
- [Astro](Astro) — JavaScript を使う Web フレームワーク
- [npm / Node.js](npm) — JavaScript のパッケージ管理

---

← [STEP 9 Markdown](Markdown) ｜ [ホーム](Home) ｜ [STEP 11 TypeScript](TypeScript) →
