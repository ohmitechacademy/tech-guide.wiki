# NumPy / pandas 基礎

データサイエンスの 2 大ライブラリである **NumPy** と **pandas** の **復習と Web 開発との接続ポイント** をまとめます。大学の DS 演習で使ったはずですが、Web 実装の文脈での使い方を整理します。

---

## NumPy

### ndarray（多次元配列）の基本

```python
import numpy as np

# リストから配列を作成
a = np.array([1, 2, 3, 4, 5])
b = np.array([[1, 2, 3], [4, 5, 6]])   # 2次元

print(a.shape)    # (5,)
print(b.shape)    # (2, 3)
print(b.dtype)    # int64

# 特殊な配列の作成
np.zeros((3, 4))      # すべて 0 の 3×4 配列
np.ones((2, 3))       # すべて 1
np.eye(3)             # 3×3 単位行列
np.arange(0, 10, 2)   # [0, 2, 4, 6, 8]
np.linspace(0, 1, 5)  # 0〜1 を等間隔に 5 点
```

### スライスとインデックス

```python
arr = np.array([[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]])

arr[0]        # [1, 2, 3]  1行目
arr[:, 1]     # [2, 5, 8]  2列目
arr[1:, :2]   # [[4, 5], [7, 8]]  部分配列

# ブールインデックス
arr[arr > 5]  # [6, 7, 8, 9]
```

### ブロードキャスト

**形状が異なる配列でも、自動的に次元を合わせて計算できる仕組み** です。

```python
a = np.array([[1, 2, 3],
              [4, 5, 6]])   # shape (2, 3)

b = np.array([10, 20, 30])  # shape (3,) → 自動的に (2, 3) に拡張

a + b
# → [[11, 22, 33],
#    [14, 25, 36]]
```

> **情報工学メモ：ブロードキャストの仕組み**  
> NumPy は演算時に次元数が少ない配列の先頭に `1` を補完し、サイズが 1 の次元を繰り返しコピー（実際にはコピーせずポインタで管理）して形状を揃えます。これにより Python の for ループを使わずに C レベルの速度で行列演算が可能になります。

### 演算と線形代数

```python
# 要素ごとの演算（Pythonのループより100倍以上速い）
a = np.array([1.0, 2.0, 3.0])
b = np.array([4.0, 5.0, 6.0])

a * b           # [4, 10, 18]   要素積
np.dot(a, b)    # 32.0          内積
np.sum(a)       # 6.0
np.mean(a)      # 2.0
np.std(a)       # 0.816...

# 行列演算
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

A @ B           # 行列積（@ 演算子）
np.linalg.inv(A)       # 逆行列
np.linalg.eig(A)       # 固有値・固有ベクトル
np.linalg.svd(A)       # 特異値分解（SVD）
```

### 乱数生成

```python
rng = np.random.default_rng(seed=42)  # 再現性のために seed を固定

rng.normal(loc=0, scale=1, size=(100, 3))   # 正規分布
rng.uniform(low=0, high=1, size=50)          # 一様分布
rng.integers(0, 10, size=20)                 # 整数乱数
```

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

# 左外部結合（左側のすべての行を保持）
merged = pd.merge(df1, df2, on="user_id", how="left")

# 縦方向に結合
combined = pd.concat([df1, df2], ignore_index=True)
```

### NumPy との連携

pandas の内部は NumPy で動いています。相互変換は簡単です。

```python
# DataFrame → NumPy 配列
X = df[["age", "score", "hours"]].to_numpy()  # shape (n, 3)

# NumPy 配列 → DataFrame
df_new = pd.DataFrame(X, columns=["age", "score", "hours"])

# 列ごとの統計量（NumPy で計算）
np.corrcoef(df["age"], df["score"])   # 相関係数
np.percentile(df["score"], [25, 50, 75])  # 四分位数
```

---

## Web との接続

```python
# API から JSON を取得して DataFrame に変換
import requests
response = requests.get("https://api.example.com/data")
df = pd.DataFrame(response.json())

# DataFrame を JSON に変換して API レスポンスとして返す
data = df.to_dict(orient="records")   # [{"col": val, ...}, ...]

# FastAPI で DataFrame のデータを返す例
from fastapi import FastAPI
app = FastAPI()

@app.get("/data")
def get_data():
    df = pd.read_csv("data.csv")
    return df.to_dict(orient="records")
```

---

## よくある疑問

**Q. pandas Series と NumPy 配列の違いは？**  
A. Series はインデックス（ラベル）を持ち、欠損値（NaN）を扱えます。NumPy 配列はラベルを持たない純粋な数値配列で、計算速度が速いです。機械学習モデルへの入力は NumPy 形式が多いため、前処理後に `.to_numpy()` で変換するのが一般的です。

**Q. for ループと NumPy の速度差は？**  
A. 要素数 100 万のリストで合計を計算する場合、Python ループは約 100ms、NumPy は約 1ms です（100 倍以上）。NumPy は C/Fortran で書かれたベクトル演算を使うためです。

---

## 関連ページ

- [正規表現](正規表現) — pandas の文字列列（`str.match`・`str.extract`）に使います
- [データ可視化](データ可視化) — DataFrame のデータを matplotlib/seaborn/plotly でグラフ化
- [確率・統計基礎](確率・統計基礎) — pandas で計算する統計量の意味
- [特徴量エンジニアリング](特徴量エンジニアリング) — ML のためのデータ前処理
- [教師あり学習](教師あり学習) — sklearn でのモデル訓練

---

← [STEP 20 正規表現](正規表現) ｜ [ホーム](Home) ｜ [STEP 22 確率・統計基礎](確率・統計基礎) →
