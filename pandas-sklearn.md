# pandas / scikit-learn / matplotlib

データサイエンス学部で学んだ主要ライブラリの **復習と、Web開発との接続ポイント** をまとめます。「知っているはずだけど確認したい」という場面で参照してください。

---

## pandas

### DataFrame の基本操作

```python
import pandas as pd

# CSV を読み込む
df = pd.read_csv("data.csv", encoding="utf-8")

# 基本情報を確認
df.shape          # (行数, 列数)
df.dtypes         # 各列のデータ型
df.describe()     # 数値列の統計量
df.isnull().sum() # 欠損値の数

# 列の選択
df["name"]               # Series として取得
df[["name", "age"]]      # DataFrame として取得

# 条件フィルタ
df[df["age"] >= 20]
df[(df["age"] >= 20) & (df["score"] >= 80)]

# 欠損値の処理
df.dropna()              # 欠損行を削除
df.fillna(0)             # 欠損値を 0 で埋める
df["age"].fillna(df["age"].mean())  # 平均値で補完
```

### 集計・グループ化

```python
# グループごとの集計
df.groupby("category")["score"].mean()
df.groupby("category").agg({"score": ["mean", "std"], "age": "count"})

# ピボットテーブル
df.pivot_table(values="score", index="category", aggfunc="mean")

# 並べ替え
df.sort_values("score", ascending=False).head(10)
```

### データの結合

```python
# 内部結合（共通キーのある行のみ）
merged = pd.merge(df1, df2, on="user_id", how="inner")

# 外部結合（すべての行を保持）
merged = pd.merge(df1, df2, on="user_id", how="left")

# 縦方向に結合
combined = pd.concat([df1, df2], ignore_index=True)
```

### Web との接続

```python
# API から JSON を取得して DataFrame に変換
import requests
response = requests.get("https://api.example.com/data")
df = pd.DataFrame(response.json())

# DataFrame を JSON に変換して API レスポンスとして返す
data = df.to_dict(orient="records")  # [{"col": val, ...}, ...]

# 例：FastAPI で DataFrame のデータを返す
from fastapi import FastAPI
app = FastAPI()

@app.get("/data")
def get_data():
    df = pd.read_csv("data.csv")
    return df.to_dict(orient="records")
```

---

## scikit-learn

### 基本的なモデル訓練フロー

```python
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report

# データ準備
X = df.drop("target", axis=1)
y = df["target"]

# 訓練・テスト分割
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# 前処理（スケーリング）
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)   # ← fit はしない（リーク防止）

# モデル訓練
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train_scaled, y_train)

# 評価
y_pred = model.predict(X_test_scaled)
print(f"Accuracy: {accuracy_score(y_test, y_pred):.4f}")
print(classification_report(y_test, y_pred))
```

### モデルの保存と読み込み（Web公開の準備）

```python
import joblib

# モデルと前処理パイプラインを保存
joblib.dump(model, "model.pkl")
joblib.dump(scaler, "scaler.pkl")

# 読み込み
model = joblib.load("model.pkl")
scaler = joblib.load("scaler.pkl")
```

> **pickle より joblib を推奨する理由：**  
> joblib は NumPy 配列を含むオブジェクトの保存が速く、sklearn のドキュメントでも推奨されています。

### パイプライン化（本番コードの作法）

> **データリークとは：** テストデータの情報が訓練に混入してしまう問題です。よくある例が「`fit_transform` をテストデータにも使う」こと。StandardScaler を例にすると、`fit` はデータ全体の平均・標準偏差を学習します。テストデータで `fit` すると「本来知るべきでない情報」がモデルに漏れ、評価指標が過楽観になります。正しくは `X_train` でのみ `fit` し、`X_test` には `transform` だけ適用します。Pipeline はこの手順を強制するため、データリークを防ぎやすくなります。

```python
from sklearn.pipeline import Pipeline

# 前処理とモデルを1つにまとめる
pipeline = Pipeline([
    ("scaler", StandardScaler()),
    ("model", RandomForestClassifier(n_estimators=100, random_state=42)),
])

pipeline.fit(X_train, y_train)
y_pred = pipeline.predict(X_test)

# パイプラインごと保存すれば、予測時に前処理を忘れない
joblib.dump(pipeline, "pipeline.pkl")
```

### クロスバリデーション

```python
from sklearn.model_selection import cross_val_score, StratifiedKFold

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(model, X, y, cv=cv, scoring="accuracy")

print(f"CV Accuracy: {scores.mean():.4f} ± {scores.std():.4f}")
```

---

## matplotlib / seaborn

### よく使うグラフ

```python
import matplotlib.pyplot as plt
import seaborn as sns

# 日本語フォント設定
plt.rcParams["font.family"] = "MS Gothic"      # Windows
# plt.rcParams["font.family"] = "Hiragino Sans" # Mac の場合はこちら

# ヒストグラム
plt.figure(figsize=(8, 5))
plt.hist(df["score"], bins=30, edgecolor="black")
plt.xlabel("スコア")
plt.ylabel("人数")
plt.title("スコア分布")
plt.tight_layout()
plt.savefig("score_hist.png", dpi=150)  # ファイルに保存
plt.show()

# 散布図（seaborn）
sns.scatterplot(data=df, x="study_hours", y="score", hue="passed")
plt.savefig("scatter.png", dpi=150)

# 相関ヒートマップ
sns.heatmap(df.corr(), annot=True, fmt=".2f", cmap="coolwarm")
plt.savefig("heatmap.png", dpi=150)
```

### グラフを Web で表示する（Plotly を使う）

matplotlibのグラフはWebブラウザに直接埋め込めませんが、 **Plotly** を使うとインタラクティブなグラフをHTMLに変換できます。

```bash
pip3 install plotly
```

```python
import plotly.express as px

fig = px.scatter(df, x="study_hours", y="score", color="passed",
                 title="学習時間とスコアの関係")

# HTML ファイルとして保存
fig.write_html("scatter.html")

# JSON として FastAPI から返すことも可能
fig_json = fig.to_json()
```

---

## Web 開発との接続ポイントまとめ

| DS の作業 | Web での対応 |
|-----------|------------|
| `pd.read_csv()` でデータ取得 | API から `requests.get()` でデータ取得 |
| `df.to_dict()` でデータ変換 | JSON として API レスポンスに変換 |
| `joblib.dump()` でモデル保存 | Docker コンテナに同梱してデプロイ |
| matplotlib で可視化 | Plotly でインタラクティブなWeb表示 |

---

## 関連ページ

- [Python 基礎](Python) — Python の基本構文確認
- [Python × Web API（FastAPI）](FastAPI) — 学んだモデルをAPIとして公開
- [機械学習モデルのデプロイ](MLデプロイ) — 本番環境へのリリース

---

[← STEP 17: Python 基礎](Python) ／ [STEP 19: Streamlit →](Streamlit)


---

← [STEP 17 Python 基礎](Python) ｜ [ホーム](Home) ｜ [STEP 19 Streamlit](Streamlit) →
