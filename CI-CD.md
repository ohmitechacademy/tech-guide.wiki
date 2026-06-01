# CI/CD

## CI/CD とは

**コードの変更を自動的にテスト・ビルド・デプロイする仕組み** のことです。

| 略語 | 正式名称 | 意味 |
|------|----------|------|
| **CI** | Continuous Integration | 継続的インテグレーション：コードを統合するたびに自動でテストを実行 |
| **CD** | Continuous Delivery/Deployment | 継続的デリバリー/デプロイ：テストが通ったら自動でデプロイ |

### なぜ CI/CD が必要か

手動でやっていると：
- デプロイ前にテストを忘れる
- 環境の違いで「自分のPCでは動いた」問題が起きる
- デプロイ作業が属人化する（担当者しかできない）

CI/CD があると：
- プッシュするたびに自動でテストが走る
- 問題があればすぐ通知が来る
- ボタン一つ（またはマージするだけ）でデプロイできる

---

## このプロジェクトの CI/CD

`ota_hp` はすでに CI/CD が動いています。

```
git push → GitHub → Cloudflare Pages が検知 → 自動ビルド → 自動デプロイ
```

Cloudflare Pages との連携がそのまま CD（継続的デプロイ）になっています。

このページでは、 **GitHub Actions** を使って CI（自動テスト・チェック）を追加する方法を学びます。

---

## GitHub Actions とは

GitHub に組み込まれた **CI/CD ツール** です。リポジトリに設定ファイルを置くだけで、様々な自動処理を実行できます。

設定ファイルは `.github/workflows/` フォルダに YAML 形式で書きます。

---

## YAML の基本

GitHub Actions の設定は **YAML** （ヤムル）形式で書きます。インデント（字下げ）で構造を表します。

> **YAML とは：** 設定ファイルをシンプルに書くためのデータ形式です。JSON と同じ用途ですが、`{}` や `"` が少なく人が読み書きしやすい設計です。Python の辞書・リストとよく似た構造を持ちます。
> ```
> # JSON の書き方          # YAML の書き方
> {                        name: ビルド
>   "name": "ビルド",      branches:
>   "branches": ["main"]    - main
> }
> ```

GitHub Actions の設定は **ワークフロー → ジョブ → ステップ** の3階層で構成されます。

| 単位 | 意味 |
|------|------|
| **ワークフロー** | 自動化の全体定義。`.github/workflows/*.yml` 1ファイル = 1ワークフロー |
| **ジョブ** | ワークフロー内の独立した処理単位。並列実行できる |
| **ステップ** | ジョブ内の各コマンド。上から順に実行される |

```yaml
name: 設定の名前          # ワークフロー名

on:                        # いつ実行するか（トリガー）
  push:
    branches:
      - main

jobs:                      # ジョブの定義
  build:                   # ジョブ名（任意）
    runs-on: ubuntu-latest # このジョブを動かす OS
    steps:                 # ステップの列挙
      - name: ステップの名前
        run: echo "Hello!" # 実行するコマンド
```

> **インデントに注意！**  
> YAML はインデントで構造を表します。スペースとタブを混在させるとエラーになります。必ずスペースを使ってください。

---

## 基本的なワークフロー

### コードの品質チェック（Lint）

```yaml
# .github/workflows/lint.yml
name: Lint

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest

    steps:
      - name: リポジトリをチェックアウト
        uses: actions/checkout@v4

      - name: Node.js をセットアップ
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: 依存パッケージをインストール
        run: npm install

      - name: Lint を実行
        run: npm run lint
```

このワークフローは `main` ブランチへの push または Pull Request 時に自動実行されます。

### Astro のビルドチェック

```yaml
# .github/workflows/build.yml
name: Build Check

on:
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - run: npm install

      - name: ビルドが通るか確認
        run: npm run build
```

Pull Request を出したとき、ビルドが成功するかを自動確認します。マージ前に問題を発見できます。

---

## ワークフローの画面で確認する

1. GitHub リポジトリの **Actions** タブを開く
2. 実行されたワークフロー一覧が表示される
3. クリックして詳細（どのステップで何が起きたか）を確認

| アイコン | 意味 |
|---------|------|
| ✅ 緑のチェック | 成功 |
| ❌ 赤の × | 失敗（エラーあり） |
| 🟡 黄色の丸 | 実行中 |

---

## よく使うアクション（`uses:`）

GitHub Actions には公式・コミュニティ製の再利用可能なアクションがあります。

| アクション | 用途 |
|-----------|------|
| `actions/checkout@v4` | リポジトリのコードを取得 |
| `actions/setup-node@v4` | Node.js 環境を準備 |
| `actions/setup-python@v5` | Python 環境を準備 |
| `actions/cache@v4` | キャッシュで実行を高速化 |

---

## シークレット（秘密情報）の使い方

API キーなど秘密情報をワークフロー内で使う場合、 **GitHub Secrets** に登録します。

**登録方法：**
リポジトリの Settings → Secrets and variables → Actions → New repository secret

**使い方：**
```yaml
steps:
  - name: デプロイ
    env:
      API_KEY: ${{ secrets.API_KEY }}  # Secrets から読み込む
    run: ./deploy.sh
```

コードに直接書かず、`${{ secrets.変数名 }}` で参照します。

---

## キャッシュで実行を高速化

`npm install` はパッケージのダウンロードに時間がかかります。キャッシュを使うと2回目以降が大幅に速くなります。

```yaml
steps:
  - uses: actions/checkout@v4

  - uses: actions/setup-node@v4
    with:
      node-version: '20'

  - name: npm キャッシュを使う
    uses: actions/cache@v4
    with:
      path: ~/.npm
      key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
      restore-keys: |
        ${{ runner.os }}-npm-

  - run: npm install
  - run: npm run build
```

`package-lock.json` が変わったときだけ再ダウンロードし、変わっていなければキャッシュを使います。

---

## 複数ジョブの並列実行

別々のジョブは並列で実行されます。lint と build を同時に走らせると時間を節約できます。

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm install
      - run: npm run lint

  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm install
      - run: npm run build

  # lint と build が通った後にだけ実行するジョブ
  deploy-check:
    runs-on: ubuntu-latest
    needs: [lint, build]   # ← 依存関係を指定
    steps:
      - run: echo "lint と build が両方通りました！"
```

---

## 失敗時に Slack へ通知する

ビルドが失敗したとき、Slack に自動通知できます。

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install
      - run: npm run build

      - name: 失敗時に Slack 通知
        if: failure()   # ← 前のステップが失敗したときだけ実行
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "❌ ビルド失敗: ${{ github.repository }} (${{ github.ref_name }})"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

`if: failure()` のほかに `if: success()` や `if: always()` も使えます。

---

## Pull Request と CI の連携

CI を設定すると、Pull Request の画面でテスト結果が確認できます。

```
Pull Request #5: トップページのビジュアルを更新
─────────────────────────────────────────
✅ Lint         通過 (12秒)
✅ Build Check  通過 (45秒)

マージ可能な状態です ✅
```

チームのルールとして「CI が通らない PR はマージしない」とすることで、コード品質を保てます。

---

## よくある疑問

**Q. GitHub Actions は有料？**  
A. パブリックリポジトリは無料、プライベートリポジトリは月2000分まで無料です（2024年時点）。通常の使い方では無料枠で十分です。

**Q. ワークフローが失敗したらどうする？**  
A. Actions タブで失敗したステップのログを確認します。エラーメッセージを読んで原因を特定しましょう。よくある原因は「パッケージのインストール失敗」「コードの書き間違い」です。

**Q. Cloudflare Pages との違いは？**  
A. Cloudflare Pages は CD（デプロイ）を担当し、GitHub Actions は CI（テスト・チェック）を担当します。両方組み合わせることで完全な CI/CD パイプラインになります。

---

## 関連ページ

- [GitHub](GitHub) — Actions タブの場所・リポジトリ設定
- [セキュリティ](セキュリティ) — シークレットの管理
- [Cloudflare](Cloudflare) — CD（自動デプロイ）の仕組み
- [Linux 基礎](Linux基礎) — Ubuntu 環境でのコマンド実行

---

[← STEP 15: Cloudflare](Cloudflare) ／ [STEP 17: Python 基礎 →](Python)


---

← [STEP 15 Cloudflare](Cloudflare) ｜ [ホーム](Home) ｜ [STEP 17 Python 基礎](Python) →
