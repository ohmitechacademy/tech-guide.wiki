# 機械学習モデルのデプロイ

## デプロイとは（ML文脈で）

**訓練したモデルを、他のシステムやユーザーが使えるサービスとして公開すること** です。

Jupyter Notebook でモデルを作っただけでは、あなただけしか使えません。デプロイすることで：
- Web アプリケーションから予測を取得できる
- スマートフォンアプリから呼び出せる
- 定期バッチ処理に組み込める

---

## デプロイの全体像

```
① モデルを訓練・評価する（Jupyter / Python スクリプト）
      ↓
② モデルをファイルに保存する（joblib）
      ↓
③ FastAPI で予測エンドポイントを作る
      ↓
④ Docker でコンテナ化する
      ↓
⑤ クラウドサービスにデプロイする
      ↓
⑥ 監視・更新
```

---

## ステップ 1：モデルを訓練して保存する

```python
# train.py
import pandas as pd
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import classification_report
import joblib

# データ準備
df = pd.read_csv("data.csv")
X = df.drop("target", axis=1)
y = df["target"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# パイプラインで前処理とモデルを一体化（本番で前処理を忘れない）
pipeline = Pipeline([
    ("scaler", StandardScaler()),
    ("model", GradientBoostingClassifier(n_estimators=100, random_state=42)),
])

pipeline.fit(X_train, y_train)

# 評価
y_pred = pipeline.predict(X_test)
print(classification_report(y_test, y_pred))

# 保存
joblib.dump(pipeline, "model/pipeline.pkl")
print("モデルを保存しました")
```

---

## ステップ 2：FastAPI で予測エンドポイントを作る

```python
# app/main.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import joblib
import numpy as np
from pathlib import Path

app = FastAPI(title="予測 API", version="1.0.0")

# 起動時にモデルを読み込む（リクエストごとに読み込まないようにする）
MODEL_PATH = Path("model/pipeline.pkl")
pipeline = joblib.load(MODEL_PATH)

# リクエストの型定義
class PredictionRequest(BaseModel):
    feature1: float
    feature2: float
    feature3: float
    feature4: float

# レスポンスの型定義
class PredictionResponse(BaseModel):
    prediction: int
    probability: float
    label: str

LABELS = {0: "クラスA", 1: "クラスB"}

@app.post("/predict", response_model=PredictionResponse)
def predict(request: PredictionRequest):
    features = np.array([[
        request.feature1,
        request.feature2,
        request.feature3,
        request.feature4,
    ]])

    prediction = pipeline.predict(features)[0]
    proba = pipeline.predict_proba(features)[0].max()

    return PredictionResponse(
        prediction=int(prediction),
        probability=round(float(proba), 4),
        label=LABELS.get(int(prediction), "不明"),
    )

@app.get("/health")
def health_check():
    return {"status": "ok", "model_loaded": pipeline is not None}
```

---

## ステップ 3：Docker でコンテナ化する

```
ml-api/
├── app/
│   └── main.py
├── model/
│   └── pipeline.pkl    ← 訓練済みモデル
├── Dockerfile
└── requirements.txt
```

```txt
# requirements.txt
fastapi==0.111.0
uvicorn==0.30.0
scikit-learn==1.4.0
pandas==2.2.0
numpy==1.26.0
joblib==1.4.0
```

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

# 依存パッケージのインストール（キャッシュを効かせるため先に行う）
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# アプリとモデルをコピー
COPY app/ ./app/
COPY model/ ./model/

# ポート公開と起動コマンド
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```bash
# ビルドと起動
docker build -t ml-api .
docker run -p 8000:8000 ml-api

# 動作確認
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"feature1": 5.1, "feature2": 3.5, "feature3": 1.4, "feature4": 0.2}'
```

---

## ステップ 4：クラウドへのデプロイ

### 方法 A：Render（無料枠あり・簡単）

1. [render.com](https://render.com) にアカウント作成
2. **New** → **Web Service** → GitHub リポジトリを連携
3. 設定：
   - **Environment** : Docker
   - **Build Command** : （Dockerfile があれば自動検出）
4. **Create Web Service** → 数分でデプロイ完了
5. `https://your-service.onrender.com/predict` でアクセス可能

### 方法 B：Fly.io（無料枠あり・高性能）

```bash
# Fly CLI のインストール
brew install flyctl

# アプリの初期化とデプロイ
fly auth login
fly launch          # アプリを作成（Dockerfile を自動認識）
fly deploy          # デプロイ
```

### 方法 C：Google Cloud Run（本番向け・スケーラブル）

```bash
# Google Cloud CLI でデプロイ
gcloud run deploy ml-api \
  --source . \
  --region asia-northeast1 \
  --allow-unauthenticated
```

---

## モデルのバージョン管理

モデルを更新するたびにバージョンを管理する習慣をつけましょう。

```python
import joblib
from datetime import datetime

# バージョン情報を含めて保存
metadata = {
    "version": "1.2.0",
    "trained_at": datetime.now().isoformat(),
    "accuracy": 0.923,
    "features": ["feature1", "feature2", "feature3", "feature4"],
}

joblib.dump({"pipeline": pipeline, "metadata": metadata}, "model/pipeline_v1.2.0.pkl")
```

```python
# API でバージョン情報を返す
@app.get("/model/info")
def model_info():
    return model_data["metadata"]
```

---

## モニタリング（本番後のケア）

デプロイした後も、モデルの性能を監視する必要があります。

### よくある問題：データドリフト

訓練時のデータ分布と本番データの分布がずれてくる現象です。

```python
# 予測ログを記録する仕組みを組み込む
import json
from datetime import datetime

@app.post("/predict")
def predict(request: PredictionRequest):
    prediction = pipeline.predict([features])[0]

    # ログを保存（後でドリフト分析に使う）
    log = {
        "timestamp": datetime.now().isoformat(),
        "input": request.dict(),
        "prediction": int(prediction),
    }
    with open("logs/predictions.jsonl", "a") as f:
        f.write(json.dumps(log) + "\n")

    return {"prediction": int(prediction)}
```

定期的にログを集計し、精度が落ちていたら再訓練します。

---

## よくある疑問

**Q. Jupyter Notebook のままデプロイできる？**  
A. できません。Notebook は開発ツールであり、Web サーバーではないからです。モデル訓練のコードを `.py` ファイルに書き直し、FastAPI で API 化する必要があります。

**Q. モデルのファイルサイズが大きくて困っている**  
A. tree 系モデル（GradientBoosting, RandomForest）はサイズが大きくなりがちです。軽量化の選択肢：① `n_estimators` を減らす、② `max_depth` を制限する、③ LightGBM/XGBoost を使う（より小さい）。

**Q. 予測が遅い**  
A. sklearn の推論は基本的に高速ですが、バッチ予測（複数サンプルをまとめて予測）で効率化できます。また、モデルをサーバー起動時に1回だけ読み込む（ページのコード例の通り）ようにしてください。

---

## 関連ページ

- [Python × Web API（FastAPI）](FastAPI) — API の作り方の基礎
- [Docker](Docker) — コンテナ化の詳細
- [Cloudflare](Cloudflare) — 静的サイトのデプロイ（ML APIとの連携）
- [CI/CD](CI-CD) — モデル更新の自動化

---

[← STEP 20: Python × Web API（FastAPI）](FastAPI) ／ [STEP 22: データベース × Web →](データベース-Web)


---

← [STEP 20 FastAPI](FastAPI) ｜ [ホーム](Home) ｜ [STEP 22 データベース × Web](データベース-Web) →
