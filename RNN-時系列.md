# RNN・時系列

**過去の情報を記憶しながら系列データを処理する** ニューラルネットワークです。株価・気温・センサーデータなど「時間の順序に意味がある」データに使います。現在は多くのタスクで Transformer に置き換えられていますが、軽量モデルとして今も実用的です。

---

## 時系列データの形式

```python
import numpy as np
import pandas as pd
import torch

# 時系列データの典型的な形状
# (バッチサイズ, 系列長, 特徴量数)
# 例：30 日分の気温を 10 サンプル
data = torch.randn(10, 30, 1)  # (10, 30, 1)

# 多変量時系列（気温・湿度・気圧）
data_multi = torch.randn(10, 30, 3)  # (10, 30, 3)
```

### スライディングウィンドウで学習データを作成

```python
def create_sequences(data: np.ndarray, window: int, horizon: int):
    """
    data: (T,) の 1 次元時系列
    window: 何ステップを見て予測するか
    horizon: 何ステップ先を予測するか
    """
    X, y = [], []
    for i in range(len(data) - window - horizon + 1):
        X.append(data[i : i + window])
        y.append(data[i + window : i + window + horizon])
    return np.array(X)[..., np.newaxis], np.array(y)  # (N, window, 1), (N, horizon)

# 例：過去 30 日 → 次の 7 日予測
temps = np.sin(np.linspace(0, 100, 1000)) + np.random.randn(1000) * 0.1
X, y = create_sequences(temps, window=30, horizon=7)
```

---

## LSTM（Long Short-Term Memory）

単純な RNN は長い系列で勾配消失が起きます。LSTM はゲート機構で「記憶をどれだけ保持・忘れるか」を学習します。

```python
import torch.nn as nn

class LSTMForecaster(nn.Module):
    def __init__(self, input_size, hidden_size, num_layers, output_size):
        super().__init__()
        self.lstm = nn.LSTM(
            input_size=input_size,
            hidden_size=hidden_size,
            num_layers=num_layers,
            batch_first=True,          # (batch, seq, feature)
            dropout=0.2,               # 層間のドロップアウト
            bidirectional=False,
        )
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        # x: (batch, seq_len, input_size)
        out, (h_n, c_n) = self.lstm(x)
        # out: (batch, seq_len, hidden_size)
        last = out[:, -1, :]   # 最後のタイムステップのみ使う
        return self.fc(last)   # (batch, output_size)

model = LSTMForecaster(input_size=1, hidden_size=64, num_layers=2, output_size=7)
```

### 学習

```python
from torch.utils.data import TensorDataset, DataLoader

X_t = torch.tensor(X, dtype=torch.float32)
y_t = torch.tensor(y, dtype=torch.float32)

dataset = TensorDataset(X_t, y_t)
loader = DataLoader(dataset, batch_size=32, shuffle=True)

criterion = nn.MSELoss()
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)

for epoch in range(50):
    model.train()
    for X_b, y_b in loader:
        optimizer.zero_grad()
        pred = model(X_b)
        loss = criterion(pred, y_b)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)  # 勾配クリッピング
        optimizer.step()
```

> **情報工学メモ：LSTM の 4 つのゲート**  
> LSTM は内部に「セル状態（長期記憶）」と「隠れ状態（短期記憶）」を持ちます。① **忘却ゲート**：前の記憶をどれだけ忘れるか。② **入力ゲート**：新しい情報をどれだけ記憶するか。③ **出力ゲート**：セル状態のどの部分を出力に使うか。④ **GRU** は LSTM を簡略化して 2 ゲートにしたもので、パラメータが少なく速いです。

---

## GRU（Gated Recurrent Unit）

LSTM より軽量で、多くのタスクで同等の性能を発揮します。

```python
class GRUForecaster(nn.Module):
    def __init__(self, input_size, hidden_size, output_size):
        super().__init__()
        self.gru = nn.GRU(input_size, hidden_size, num_layers=2,
                           batch_first=True, dropout=0.2)
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        out, _ = self.gru(x)
        return self.fc(out[:, -1, :])
```

---

## Transformer を使った時系列予測

近年は LSTM より Transformer ベースのモデルが高精度です。

```python
class TransformerForecaster(nn.Module):
    def __init__(self, input_size, d_model, nhead, num_layers, output_size):
        super().__init__()
        self.input_proj = nn.Linear(input_size, d_model)
        encoder_layer = nn.TransformerEncoderLayer(
            d_model=d_model, nhead=nhead, dim_feedforward=d_model*4,
            dropout=0.1, batch_first=True
        )
        self.transformer = nn.TransformerEncoder(encoder_layer, num_layers=num_layers)
        self.fc = nn.Linear(d_model, output_size)

    def forward(self, x):
        x = self.input_proj(x)          # (batch, seq, d_model)
        x = self.transformer(x)
        return self.fc(x[:, -1, :])     # 最終ステップ

model = TransformerForecaster(input_size=1, d_model=64, nhead=4, num_layers=2, output_size=7)
```

---

## sklearn での古典的な手法（参考）

```python
from sklearn.preprocessing import MinMaxScaler

# 多変量時系列の特徴量として「ラグ特徴量」を作る
df = pd.DataFrame({"temp": temps})
for lag in [1, 7, 14, 30]:
    df[f"lag_{lag}"] = df["temp"].shift(lag)

df.dropna(inplace=True)
X = df.drop("temp", axis=1)
y = df["temp"]
```

---

## 関連ページ

- [PyTorch 入門](PyTorch入門) — テンソル・学習ループ
- [深層学習入門](深層学習入門) — バックプロパゲーション・BPTT
- [NLP 基礎](NLP基礎) — 系列モデルのテキスト応用
- [データ可視化](データ可視化) — 予測結果のプロット

---

← [STEP 36 CNN（画像認識）](CNN) ｜ [ホーム](Home) ｜ [STEP 38 NLP 基礎](NLP基礎) →
