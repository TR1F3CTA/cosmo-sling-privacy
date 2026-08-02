# Cosmo Sling Privacy Policy

Cosmo Sling（Android）のプライバシーポリシー公開用静的サイトです。外部ライブラリ、依存パッケージ、ビルド作業は不要です。

## ローカルで確認する

PowerShellで次を実行します。

```powershell
cd "C:\Users\U\Desktop\cosmo-sling-privacy"
python -m http.server 8080
```

ブラウザで`http://localhost:8080`を開きます。`index.html`を直接開いても確認できます。

## Vercelへ公開する

### Vercel Web画面を使用する場合

1. このフォルダをGitHubなどの専用リポジトリへ保存します。
2. Vercelへログインし、`Add New` → `Project`からリポジトリをインポートします。
3. Framework Presetは`Other`、Build Commandは空欄、Output Directoryは`.`のままデプロイします。
4. 発行されたHTTPS URLを、Google Play ConsoleのCosmo Slingのプライバシーポリシー欄へ登録します。

### Vercel CLIを使用する場合

Vercel CLIを導入済みの場合、このフォルダで`vercel`、公開時は`vercel --prod`を実行します。本サイトの作成時点では、デプロイ、ログイン、リポジトリ作成は実施していません。

## 更新時の注意

Google Play Games Services、Google Mobile Ads、Google Play Billing、保存情報、広告同意、対象年齢などの実装や運用が変わった場合は、`index.html`と最終更新日を実態に合わせて更新してください。Google Play Consoleのデータセーフティ回答とも一致させてください。
