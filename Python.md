# Python 基礎

> **データサイエンス学部の方へ：**  
> このページは Python をすでに知っている方を対象にした **クイックリファレンス** です。  
> 基本構文の確認と、Web 開発・自動化でよく使うパターンを中心にまとめています。

---

## クイックリファレンス

### データ型・変換

```python
type(42)           # <class 'int'>
type("hello")      # <class 'str'>
type([1, 2])       # <class 'list'>
type({"a": 1})     # <class 'dict'>

int("42")          # 42
float("3.14")      # 3.14
str(100)           # "100"
list(range(5))     # [0, 1, 2, 3, 4]
```

### リスト・内包表記

```python
nums = [3, 1, 4, 1, 5, 9, 2, 6]

squares = [x**2 for x in nums]
evens   = [x for x in nums if x % 2 == 0]
pairs   = [(i, x) for i, x in enumerate(nums)]

sorted(nums)                      # [1, 1, 2, 3, 4, 5, 6, 9]
sorted(nums, reverse=True)
min(nums), max(nums), sum(nums)

set(nums)   # 重複削除
",".join(map(str, nums))
```

### 辞書操作

```python
d = {"name": "田中", "age": 22, "score": 88.5}

d.get("name", "不明")
d.setdefault("gender", "未設定")

for key, val in d.items():
    print(f"{key}: {val}")

# 辞書内包表記
score_map = {row["name"]: row["score"] for row in records}

# マージ（Python 3.9+）
merged = d1 | d2
```

### 関数・型ヒント

```python
def calculate_mean(values: list[float]) -> float:
    return sum(values) / len(values)

def greet(name: str, greeting: str = "こんにちは") -> str:
    return f"{greeting}、{name}さん！"

# lambda（一行の無名関数）
sorted_items = sorted(records, key=lambda r: r["score"], reverse=True)
```

---

## 仮想環境（venv）

プロジェクトごとにパッケージのバージョンを分離します。conda 環境と同じ概念です。

```bash
# 仮想環境を作成・有効化
python3 -m venv .venv
.venv\Scripts\activate         # Windows
source .venv/bin/activate      # Mac / Linux

# パッケージ管理
pip install fastapi pandas scikit-learn streamlit
pip freeze > requirements.txt  # 現在の環境を記録
pip install -r requirements.txt  # 別環境で再現

deactivate  # 終了
```

> `.venv/` フォルダは `.gitignore` に追加し、`requirements.txt` だけを Git 管理します。

---

## ファイル操作

### pathlib（推奨）

```python
from pathlib import Path

p = Path("src/content/news")
p.mkdir(parents=True, exist_ok=True)

# ファイル一覧
md_files = list(p.glob("*.md"))    # Markdown だけ
all_files = list(p.rglob("*"))     # 再帰的にすべて

# 読み書き
text = Path("README.md").read_text(encoding="utf-8")
Path("output.md").write_text(content, encoding="utf-8")

# パス情報
p = Path("src/pages/index.astro")
p.name    # "index.astro"
p.stem    # "index"
p.suffix  # ".astro"
p.parent  # Path("src/pages")
p.exists()
```

### CSV / JSON

```python
import csv, json

# CSV 読み込み
with open("data.csv", encoding="utf-8") as f:
    records = list(csv.DictReader(f))

# CSV 書き込み
with open("output.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "score"])
    writer.writeheader()
    writer.writerows(records)

# JSON
data = json.loads(Path("data.json").read_text())
Path("out.json").write_text(json.dumps(data, ensure_ascii=False, indent=2))
```

---

## Web スクレイピング

```python
import requests
from bs4 import BeautifulSoup
import time

def scrape_page(url: str) -> dict:
    response = requests.get(url, headers={"User-Agent": "Mozilla/5.0"}, timeout=10)
    response.raise_for_status()  # 4xx/5xx でエラー
    soup = BeautifulSoup(response.text, "html.parser")
    return {
        "title": soup.find("title").text.strip(),
        "links": [a.get("href") for a in soup.find_all("a", href=True)],
    }

for url in urls:
    results.append(scrape_page(url))
    time.sleep(1)  # サーバーに優しく
```

---

## Web 開発でよく使うパターン

### 環境変数（.env）

```python
from dotenv import load_dotenv
import os

load_dotenv()  # .env ファイルを読み込む

DATABASE_URL = os.environ["DATABASE_URL"]
API_KEY      = os.getenv("API_KEY", "default")
```

```bash
pip install python-dotenv
```

### ロギング

```python
import logging

logging.basicConfig(level=logging.INFO,
                    format="%(asctime)s [%(levelname)s] %(message)s")
logger = logging.getLogger(__name__)

logger.info("処理を開始します")
logger.warning("データが空です")
logger.error("接続に失敗しました: %s", err)
```

### 型定義（TypedDict / dataclass）

```python
from typing import TypedDict
from dataclasses import dataclass, field

class NewsItem(TypedDict):
    title: str
    date: str
    category: str

@dataclass
class User:
    name: str
    email: str
    score: float = 0.0
    tags: list[str] = field(default_factory=list)
```

---

## ota_hp のコンテンツを Python で自動生成する

```python
import csv
from pathlib import Path

def generate_news_from_csv(csv_path: str, output_dir: str = "src/content/news"):
    Path(output_dir).mkdir(parents=True, exist_ok=True)
    with open(csv_path, encoding="utf-8") as f:
        for row in csv.DictReader(f):
            slug = row["title"][:20].replace(" ", "-")
            filepath = Path(output_dir) / f"{row['date']}-{slug}.md"
            filepath.write_text(f"""---
title: "{row['title']}"
date: {row['date']}
category: "{row['category']}"
---

{row['body']}
""", encoding="utf-8")
            print(f"生成: {filepath}")

generate_news_from_csv("news_data.csv")
```

---

## よくある疑問

**Q. `python` と `python3` どちらを使う？**  
A. Mac/Linux では `python3` を使ってください。

**Q. 仮想環境と conda の違いは？**  
A. conda は Python 自体のバージョン管理もできます。venv は軽量で標準ライブラリに含まれており、Web 開発プロジェクトでは venv が一般的です。

---

## 関連ページ

- [pandas / scikit-learn / matplotlib](pandas-sklearn) — DS ライブラリの復習
- [Streamlit](Streamlit) — Python だけで Web アプリを作る
- [Python × Web API（FastAPI）](FastAPI) — 本格的な API 開発

---

[← STEP 16: CI/CD](CI-CD) ／ [STEP 18: pandas / scikit-learn / matplotlib →](pandas-sklearn)


---

← [STEP 16 CI/CD](CI-CD) ｜ [ホーム](Home) ｜ [STEP 18 pandas / scikit-learn](pandas-sklearn) →
