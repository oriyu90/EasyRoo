# EasyRoo website

EasyRooの公式Webサイトです。静的ファイルのみで構成し、アプリ本体の実行時依存には影響しません。

## 更新方法

1. `website/` 内のHTML、CSS、画像、SEOファイルを変更する
2. 変更を `main` ブランチへpushする
3. GitHub ActionsがCloudflare Pagesの `easyroo` プロジェクトへ自動公開する

手動実行する場合は、GitHubのActions画面から「Deploy website to Cloudflare Pages」を開き、Run workflowを選びます。

## GitHub Secrets

リポジトリの Settings → Secrets and variables → Actions に次を登録します。

- `CLOUDFLARE_API_TOKEN`: Cloudflare Pagesの編集権限だけを持つAPIトークン
- `CLOUDFLARE_ACCOUNT_ID`: CloudflareのAccount ID

トークンをリポジトリ内のファイルへ直接書かないでください。

初回のみ、Cloudflareの Workers & Pages でDirect Upload形式の `easyroo` プロジェクトを作成し、
Production branchを `main` に設定します。以後の更新はGitHub Actionsが担当します。
