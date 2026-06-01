# CNN（画像認識）

**畳み込みニューラルネットワーク（Convolutional Neural Network）** は画像・音声・時系列データに強いアーキテクチャです。「局所的な特徴を検出する」という画像の性質を反映した設計になっています。

---

## 畳み込み層

画像の局所領域にフィルタ（カーネル）をスライドさせながら特徴を検出します。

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

> **情報工学メモ：なぜ全結合層より良いか**  
> 224×224×3 = 150,528 次元の入力を全結合すると、第 1 層だけで数億パラメータが必要です。畳み込みは「同じフィルタを画像全体に適用（重み共有）」するため、小さいフィルタでも画像のどこにあっても同じ特徴（エッジ・曲線）を検出できます。これが **位置不変性（Translation Invariance）** です。

### プーリング層

特徴マップを縮小します。位置のわずかなズレに不変になります。

```python
pool = nn.MaxPool2d(kernel_size=2, stride=2)  # 2×2 の最大値を取り、1/2 に縮小
```

---

## 基本的な CNN の実装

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

---

## 転移学習（Transfer Learning）

大規模データセット（ImageNet）で学習済みのモデルを流用します。少ないデータでも高精度を達成できます。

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

### データオーグメンテーション

少ないデータを水増しします。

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

---

## ResNet の仕組み（残差接続）

152 層などの超深層ネットが学習できる理由は **残差接続（Skip Connection）** です。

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

---

## 代表的なアーキテクチャ

| モデル | 特徴 | 用途 |
|--------|------|------|
| ResNet-18/50 | 残差接続。転移学習の定番 | 汎用画像分類 |
| EfficientNet | 精度・速度のバランスが良い | モバイル・本番 |
| ViT（Vision Transformer）| Transformer を画像に適用 | 大規模学習 |

---

## 関連ページ

- [PyTorch 入門](PyTorch入門) — テンソル・学習ループの基礎
- [深層学習入門](深層学習入門) — バッチ正規化・ドロップアウトの理論
- [Hugging Face 入門](HuggingFace入門) — ViT など Transformer 系の利用

---

← [STEP 35 PyTorch 入門](PyTorch入門) ｜ [ホーム](Home) ｜ [STEP 37 RNN・時系列](RNN-時系列) →
