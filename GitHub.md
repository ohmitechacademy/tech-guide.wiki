# GitHub

## GitHubとは

**Git で管理しているファイルをインターネット上に保存・共有できるサービス** です。

Git がローカル（自分の PC）でのバージョン管理ツールだとすると、GitHub はその保存場所をクラウドに用意してくれるサービスです。

> **Google ドライブで例えると：**  
> 自分のPC上のファイルを Google ドライブに保存すると、他の人と共有できますよね。  
> GitHub はコードやテキストファイルに特化した「Google ドライブ」のようなものです。

主な機能：
- コードをオンラインで保存・共有する
- 変更内容をチームでレビューする（ **Pull Request** ）
- 変更をきっかけに自動でサイトを更新する

---

## 画面の見方

GitHubのリポジトリページには、主に以下のタブがあります。

| タブ | 内容 |
|------|------|
| **Code** | ファイルの一覧・内容の閲覧 |
| **Issues** | バグ報告・タスク管理 |
| **Pull requests** | 変更のレビュー・マージ |
| **Actions** | 自動処理（CI/CD）の実行状況 |
| **Settings** | リポジトリの設定 |

---

## リポジトリのクローン（初回だけ）

**クローン** とは、GitHub 上のリポジトリを自分の PC にまるごとコピーすることです。

```bash
git clone https://github.com/ohmitechacademy/ota_hp.git
```

このコマンドを実行すると、`ota_hp` というフォルダが作られ、中にすべてのファイルが入ります。

---

## Pull Request とは

**Pull Request（PR）** は、「自分が加えた変更を、チームに確認してもらってからメインのブランチに取り込む」ための仕組みです。

直接 `main` ブランチを変更するのではなく、一度 PR を通すことで：
- 誰かに確認してもらえる（レビュー）
- ミスを防げる
- 変更の記録が残る

### Pull Request の流れ

```
① feature ブランチで作業・コミット・プッシュ
      ↓
② GitHub で Pull Request を作成
      ↓
③ チームメンバーがコードを確認（レビュー）
      ↓
④ 問題なければ「Merge」して main に取り込む
      ↓
⑤ Cloudflare Pages が自動でサイトを更新
```

### Pull Request の作り方

1. `git push` でブランチを GitHub にアップロードする
2. GitHub のリポジトリページを開くと、黄色いバナーで **「Compare & pull request」** ボタンが表示される
3. クリックして変更内容の説明を書く
4. **「Create pull request」** をクリック

レビュアーがコメントや承認をしたら **「Merge pull request」** → **「Confirm merge」** でマージ完了です。

---

## GitHub Pages

リポジトリのファイルをそのまま静的サイトとして無料で公開できる機能です。

> このプロジェクトでは **Cloudflare Pages** を使っているため、GitHub Pages は使っていません。  
> 仕組みは似ているので参考として知っておいてください。

### 設定方法

1. リポジトリの **Settings** → **Pages** を開く
2. **Branch** で `main` を選択して **Save**
3. 数分後に `https://ohmitechacademy.github.io/ota_hp/` で公開される

---

## GitHub Wiki

リポジトリに紐づいたドキュメントサイトを作れる機能です。今あなたが読んでいるこのページがまさに GitHub Wiki です。

Markdown（`#` で見出し、`**` で太字など）という書式でページを書きます。

### Web ブラウザから編集する方法

1. Wiki のページを開く
2. 右上の **「Edit」** をクリック
3. テキストを編集する
4. **「Save Page」** をクリック

### ターミナルから編集する方法

```bash
# Wiki リポジトリをクローン（初回だけ）
git clone https://github.com/ohmitechacademy/tech-guide.wiki.git
cd tech-guide.wiki

# ファイルを編集後
git add .
git commit -m "Git ページの内容を追記"
git push origin master
```

> **`master` ブランチについて**  
> ふだんのコード管理では `main` ブランチを使いますが、GitHub Wiki は GitHub が管理する別リポジトリで、デフォルトが `master` になっています。  
> これは GitHub の仕様であり、間違いではありません。Wiki 専用の話として覚えておいてください。

---

## よくある疑問

**Q. GitHub と Git は別物？**  
A. はい。Git はツール（バージョン管理の仕組み）、GitHub はサービス（Gitリポジトリのホスティングサービス）です。Git は GitHub がなくても使えます。

**Q. アカウントが必要？**  
A. 読むだけなら不要です。コードのプッシュや PR の作成にはアカウントが必要です。

---

## 関連ページ

- [Git](Git) — バージョン管理の基礎
- [Cloudflare](Cloudflare) — マージ後の自動デプロイ

---

[← STEP 3: Git](Git) ／ [STEP 5: HTML / CSS →](HTML-CSS)
