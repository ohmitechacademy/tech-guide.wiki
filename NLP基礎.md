# NLP 基礎

**自然言語処理（Natural Language Processing）** はテキストデータをコンピュータで扱う分野です。テキスト分類・感情分析・機械翻訳・要約・質問応答などに使います。Transformer の登場でこの分野は大きく変わりました。

---

## テキストの前処理

### トークナイズ

```python
import re

text = "私はデータサイエンスを勉強しています。MLが楽しいです！"

# 単純な分割（日本語は形態素解析が必要）
words = text.split()                           # スペース区切り（英語向け）

# 正規表現で句読点を除去
text_clean = re.sub(r"[。、！？「」『』【】\[\]()（）]", " ", text)

# MeCab による日本語形態素解析（要インストール）
# pip install mecab-python3
import MeCab
tagger = MeCab.Tagger("-Owakati")
tokens = tagger.parse(text).split()
print(tokens)  # ['私', 'は', 'データ', 'サイエンス', 'を', '勉強', 'し', 'て', 'い', 'ます', '。']
```

### ストップワードの除去

```python
stopwords = {"は", "を", "に", "が", "で", "て", "の", "し", "い", "ます", "です"}
tokens_filtered = [t for t in tokens if t not in stopwords and len(t) > 1]
```

---

## Bag of Words と TF-IDF

### CountVectorizer（単語の出現回数）

```python
from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer

corpus = [
    "機械学習は面白い",
    "深層学習はさらに面白い",
    "データサイエンスと機械学習",
]

# Bag of Words（単語の出現回数）
cv = CountVectorizer()
X_bow = cv.fit_transform(corpus)
print(cv.get_feature_names_out())
print(X_bow.toarray())
```

### TF-IDF（単語の重要度）

よく出る単語（「は」「の」など）の重みを下げ、文書固有の重要語を強調します。

```python
tfidf = TfidfVectorizer(max_features=1000)
X_tfidf = tfidf.fit_transform(corpus)

# テキスト分類の例
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X_tfidf, labels, test_size=0.2)
clf = LogisticRegression()
clf.fit(X_train, y_train)
print(f"精度: {clf.score(X_test, y_test):.3f}")
```

---

## 単語埋め込み（Word Embeddings）

単語を高次元ベクトルで表現し、意味的な類似度を距離で表します。

### Word2Vec

```python
from gensim.models import Word2Vec

# コーパスを単語リストのリストとして渡す
sentences = [["猫", "は", "かわいい"], ["犬", "も", "かわいい"]]
w2v = Word2Vec(sentences, vector_size=100, window=5, min_count=1, epochs=10)

# 類似単語
w2v.wv.most_similar("猫", topn=5)

# 演算（king - man + woman ≈ queen の日本語版）
w2v.wv.most_similar(positive=["東京", "大阪"], negative=["東京"], topn=3)
```

---

## Transformer の仕組み

現代の NLP のほぼすべては Transformer アーキテクチャに基づいています。

```
入力テキスト
    ↓
Tokenizer（サブワード分割）
    ↓
Embedding（トークン → ベクトル）
    ↓
Positional Encoding（位置情報を加算）
    ↓
Self-Attention 層 ×N（全トークン間の関係を計算）
    ↓
Feed-Forward 層
    ↓
出力
```

> **情報工学メモ：Self-Attention の仕組み**  
> 各トークンが「他のどのトークンに注目すべきか」を学習します。Q（クエリ）・K（キー）・V（バリュー）の 3 つの行列を計算し、Attention スコア = softmax(QKᵀ / √d_k) × V で出力を得ます。これにより「彼がその本を読んだ」という文で「彼」と「読んだ」の関係を長距離でも捉えられます。LSTM と違い並列計算が可能なため、大規模な学習ができます。

---

## テキスト分類の実践例

```python
from transformers import AutoTokenizer, AutoModelForSequenceClassification
import torch

# 感情分析（日本語対応モデル）
model_name = "koheiduck/bert-japanese-finetuned-sentiment"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForSequenceClassification.from_pretrained(model_name)

text = "この映画はとても面白かったです！"
inputs = tokenizer(text, return_tensors="pt", truncation=True, max_length=512)

with torch.no_grad():
    outputs = model(**inputs)
    probs = torch.softmax(outputs.logits, dim=1)

labels = ["Negative", "Positive"]
pred_idx = probs.argmax().item()
print(f"感情: {labels[pred_idx]}  確信度: {probs[0][pred_idx]:.3f}")
```

---

## 主要なタスクと手法の対応

| タスク | 手法 |
|--------|------|
| テキスト分類 | TF-IDF + ロジスティック回帰 / BERT ファインチューニング |
| 固有表現認識 | BERT + Token Classification |
| 機械翻訳 | seq2seq Transformer（T5・MarianMT） |
| 要約 | BART・T5 |
| 質問応答 | BERT + SQuAD ファインチューニング |
| テキスト生成 | GPT 系 / LLM |

---

## 関連ページ

- [RNN・時系列](RNN-時系列) — LSTM・GRU（Transformer 以前の NLP 基盤）
- [LLM 活用入門](LLM活用入門) — 大規模言語モデルの実用的な使い方
- [Hugging Face 入門](HuggingFace入門) — NLP モデルのライブラリ

---

← [STEP 37 RNN・時系列](RNN-時系列) ｜ [ホーム](Home) ｜ [STEP 39 LLM 活用入門](LLM活用入門) →
