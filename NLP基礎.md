# NLP 基礎

**自然言語処理（Natural Language Processing, NLP）** は、人間の言語（テキスト・音声）をコンピュータで扱う分野です。テキスト分類・感情分析・情報抽出・機械翻訳・質問応答など、多様なタスクをカバーします。

2017 年に Transformer アーキテクチャが登場して以来、NLP の手法は大きく変わりました。従来は「テキストを数値に変換して機械学習モデルに渡す」という手順が必要でしたが、現在は BERT・GPT などの事前学習済みモデルをファインチューニングするか、LLM に直接指示するだけで多くのタスクを解けます。ただし、その土台となる「テキストをどう前処理するか・どう特徴量にするか」の理解は依然として重要です。

---

## テキストの前処理

コンピュータはテキストをそのまま扱えません。まずテキストを**トークン（意味の最小単位）**に分割し、数値化する必要があります。英語はスペース区切りで単純に分割できますが、日本語は単語の境界が明示されないため、形態素解析が必要です。

### MeCab による日本語形態素解析

形態素解析は文章を形態素（品詞を持つ最小単位）に分割する処理です。MeCab は日本語の形態素解析で最も広く使われるツールです。

```python
# pip install mecab-python3
import MeCab
import re

text = "私はデータサイエンスを勉強しています。MLが楽しいです！"

# -Owakati：空白区切りで単語を出力するモード
tagger = MeCab.Tagger("-Owakati")
tokens = tagger.parse(text).split()
print(tokens)
# ['私', 'は', 'データ', 'サイエンス', 'を', '勉強', 'し', 'て', 'い', 'ます', '。', 'ML', 'が', '楽しい', 'です', '！']

# 詳細な品詞情報が必要な場合
tagger_detail = MeCab.Tagger()
node = tagger_detail.parseToNode(text)
while node:
    if node.surface:
        surface = node.surface          # 表層形（元の単語）
        feature = node.feature.split(",")
        pos = feature[0]                # 品詞（名詞・動詞・助詞など）
        print(f"{surface:10} {pos}")
    node = node.next
```

### ストップワードの除去

「は」「を」「に」のような助詞や「です」「ます」のような表現は、文書の意味の区別にほとんど寄与しません。こうした語を**ストップワード**と呼び、除去することでノイズを減らします。

```python
stopwords = {"は", "を", "に", "が", "で", "て", "の", "し", "い", "ます", "です", "た", "も"}
tokens_filtered = [t for t in tokens if t not in stopwords and len(t) > 1]
print(tokens_filtered)
# ['データ', 'サイエンス', '勉強', 'ML', '楽しい']
```

---

## Bag of Words と TF-IDF

テキストを数値ベクトルに変換する最も基本的な方法が Bag of Words です。各文書を「単語の出現回数の配列」として表現します。単語の順序は無視されますが、分類タスクでは十分機能します。

### CountVectorizer

```python
from sklearn.feature_extraction.text import CountVectorizer

corpus = [
    "機械学習は面白い",
    "深層学習はさらに面白い",
    "データサイエンスと機械学習",
]

cv = CountVectorizer()
X_bow = cv.fit_transform(corpus)
print(cv.get_feature_names_out())
# ['さらに' 'データサイエンス' 'と' 'は' 'はさらに' '機械学習' '深層学習' '面白い']
print(X_bow.toarray())
# 各行が文書、各列が単語の出現回数
```

### TF-IDF

CountVectorizer の問題は、「は」「が」のようにどの文書にも登場する単語が高い値を持つことです。**TF-IDF** はこれを解決します。

- **TF（Term Frequency）**：その文書内での単語の出現頻度
- **IDF（Inverse Document Frequency）**：多くの文書に出現する単語ほど低い値にする

つまり「特定の文書にだけよく出てくる単語」が高いスコアを得ます。

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split

# max_features で語彙サイズを制限
tfidf = TfidfVectorizer(max_features=1000)
X_tfidf = tfidf.fit_transform(corpus)

# テキスト分類の例（実際は大量のデータが必要）
# X_train, X_test, y_train, y_test = train_test_split(X_tfidf, labels, test_size=0.2)
# clf = LogisticRegression(max_iter=1000)
# clf.fit(X_train, y_train)
# print(f"精度: {clf.score(X_test, y_test):.3f}")
```

TF-IDF + ロジスティック回帰はシンプルながら、ニュース分類・スパムフィルタ・レビュー分類などで実用的な精度を出します。ベースラインとして最初に試す価値があります。

---

## spaCy による言語解析

**spaCy** は産業用途に設計された高速な NLP ライブラリです。MeCab が形態素解析に特化しているのに対し、spaCy は品詞タグ付け・固有表現認識（NER）・係り受け解析を統合的に提供します。日本語は `ja_core_news_sm`（小・高速）や `ja_core_news_trf`（大・高精度）モデルを使います。

```bash
pip install spacy
python -m spacy download ja_core_news_sm
```

### 基本的な解析

```python
import spacy

nlp = spacy.load("ja_core_news_sm")

text = "滋賀大学データサイエンス学部の田中教授が、京都で開催された学会で発表しました。"
doc = nlp(text)

# トークンと品詞
for token in doc:
    print(f"{token.text:12} {token.pos_:8} {token.lemma_}")
# 滋賀大学        PROPN    滋賀大学
# データサイエンス  NOUN     データサイエンス
# ...
```

### 固有表現認識（NER）

固有表現認識は、テキスト中の「人名・組織名・地名・日付」などの固有表現を自動的に識別するタスクです。顧客データのクレンジング、ニュース記事の情報抽出、Q&A システムなど広く使われます。

```python
import spacy

nlp = spacy.load("ja_core_news_sm")

texts = [
    "ソフトバンクグループの孫正義社長が東京都渋谷区で記者会見を開いた。",
    "2024年3月に滋賀大学で開催されたシンポジウムには200名が参加した。",
    "トヨタ自動車は愛知県豊田市に本社を置く自動車メーカーです。",
]

for text in texts:
    doc = nlp(text)
    print(f"\n文: {text}")
    for ent in doc.ents:
        print(f"  [{ent.label_:8}] {ent.text}")
```

```
文: ソフトバンクグループの孫正義社長が東京都渋谷区で記者会見を開いた。
  [ORG     ] ソフトバンクグループ
  [PERSON  ] 孫正義
  [GPE     ] 東京都渋谷区

文: 2024年3月に滋賀大学で開催されたシンポジウムには200名が参加した。
  [DATE    ] 2024年3月
  [ORG     ] 滋賀大学
```

主なエンティティラベル：`PERSON`（人名）、`ORG`（組織）、`GPE`（地名・国）、`DATE`（日付）、`MONEY`（金額）、`PRODUCT`（製品）

### 係り受け解析

文中の単語間の依存関係（どの単語がどの単語に係るか）を解析します。

```python
text = "田中さんが大阪で開催された会議に参加した。"
doc = nlp(text)

for token in doc:
    if token.dep_ not in ("punct",):
        print(f"{token.text} --[{token.dep_}]--> {token.head.text}")
# 田中   --[nsubj  ]--> 参加
# 大阪   --[nmod   ]--> 開催
# 会議   --[obl    ]--> 参加
# 参加   --[ROOT   ]--> 参加
```

---

## 単語埋め込み（Word Embeddings）

Bag of Words では単語の意味関係を表現できません（「猫」と「ねこ」が別の次元になる）。単語埋め込みは**単語を密な実数ベクトルで表現し、意味が近い単語は空間上でも近くに配置**します。

### Word2Vec

文脈（周辺の単語）から単語の意味を学習します。「東京 - 日本 + フランス ≈ パリ」のように、ベクトル演算で意味の類推ができます。

```python
from gensim.models import Word2Vec

# コーパスは単語リストのリストとして渡す
sentences = [
    ["機械学習", "は", "面白い"],
    ["深層学習", "は", "さらに", "面白い"],
    ["データサイエンス", "と", "機械学習"],
]
w2v = Word2Vec(sentences, vector_size=100, window=5, min_count=1, epochs=10)

# 類似単語
print(w2v.wv.most_similar("機械学習", topn=3))

# 単語ベクトルの取得
vec = w2v.wv["データサイエンス"]  # 100 次元のベクトル
print(vec.shape)  # (100,)
```

実用では、自前のコーパスで学習するより日本語 Wikipedia などで事前学習済みのモデルを使う方が精度が高いです。

---

## Transformer の仕組み

現代の NLP モデルのほぼすべては Transformer アーキテクチャに基づいています。Transformer が登場する前は、RNN・LSTM が主流でしたが、長文での情報の「忘れ」と並列計算の困難さが課題でした。

Transformer はこれを **Self-Attention（自己注意機構）** で解決しました。Self-Attention は「文中のすべての単語が、他のすべての単語にどれだけ注目すべきか」を同時に計算します。

```
入力テキスト
    ↓
Tokenizer（サブワード分割）
    ↓
Embedding（トークン → ベクトル）+ Positional Encoding（位置情報）
    ↓
Self-Attention 層 ×N
  「彼がその本を読んだ」→ 「読んだ」は「彼」と「本」の両方に注目
    ↓
Feed-Forward 層
    ↓
出力
```

> **情報工学メモ：Self-Attention の計算**  
> 各トークンから Q（クエリ）・K（キー）・V（バリュー）の 3 つのベクトルを計算します。トークン間の注意の重みは `softmax(QKᵀ / √d_k)` で求め、重みで V を加重平均したものが出力です。`√d_k` はスケールファクタで、内積が大きくなりすぎて softmax が飽和するのを防ぎます。RNN と違い全トークン間を一度に計算できるため、GPU による並列化が可能で大規模学習に適しています。

---

## テキスト分類の実践例（BERT）

事前学習済みの BERT モデルを使うと、少量のデータでも高精度な分類ができます。

```python
from transformers import AutoTokenizer, AutoModelForSequenceClassification
import torch

# 日本語感情分析モデル
model_name = "koheiduck/bert-japanese-finetuned-sentiment"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForSequenceClassification.from_pretrained(model_name)

texts = [
    "この映画はとても面白かったです！",
    "サービスが最悪でした。二度と行きません。",
    "普通でした。特に印象はありません。"
]

for text in texts:
    inputs = tokenizer(text, return_tensors="pt", truncation=True, max_length=512)
    with torch.no_grad():
        outputs = model(**inputs)
        probs = torch.softmax(outputs.logits, dim=1)[0]

    labels = ["Negative", "Positive"]
    pred_idx = probs.argmax().item()
    print(f"[{labels[pred_idx]} {probs[pred_idx]:.2f}] {text}")
```

---

## 主要タスクと手法の対応

| タスク | ベースライン | 高精度 |
|--------|------------|--------|
| テキスト分類 | TF-IDF + ロジスティック回帰 | BERT ファインチューニング |
| 固有表現認識 | spaCy（ja_core_news_trf） | BERT + Token Classification |
| 感情分析 | TF-IDF + SVM | 日本語 BERT ファインチューニング |
| 機械翻訳 | — | seq2seq Transformer（MarianMT） |
| 要約 | — | BART・T5 |
| 質問応答 | — | BERT + SQuAD ファインチューニング |
| テキスト生成 | — | GPT 系 / LLM API |

---

## 関連ページ

- [RNN・時系列](RNN-時系列) — LSTM・GRU（Transformer 以前の NLP 基盤）
- [LLM 活用入門](LLM活用入門) — 大規模言語モデルの実用的な使い方（Tool Use・RAG）
- [Hugging Face 入門](HuggingFace入門) — NLP モデルのライブラリ・ファインチューニング

---

← [STEP 37 RNN・時系列](RNN-時系列) ｜ [ホーム](Home) ｜ [STEP 39 LLM 活用入門](LLM活用入門) →
