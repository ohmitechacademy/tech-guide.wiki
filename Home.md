# 近江テック・アカデミー テックガイド

`ota_hp`（コーポレートサイト）の運営・管理に必要な技術知識と、データサイエンスを Web に活かすための実践知識をまとめた教材です。

---

## はじめに

このガイドは **滋賀大学データサイエンス学部の学生** を主な対象としています。  

- **コース 1〜4**：Web・インフラの知識をゼロから積み上げます（Python・DB 知識は問いません）
- **コース 5**：Python・pandas・scikit-learn の知識を Web 開発に繋げます

JavaScript・TypeScript のページには **「Python で言うと…」** ボックスを設けており、既存の Python 知識から類推しながら読めるようにしています。

---

## コース一覧

### コース 1｜開発環境を整える
どのプロジェクトでも必要なツールと OS の基礎です。まずここから始めましょう。

| STEP | ページ | 内容 |
|------|--------|------|
| 1 | [ターミナル](ターミナル) | ターミナルの開き方・基本コマンド |
| 2 | [環境構築](環境構築) | Git・Docker・VS Code のインストール |
| 3 | [Linux 基礎](Linux基礎) | ファイル権限・プロセス管理・SSH・シェルスクリプト |
| 4 | [Git](Git) | バージョン管理の基礎・ブランチ戦略 |
| 5 | [GitHub](GitHub) | リポジトリ管理・Pull Request・コンフリクト解決 |

---

### コース 2｜Web の仕組みを理解する
コードを書く前に「インターネットがどう動くか」を理解します。

| STEP | ページ | 内容 |
|------|--------|------|
| 6 | [ネットワーク基礎](ネットワーク基礎) | HTTP メソッド・ステータスコード・DNS・CDN |
| 7 | [セキュリティ](セキュリティ) | HTTPS・秘密情報管理・よくある脆弱性 |
| 8 | [HTML / CSS](HTML-CSS) | マークアップ・スタイリングの基礎 |
| 9 | [Markdown](Markdown) | 記法の早見表・コンテンツの書き方 |

---

### コース 3｜フロントエンド開発
Web ページを動かすプログラミング言語と、`ota_hp` のフレームワークを学びます。

| STEP | ページ | 内容 |
|------|--------|------|
| 10 | [JavaScript 基礎](JavaScript) | 変数・配列・非同期処理・DOM 操作（Python 比較付き） |
| 11 | [TypeScript](TypeScript) | 型安全な JavaScript・Astro での型定義（Python 比較付き） |
| 12 | [npm / Node.js](npm) | パッケージ管理・npm コマンド |
| 13 | [Astro](Astro) | フレームワーク基礎・動的ルーティング・コンテンツ管理 |

---

### コース 4｜インフラ・デプロイ
作ったサイトを安定して公開・運用するための技術です。

| STEP | ページ | 内容 |
|------|--------|------|
| 14 | [Docker](Docker) | ローカル開発環境の構築・起動手順 |
| 15 | [Cloudflare](Cloudflare) | 自動デプロイの仕組み・デバッグ・ドメイン設定 |
| 16 | [CI/CD](CI-CD) | GitHub Actions・自動テスト・自動デプロイ |

---

### コース 5｜データサイエンス × Web
**Python・pandas・scikit-learn の知識を Web 開発に繋げます。** DS 学生の強みを活かした実践コースです。

| STEP | ページ | 内容 |
|------|--------|------|
| 17 | [Python 基礎](Python) | クイックリファレンス・venv・Web 文脈での活用 |
| 18 | [pandas / scikit-learn / matplotlib](pandas-sklearn) | DS ライブラリ復習・Web との接続ポイント |
| 19 | [Streamlit](Streamlit) | Python だけで作るインタラクティブ Web アプリ |
| 20 | [Python × Web API（FastAPI）](FastAPI) | REST API 開発・pandas / sklearn との統合 |
| 21 | [機械学習モデルのデプロイ](MLデプロイ) | sklearn → FastAPI → Docker → クラウド公開 |
| 22 | [データベース × Web](データベース-Web) | SQL 復習・SQLAlchemy・FastAPI との統合 |

---

## コードサンプル

各テーマのコードサンプルは [examples/](https://github.com/ohmitechacademy/tech-guide/tree/main/examples) フォルダに格納しています。

## 関連リポジトリ

- [ota_hp](https://github.com/ohmitechacademy/ota_hp) — コーポレートサイト本体
- [tech-guide](https://github.com/ohmitechacademy/tech-guide) — このリポジトリ
