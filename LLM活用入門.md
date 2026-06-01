# LLM 活用入門

**大規模言語モデル（Large Language Model）** を API 経由で利用し、アプリやデータ分析に組み込む方法を学びます。モデルを自分で学習させなくても、プロンプトで多彩なタスクをこなせるのが LLM の強みです。

---

## API の基本的な使い方

### Anthropic API（Claude）

```bash
pip install anthropic
```

```python
import anthropic

client = anthropic.Anthropic()  # ANTHROPIC_API_KEY 環境変数を参照

message = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Pythonで素数を列挙する関数を書いてください"}
    ]
)
print(message.content[0].text)
```

### OpenAI API（ChatGPT / GPT-4）

```python
from openai import OpenAI

client = OpenAI()  # OPENAI_API_KEY 環境変数を参照

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": "あなたはデータサイエンスの専門家です"},
        {"role": "user",   "content": "特徴量エンジニアリングのベストプラクティスを教えてください"}
    ],
    temperature=0.7,   # 0: 確定的、1: 多様
    max_tokens=500,
)
print(response.choices[0].message.content)
```

---

## プロンプトエンジニアリング

### 基本テクニック

```python
# ゼロショット：説明なしでタスク
prompt_zero = "以下の文章のネガポジを判定してください：「この映画は最高でした」"

# Few-shot：例を見せてから質問
prompt_few = """
以下のルールでネガポジ判定してください：

例：
「最悪でした」→ Negative
「素晴らしい体験」→ Positive
「普通だった」→ Neutral

判定してください：「思ったより良かった」
"""

# Chain-of-Thought：推論ステップを要求
prompt_cot = """
問題を解く前に、まずステップごとに考えてから答えを出してください。

問題：1から100の整数で、3の倍数か5の倍数の合計を求めてください。
"""
```

### システムプロンプトで役割を定義

```python
import anthropic

client = anthropic.Anthropic()

def analyze_data_with_llm(df_info: str, question: str) -> str:
    message = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        system="""あなたはデータサイエンティストです。
ユーザーがデータの概要を説明し、分析の質問をします。
Python の pandas/sklearn を使った具体的な分析手法を提案してください。
コードを含む回答を心がけてください。""",
        messages=[{
            "role": "user",
            "content": f"データの概要：\n{df_info}\n\n質問：{question}"
        }]
    )
    return message.content[0].text

# 使い方
import pandas as pd
df = pd.read_csv("data.csv")
info = df.describe().to_string()
answer = analyze_data_with_llm(info, "欠損値のパターンを分析して前処理の方針を提案してください")
print(answer)
```

---

## RAG（検索拡張生成）

LLM は学習データの期限（Knowledge Cutoff）以降の情報を知りません。RAG は「ユーザーの質問に関連するドキュメントを検索して、そのドキュメントとともに LLM に渡す」ことで、最新情報や社内文書に回答できるようにします。

```python
# シンプルな RAG の実装例
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity
import anthropic

# 知識ベース（社内文書・マニュアルなど）
documents = [
    "環境構築にはDockerを使います。docker compose upで起動してください。",
    "デプロイはCloudflare Pagesを使い、main ブランチにマージすると自動実行されます。",
    "コードレビューはGitHubのPull Requestで行います。",
]

def retrieve(query: str, docs: list[str], top_k: int = 2) -> list[str]:
    vectorizer = TfidfVectorizer()
    tfidf_matrix = vectorizer.fit_transform(docs + [query])
    sims = cosine_similarity(tfidf_matrix[-1], tfidf_matrix[:-1])[0]
    top_indices = sims.argsort()[::-1][:top_k]
    return [docs[i] for i in top_indices]

def rag_query(question: str) -> str:
    relevant_docs = retrieve(question, documents)
    context = "\n\n".join(relevant_docs)

    client = anthropic.Anthropic()
    message = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"""以下の参考資料をもとに質問に答えてください。

参考資料：
{context}

質問：{question}"""
        }]
    )
    return message.content[0].text

print(rag_query("デプロイの方法を教えてください"))
```

---

## 構造化出力（JSON モード）

```python
import json

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=512,
    messages=[{
        "role": "user",
        "content": """以下の文章から人物情報をJSONで抽出してください。
        
文章：「田中太郎（28歳、東京在住）はデータサイエンティストとして働いています。」

出力形式：{"name": string, "age": int, "location": string, "job": string}
JSONのみ出力してください。"""
    }]
)

data = json.loads(message.content[0].text)
print(data)  # {'name': '田中太郎', 'age': 28, 'location': '東京', 'job': 'データサイエンティスト'}
```

---

## データ分析への応用

```python
import pandas as pd

df = pd.read_csv("survey_results.csv")  # 自由記述アンケート

def batch_classify(texts: list[str], categories: list[str]) -> list[str]:
    """複数テキストを一括分類"""
    prompt = f"""
以下のカテゴリに分類してください：{categories}

テキストを1行ずつ出力し、各行を「テキスト::カテゴリ」の形式にしてください：

{chr(10).join(f"{i+1}. {t}" for i, t in enumerate(texts))}
"""
    message = client.messages.create(
        model="claude-haiku-4-5-20251001",  # 高速・安価なモデルを使う
        max_tokens=1000,
        messages=[{"role": "user", "content": prompt}]
    )
    # 結果をパース
    return [line.split("::")[-1].strip() for line in message.content[0].text.strip().split("\n")]

categories = ["バグ報告", "機能要望", "質問", "その他"]
df["category"] = batch_classify(df["comment"].tolist()[:100], categories)
```

---

## コストと使い分け

| モデル | 用途 | 速度 |
|--------|------|------|
| claude-haiku-4-5 | 大量処理・シンプルなタスク | 最速・最安 |
| claude-sonnet-4-6 | 通常の開発・分析 | バランス |
| claude-opus-4-8 | 複雑な推論・高精度が必要 | 最高品質 |

---

## 関連ページ

- [NLP 基礎](NLP基礎) — テキスト処理の基礎
- [Hugging Face 入門](HuggingFace入門) — OSS モデルのローカル実行
- [FastAPI](FastAPI) — LLM 機能を API として公開

---

← [STEP 38 NLP 基礎](NLP基礎) ｜ [ホーム](Home) ｜ [STEP 40 Hugging Face 入門](HuggingFace入門) →
