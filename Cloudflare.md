# Cloudflare

## デプロイとは

**作ったものを、実際にユーザーが使える状態にすること**です。

開発中のコードはあなたの PC の中だけにあります（`localhost`）。デプロイすることで、インターネット上のサーバーにそのコードを置き、世界中からアクセスできる状態になります。

```
開発中（あなたのPC）            デプロイ後（インターネット上）
┌─────────────────┐              ┌─────────────────────┐
│  localhost:4321  │  ─→ デプロイ→ │  ohmitechacademy.com │
│ （自分だけが見える）│              │ （誰でもアクセスできる）│
└─────────────────┘              └─────────────────────┘
```

### デプロイで起きていること

デプロイは大きく3つの工程に分かれます。

| 工程 | 意味 | ota_hp での担当 |
|------|------|----------------|
| **ビルド** | ソースコード → ブラウザが読めるファイルに変換 | Cloudflare Pages が自動実行 |
| **転送** | 生成したファイルをサーバーに置く | Cloudflare Pages が自動実行 |
| **公開** | ドメインと紐づけて外部からアクセス可能にする | Cloudflare DNS が管理 |

> **「ビルド」が必要な理由：** Astro で書いたコードは `.astro` という特殊な形式です。ブラウザは `.astro` を直接読めないため、標準的な HTML/CSS/JS ファイルに変換（ビルド）してからサーバーに置く必要があります。

---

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

## ビルド失敗時のデバッグ

デプロイが ❌ Failed になったときの調査手順です。

### 1. ビルドログを確認する

1. Deployments タブで赤い **Failed** をクリック
2. **「View build log」** をクリック
3. ログを下にスクロールし、赤字のエラーを探す

### 2. よくあるエラーパターン

**型エラー（TypeScript）：**
```
error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'
```
→ TypeScript の型が合っていません。該当箇所を修正してください。

**モジュールが見つからない：**
```
Cannot find module 'astro:content'
```
→ `npm install` が必要か、`astro.config.mjs` の設定が間違っています。

**環境変数が未設定：**
```
Error: Missing required environment variable: API_KEY
```
→ Cloudflare Pages の **Settings → Environment variables** に変数を追加してください。

**ビルドコマンドのエラー：**
```
Command 'npm run build' exited with code 1
```
→ ローカルで `npm run build` を実行して同じエラーが出るか確認してください。ローカルで再現できればデバッグしやすくなります。

### 3. ローカルでビルドを確認する習慣

push する前にローカルでビルドが通ることを確認すると、Cloudflare 上でのエラーを減らせます。

```bash
npm run build      # ビルドしてみる
npm run preview    # ビルド結果をブラウザで確認
```

---

## 環境変数の設定

本番環境でのみ必要な API キーなどは Cloudflare Pages で管理します。

**設定手順：**
1. [Cloudflare ダッシュボード](https://dash.cloudflare.com) → Pages プロジェクト
2. **Settings** タブ → **Environment variables**
3. **「Add variable」** をクリック
4. 変数名（例：`API_KEY`）と値を入力 → **「Save」**

**プレビュー環境と本番環境を分けることも可能：**

| 環境 | 用途 |
|------|------|
| **Production** | `main` ブランチへのデプロイ（本番サイト） |
| **Preview** | それ以外のブランチへのデプロイ（確認用） |

コード側では `import.meta.env.変数名` でアクセスします（Astro の場合）。

```js
const apiKey = import.meta.env.API_KEY;
```

---

## よくある疑問

**Q. ビルドが失敗したらどうすれば？**  
A. 上の「ビルド失敗時のデバッグ」セクションを参照してください。まずビルドログを確認し、ローカルで `npm run build` を試すのが最速の解決方法です。

**Q. 手動でデプロイしたい場合は？**  
A. Deployments タブの右上に **「Retry deployment」** ボタンがあります。

---

## 関連ページ

- [GitHub](GitHub) — マージの操作方法
- [Astro](Astro) — ビルドされるサイトのフレームワーク

---

[← STEP 14: Docker](Docker) ／ [STEP 16: CI/CD →](CI-CD)


---

← [STEP 14 Docker](Docker) ｜ [ホーム](Home) ｜ [STEP 16 CI/CD](CI-CD) →
