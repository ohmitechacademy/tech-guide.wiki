# Python 基礎

## Python とは

**シンプルな文法で幅広い用途に使えるプログラミング言語**です。

Web 開発・データ分析・AI・自動化スクリプトなど、あらゆる場面で使われています。JavaScript と並んで、最初に学ぶ言語として人気があります。

このプロジェクトでは：
- コンテンツの一括生成・変換スクリプト
- Web スクレイピングによる情報収集
- 作業の自動化

などに活用できます。

---

## インストールと実行

### インストール確認

```bash
python3 --version
```

`Python 3.x.x` と表示されればインストール済みです。

インストールされていない場合は [python.org](https://www.python.org/downloads/) からダウンロードしてください。

### スクリプトの実行

```python
# hello.py というファイルを作成
print("こんにちは、Python！")
```

```bash
python3 hello.py
# → こんにちは、Python！
```

---

## 基本構文

### 変数と型

```python
name = "近江テック・アカデミー"  # 文字列（str）
age = 3                          # 整数（int）
price = 1980.5                   # 小数（float）
is_open = True                   # 真偽値（bool）

print(name)   # → 近江テック・アカデミー
print(age)    # → 3
```

JavaScript と違い、`const` や `let` は不要です。変数名 = 値 で書きます。

### 文字列の操作

```python
greeting = "こんにちは"
name = "太郎"

# f文字列（テンプレートリテラルに相当）
message = f"{greeting}、{name}さん！"
print(message)  # → こんにちは、太郎さん！

# 文字列の長さ
print(len(greeting))  # → 5

# 大文字・小文字変換
text = "Hello"
print(text.upper())  # → HELLO
print(text.lower())  # → hello
```

### 条件分岐

```python
score = 85

if score >= 90:
    print("優")
elif score >= 70:
    print("良")
else:
    print("可")
# → 良
```

> **インデント（字下げ）が重要！**  
> Python はブロックを `{}` ではなく **インデント（スペース4つ）** で表します。インデントがずれるとエラーになります。

### ループ

```python
# リストを繰り返す
fruits = ["りんご", "バナナ", "みかん"]

for fruit in fruits:
    print(fruit)
# → りんご
# → バナナ
# → みかん

# 数値の範囲で繰り返す
for i in range(3):
    print(i)
# → 0
# → 1
# → 2
```

### 関数

```python
def greet(name):
    return f"こんにちは、{name}さん！"

result = greet("花子")
print(result)  # → こんにちは、花子さん！
```

### リストと辞書

```python
# リスト（JavaScript の配列に相当）
items = ["Git", "GitHub", "Astro"]
items.append("Docker")       # 末尾に追加
print(items[0])              # → Git（0始まり）
print(len(items))            # → 4

# 辞書（JavaScript のオブジェクトに相当）
person = {
    "name": "山田 太郎",
    "role": "エンジニア",
}
print(person["name"])        # → 山田 太郎
person["age"] = 25           # キーを追加
```

---

## ファイル操作

### ファイルを読み込む

```python
# テキストファイルを読む
with open("README.md", "r", encoding="utf-8") as f:
    content = f.read()
    print(content)

# 1行ずつ読む
with open("README.md", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())  # strip() で改行を除去
```

### ファイルに書き込む

```python
lines = ["# タイトル", "", "本文テキストです。"]

with open("output.md", "w", encoding="utf-8") as f:
    f.write("\n".join(lines))

print("ファイルを書き込みました")
```

### フォルダ内のファイルを一覧取得

```python
import os

# カレントディレクトリのファイル一覧
files = os.listdir(".")
for file in files:
    print(file)

# 特定の拡張子だけ取得
md_files = [f for f in os.listdir(".") if f.endswith(".md")]
print(md_files)
```

---

## Web スクレイピング

### 必要なパッケージ

```bash
pip3 install requests beautifulsoup4
```

> **pip とは？**  
> Python のパッケージ管理ツールです。npm に相当します。`pip3 install パッケージ名` でインストールします。

### ページの内容を取得する

```python
import requests

url = "https://example.com"
response = requests.get(url)

print(response.status_code)  # → 200（成功）
print(response.text[:500])   # HTML の最初の500文字を表示
```

### HTML を解析して要素を取得する

```python
from bs4 import BeautifulSoup
import requests

url = "https://example.com"
response = requests.get(url)
soup = BeautifulSoup(response.text, "html.parser")

# タイトルを取得
title = soup.find("title")
print(title.text)

# すべてのリンクを取得
links = soup.find_all("a")
for link in links:
    print(link.get("href"), link.text)
```

> **スクレイピングの注意事項**  
> - サイトの利用規約でスクレイピングが禁止されていないか確認する
> - サーバーに過剰な負荷をかけない（連続アクセスを避ける）
> - 取得したデータの著作権に注意する

---

## ota_hp との連携例

### コンテンツの一括生成

`src/content/news/` フォルダに Markdown ファイルを自動生成するスクリプトです。

```python
import os
from datetime import datetime

def create_news_file(title, body, category="お知らせ"):
    today = datetime.today().strftime("%Y-%m-%d")
    filename = f"{today}-{title[:10].replace(' ', '-')}.md"
    filepath = os.path.join("src/content/news", filename)

    content = f"""---
title: "{title}"
date: {today}
category: "{category}"
---

{body}
"""
    with open(filepath, "w", encoding="utf-8") as f:
        f.write(content)

    print(f"作成しました: {filepath}")

# 実行例
create_news_file(
    title="春のオープンキャンパスのお知らせ",
    body="詳細は以下をご覧ください。\n\n日時：〇月〇日（土）10:00〜16:00",
    category="イベント"
)
```

### CSV からコンテンツを一括生成

```python
import csv
import os
from datetime import datetime

def create_from_csv(csv_path):
    with open(csv_path, "r", encoding="utf-8") as f:
        reader = csv.DictReader(f)
        for row in reader:
            create_news_file(
                title=row["タイトル"],
                body=row["本文"],
                category=row["カテゴリ"]
            )

# news_data.csv を読み込んで一括生成
create_from_csv("news_data.csv")
```

---

## よくある疑問

**Q. Python と JavaScript、どっちを先に学べばいい？**  
A. どちらから始めても OK です。ただしこのプロジェクトでは Astro（JavaScript）が中心のため、JavaScript を先に学ぶと実務に直結します。Python は自動化・スクリプト作業の追加スキルとして学ぶのがおすすめです。

**Q. `python` と `python3` どちらを使う？**  
A. Mac/Linux では `python3` を使ってください。`python` は古い Python 2 を指す場合があります。

**Q. `pip3` でインストールしたパッケージはどこに入る？**  
A. システムの Python 環境にインストールされます。プロジェクトごとに環境を分けたい場合は **venv（仮想環境）** を使います。

---

## 関連ページ

- [JavaScript 基礎](JavaScript) — 同じ概念を JavaScript で確認
- [npm / Node.js](npm) — Python の pip に相当するもの
- [ターミナル](ターミナル) — スクリプト実行の基礎

---

[← STEP 13: Cloudflare](Cloudflare) ／ [STEP 15: TypeScript →](TypeScript)
