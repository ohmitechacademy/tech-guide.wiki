# Hugging Face 入門

**Hugging Face** は機械学習モデルを公開・共有・利用するためのプラットフォームです。`transformers` ライブラリを使うと BERT・GPT・Stable Diffusion などの最先端モデルを数行のコードで利用できます。

```bash
pip install transformers datasets accelerate
```

---

## Pipeline API（最速で試す）

```python
from transformers import pipeline

# 感情分析
classifier = pipeline("sentiment-analysis",
                       model="distilbert-base-uncased-finetuned-sst-2-english")
result = classifier("I love this product! It works perfectly.")
# → [{'label': 'POSITIVE', 'score': 0.9998}]

# 日本語感情分析
ja_classifier = pipeline("sentiment-analysis",
                          model="daigo/bert-base-japanese-sentiment")
result = ja_classifier("この映画は最高でした！")

# テキスト生成
generator = pipeline("text-generation", model="gpt2")
text = generator("The future of AI is", max_length=50, num_return_sequences=3)

# 固有表現認識（NER）
ner = pipeline("ner", model="dslim/bert-base-NER")
result = ner("Barack Obama was born in Honolulu, Hawaii.")

# 翻訳（日本語→英語）
translator = pipeline("translation", model="Helsinki-NLP/opus-mt-ja-en")
result = translator("データサイエンスは面白い")

# 要約
summarizer = pipeline("summarization", model="facebook/bart-large-cnn")
text = "長い文章..." * 10
result = summarizer(text, max_length=130, min_length=30)
```

---

## Tokenizer の使い方

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("cl-tohoku/bert-base-japanese-whole-word-masking")

# テキスト → トークン ID
text = "データサイエンスを学んでいます"
encoded = tokenizer(text, return_tensors="pt", truncation=True, max_length=128)

print(encoded["input_ids"])       # トークン ID
print(encoded["attention_mask"])  # 実際のトークン=1、パディング=0

# ID → テキスト（デコード）
ids = encoded["input_ids"][0]
print(tokenizer.decode(ids))

# バッチ処理（複数文章を同時に）
texts = ["文章1", "文章2", "文章3"]
batch = tokenizer(texts, padding=True, truncation=True,
                  max_length=128, return_tensors="pt")
```

---

## ファインチューニング

事前学習済みモデルを自分のデータでさらに学習させます。少ないデータでも高精度を実現できます。

```python
from transformers import (
    AutoTokenizer, AutoModelForSequenceClassification,
    TrainingArguments, Trainer
)
from datasets import Dataset
import numpy as np
from sklearn.metrics import accuracy_score

# データ準備
train_data = {
    "text": ["面白い映画", "つまらない映画", "最高の作品", "見る価値なし"],
    "label": [1, 0, 1, 0]
}
train_dataset = Dataset.from_dict(train_data)

# トークナイズ
model_name = "cl-tohoku/bert-base-japanese"
tokenizer = AutoTokenizer.from_pretrained(model_name)

def tokenize(examples):
    return tokenizer(examples["text"], truncation=True, max_length=128)

train_dataset = train_dataset.map(tokenize, batched=True)

# モデル（出力層を 2 クラス分類に変更）
model = AutoModelForSequenceClassification.from_pretrained(model_name, num_labels=2)

# 学習設定
training_args = TrainingArguments(
    output_dir="./results",
    num_train_epochs=3,
    per_device_train_batch_size=8,
    learning_rate=2e-5,
    warmup_steps=100,
    weight_decay=0.01,
    logging_steps=10,
    save_strategy="epoch",
)

def compute_metrics(pred):
    labels = pred.label_ids
    preds = pred.predictions.argmax(-1)
    return {"accuracy": accuracy_score(labels, preds)}

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
    compute_metrics=compute_metrics,
)

trainer.train()
trainer.save_model("./my_model")  # モデルを保存
```

---

## datasets ライブラリ

Hugging Face のデータセットハブから公開データセットを取得できます。

```python
from datasets import load_dataset

# 有名なデータセット
imdb = load_dataset("imdb")           # 映画レビュー（英語）
squad = load_dataset("squad")         # 質問応答データ
mnist = load_dataset("mnist")         # 手書き数字

# pandas に変換
df = imdb["train"].to_pandas()
print(df.head())

# フィルタリング
positive_reviews = imdb["train"].filter(lambda x: x["label"] == 1)
```

---

## モデルを Hugging Face Hub に公開

```python
from transformers import AutoModelForSequenceClassification, AutoTokenizer

model = AutoModelForSequenceClassification.from_pretrained("./my_model")
tokenizer = AutoTokenizer.from_pretrained("cl-tohoku/bert-base-japanese")

# Hub にアップロード（要: huggingface-cli login）
model.push_to_hub("your-username/my-sentiment-model")
tokenizer.push_to_hub("your-username/my-sentiment-model")

# 公開したモデルを使う
from transformers import pipeline
clf = pipeline("sentiment-analysis", model="your-username/my-sentiment-model")
```

---

## よく使うモデルの選び方

| タスク | 推奨モデル（日本語） |
|--------|---------------------|
| テキスト分類 | `cl-tohoku/bert-base-japanese` |
| 固有表現認識 | `jureki/bert-base-nlu-japanese` |
| 質問応答 | `cl-tohoku/bert-base-japanese` + SQuAD-JA |
| テキスト生成 | `rinna/japanese-gpt-1b` |
| 文の埋め込み | `sonoisa/sentence-bert-base-ja-mean-tokens` |

---

## 関連ページ

- [NLP 基礎](NLP基礎) — テキスト処理の基礎知識
- [LLM 活用入門](LLM活用入門) — API 経由での LLM 活用
- [実験管理](実験管理) — ファインチューニングの実験記録
- [機械学習基盤](機械学習基盤) — 本番環境でのモデル提供

---

← [STEP 39 LLM 活用入門](LLM活用入門) ｜ [ホーム](Home) ｜ [STEP 41 実験管理（MLflow/wandb）](実験管理) →
