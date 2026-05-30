# Git

## Gitとは

ファイルの変更履歴を記録・管理する**バージョン管理システム**です。「いつ・誰が・何を変えたか」を追跡でき、過去の状態に戻すことも可能です。

---

## 基本的な流れ

```
作業ディレクトリ → ステージング → ローカルリポジトリ → リモートリポジトリ
  (ファイル編集)     (git add)      (git commit)         (git push)
```

---

## よく使うコマンド

### 初期設定

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### リポジトリの作成・取得

```bash
git init               # 新規リポジトリを作成
git clone <URL>        # 既存リポジトリをコピー
```

### 変更を記録する

```bash
git status             # 変更状態を確認
git add <ファイル>      # ステージングに追加
git add .              # すべての変更をステージング
git commit -m "メッセージ"  # コミット（履歴として保存）
```

### リモートと同期する

```bash
git push origin main   # リモートに送る
git pull origin main   # リモートから取得して統合
git fetch              # リモートの変更を取得（統合はしない）
```

### 履歴を確認する

```bash
git log --oneline      # コミット履歴を一覧表示
git diff               # 変更差分を確認
```

---

## ブランチ

ブランチとは、作業を本流から切り離して進めるための仕組みです。機能追加やバグ修正を安全に行えます。

```bash
git branch                   # ブランチ一覧を確認
git branch <ブランチ名>       # ブランチを作成
git switch <ブランチ名>       # ブランチを切り替え
git switch -c <ブランチ名>    # 作成と切り替えを同時に行う
git merge <ブランチ名>        # 現在のブランチに統合
```

---

## このプロジェクトのブランチ戦略

| ブランチ | 役割 |
|----------|------|
| `main` | 本番環境に反映される安定版 |
| `feature/xxx` | 機能追加・修正作業用 |

### 基本的な作業フロー

```bash
# 1. 作業ブランチを作成
git switch -c feature/update-top-page

# 2. ファイルを編集してコミット
git add .
git commit -m "トップページのビジュアルを更新"

# 3. GitHubにプッシュ
git push origin feature/update-top-page

# 4. GitHubでPull Requestを作成 → レビュー → mainにマージ
```

---

## 関連ページ

- [GitHub](GitHub) — リモートリポジトリの管理
