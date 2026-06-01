# PyTorch 入門

Python で最も使われている深層学習フレームワークです。NumPy に似た API と動的計算グラフ（実行時にグラフが構築される）が特徴で、研究・実務ともに標準的な選択肢です。

```bash
pip install torch torchvision
```

---

## テンソル（Tensor）

NumPy の ndarray に GPU 対応・自動微分が加わったものです。

```python
import torch
import numpy as np

# テンソルの作成
t = torch.tensor([1.0, 2.0, 3.0])
m = torch.zeros(3, 4)
r = torch.randn(2, 3)    # 標準正規分布

# NumPy との相互変換
a = np.array([1.0, 2.0, 3.0])
t = torch.from_numpy(a)     # NumPy → Tensor
a2 = t.numpy()               # Tensor → NumPy

# GPU に移す（CUDA が使えるとき）
device = "cuda" if torch.cuda.is_available() else "cpu"
t = t.to(device)
print(f"使用デバイス: {device}")

# 形状操作
t = torch.randn(2, 3, 4)
print(t.shape)         # torch.Size([2, 3, 4])
t_flat = t.view(2, -1) # → (2, 12)
t_perm = t.permute(2, 0, 1)  # 軸の並べ替え → (4, 2, 3)
```

---

## 自動微分（autograd）

計算グラフを自動で構築し、任意のパラメータへの勾配を自動計算します。

```python
# 勾配を計算するテンソルに requires_grad=True
x = torch.tensor(3.0, requires_grad=True)

# 順伝播
y = x ** 2 + 2 * x + 1   # y = (x+1)²

# 逆伝播（dy/dx を計算）
y.backward()

print(f"dy/dx at x=3: {x.grad}")  # 2x + 2 = 8
```

---

## ニューラルネットの実装

### nn.Module でモデルを定義

```python
import torch.nn as nn
import torch.nn.functional as F

class MLP(nn.Module):
    """多層パーセプトロン"""
    def __init__(self, input_dim, hidden_dim, output_dim):
        super().__init__()
        self.fc1 = nn.Linear(input_dim, hidden_dim)
        self.bn1 = nn.BatchNorm1d(hidden_dim)
        self.fc2 = nn.Linear(hidden_dim, hidden_dim)
        self.fc3 = nn.Linear(hidden_dim, output_dim)
        self.dropout = nn.Dropout(p=0.3)

    def forward(self, x):
        x = F.relu(self.bn1(self.fc1(x)))
        x = self.dropout(x)
        x = F.relu(self.fc2(x))
        x = self.fc3(x)          # 出力層には活性化関数をかけない
        return x

model = MLP(input_dim=28*28, hidden_dim=256, output_dim=10)
print(model)
```

### Dataset と DataLoader

```python
from torch.utils.data import Dataset, DataLoader

class TabularDataset(Dataset):
    def __init__(self, X, y):
        self.X = torch.tensor(X, dtype=torch.float32)
        self.y = torch.tensor(y, dtype=torch.long)

    def __len__(self):
        return len(self.X)

    def __getitem__(self, idx):
        return self.X[idx], self.y[idx]

dataset = TabularDataset(X_train.to_numpy(), y_train.to_numpy())
loader = DataLoader(dataset, batch_size=32, shuffle=True)
```

---

## 学習ループ

```python
model = MLP(input_dim=X_train.shape[1], hidden_dim=128, output_dim=num_classes)
model = model.to(device)

criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3, weight_decay=1e-4)

def train_epoch(model, loader, optimizer, criterion):
    model.train()   # 学習モード（Dropout・BN が有効）
    total_loss = 0
    for X_batch, y_batch in loader:
        X_batch, y_batch = X_batch.to(device), y_batch.to(device)
        optimizer.zero_grad()        # 勾配をリセット
        outputs = model(X_batch)     # 順伝播
        loss = criterion(outputs, y_batch)
        loss.backward()              # 逆伝播
        optimizer.step()             # パラメータ更新
        total_loss += loss.item()
    return total_loss / len(loader)

def evaluate(model, loader, criterion):
    model.eval()    # 推論モード（Dropout・BN が固定）
    total_loss, correct = 0, 0
    with torch.no_grad():           # 勾配を計算しない（メモリ節約）
        for X_batch, y_batch in loader:
            X_batch, y_batch = X_batch.to(device), y_batch.to(device)
            outputs = model(X_batch)
            total_loss += criterion(outputs, y_batch).item()
            correct += (outputs.argmax(1) == y_batch).sum().item()
    return total_loss / len(loader), correct / len(loader.dataset)

# 学習実行
for epoch in range(50):
    train_loss = train_epoch(model, train_loader, optimizer, criterion)
    val_loss, val_acc = evaluate(model, val_loader, criterion)
    if epoch % 10 == 0:
        print(f"Epoch {epoch:3d}: loss={train_loss:.4f}  val_acc={val_acc:.3f}")
```

---

## モデルの保存と読み込み

```python
# 保存（state_dict のみ保存するのが推奨）
torch.save(model.state_dict(), "model.pth")

# 読み込み
model2 = MLP(input_dim=..., hidden_dim=128, output_dim=10)
model2.load_state_dict(torch.load("model.pth", map_location=device))
model2.eval()
```

---

## MNIST で試してみる（手書き数字分類）

```python
from torchvision import datasets, transforms

transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.1307,), (0.3081,))
])

train_data = datasets.MNIST("./data", train=True, download=True, transform=transform)
test_data = datasets.MNIST("./data", train=False, transform=transform)

train_loader = DataLoader(train_data, batch_size=64, shuffle=True)
test_loader = DataLoader(test_data, batch_size=64)

model = MLP(28*28, 256, 10).to(device)
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)
criterion = nn.CrossEntropyLoss()

for epoch in range(10):
    train_epoch(model, train_loader, optimizer, criterion)
    _, acc = evaluate(model, test_loader, criterion)
    print(f"Epoch {epoch+1}: test acc = {acc:.3f}")
# → 10 エポックで約 97〜98% の精度
```

---

## 関連ページ

- [深層学習入門](深層学習入門) — ニューラルネットの理論
- [CNN（画像認識）](CNN) — 画像に特化したアーキテクチャ
- [RNN・時系列](RNN-時系列) — 系列データの扱い
- [実験管理](実験管理) — 学習ログの記録

---

← [STEP 34 深層学習入門](深層学習入門) ｜ [ホーム](Home) ｜ [STEP 36 CNN（画像認識）](CNN) →
