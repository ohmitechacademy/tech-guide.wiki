# CNN（画像認識）

**畳み込みニューラルネットワーク（Convolutional Neural Network）** は画像・音声・時系列データに強いアーキテクチャです。「局所的な特徴を検出する」という画像の性質を反映した設計になっています。

---

## はじめて読む人へ

CNN は、画像のような格子状データから特徴を取り出すニューラルネットワークです。小さなフィルタで画像の一部を見ながら、線・角・模様・物体の形を段階的に学習します。

コードやコマンドが出てきたら、最初から全部を覚えようとしなくて大丈夫です。まずは「何を入力し、何が処理され、何が出力されるのか」を文章で説明できるように読むと、手を動かす前の理解が安定します。

### 読む前に押さえること

- 畳み込み層は、画像の局所的な特徴を検出します。
- プーリングは、位置の細かい違いを吸収しながらサイズを小さくします。
- 転移学習では、学習済みモデルを自分のデータに合わせて使います。

### 読み終えたら説明できること

- 入力テンソルの形 `(batch, channel, height, width)` を説明できる。
- 畳み込みとプーリングの役割を理解できる。
- ResNet などの学習済みモデルを使う理由を説明できる。

---

## 畳み込み層

畳み込み層は、小さなフィルタを画像の上で少しずつ動かしながら特徴を取り出します。フィルタは、線、角、模様のような局所的なパターンに反応する重みの集まりです。

全結合層で画像の全ピクセルを一度に見るのではなく、近くのピクセルのまとまりを見ることで、画像の空間的な構造を利用できます。これが CNN が画像に強い理由です。

画像の局所領域にフィルタ（カーネル）をスライドさせながら特徴を検出します。

次のコードでは、RGB 画像を受け取る 2 次元畳み込み層を作り、入力テンソルを通したときの形を確認します。CNN では、テンソルの形を読むことがとても重要です。

```python
import torch
import torch.nn as nn

# 畳み込み層の定義
# in_channels=3: RGB 3 チャンネル
# out_channels=32: 32 種類のフィルタ
# kernel_size=3: 3×3 のフィルタ
conv = nn.Conv2d(in_channels=3, out_channels=32, kernel_size=3, padding=1)

# 入力テンソル：(バッチ数, チャンネル数, 高さ, 幅)
x = torch.randn(8, 3, 224, 224)   # 8 枚の 224×224 RGB 画像
out = conv(x)
print(f"入力: {x.shape}  → 出力: {out.shape}")  # → (8, 32, 224, 224)
```

入力の形 `(8, 3, 224, 224)` は、8 枚の画像、RGB 3 チャンネル、高さ 224、幅 224 を表します。出力のチャンネル数が 32 になるのは、32 種類のフィルタを使っているからです。

> **情報工学メモ：なぜ全結合層より良いか**  
> 224×224×3 = 150,528 次元の入力を全結合すると、第 1 層だけで数億パラメータが必要です。畳み込みは「同じフィルタを画像全体に適用（重み共有）」するため、小さいフィルタでも画像のどこにあっても同じ特徴（エッジ・曲線）を検出できます。これが **位置不変性（Translation Invariance）** です。

### プーリング層

特徴マップを縮小します。位置のわずかなズレに不変になります。

Max Pooling は、小さな領域の中で最も強く反応した値を残します。これにより、画像中の特徴の位置が少しずれても、同じような特徴として扱いやすくなります。

```python
pool = nn.MaxPool2d(kernel_size=2, stride=2)  # 2×2 の最大値を取り、1/2 に縮小
```

`kernel_size=2, stride=2` では、縦横のサイズがおおよそ半分になります。計算量を減らしつつ、重要な特徴を残すために使います。

---

## 基本的な CNN の実装

次のモデルは、畳み込み層で画像特徴を抽出し、最後に全結合層でクラス分類する基本的な CNN です。前半の `features` が特徴抽出、後半の `classifier` が分類器です。

```python
class SimpleCNN(nn.Module):
    def __init__(self, num_classes=10):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(1, 32, 3, padding=1),  # 28×28 → 28×28
            nn.BatchNorm2d(32),
            nn.ReLU(),
            nn.MaxPool2d(2),                 # 28×28 → 14×14
            nn.Conv2d(32, 64, 3, padding=1), # 14×14 → 14×14
            nn.BatchNorm2d(64),
            nn.ReLU(),
            nn.MaxPool2d(2),                 # 14×14 → 7×7
        )
        self.classifier = nn.Sequential(
            nn.Flatten(),                    # (N, 64, 7, 7) → (N, 3136)
            nn.Linear(64 * 7 * 7, 256),
            nn.ReLU(),
            nn.Dropout(0.5),
            nn.Linear(256, num_classes),
        )

    def forward(self, x):
        return self.classifier(self.features(x))

# MNIST（28×28 グレースケール）で試す
model = SimpleCNN(num_classes=10)
```

MNIST は 1 チャンネルの 28×28 画像なので、最初の `Conv2d` は `in_channels=1` です。2 回の MaxPool により、28×28 が 14×14、さらに 7×7 に縮小され、`Flatten` で 1 次元にして分類器へ渡します。

---

## 転移学習（Transfer Learning）

大規模データセット（ImageNet）で学習済みのモデルを流用します。少ないデータでも高精度を達成できます。

転移学習では、すでに大規模画像データで学んだ特徴抽出器を使い、最後の出力層だけを自分のクラス数に合わせます。少ないデータでゼロから CNN を学習するより安定しやすい方法です。

```python
import torchvision.models as models
import torch.nn as nn

# ImageNet で学習済みの ResNet-18 を使う
base_model = models.resnet18(weights=models.ResNet18_Weights.DEFAULT)

# 出力層だけ自分のクラス数に変更
num_features = base_model.fc.in_features  # 512
base_model.fc = nn.Linear(num_features, num_classes)

# ファインチューニング：全層を学習（少データなら出力層だけでもよい）
optimizer = torch.optim.Adam([
    {"params": base_model.layer4.parameters(), "lr": 1e-4},  # 後半層：小さい学習率
    {"params": base_model.fc.parameters(), "lr": 1e-3},      # 出力層：大きい学習率
])
```

`base_model.fc` は ResNet の最後の分類層です。ここを自分の `num_classes` に合わせて置き換えます。後半層は小さい学習率、出力層は大きい学習率にすることで、既存の特徴を壊しすぎず新しい分類に適応させます。

### データオーグメンテーション

少ないデータを水増しします。

データオーグメンテーションは、画像を少し変形して訓練データのバリエーションを増やす手法です。左右反転や回転をしてもラベルが変わらないタスクでは、過学習を減らす助けになります。

```python
from torchvision import transforms

train_transform = transforms.Compose([
    transforms.RandomHorizontalFlip(p=0.5),      # 左右反転
    transforms.RandomRotation(degrees=15),        # ±15° 回転
    transforms.ColorJitter(brightness=0.3, contrast=0.3),  # 明度・コントラスト変動
    transforms.RandomCrop(224),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406],
                         std=[0.229, 0.224, 0.225]),  # ImageNet の平均・標準偏差
])

val_transform = transforms.Compose([
    transforms.Resize(256),
    transforms.CenterCrop(224),
    transforms.ToTensor(),
    transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225]),
])
```

訓練時にはランダムな変換を入れますが、検証時にはランダム性を避け、Resize と CenterCrop のような固定の変換を使います。評価条件が毎回変わると、性能比較が不安定になるからです。

---

## ResNet の仕組み（残差接続）

152 層などの超深層ネットが学習できる理由は **残差接続（Skip Connection）** です。

深いネットワークでは、層を重ねるほど勾配が伝わりにくくなり、学習が難しくなることがあります。残差接続は、入力を後の層へ直接足すことで、情報と勾配の通り道を作ります。

```python
class ResidualBlock(nn.Module):
    def __init__(self, channels):
        super().__init__()
        self.conv1 = nn.Conv2d(channels, channels, 3, padding=1)
        self.bn1 = nn.BatchNorm2d(channels)
        self.conv2 = nn.Conv2d(channels, channels, 3, padding=1)
        self.bn2 = nn.BatchNorm2d(channels)

    def forward(self, x):
        residual = x                   # 入力を「スキップ」しておく
        out = nn.ReLU()(self.bn1(self.conv1(x)))
        out = self.bn2(self.conv2(out))
        out = out + residual           # スキップ接続：入力を直接加算
        return nn.ReLU()(out)
        # 効果：最悪でも入力をそのまま流すので勾配消失が起きにくい
```

`out + residual` によって、畳み込み層を通した変換結果に元の入力を足しています。これにより、層が何も学ばない場合でも入力をそのまま流せるため、深いモデルを学習しやすくなります。

---

## 代表的なアーキテクチャ

| モデル | 特徴 | 用途 |
|--------|------|------|
| ResNet-18/50 | 残差接続。転移学習の定番 | 汎用画像分類 |
| EfficientNet | 精度・速度のバランスが良い | モバイル・本番 |
| ViT（Vision Transformer）| Transformer を画像に適用 | 大規模学習 |

---


## 確認問題

1. CNN（画像認識） は、何の問題を解決するための考え方・道具ですか。
2. このページで出てきた重要語を 3 つ選び、それぞれ 1 文で説明してください。
3. コード例やコマンド例がある場合、入力・処理・出力を分けて説明してください。
4. このページの内容が、前後の STEP や自分の作りたいものにどうつながるか説明してください。

---

## 関連ページ

- [PyTorch 入門](PyTorch入門) — テンソル・学習ループの基礎
- [深層学習入門](深層学習入門) — バッチ正規化・ドロップアウトの理論
- [Hugging Face 入門](HuggingFace入門) — ViT など Transformer 系の利用

---

← [STEP 35 PyTorch 入門](PyTorch入門) ｜ [ホーム](Home) ｜ [STEP 37 RNN・時系列](RNN-時系列) →
