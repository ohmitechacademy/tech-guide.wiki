# Python × Web API（FastAPI）

## Web API とは

**Web API** （Application Programming Interface）とは、プログラムから HTTP で呼び出せるインターフェースです。

たとえば：
- 天気アプリが気象データを取得する仕組み
- フロントエンド（Astro）がデータをサーバーから取得する仕組み
- scikit-learn モデルに予測をリクエストする仕組み

DS の文脈では「訓練したモデルを API として公開する」のが典型的な使い方です。

---

## FastAPI とは

**Python で REST API を作るためのフレームワーク** です。Python の型ヒントを活用した自動ドキュメント生成と高速な動作が特徴です。

> **情報工学メモ：REST とは何か（ステートレス、リソース指向、HTTP メソッドとの対応）**  
> **REST**（Representational State Transfer）は Web API の設計スタイルの一つです。主な原則は以下の 3 つです。① **リソース指向** ：操作対象を URL で表現します（例：`/users/1` はユーザー ID=1 のリソース）。② **HTTP メソッドで操作を表現** ：取得は `GET`、作成は `POST`、更新は `PUT/PATCH`、削除は `DELETE` と役割を分担します。③ **ステートレス** ：各リクエストはそれだけで完結し、サーバー側はセッション情報を保持しません（認証情報などはリクエストごとに送ります）。これにより、サーバーをスケールアウト（複数台に増やす）しやすくなります。FastAPI はこの REST の原則に沿って API を作るフレームワークです。REST 設計の詳細（認証・バージョニング・ステータスコードの使い分けなど）は [Web / API 設計（STEP 53）](WebAPI設計) で扱います。

```bash
pip3 install fastapi uvicorn
```

> **uvicorn** は FastAPI アプリを動かすための ASGI サーバーです。**ASGI**（Asynchronous Server Gateway Interface）とは、Python の Web アプリとサーバーをつなぐ非同期対応の規格です。古い規格 WSGI の後継で、`async/await` を使った高速な処理が可能です。

---

## エンドポイントとは

**API に対してリクエストを送る「窓口」の URL** のことです。`/users` や `/predict` など、用途ごとに異なる URL（エンドポイント）を定義します。

FastAPI では `@app.get("/url")` のようなデコレーターで、URL とそれを処理する関数を紐づけます。

## 最初の API

```python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello, FastAPI!"}

@app.get("/items/{item_id}")
def read_item(item_id: int, q: str = None):
    return {"item_id": item_id, "q": q}
```

起動します：

```bash
uvicorn main:app --reload
# → http://localhost:8000 で API が起動します
# → http://localhost:8000/docs で自動生成ドキュメントが見られます
```

**`--reload`** をつけると、コードを変更するたびに自動再起動します（開発時に便利です）。

---

## HTTP メソッドとエンドポイント

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

# 仮のデータストア
items = []

# GET：データを取得します
@app.get("/items")
def get_items():
    return items

# POST：データを作成します
class Item(BaseModel):
    name: str
    price: float
    in_stock: bool = True

@app.post("/items")
def create_item(item: Item):
    items.append(item)
    return item

# DELETE：データを削除します
@app.delete("/items/{index}")
def delete_item(index: int):
    removed = items.pop(index)
    return {"removed": removed}
```

---

## Pydantic モデル（型の自動検証）

> **バリデーションとは：** 受け取ったデータが正しい形式・範囲かをチェックすることです。例えば「年齢は整数でなければならない」「メールアドレスは @ を含む」などのルールを自動で検証します。不正なデータが来ると 422 エラーを返し、処理を続けません。

Pydantic を使うと、リクエストのデータを型で検証できます。

```python
from pydantic import BaseModel, Field
from typing import Optional
from datetime import date

class NewsItem(BaseModel):
    title: str = Field(..., min_length=1, max_length=200)
    content: str
    author: str
    published_at: date
    tags: list[str] = []
    is_published: bool = False

@app.post("/news")
def create_news(item: NewsItem):
    # FastAPI が自動でバリデーションしてくれます
    # 型が合わなければ 422 エラーが返ります
    return {"created": item}
```

---

## pandas と組み合わせる

```python
import pandas as pd
from fastapi import FastAPI
from fastapi.responses import JSONResponse

app = FastAPI()

@app.get("/data/summary")
def get_summary():
    df = pd.read_csv("data.csv")
    summary = {
        "rows": len(df),
        "columns": list(df.columns),
        "mean_score": df["score"].mean(),
        "top10": df.nlargest(10, "score").to_dict(orient="records"),
    }
    return summary

@app.get("/data/filter")
def filter_data(min_score: float = 0, category: str = None):
    df = pd.read_csv("data.csv")
    if min_score:
        df = df[df["score"] >= min_score]
    if category:
        df = df[df["category"] == category]
    return df.to_dict(orient="records")
```

---

## 非同期処理（async def）

FastAPI は非同期処理に対応しています。I/O 待ちが多い処理（DB クエリ、外部 API 呼び出し）は `async def` にすると並列処理できます。

```python
import httpx  # 非同期 HTTP クライアント

@app.get("/external-data")
async def get_external():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://api.example.com/data")
        return response.json()
```

CPU バウンドな処理（機械学習の推論など）は通常の `def` でも構いません。

---

## ミドルウェア（CORS の設定）

フロントエンド（Astro など別のドメイン）から API を呼ぶ場合、**CORS** の設定が必要です。

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:4321", "https://ohmitechacademy.com"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## 自動ドキュメント

FastAPI は型情報から自動で API ドキュメントを生成します。

| URL | 内容 |
|-----|------|
| `http://localhost:8000/docs` | Swagger UI（インタラクティブに試せます） |
| `http://localhost:8000/redoc` | ReDoc（読みやすい仕様書） |

ブラウザから直接 API をテストできるため、開発・デバッグが非常に楽です。

---

## Docker で動かす

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```txt
# requirements.txt
fastapi
uvicorn
pandas
scikit-learn
joblib
```

```bash
docker build -t my-api .
docker run -p 8000:8000 my-api
```

---

## よくある疑問

**Q. Flask との違いは？**  
A. FastAPI は型ヒントを活用した自動バリデーション・ドキュメント生成・非同期対応が標準で付いています。Flask はシンプルで歴史が長く情報も多いですが、型の安全性は弱いです。新規プロジェクトは FastAPI が推奨されることが多いです。

**Q. データは DB に保存すべき？**  
A. 本番 API では必須です。このページのサンプルはメモリや CSV を使っていますが、再起動でデータが消えます。[データベース × Web](データベース-Web) ページで DB との接続方法を解説しています。

**Q. 認証はどうする？**  
A. FastAPI には OAuth2・JWT 認証のサポートが組み込まれています。公式ドキュメントの「Security」セクションを参照してください。

---

## 関連ページ

- [pandas / scikit-learn / matplotlib](pandas-sklearn) — モデルの準備
- [機械学習モデルのデプロイ](MLデプロイ) — この API を本番に公開する
- [データベース × Web](データベース-Web) — データの永続化
- [Docker](Docker) — コンテナ化の詳細
- [セキュリティ](セキュリティ) — API のセキュリティ対策

---

← [STEP 24 Streamlit](Streamlit) ｜ [ホーム](Home) ｜ [STEP 26 機械学習モデルのデプロイ](MLデプロイ) →
