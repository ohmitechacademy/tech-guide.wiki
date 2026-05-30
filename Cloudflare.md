# Cloudflare

## Cloudflareとは

CDN・DNS・セキュリティ・デプロイなど多機能なクラウドサービスです。このプロジェクトでは **Cloudflare Pages** を使ってサイトをホスティングしています。

---

## Cloudflare Pages とは

GitHubリポジトリと連携して、`main` ブランチへのマージを検知すると自動でビルド・デプロイしてくれるホスティングサービスです。

```
GitHubにpush → Cloudflare Pagesが自動ビルド → サイトが更新される
```

---

## デプロイの流れ

通常の作業では **自動デプロイ** のため手動操作は不要です。

1. `feature/xxx` ブランチで作業・コミット
2. GitHub で Pull Request を作成
3. `main` にマージ
4. Cloudflare Pages が自動でビルド・デプロイ
5. 本番サイトに反映（数分以内）

### デプロイ状況の確認

Cloudflare ダッシュボード → **Workers & Pages** → プロジェクト名 → **Deployments** タブ

---

## 初期セットアップ（参考）

> 既にセットアップ済みのため、通常は不要です。

1. [Cloudflare ダッシュボード](https://dash.cloudflare.com) にログイン
2. **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**
3. GitHubアカウントを連携してリポジトリを選択
4. ビルド設定を入力：

| 項目 | 値 |
|------|----|
| Framework preset | Astro |
| Build command | `npm run build` |
| Build output directory | `dist` |

5. **Save and Deploy**

---

## ドメイン設定

カスタムドメインを割り当てることで、独自URLでサイトを公開できます。

### 設定手順

1. Cloudflare ダッシュボード → Pages プロジェクト → **Custom domains**
2. **Set up a custom domain** をクリック
3. 使用するドメインを入力（例：`example.com`）
4. DNSレコードが自動で追加される

> ドメインが Cloudflare で管理されている場合、DNS設定は自動で行われます。

---

## 関連ページ

- [GitHub](GitHub) — リポジトリとの連携
- [Astro](Astro) — ビルドされるサイトのフレームワーク
