# GitHub

## GitHubとは

Gitリポジトリをクラウド上でホスティングするサービスです。チームでのコード共有・レビュー・デプロイの自動化などができます。

---

## リポジトリの操作

### クローン（初回取得）

```bash
git clone https://github.com/ohmitechacademy/ota_hp.git
cd ota_hp
```

### Pull Request（PR）の流れ

1. 作業ブランチを作成してコミット・プッシュ
2. GitHub上で **「Compare & pull request」** をクリック
3. 変更内容を説明して **「Create pull request」**
4. レビュー・承認後に **「Merge pull request」**

---

## GitHub Pages

リポジトリのファイルをそのまま静的サイトとして公開できる機能です。

### 設定方法

1. リポジトリの **Settings** → **Pages** を開く
2. **Source** で公開するブランチ（例：`main`）とフォルダ（`/ (root)` または `/docs`）を選択
3. **Save** → 数分後に `https://<org>.github.io/<repo>/` で公開

> このプロジェクトでは Cloudflare Pages を使用しているため GitHub Pages は使いません。

---

## GitHub Wiki

リポジトリに紐づいたドキュメントサイトを作れる機能です。このページ自体がそれにあたります。

### Wiki ページの編集方法

**Web UI から編集する場合：**
1. Wiki ページ右上の **「Edit」** をクリック
2. Markdown で内容を編集
3. **「Save Page」** をクリック

**Git から編集する場合：**
```bash
git clone https://github.com/ohmitechacademy/tech-guide.wiki.git
cd tech-guide.wiki
# ファイルを編集
git add .
git commit -m "ページを更新"
git push origin master
```

---

## よく使う画面

| 画面 | 場所 | 用途 |
|------|------|------|
| Code | リポジトリトップ | ファイルの閲覧・ダウンロード |
| Pull requests | PRタブ | コードレビュー・マージ |
| Actions | Actionsタブ | CI/CD の実行状況確認 |
| Settings | Settingsタブ | リポジトリ設定 |

---

## 関連ページ

- [Git](Git) — バージョン管理の基礎
- [Cloudflare](Cloudflare) — デプロイ先の設定
