# Dopamine Nudge（Firebase Hosting）

リポジトリ例: [yuki2737/dopamine-nudge](https://github.com/yuki2737/dopamine-nudge)

## 公開URL（Hosting）

デプロイに成功していれば、次のようなURLで**インターネット上に公開**されます:

- **`https://dopamine-nudge.web.app`**（このリポジトリの Hosting サイト）
- `https://dopamine-nudge.firebaseapp.com`

> **注意:** プロジェクトのデフォルトURL（例: `https://todo-os-42b7c.web.app`）は**別アプリ**が載っていることがあります。必ず **`dopamine-nudge.web.app`** を開いてください。

`public/` が公開ディレクトリのため、ルートの `index.html` を本番に載せるには **`public/index.html` へコピー**が必要です。`npm run deploy` の前に `predeploy` で自動コピーします。GitHub Actions でも同じ処理をしています。

## GitHub に接続する（初回）

空のリポジトリ [yuki2737/dopamine-nudge](https://github.com/yuki2737/dopamine-nudge) に、手元のフォルダを紐づけて push します。

```bash
cd /path/to/dopamine-nudge
git init
git branch -M main
git remote add origin https://github.com/yuki2737/dopamine-nudge.git
git add .
git commit -m "Initial commit"
git push -u origin main
```

SSH を使う場合は `git remote add origin git@github.com:yuki2737/dopamine-nudge.git` に読み替えてください。

## 自動デプロイ（GitHub Actions）

`main` へ push すると Firebase Hosting（本番）へデプロイされます（`.github/workflows/firebase-hosting-merge.yml`）。

### 1) サービスアカウント用シークレットを登録

GitHub リポジトリ → **Settings → Secrets and variables → Actions → New repository secret**

| Name | 値 |
|------|-----|
| `FIREBASE_SERVICE_ACCOUNT_TODO_OS_42B7C` | Firebase 用サービスアカウントの **JSON キー全文**（1行にまとめずそのまま貼る） |

JSON の入手例:

1. [Firebase Console](https://console.firebase.google.com/) → プロジェクト **todo-os-42b7c** → ⚙ プロジェクトの設定 → **サービス アカウント**
2. **新しい秘密鍵の生成** で JSON をダウンロード
3. その内容をシークレットの値に貼り付け

または Hosting 画面の **「GitHub と連携」** ウィザードに従うと、シークレット名が案内される場合があります。その名前が違うときは `.github/workflows/*.yml` 内の `firebaseServiceAccount: ${{ secrets.XXX }}` を **同じ名前**に合わせてください。

### 2) 動作確認

`main` にマージ／push 後、GitHub の **Actions** タブでワークフローが成功すれば、`https://dopamine-nudge.web.app` が更新されます。

### PR プレビュー（任意）

`.github/workflows/firebase-hosting-pull-request.yml` で、同一リポジトリからの Pull Request にプレビューデプロイを試せます（フォークからの PR ではシークレットが渡らないため無効化しています）。

## ローカル開発

```bash
npm install
npm run dev
```

## Firebase にデプロイする

### 1) プロジェクトID

`.firebaserc` の `default` は **todo-os-42b7c** です。別プロジェクトに変える場合はここを書き換え、GitHub Actions の `projectId` とシークレット名も合わせてください。

### 2) ログイン（初回・トラブル時）

グローバル `npm i -g firebase-tools` が **`EACCES`** になる環境では、**グローバルは使わず** 次で十分です。

```bash
npm install
npx firebase login
npm run deploy
```

または `package.json` の `firebase-tools` を使う:

```bash
npm run firebase -- login
npm run deploy
```

### 3) `firebase init` は必須ではない

すでに `firebase.json` と `.firebaserc` があるので、**プロジェクトIDさえ正しければ `firebase init` は不要**です。

---

## ターミナルに出ていたエラーの意味（整理）

| 現象 | 原因 |
|------|------|
| `npm i -g firebase-tools` → **EACCES** | `/usr/local/lib/node_modules` への書き込み権限がない（グローバル領域の所有者の問題） |
| `npm install firebase` | これは **Web用 SDK**（アプリからFirestore等を使うため）。**CLI ではない** |
| `firebase login` → unexpected error | 壊れた／古い **グローバルの `firebase`** を叩いている可能性。`npx firebase-tools login` か `npm run firebase -- login` を使う |
| `Must select at least one feature` | **スペース**で Hosting 等を選んでから Enter（未選択のまま Enter した） |
| `firebase init` → Project Setup で失敗 | 多くは **`.firebaserc` がプレースホルダのまま** → API **403**。あわせて、プロンプトで **操作が遅いと Timed out** することもある |
| `ExitPromptError: SIGINT` | **Ctrl+C** で対話を中断した |

詳細はプロジェクト直下の **`firebase-debug.log`** を参照。

---

## 補足

- 公開ディレクトリは `firebase.json` の **`"public": "public"`**。
- `ignore` に `**/node_modules/**` があれば `node_modules` はデプロイされません（現在の `firebase.json` の `ignore` も参照）。
