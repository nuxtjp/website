# 所有リポジトリからのサイト公開

公開先: https://nuxt.jp、Worker `nuxtjp-website`。`.github/site-release.json` が責務・version・domain・build root・出力を束縛する正本。中央管理repoのcheckoutやcredentialは不要。

1. 対象サイトのPRをmainへマージする。`requiredWorkflows` と必須チェック成功後に、現在のmain commitであることを確認する。
2. Cloudflare認証情報なしでビルドし、対象・source SHA・配信ファイルのhashを含むarchiveを保存する。
3. 有効化済みのproduction Environmentで同じarchiveを既存本番Workerへ配備する。全assetを照合し、rollbackと受入receiptを残す。公開previewは作らない。

## 本番の設定

mainに実効的なPR・必須CIの保護を設定する。既存の `site-production-nuxtjp` Environmentに次の異なるsecretを設定する。本人用の広い管理tokenは流用しない。

- `CLOUDFLARE_WORKER_DEPLOY_TOKEN`: 対象accountのWorkers Scripts Write。固定版Wranglerにのみ渡す。
- `CLOUDFLARE_OBSERVE_TOKEN`: 対象accountのWorkers Scripts Readと対象zoneのZone Read・DNS Read。Wranglerには渡さない。

Workers Scripts権限はaccount単位であり、Worker単位ではない。配備前に既存本番binding、rollback情報、workers.dev・preview URL無効を確認し、配備後もDNS・custom domainの非変更と公開成果物を照合する。

`SITE_DEPLOY_ENABLED=true` と `SITE_AUTO_MAIN_DEPLOY_ENABLED=true` の両方でmain自動配備が有効になる。未設定の場合はarchive準備までに止まる。ソース変更だけでEnvironment・provider設定が完了したとは扱わない。失敗を理由にwriteを自動再試行せず、配信中のsourceとreceiptを確認する。

## 既存タグ経路

`site/nuxtjp/v<version>` のタグ経路は別運用として残す。実効的なEnvironmentのrequired reviewersとタグ制限、既存の `CLOUDFLARE_DEPLOY_TOKEN` を使用し、mainではこのsecretにフォールバックしない。タグ版の初回pushだけがwrite可能で、再実行は同じsource/versionの読み合わせのみ。切り戻しは保存されたrollback情報を確認した別操作とする。

参考: [Cloudflare GitHub Actions](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/)、[GitHub Environment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)。
