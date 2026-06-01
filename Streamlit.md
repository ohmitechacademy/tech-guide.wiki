# Streamlit

## Streamlit とは

**Python スクリプトだけでインタラクティブな Web アプリを作れるライブラリ** です。

HTML・CSS・JavaScript を書かずに、pandas のデータや scikit-learn の予測結果をそのままブラウザで可視化できます。データサイエンティストが分析結果を素早くデモとして共有するのに最適です。

```bash
pip install streamlit
```

---

## 最初のアプリ

```python
# app.py
import streamlit as st

st.title("はじめての Streamlit アプリ")
st.write("Hello, World!")

name = st.text_input("名前を入力してください")
if name:
    st.success(f"こんにちは、{name}さん！")
```

```bash
streamlit run app.py
# → http://localhost:8501 でブラウザが自動的に開く
```

コードを保存するたびにブラウザが自動更新されます。

---

## よく使う UI 部品

### テキスト表示

```python
st.title("大見出し")
st.header("中見出し")
st.subheader("小見出し")
st.text("等幅テキスト")
st.markdown("**Markdown** も使えます")
st.write("なんでも表示できる汎用コマンド")

# コードブロック
st.code("""
def hello():
    return "world"
""", language="python")
```

### 入力ウィジェット

```python
name    = st.text_input("名前", placeholder="田中 太郎")
age     = st.number_input("年齢", min_value=0, max_value=120, value=20)
level   = st.slider("レベル", 1, 10, 5)
agree   = st.checkbox("利用規約に同意する")
genre   = st.selectbox("ジャンル", ["SF", "ミステリー", "恋愛"])
genres  = st.multiselect("好きなジャンル（複数可）", ["SF", "ミステリー", "恋愛"])
clicked = st.button("送信")

if clicked:
    st.write(f"{name}（{age}歳）が選択: {genre}")
```

### ファイルアップロード

```python
uploaded = st.file_uploader("CSV ファイルをアップロード", type="csv")
if uploaded:
    df = pd.read_csv(uploaded)
    st.dataframe(df)
```

---

## pandas との組み合わせ

```python
import streamlit as st
import pandas as pd

st.title("成績分析ダッシュボード")

# CSV 読み込み（キャッシュで高速化）
@st.cache_data
def load_data(path: str) -> pd.DataFrame:
    return pd.read_csv(path)

df = load_data("scores.csv")

# フィルタ UI
min_score = st.slider("最低スコア", 0, 100, 60)
filtered  = df[df["score"] >= min_score]

# テーブル表示
st.subheader(f"該当者: {len(filtered)} 名")
st.dataframe(filtered.sort_values("score", ascending=False))

# 統計情報
col1, col2, col3 = st.columns(3)
col1.metric("平均スコア", f"{filtered['score'].mean():.1f}")
col2.metric("最高スコア", filtered["score"].max())
col3.metric("合格率", f"{(filtered['score'] >= 60).mean():.1%}")
```

---

## グラフの表示

### matplotlib / seaborn

```python
import matplotlib.pyplot as plt
import seaborn as sns

fig, ax = plt.subplots(figsize=(8, 4))
ax.hist(df["score"], bins=20, edgecolor="black")
ax.set_xlabel("スコア")
ax.set_ylabel("人数")
st.pyplot(fig)
```

### Plotly（インタラクティブ）

```python
import plotly.express as px

fig = px.scatter(df, x="study_hours", y="score",
                 color="passed", hover_data=["name"],
                 title="学習時間とスコアの関係")
st.plotly_chart(fig, use_container_width=True)
```

---

## scikit-learn モデルを組み込む

```python
import streamlit as st
import pandas as pd
import joblib

st.title("予測デモ")

# モデルを読み込む（起動時に1回だけ）
@st.cache_resource
def load_model():
    return joblib.load("pipeline.pkl")

pipeline = load_model()

# 入力フォーム
st.header("特徴量を入力してください")
col1, col2 = st.columns(2)
with col1:
    feature1 = st.number_input("特徴量1", value=5.1)
    feature2 = st.number_input("特徴量2", value=3.5)
with col2:
    feature3 = st.number_input("特徴量3", value=1.4)
    feature4 = st.number_input("特徴量4", value=0.2)

if st.button("予測する"):
    X = [[feature1, feature2, feature3, feature4]]
    pred = pipeline.predict(X)[0]
    proba = pipeline.predict_proba(X)[0].max()

    st.success(f"予測結果: **クラス {pred}**（確信度: {proba:.1%}）")
    st.progress(proba)
```

---

## レイアウトの整理

```python
# サイドバー
with st.sidebar:
    st.header("設定")
    theme = st.selectbox("テーマ", ["明るい", "暗い"])
    show_raw = st.checkbox("生データを表示")

# タブ
tab1, tab2, tab3 = st.tabs(["📊 グラフ", "📋 データ", "⚙️ 設定"])
with tab1:
    st.write("グラフをここに表示")
with tab2:
    if show_raw:
        st.dataframe(df)

# 展開ボックス（折りたたみ）
with st.expander("詳細情報を見る"):
    st.write("ここに詳細を書く")
```

---

## デプロイ（Streamlit Community Cloud）

Streamlit が提供する **無料のホスティングサービス** です。GitHub と連携するだけでデプロイできます。

### 手順

1. アプリのコードを GitHub リポジトリに push
2. `requirements.txt` をリポジトリのルートに置く
3. [share.streamlit.io](https://share.streamlit.io) にログイン（GitHub アカウントで OK）
4. **「New app」** → リポジトリ・ブランチ・ファイル名（例：`app.py`）を指定
5. **「Deploy!」** → 数分でデプロイ完了

`https://your-app.streamlit.app` のような URL でアクセスできます。

### Docker でローカル本番確認

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8501
CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0"]
```

```bash
docker build -t streamlit-app .
docker run -p 8501:8501 streamlit-app
```

---

## FastAPI との使い分け

| | Streamlit | FastAPI |
|-|-----------|---------|
| 用途 | データ可視化・デモ・社内ツール | 本番 API・フロントエンドとの連携 |
| 難易度 | 低い（Python だけ） | 中程度（API 設計の知識が必要） |
| フロントエンドの自由度 | 限定的（Streamlit の UI に依存） | 高い（何でも作れる） |
| 向いている人 | DS エンジニア・分析者 | バックエンドエンジニア |

**判断基準：** まずは Streamlit で素早くデモを作り、本格公開が必要になったら FastAPI に移行する、という流れが効率的です。

---

## よくある疑問

**Q. Streamlit アプリはデータを保持できる？**  
A. デフォルトでは保持できません（再実行のたびにリセット）。`st.session_state` を使うと、セッション中のデータを保持できます。

```python
if "count" not in st.session_state:
    st.session_state.count = 0

if st.button("カウントアップ"):
    st.session_state.count += 1

st.write(f"カウント: {st.session_state.count}")
```

**Q. 認証（ログイン機能）は付けられる？**  
A. Streamlit Community Cloud では GitHub アカウントによるアクセス制限ができます。カスタム認証は `streamlit-authenticator` ライブラリが使えます。

---

## 関連ページ

- [pandas / scikit-learn / matplotlib](pandas-sklearn) — データの準備
- [Python × Web API（FastAPI）](FastAPI) — より本格的な API 開発
- [Docker](Docker) — コンテナ化してデプロイ

---

[← STEP 18: pandas / scikit-learn / matplotlib](pandas-sklearn) ／ [STEP 20: Python × Web API（FastAPI） →](FastAPI)


---

← [STEP 18 pandas / scikit-learn](pandas-sklearn) ｜ [ホーム](Home) ｜ [STEP 20 FastAPI](FastAPI) →
