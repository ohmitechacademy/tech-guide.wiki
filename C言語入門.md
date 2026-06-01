# C 言語入門

> コース 0 の最初のページです。「プログラムを書くとどうやって動くのか」をコンピュータに最も近い視点で学びます。

---

## なぜ C 言語から始めるのか

Python や JavaScript は「細かいことをやってくれる」言語です。メモリの確保・解放、型の扱い、実行の仕組みをすべて裏で自動処理します。

C 言語はそれらを **自分で書く** 言語です。面倒に聞こえますが、これによって

- プログラムが実際にメモリの何番地に何を置いているか
- 関数呼び出しのときに何が起きているか
- ループが遅い・速いの理由はどこにあるか

が見えるようになります。OS・ネットワーク・データベースなど「コンピュータの核心」はほぼ C で書かれており、C を学ぶことはそれらを読み解く共通言語を得ることでもあります。

---

## コンパイルと実行

Python や JavaScript は書いたコードをそのまま実行できます（インタープリタ言語）。  
C はいちど **コンパイル**（翻訳）してから実行します。

```
ソースコード (.c)
    ↓ gcc（コンパイラ）が翻訳
機械語 (実行ファイル)
    ↓ CPU が直接実行
```

**最初のプログラムを動かしてみる：**

```c
#include <stdio.h>

int main(void) {
    printf("Hello, World!\n");
    return 0;
}
```

**コンパイルと実行（ターミナル）：**

```bash
gcc hello.c -o hello   # コンパイル（hello という実行ファイルを作る）
./hello                 # 実行
```

出力：
```
Hello, World!
```

> **各行の意味：**
> - `#include <stdio.h>`：標準入出力ライブラリを取り込む（`printf` を使うために必要）
> - `int main(void)`：プログラムの開始点。OS はここから実行を始める
> - `return 0;`：「正常終了」を OS に伝える

---

## データ型

C では変数を使う前に **型** を宣言しなければなりません。

```c
int    age = 21;          // 整数（-2億〜2億程度）
long   population = 1000000000L; // 大きい整数
float  pi = 3.14f;        // 小数（精度低め）
double precise = 3.14159; // 小数（精度高め）
char   grade = 'A';       // 1文字
```

| 型 | サイズ（目安） | 範囲（目安） |
|----|--------------|------------|
| `char` | 1 バイト | -128 〜 127 |
| `int` | 4 バイト | 約 ±21 億 |
| `long` | 8 バイト | 約 ±920 京 |
| `float` | 4 バイト | 小数（約 7 桁精度） |
| `double` | 8 バイト | 小数（約 15 桁精度） |

> **なぜサイズが決まっているのか？**  
> コンピュータはメモリを「何バイト使うか」を事前に知りたがります。型を宣言することで「ここに 4 バイト確保する」と決まり、CPU が効率よく処理できます。

### 型の変換

```c
int   a = 7;
int   b = 2;
double result;

result = a / b;         // 3  ← 整数÷整数 は整数になる（切り捨て）
result = (double)a / b; // 3.5 ← キャストで double に変換してから割る
```

---

## 変数と演算子

```c
int x = 10;
int y = 3;

printf("%d\n", x + y);  // 13
printf("%d\n", x - y);  // 7
printf("%d\n", x * y);  // 30
printf("%d\n", x / y);  // 3  （整数除算）
printf("%d\n", x % y);  // 1  （余り）
```

**インクリメント・デクリメント：**

```c
int i = 5;
i++;   // i = 6（後置インクリメント）
i--;   // i = 5（後置デクリメント）
++i;   // i = 6（前置インクリメント）
```

**printf の書式指定子：**

| 書式 | 型 | 例 |
|------|----|---|
| `%d` | int | `printf("%d", 42)` → `42` |
| `%f` | float / double | `printf("%.2f", 3.14159)` → `3.14` |
| `%c` | char | `printf("%c", 'A')` → `A` |
| `%s` | 文字列 | `printf("%s", "hello")` → `hello` |

---

## 入力（scanf）

```c
#include <stdio.h>

int main(void) {
    int age;
    printf("年齢を入力してください: ");
    scanf("%d", &age);   // & はアドレス演算子（後述）
    printf("あなたは %d 歳です。\n", age);
    return 0;
}
```

> **`&age` の `&` は何？**  
> `scanf` は「変数に値を書き込む」必要があります。そのために変数のメモリ上の住所（アドレス）を渡します。`&age` は「age が置かれているメモリの番地」です。これがポインタの入口です（詳しくは後述）。

---

## 条件分岐

```c
int score = 75;

if (score >= 80) {
    printf("優\n");
} else if (score >= 60) {
    printf("良\n");   // ← これが実行される
} else {
    printf("不可\n");
}
```

**switch 文：**

値が決まった候補のどれかに当たるときに使います。

```c
char grade = 'B';

switch (grade) {
    case 'A':
        printf("優秀\n");
        break;
    case 'B':
        printf("良好\n");   // ← これが実行される
        break;
    case 'C':
        printf("普通\n");
        break;
    default:
        printf("不明\n");
}
```

> **`break` を忘れると？**  
> 次の `case` にそのまま落ちていきます（フォールスルー）。意図しないバグの原因になるので必ず書く習慣をつけましょう。

---

## 繰り返し

**for ループ：**

```c
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);   // 0, 1, 2, 3, 4
}
```

**while ループ：**

```c
int n = 1;
while (n <= 10) {
    printf("%d ", n);
    n++;
}
// → 1 2 3 4 5 6 7 8 9 10
```

**do-while ループ（最低1回は実行される）：**

```c
int input;
do {
    printf("1〜10の数を入力: ");
    scanf("%d", &input);
} while (input < 1 || input > 10);
```

---

## 配列

**配列** とは同じ型の値を連続して並べたメモリ領域です。

```c
int scores[5] = {85, 72, 91, 68, 79};

// アクセス（0始まり）
printf("%d\n", scores[0]);  // 85
printf("%d\n", scores[4]);  // 79

// 全要素を表示
for (int i = 0; i < 5; i++) {
    printf("scores[%d] = %d\n", i, scores[i]);
}
```

> **配列とメモリ：**  
> `int scores[5]` は「int（4バイト）× 5 = 20バイト」を連続したメモリ領域に確保します。`scores[0]` はその先頭番地、`scores[1]` は4バイト後ろ、というように並んでいます。

**配列の要素数：**

```c
int n = sizeof(scores) / sizeof(scores[0]);   // 20 / 4 = 5
```

---

## 文字列

C に文字列型はありません。`char` の配列で表します。

```c
char name[] = "田中太郎";  // 末尾に '\0'（ヌル文字）が自動で入る
printf("%s\n", name);
```

> **ヌル文字（`\0`）とは？**  
> 文字列の終わりを示す特殊文字（値は 0）です。`"hello"` は実際には `{'h','e','l','l','o','\0'}` の 6 文字分の配列として保存されます。`printf` などはこの `\0` が来るまで読み続けます。

**文字列操作（`<string.h>`）：**

```c
#include <string.h>

char s1[] = "Hello";
char s2[] = "World";

printf("%zu\n", strlen(s1));   // 5（長さ）
strcmp(s1, s2);                 // 0なら等しい、負なら s1 < s2、正なら s1 > s2
```

---

## 関数

```c
#include <stdio.h>

// 関数のプロトタイプ宣言（main より前に書く）
int add(int a, int b);
int factorial(int n);

int main(void) {
    printf("%d\n", add(3, 5));       // 8
    printf("%d\n", factorial(5));    // 120
    return 0;
}

// 関数の定義
int add(int a, int b) {
    return a + b;
}

// 再帰関数
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}
```

> **プロトタイプ宣言とは？**  
> C はソースを上から読むため、`main` より後に定義された関数を `main` から呼ぶには、先に「こういう関数が存在する」と宣言が必要です。

---

## ポインタ

C の最重要概念です。**ポインタとは「メモリの番地（アドレス）を格納する変数」** です。

```c
int x = 42;
int *p = &x;   // p は「int を指すポインタ」。&x は x のアドレス

printf("x の値: %d\n", x);       // 42
printf("x のアドレス: %p\n", &x); // 例: 0x7fff5fbff5ac
printf("p が指す値: %d\n", *p);  // 42 （*p で「p が指す場所の値」を取得）
```

**アドレス演算子とデリファレンス演算子：**

| 演算子 | 意味 | 例 |
|--------|------|----|
| `&` | 変数のアドレスを取得 | `&x` → `0x7fff...` |
| `*` | アドレスが指す値を取得（デリファレンス） | `*p` → `42` |

**ポインタ経由で値を変更する：**

```c
*p = 100;              // p が指す場所（= x）に 100 を書き込む
printf("%d\n", x);     // 100
```

### ポインタが必要な理由：関数で値を変更する

C では関数の引数は **コピー** されます（値渡し）。ポインタを使うと呼び出し元の変数を直接変更できます。

```c
void swap(int *a, int *b) {
    int tmp = *a;
    *a = *b;
    *b = tmp;
}

int main(void) {
    int x = 3, y = 7;
    swap(&x, &y);
    printf("x=%d, y=%d\n", x, y);  // x=7, y=3
    return 0;
}
```

---

## 動的メモリ管理

配列のサイズを実行時に決めたいとき、**ヒープ** 領域にメモリを確保します。

```c
#include <stdlib.h>

int n = 5;
int *arr = malloc(n * sizeof(int));  // 5個分の int を確保

if (arr == NULL) {
    printf("メモリ確保失敗\n");
    return 1;
}

for (int i = 0; i < n; i++) {
    arr[i] = i * 10;
}

// 使い終わったら必ず解放する
free(arr);
arr = NULL;
```

> **malloc と free：**  
> `malloc` でヒープ領域を確保し、使い終わったら `free` で解放します。`free` を忘れると **メモリリーク**（プログラムが終わるまでメモリが占有され続ける）が起きます。Python や JavaScript ではガベージコレクタが自動でやってくれますが、C では自分で管理します。

**スタックとヒープの違い：**

| | スタック | ヒープ |
|--|---------|--------|
| 確保方法 | 変数宣言で自動 | `malloc` で手動 |
| 解放方法 | 関数を抜けると自動 | `free` で手動 |
| サイズ | コンパイル時に決まる | 実行時に決められる |
| 速度 | 速い | 遅い（管理コストがある） |

---

## 構造体

複数のデータをまとめた自分だけの型を定義できます。

```c
#include <stdio.h>
#include <string.h>

// 構造体の定義
struct Student {
    char name[50];
    int  age;
    double gpa;
};

int main(void) {
    struct Student s;
    strcpy(s.name, "田中太郎");
    s.age = 21;
    s.gpa = 3.8;

    printf("名前: %s\n", s.name);
    printf("年齢: %d\n", s.age);
    printf("GPA : %.1f\n", s.gpa);
    return 0;
}
```

**typedef で短く書く：**

```c
typedef struct {
    char name[50];
    int  age;
    double gpa;
} Student;

Student s;   // struct Student s; の代わりに使える
```

---

## ファイル入出力

```c
#include <stdio.h>

int main(void) {
    // ファイルへの書き込み
    FILE *fp = fopen("output.txt", "w");
    if (fp == NULL) {
        printf("ファイルを開けません\n");
        return 1;
    }
    fprintf(fp, "Hello, File!\n");
    fclose(fp);

    // ファイルからの読み込み
    FILE *fp2 = fopen("output.txt", "r");
    char line[256];
    while (fgets(line, sizeof(line), fp2) != NULL) {
        printf("%s", line);
    }
    fclose(fp2);

    return 0;
}
```

---

## よくあるバグと注意点

**1. 配列の範囲外アクセス（バッファオーバーフロー）**

```c
int arr[3] = {1, 2, 3};
arr[5] = 99;  // 未定義動作。プログラムが壊れることがある
```

**2. 解放後のポインタを使う（Use After Free）**

```c
int *p = malloc(sizeof(int));
free(p);
*p = 42;  // 危険！解放後のメモリに書き込み
```

**3. ヌルポインタのデリファレンス**

```c
int *p = NULL;
*p = 10;  // セグメンテーション違反（クラッシュ）
```

> これらのバグは Python や JavaScript では自動で防いでくれます。C では自分で防ぐ必要があります。だからこそ、「なぜ他の言語が安全なのか」が C を学ぶとわかります。

---

## Python / JavaScript との比較

| 特徴 | C | Python | JavaScript |
|------|---|--------|-----------|
| 型宣言 | 必須 | 不要 | 不要（TypeScript で任意） |
| メモリ管理 | 手動（malloc/free） | 自動（GC） | 自動（GC） |
| コンパイル | 必要 | 不要 | 不要（JIT） |
| 実行速度 | 非常に速い | 遅め | 中程度 |
| ポインタ | あり | なし | なし |
| 文字列型 | なし（char配列） | あり | あり |

---

## まとめ

C 言語で学んだこと：

- **コンパイル**：ソースコードが機械語になる仕組み
- **型とサイズ**：変数が何バイト占めるかを自分で意識する
- **ポインタ**：メモリの番地を直接扱う
- **手動メモリ管理**：malloc/free でヒープを制御する
- **バッファオーバーフロー**：安全でない操作の具体的な例

これらは [コンパイラの仕組み](コンパイラの仕組み)・[OS 詳解](OS詳解)・[並列・並行処理](並列・並行処理) を理解するための土台になります。

---

## 関連ページ

- [コンパイラの仕組み](コンパイラの仕組み) — ソースコードが実行ファイルになるまで
- [OS 詳解](OS詳解) — プロセス・メモリ管理の詳細
- [アルゴリズム・データ構造](アルゴリズム-データ構造) — C で実装するアルゴリズム
- [コンピュータ基礎](コンピュータ基礎) — CPU・メモリの仕組み

---

← [STEP 30 コンパイラの仕組み](コンパイラの仕組み) ｜ [ホーム](Home) ｜ [STEP 32 ネットワーク詳解](ネットワーク詳解) →
