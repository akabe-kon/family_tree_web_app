# 親戚名簿・家系図 Webアプリ

Google スプレッドシート（「親戚マスタ」シート）および Google Apps Script（GAS）と連携し、合言葉認証付きで家系図ビュー・リストビューを表示する Web アプリです。GitHub Pages（`main` ブランチ）で公開しています。

---

## ブランチ運用ルール

| ブランチ | 役割 | 直接 push | 反映方法 |
| :--- | :--- | :---: | :--- |
| `main` | 本番公開用（GitHub Pages の公開元） | 不可（PR 推奨） | `dev` から Pull Request を作成し、差分確認後にマージ |
| `dev` | 開発・検証用（一人作業時の基本ブランチ） | 可 | 普段の作業を commit / push |

> **今後メンバーが増えた場合:**
> 複数人で同時作業する際は、`dev` から `feature/〇〇`（例: `feature/tree-filter`）のような作業ブランチを作成して作業し、`dev` へ PR を出してください。`main` への反映は動作確認済みの `dev` から行います。

---

## 開発・公開手順

### 1. 日常の作業（`dev` ブランチ）

```bash
git checkout dev
git pull origin dev
# index.html などの編集・動作確認を行う
git add .
git commit -m "変更内容の要約"
git push origin dev
```

### 2. 公開反映（`dev` → `main` の Pull Request）

1. GitHub 上で `base: main` ← `compare: dev` の **Pull Request** を作成します。
2. **Files changed** タブで意図しない変更や設定ミス（`GAS_API_URL` や合言葉・誤字など）がないか差分を確認します。
3. 問題なければ **Merge pull request** を実行します（複数人開発時はレビュー完了後にマージ）。
4. GitHub Actions（`pages build and deployment`）が完了すると、GitHub Pages に反映されます。

### 3. マージ後のローカル同期

```bash
git checkout main
git pull origin main
git checkout dev
git merge main
git push origin dev
```

---

## 初期セットアップ・設定箇所

* **スプレッドシート / GAS:** `親戚マスタ` シートを用意し、GAS をウェブアプリ（`/exec`、アクセス権：全員）としてデプロイします。
* **Web アプリ側（`index.html`）:** `GAS_API_URL`（および必要に応じて `GOOGLE_FORM_URL`）に発行された URL を設定します。
* **合言葉:** GAS 側の `PASSCODE` と、閲覧時に入力する合言葉を一致させます。
