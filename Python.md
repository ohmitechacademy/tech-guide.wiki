# Python 基礎

> プログラミングが初めての方でも読めるように書かれた入門ページです。データサイエンス・Web API・自動化など幅広い用途で使われる Python を、動かしながら学びます。

---

## Python とは

**汎用プログラミング言語** です。読みやすい文法と豊富なライブラリが特徴で、データサイエンス・Web 開発・自動化・機械学習など幅広い分野で使われています。

```python
# これが Python のコードです
print("Hello, World!")
```

---

## まず動かしてみる

**Python インタープリタ（REPL）をターミナルで起動：**

```bash
python3
```

```
>>> print("Hello, World!")
Hello, World!
>>> 1 + 2
3
>>> "Python" + " is fun"
'Python is fun'
>>> exit()   # 終了
```

**スクリプトファイルを実行：**

```bash
# hello.py を作って
python3 hello.py
```

> コメントは `#` から行末まで。プログラムの実行には影響しません。

---

## 変数とデータ型

**変数** は値に名前をつけて保存する箱です。Python では型宣言が不要で、代入するだけで使えます。

```python
name = "田中太郎"     # 文字列（str）
age = 21              # 整数（int）
height = 170.5        # 小数（float）
is_student = True     # 真偽値（bool）
nothing = None        # 値なし（None）
```

**型を確認する：**

```python
print(type(name))     # <class 'str'>
print(type(age))      # <class 'int'>
print(type(is_student))  # <class 'bool'>
```

**型を変換する：**

```python
int("42")       # "42" → 42
float("3.14")   # "3.14" → 3.14
str(100)        # 100 → "100"
bool(0)         # 0 → False（0・空文字・None は False、それ以外は True）
```

---

## 文字列

```python
greeting = "こんにちは"
name = "太郎"

# 結合
message = greeting + "、" + name + "さん！"
print(message)   # こんにちは、太郎さん！

# 繰り返し
print("=" * 30)  # ============================

# 長さ
print(len(greeting))  # 5

# スライス
s = "Hello, World!"
print(s[0])      # H（先頭）
print(s[-1])     # !（末尾）
print(s[0:5])    # Hello（0番目〜4番目）
print(s[7:])     # World!（7番目以降）
```

**f-string（文字列に変数を埋め込む）：**

```python
name = "田中"
age = 21
print(f"名前: {name}、年齢: {age}歳")
# → 名前: 田中、年齢: 21歳

pi = 3.14159
print(f"π ≈ {pi:.2f}")  # 小数点2桁まで
# → π ≈ 3.14
```

**よく使う文字列メソッド：**

```python
s = "  Hello, World!  "

s.strip()         # "Hello, World!"（前後の空白を除去）
s.lower()         # "  hello, world!  "（小文字に）
s.upper()         # "  HELLO, WORLD!  "（大文字に）
s.replace("Hello", "Hi")  # "  Hi, World!  "（置換）
s.split(", ")     # ["  Hello", "World!  "]（分割）
"Python".startswith("Py")  # True
"Python".endswith("on")    # True
```

---

## 演算子

```python
# 算術演算子
print(10 + 3)   # 13
print(10 - 3)   # 7
print(10 * 3)   # 30
print(10 / 3)   # 3.333...（小数）
print(10 // 3)  # 3     （整数除算・切り捨て）
print(10 % 3)   # 1     （余り）
print(2 ** 10)  # 1024  （べき乗）

# 比較演算子（結果は True か False）
print(5 > 3)   # True
print(5 == 5)  # True （等しい）
print(5 != 3)  # True （等しくない）

# 論理演算子
print(True and False)   # False
print(True or False)    # True
print(not True)         # False
```

---

## 条件分岐（if / elif / else）

```python
score = 75

if score >= 80:
    print("優")
elif score >= 60:
    print("良")   # ← これが実行される
elif score >= 40:
    print("可")
else:
    print("不可")
```

**インデント（字下げ）が重要：**

Python はブロックをインデント（スペース4つ）で区別します。C 言語や JavaScript の `{}` に相当します。

```python
if True:
    print("この行はブロックの中")
    print("この行も")
print("この行はブロックの外")
```

**1行の条件式（三項演算子）：**

```python
status = "成人" if age >= 18 else "未成年"
```

---

## 繰り返し

### for ループ

```python
fruits = ["りんご", "バナナ", "みかん"]

for fruit in fruits:
    print(fruit)

# range() で数値のループ
for i in range(5):
    print(i)   # 0, 1, 2, 3, 4

for i in range(1, 11):
    print(i)   # 1, 2, 3, ..., 10

for i in range(0, 10, 2):
    print(i)   # 0, 2, 4, 6, 8（ステップ2）

# enumerate() でインデックスと値を同時に取れる
for i, fruit in enumerate(fruits):
    print(f"{i}: {fruit}")
# 0: りんご
# 1: バナナ
# 2: みかん
```

### while ループ

```python
count = 0
while count < 5:
    print(count)
    count += 1   # count = count + 1 と同じ

# break と continue
for i in range(10):
    if i == 3:
        continue   # i=3 をスキップ
    if i == 7:
        break      # i=7 でループを終了
    print(i)
```

---

## リスト（List）

順番を持つデータの集まりです。

```python
scores = [85, 72, 91, 68, 79]

# アクセス
print(scores[0])   # 85（先頭）
print(scores[-1])  # 79（末尾）

# 変更
scores[0] = 90

# 追加・削除
scores.append(88)         # 末尾に追加
scores.insert(0, 100)     # 先頭に挿入
scores.remove(72)         # 72 を削除（最初の1つ）
popped = scores.pop()     # 末尾を取り出して削除

# 長さ・集計
len(scores)
sum(scores)
min(scores)
max(scores)

# 並べ替え
sorted(scores)              # 元のリストは変えない（新しいリストを返す）
sorted(scores, reverse=True)
scores.sort()               # 元のリストを変える

# スライス
scores[1:3]    # インデックス1〜2の要素
scores[:3]     # 先頭から3つ
scores[2:]     # 3番目以降

# 要素の確認
print(85 in scores)   # True
```

**リスト内包表記（短く書けて、関数型スタイル）：**

```python
numbers = [1, 2, 3, 4, 5]

doubled = [n * 2 for n in numbers]         # [2, 4, 6, 8, 10]
evens   = [n for n in numbers if n % 2 == 0]  # [2, 4]
squared_evens = [n**2 for n in numbers if n % 2 == 0]  # [4, 16]
```

---

## タプル（Tuple）

変更できないリストです。座標・RGB 値など「変えてはいけないデータ」に使います。

```python
point = (3, 4)
rgb = (255, 128, 0)

# アクセスはリストと同じ
print(point[0])  # 3

# 変更しようとするとエラー
# point[0] = 5  # TypeError

# アンパック（一括代入）
x, y = point
print(x, y)  # 3 4
```

---

## 辞書（Dictionary）

キーと値のペアでデータを管理します。

```python
person = {
    "name": "田中太郎",
    "age": 21,
    "scores": [85, 72, 91],
}

# 値の取得
print(person["name"])              # 田中太郎
print(person.get("email", "未設定"))  # "未設定"（キーがなければデフォルト値）

# 値の変更・追加
person["age"] = 22
person["email"] = "tanaka@example.com"

# キーの確認
print("name" in person)  # True

# 全要素を繰り返す
for key, value in person.items():
    print(f"{key}: {value}")

# キー一覧・値一覧
list(person.keys())    # ["name", "age", "scores", "email"]
list(person.values())  # ["田中太郎", 22, [...], "tanaka@example.com"]
```

**辞書内包表記：**

```python
students = [
    {"name": "田中", "score": 85},
    {"name": "山田", "score": 72},
]

# 名前 → スコア のマッピングを作る
score_map = {s["name"]: s["score"] for s in students}
# {"田中": 85, "山田": 72}
```

---

## セット（Set）

重複なし・順序なしの集まりです。

```python
tags = {"Python", "Web", "AI", "Python"}  # 重複は自動で消える
print(tags)   # {'Python', 'Web', 'AI'}

tags.add("Data")
tags.remove("Web")

# 集合演算
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

print(a | b)  # 和集合 {1,2,3,4,5,6}
print(a & b)  # 積集合 {3,4}
print(a - b)  # 差集合 {1,2}

# よく使う用途：重複を除去する
nums = [1, 2, 2, 3, 3, 3]
unique = list(set(nums))  # [1, 2, 3]
```

---

## 関数

**関数** とは、まとまった処理に名前をつけて繰り返し使えるようにしたものです。

```python
def greet(name):
    return f"こんにちは、{name}さん！"

print(greet("田中"))  # こんにちは、田中さん！
print(greet("山田"))  # こんにちは、山田さん！
```

**デフォルト引数：**

```python
def power(base, exp=2):
    return base ** exp

print(power(3))     # 9（exp=2 がデフォルト）
print(power(3, 3))  # 27
```

**複数の戻り値：**

```python
def min_max(numbers):
    return min(numbers), max(numbers)   # タプルで返す

low, high = min_max([3, 1, 4, 1, 5, 9])
print(low, high)   # 1 9
```

**型ヒント（推奨）：**

```python
def calculate_bmi(weight: float, height: float) -> float:
    return weight / (height / 100) ** 2

bmi = calculate_bmi(70, 175)
print(f"BMI: {bmi:.1f}")   # BMI: 22.9
```

**lambda（無名関数・簡単な関数を1行で）：**

```python
square = lambda x: x ** 2
print(square(5))  # 25

# sorted() の key によく使う
students = [{"name": "田中", "score": 85}, {"name": "山田", "score": 72}]
sorted_students = sorted(students, key=lambda s: s["score"], reverse=True)
```

---

## エラーハンドリング（try / except）

エラーが起きても、プログラムが止まらないように処理します。

```python
def divide(a, b):
    try:
        result = a / b
        return result
    except ZeroDivisionError:
        print("ゼロで割ることはできません")
        return None
    except TypeError as e:
        print(f"型エラー: {e}")
        return None
    finally:
        print("処理完了")  # 成功・失敗に関わらず実行

print(divide(10, 2))    # 5.0
print(divide(10, 0))    # ゼロで割ることはできません → None
```

**よくある例外：**

| 例外クラス | 発生場面 |
|-----------|---------|
| `ValueError` | 不正な値（`int("abc")` など） |
| `TypeError` | 不正な型（`"3" + 3` など） |
| `KeyError` | 辞書に存在しないキー |
| `IndexError` | リストの範囲外アクセス |
| `FileNotFoundError` | ファイルが見つからない |
| `ZeroDivisionError` | ゼロで割り算 |

---

## クラス

**クラス** は、データ（属性）と操作（メソッド）をまとめた設計図です。

```python
class Student:
    # コンストラクタ（インスタンス生成時に呼ばれる）
    def __init__(self, name: str, student_id: str):
        self.name = name
        self.student_id = student_id
        self.scores = []

    def add_score(self, score: float):
        self.scores.append(score)

    def average(self) -> float:
        if not self.scores:
            return 0.0
        return sum(self.scores) / len(self.scores)

    def __str__(self):
        return f"Student({self.name}, ID={self.student_id})"

# インスタンスを作る
s = Student("田中太郎", "DS2024001")
s.add_score(85)
s.add_score(92)

print(s)              # Student(田中太郎, ID=DS2024001)
print(s.average())    # 88.5
print(s.name)         # 田中太郎
```

> クラスの詳細は [オブジェクト指向](オブジェクト指向) ページで学びます。

---

## ファイル操作

```python
# テキストファイルを書く
with open("output.txt", "w", encoding="utf-8") as f:
    f.write("こんにちは\n")
    f.write("Python\n")

# テキストファイルを読む
with open("output.txt", "r", encoding="utf-8") as f:
    content = f.read()           # 全体を文字列として読む
    # lines = f.readlines()     # 1行ずつのリストとして読む

# with ブロックを抜けると自動でファイルが閉じられる

# pathlib を使う（より直感的）
from pathlib import Path

Path("output.txt").write_text("Hello\n", encoding="utf-8")
text = Path("output.txt").read_text(encoding="utf-8")
```

---

## モジュールとパッケージ

```python
# 標準ライブラリ
import os
import sys
import math
import random
from datetime import datetime, timedelta
from collections import Counter, defaultdict

# 使い方
print(math.sqrt(16))       # 4.0
print(math.pi)              # 3.14159...
print(random.randint(1, 6)) # サイコロ（1〜6）

today = datetime.now()
print(today.strftime("%Y-%m-%d"))  # 2024-01-15

# 外部ライブラリ（pip でインストールが必要）
# import pandas as pd
# import numpy as np
```

---

## 仮想環境（venv）

プロジェクトごとにパッケージのバージョンを分離します。

```bash
# 仮想環境を作成
python3 -m venv .venv

# 有効化
source .venv/bin/activate      # Mac / Linux
.venv\Scripts\activate         # Windows

# プロンプトに (.venv) が表示される
(.venv) $ pip install pandas fastapi

# 現在の環境を記録
pip freeze > requirements.txt

# 別環境で同じ環境を再現
pip install -r requirements.txt

# 終了
deactivate
```

> `.venv/` フォルダは `.gitignore` に追加し、`requirements.txt` だけを Git で管理します。

---

## よく使うパターン集

### CSV / JSON

```python
import csv, json
from pathlib import Path

# CSV 読み込み
with open("data.csv", encoding="utf-8") as f:
    records = list(csv.DictReader(f))
# → [{"name": "田中", "score": "85"}, ...]

# JSON 読み書き
data = json.loads(Path("data.json").read_text(encoding="utf-8"))
Path("out.json").write_text(json.dumps(data, ensure_ascii=False, indent=2), encoding="utf-8")
```

### 環境変数（秘密情報の管理）

```python
from dotenv import load_dotenv
import os

load_dotenv()  # .env ファイルを読み込む

API_KEY = os.getenv("API_KEY", "default-key")
DATABASE_URL = os.environ["DATABASE_URL"]   # なければ KeyError
```

### ロギング

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s"
)
logger = logging.getLogger(__name__)

logger.info("処理を開始します")
logger.warning("データが空です")
logger.error("接続に失敗しました: %s", err)
```

### 型定義（dataclass）

```python
from dataclasses import dataclass, field

@dataclass
class NewsItem:
    title: str
    date: str
    category: str
    tags: list[str] = field(default_factory=list)

item = NewsItem(title="入試説明会", date="2024-02-01", category="イベント")
print(item.title)  # 入試説明会
```

---

## よくある疑問

**Q. `python` と `python3` どちらを使う？**  
A. Mac/Linux では `python3` を使ってください。`python` は古い Python 2 を指すことがあります。

**Q. インデントはスペース何個？**  
A. 4 つが標準（PEP 8）。タブとスペースを混在させるとエラーになります。

**Q. `None` と `False` と `0` はどう違う？**  
A. 型が違います（`NoneType`, `bool`, `int`）。意味的には「値なし」「偽」「ゼロ」です。`if` の条件式では 3 つとも偽として扱われます。

**Q. リストとタプルはどう使い分ける？**  
A. 変更する可能性があるならリスト、変更しないならタプル。関数の戻り値など「複数値を返すだけ」のときにタプルがよく使われます。

---

## 関連ページ

- [pandas / scikit-learn / matplotlib](pandas-sklearn) — データサイエンスライブラリ
- [FastAPI](FastAPI) — Python で Web API を作る
- [Streamlit](Streamlit) — Python だけで Web アプリを作る
- [オブジェクト指向](オブジェクト指向) — クラスの詳細
- [関数型プログラミング](関数型プログラミング) — lambda・map・filter の詳細
- [テスト方法論](テスト方法論) — Python のテストの書き方（pytest）
- [正規表現](正規表現) — re モジュールの使い方

---

← [STEP 16 CI/CD](CI-CD) ｜ [ホーム](Home) ｜ [STEP 18 pandas / scikit-learn](pandas-sklearn) →
