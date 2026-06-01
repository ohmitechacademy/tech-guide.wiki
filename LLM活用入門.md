# LLM 活用入門

**大規模言語モデル（Large Language Model, LLM）** は、膨大なテキストデータから事前学習した巨大なニューラルネットワークです。翻訳・要約・コード生成・質問応答など多様なタスクを、追加学習なしにプロンプト（指示文）だけでこなせます。

LLM をアプリに組み込む主な方法は 2 つです。**API 経由の利用**（Claude・GPT-4 などのクラウドモデル）と、**ローカル実行**（Llama など OSS モデル）。本ページでは API 利用を中心に解説します。OSS モデルのローカル実行は [Hugging Face 入門](HuggingFace入門) を参照してください。

---

## API の基本的な使い方

### Anthropic API（Claude）

Claude は Anthropic が提供するモデルです。API キーを環境変数 `ANTHROPIC_API_KEY` に設定してから使います。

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
    temperature=0.7,   # 0: 確定的、1: 多様な出力
    max_tokens=500,
)
print(response.choices[0].message.content)
```

---

## プロンプトエンジニアリング

LLM の性能は「どう指示するか」に大きく左右されます。同じモデルでも、プロンプトの書き方で回答の質が大きく変わります。

### 基本テクニック

**ゼロショット**は例を見せずにそのままタスクを指示する方法です。シンプルなタスクには十分機能します。**Few-shot** は「例を見せてから質問する」方法で、出力フォーマットや判断基準を伝えたいときに有効です。**Chain-of-Thought（CoT）** は「まずステップごとに考えてから答えを出してください」と指示することで、モデルに推論ステップを踏ませる手法です。算数や論理推論のような問題で特に効果があります。

```python
# ゼロショット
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

システムプロンプトはモデルの「基本方針」を定義します。ユーザーの指示より前に読み込まれ、モデルの振る舞いを制御します。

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

import pandas as pd
df = pd.read_csv("data.csv")
answer = analyze_data_with_llm(df.describe().to_string(), "欠損値のパターンを分析して前処理の方針を提案してください")
print(answer)
```

---

## Tool Use（関数呼び出し）

Tool Use（OpenAI では Function Calling と呼ぶ）は、**LLM が自分でツールを選択し、必要な引数を生成して関数を呼び出せる**仕組みです。

通常の API 呼び出しでは、LLM はテキストを返すだけです。Tool Use を使うと、LLM は「このタスクにはこの関数が必要だ」と判断し、その関数の引数を JSON で返します。アプリ側はその引数で実際の関数を実行し、結果を LLM に戻すことで、LLM は最終的な回答を生成します。

```
ユーザーの質問
    ↓
LLM が「ツールが必要」と判断
    ↓
ツール名と引数 JSON を返す
    ↓
アプリが実際の関数を実行
    ↓
実行結果を LLM に渡す
    ↓
LLM が結果をもとに最終回答を生成
```

### Anthropic API での Tool Use

```python
import anthropic
import json

client = anthropic.Anthropic()

# 使えるツールを定義（JSON Schema でパラメータを指定）
tools = [
    {
        "name": "get_weather",
        "description": "指定した都市の現在の天気を取得します",
        "input_schema": {
            "type": "object",
            "properties": {
                "city": {
                    "type": "string",
                    "description": "都市名（例：Tokyo, Osaka）"
                },
                "unit": {
                    "type": "string",
                    "enum": ["celsius", "fahrenheit"],
                    "description": "温度の単位"
                }
            },
            "required": ["city"]
        }
    },
    {
        "name": "calculate",
        "description": "数式を計算します",
        "input_schema": {
            "type": "object",
            "properties": {
                "expression": {
                    "type": "string",
                    "description": "計算する数式（例：2 + 2 * 3）"
                }
            },
            "required": ["expression"]
        }
    }
]

# 実際の関数
def get_weather(city: str, unit: str = "celsius") -> dict:
    # 実際のアプリでは外部 API を呼ぶ（ここはダミー）
    return {"city": city, "temperature": 22, "unit": unit, "condition": "晴れ"}

def calculate(expression: str) -> dict:
    result = eval(expression)  # 本番では安全な評価器を使うこと
    return {"expression": expression, "result": result}

# ツールの実行マップ
tool_functions = {"get_weather": get_weather, "calculate": calculate}

def chat_with_tools(user_message: str) -> str:
    messages = [{"role": "user", "content": user_message}]

    # 1回目：LLM がツールを選択
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        tools=tools,
        messages=messages
    )

    # ツール呼び出しが必要な場合
    while response.stop_reason == "tool_use":
        tool_results = []

        for block in response.content:
            if block.type == "tool_use":
                # LLM が選んだツールを実行
                func = tool_functions[block.name]
                result = func(**block.input)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": json.dumps(result, ensure_ascii=False)
                })

        # ツール結果を LLM に渡して続きを生成
        messages.append({"role": "assistant", "content": response.content})
        messages.append({"role": "user", "content": tool_results})

        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=1024,
            tools=tools,
            messages=messages
        )

    # テキストブロックを結合して返す
    return "".join(block.text for block in response.content if hasattr(block, "text"))

print(chat_with_tools("東京の天気と、15 × 28 の計算結果を教えてください"))
```

### データ分析での Tool Use 活用例

LLM に pandas の関数を「ツール」として渡すことで、自然言語で DataFrame の分析を指示できます。

```python
import pandas as pd
import anthropic
import json

client = anthropic.Anthropic()

df = pd.DataFrame({
    "name": ["Alice", "Bob", "Charlie", "Dave"],
    "score": [85, 92, 78, 95],
    "department": ["DS", "CS", "DS", "CS"]
})

tools = [
    {
        "name": "get_stats",
        "description": "指定した列の統計情報を取得します",
        "input_schema": {
            "type": "object",
            "properties": {
                "column": {"type": "string", "description": "列名"},
                "group_by": {"type": "string", "description": "グループ化する列名（省略可）"}
            },
            "required": ["column"]
        }
    }
]

def get_stats(column: str, group_by: str = None) -> dict:
    if group_by:
        result = df.groupby(group_by)[column].describe().to_dict()
    else:
        result = df[column].describe().to_dict()
    return result

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=512,
    tools=tools,
    messages=[{"role": "user", "content": "部門別のスコアの平均と標準偏差を教えてください"}]
)

if response.stop_reason == "tool_use":
    for block in response.content:
        if block.type == "tool_use":
            result = get_stats(**block.input)
            print(f"ツール呼び出し: {block.name}({block.input})")
            print(f"結果: {result}")
```

---

## RAG（検索拡張生成）

LLM は学習データの期限（Knowledge Cutoff）以降の情報を知りません。**RAG（Retrieval-Augmented Generation）** は「ユーザーの質問に関連するドキュメントを検索し、そのドキュメントを LLM に一緒に渡す」ことで、最新情報や社内文書に回答できるようにします。

RAG のパイプラインは以下の 3 ステップです：
1. **インデックス作成**：ドキュメントをベクトル化して検索可能な状態にする
2. **検索（Retrieval）**：質問と類似度の高いドキュメントを取得する
3. **生成（Generation）**：取得したドキュメントを文脈として LLM に渡し、回答を生成する

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity
import anthropic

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

実用的な RAG では TF-IDF の代わりにベクトルデータベース（Chroma・Pinecone・pgvector など）と埋め込みモデルを使うのが一般的です。精度が大幅に向上します。

---

## 構造化出力（JSON モード）

LLM にテキストではなく JSON を出力させることで、プログラムから扱いやすくなります。出力形式を明示的に指示し、`json.loads` でパースします。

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

## データ分析への応用：バッチ処理

大量のテキストデータを分類・分析する場合は、安価で高速なモデルを使います。

```python
import pandas as pd

df = pd.read_csv("survey_results.csv")  # 自由記述アンケート

def batch_classify(texts: list[str], categories: list[str]) -> list[str]:
    prompt = f"""以下のカテゴリに分類してください：{categories}

テキストを1行ずつ出力し、各行を「テキスト::カテゴリ」の形式にしてください：

{chr(10).join(f"{i+1}. {t}" for i, t in enumerate(texts))}
"""
    message = client.messages.create(
        model="claude-haiku-4-5-20251001",  # 高速・安価なモデルで処理
        max_tokens=1000,
        messages=[{"role": "user", "content": prompt}]
    )
    return [line.split("::")[-1].strip() for line in message.content[0].text.strip().split("\n")]

categories = ["バグ報告", "機能要望", "質問", "その他"]
df["category"] = batch_classify(df["comment"].tolist()[:100], categories)
```

---

## モデルの使い分け

| モデル | 用途 | 特徴 |
|--------|------|------|
| claude-haiku-4-5 | 大量処理・単純なタスク | 最速・最安 |
| claude-sonnet-4-6 | 通常の開発・分析・Tool Use | バランス型 |
| claude-opus-4-8 | 複雑な推論・高精度が必要 | 最高品質 |
| gpt-4o | OpenAI エコシステム | 幅広い対応 |

Tool Use や複雑な推論には `sonnet` 以上を推奨します。`haiku` は単純な分類・抽出タスクに向いています。

---

## 関連ページ

- [NLP 基礎](NLP基礎) — テキスト処理の基礎・Transformer の仕組み
- [Hugging Face 入門](HuggingFace入門) — OSS モデルのローカル実行・ファインチューニング
- [FastAPI](FastAPI) — LLM 機能を API として公開

---

← [STEP 38 NLP 基礎](NLP基礎) ｜ [ホーム](Home) ｜ [STEP 40 Hugging Face 入門](HuggingFace入門) →
