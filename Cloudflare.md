# Cloudflare

## Cloudflareとは

**Web サービスをインターネット上で高速・安全に届けるためのクラウドサービス** です。

このプロジェクトでは、主に **Cloudflare Pages** という機能を使っています。

---

## Cloudflare Pages とは

GitHub のリポジトリと連携して、 **コードを自動でビルドしてインターネット上に公開してくれる** ホスティングサービスです。

> **「ビルド」とは？**  
> Astro などのフレームワークで書いたコードは、そのままではブラウザで表示できません。  
> ビルドとは、コードをブラウザが読める HTML/CSS/JS ファイルに変換する作業のことです。  
> Cloudflare Pages はこの作業を自動でやってくれます。

---

## 自動デプロイの仕組み

一番大切な仕組みがこれです。 **コードを GitHub の `main` ブランチにマージするだけで、サイトが自動更新されます。**

```
① feature ブランチで作業・コミット
      ↓
② GitHub で Pull Request を作成・マージ（main に反映）
      ↓
③ Cloudflare Pages が変更を検知
      ↓
④ 自動でビルド・デプロイ（数分以内）
      ↓
⑤ 本番サイトに反映完了 🎉
```

つまり、普段の作業では **Cloudflare のダッシュボードを直接触ることはほとんどありません。**

---

## デプロイ状況の確認方法

「サイトが更新されているかな？」と確認したいときは：

1. [Cloudflare ダッシュボード](https://dash.cloudflare.com) にログイン
2. 左メニューの **Workers & Pages** をクリック
3. プロジェクト名（`ota_hp` など）をクリック
4. **Deployments** タブを開く

ここに最新のデプロイ履歴が表示されます。

| ステータス | 意味 |
|------------|------|
| ✅ Success | デプロイ成功・サイトに反映済み |
| 🔄 Building | ビルド中（数分待ってください） |
| ❌ Failed | ビルドエラー（コードに問題がある可能性） |

---

## ドメインとは

**ドメイン** とは、サイトの住所にあたる文字列のことです。

例：`https://example.com` の `example.com` の部分がドメインです。

Cloudflare Pages でデプロイすると、最初は `xxx.pages.dev` という URL でアクセスできます。  
独自のドメイン（`ohmitechacademy.com` など）を使いたい場合は、カスタムドメインの設定が必要です。

### カスタムドメインの設定手順

1. Cloudflare ダッシュボード → Pages プロジェクト → **Custom domains** タブ
2. **「Set up a custom domain」** をクリック
3. 使用するドメインを入力（例：`ohmitechacademy.com`）
4. 指示に従って DNS の設定を行う

> ドメインが Cloudflare で管理されている場合、DNS の設定は自動で行われます。

---

## 初期セットアップ（参考）

> すでにセットアップ済みのため、通常は不要です。新しいプロジェクトを作る場合の参考にしてください。

1. [Cloudflare ダッシュボード](https://dash.cloudflare.com) にログイン
2. **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**
3. GitHub アカウントを連携してリポジトリを選択
4. ビルド設定を入力する：

| 項目 | 値 |
|------|----|
| Framework preset | Astro |
| Build command | `npm run build` |
| Build output directory | `dist` |

5. **「Save and Deploy」** をクリック → 初回デプロイが始まります

---

## よくある疑問

**Q. ビルドが失敗したらどうすれば？**  
A. Deployments タブでエラーログを確認できます。多くの場合、コードの書き間違いが原因です。ログを見てもわからない場合はチームメンバーに相談しましょう。

**Q. 手動でデプロイしたい場合は？**  
A. Deployments タブの右上に **「Retry deployment」** ボタンがあります。

---

## 関連ページ

- [GitHub](GitHub) — マージの操作方法
- [Astro](Astro) — ビルドされるサイトのフレームワーク

---

[← STEP 12: Docker](Docker) ／ [STEP 14: Python 基礎 →](Python)
