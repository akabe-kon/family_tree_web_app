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

* **スプレッドシート / GAS:** `親戚マスタ` シートを用意します。GAS はウェブアプリ（`/exec`、アクセス権：全員）としてデプロイするため、URLを知る人は誰でも呼び出せます。URLを秘密として扱わず、GAS側で合言葉を検証し、公開を許可した列だけを返してください。返却列を許可リストで指定する場合は、リストビューのフリガナ表示用に`furigana`も含めてください。
* **Web アプリ側（`index.html`）:** `GAS_API_URL`（および必要に応じて `GOOGLE_FORM_URL`）に発行された URL を設定します。データ取得は POST を使うため、GAS 側も `doPost` に対応させてください。
* **合言葉:** GAS のスクリプトプロパティ `PASSCODE` に十分長いランダムな値を設定し、閲覧者に共有します。ソースコードやシートには記載せず、他サービスと使い回さないでください。Webアプリ側ではタブを閉じるまでの間だけ保持します。誤入力回数による全体ロックは行いません（第三者が全員を締め出せるため）。
