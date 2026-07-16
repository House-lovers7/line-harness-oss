<!-- generated-by: scripts/generate_engineering_docs.py -->
# line-harness — 学習・保守ロードマップ

> 生成日: 2026-07-16 / 対象: `line-harness` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## Day 1: 起動と全体像

1. install候補: `pnpm install --frozen-lockfile`
2. 最初の実行/検査: `npm run dev  # wrangler dev`
3. `.` を読み、責務は実装と既存READMEを確認の境界を確認
4. `packages/plugin-template` を読み、共有ライブラリ、型、再利用可能な機能の境界を確認
5. `packages/mcp-server` を読み、共有ライブラリ、型、再利用可能な機能の境界を確認
6. `packages/shared` を読み、共有ライブラリ、型、再利用可能な機能の境界を確認
7. `packages/sdk` を読み、共有ライブラリ、型、再利用可能な機能の境界を確認

## Day 2–3: 主要契約

- API 7件のうち `apps/worker/src/routes/meet-callback.ts` をcallerから追う
- `packages/db/schema.sql` の 71 entityとmigration順序を確認
- `apps/web/src/app/page.tsx` から主要画面状態を確認
- external/config: Stripe, LINE / API_KEY, LINE_CHANNEL_ACCESS_TOKEN, LINE_CHANNEL_SECRET, LINE_LOGIN_CHANNEL_ID, LINE_LOGIN_CHANNEL_SECRET, WORKER_URL, LIFF_URL, STRIPE_WEBHOOK_SECRET, ADMIN_ORIGIN, ADMIN_ALLOW_CROSS_SITE, X_HARNESS_URL, NEXT_PUBLIC_API_URL, LINE_HARNESS_API_URL, LINE_HARNESS_API_KEY, LINE_HARNESS_ACCOUNT_ID, LINE_CHANNEL_SECRET, LINE_CHANNEL_ACCESS_TOKEN, API_KEY, NEXT_PUBLIC_API_URL, LINE_HARNESS_API_URL

## 最初の変更前

- 変更対象に最も近いtest: `vitest.config.ts`, `scripts/update-banner-toggle.test.ts`, `scripts/inflow-link-tag-ui.test.ts`, `scripts/check-migrations.test.ts`, `scripts/release/build-bundle.test.ts`, `scripts/release/update-manifest.test.ts`, `packages/sdk/tests/errors.test.ts`, `packages/sdk/tests/http.test.ts`, `packages/sdk/tests/delay.test.ts`, `packages/sdk/tests/workflows.test.ts`
- 既存ADR/docs: `README.en.md`, `README.es.md`, `README.md`, `README.zh-CN.md`, `README.ko.md`, `docs/CREATE_LINE_HARNESS_SANDBOX.md`, `docs/OSS-SYNC-CHARTER.md`, `docs/OSS-SANDBOX-MERGE-GATE.md`, `docs/FORK_CLOUDFLARE_WORKFLOW.md`, `docs/ADMIN-AUTH.md`, `docs/ad-conversion-spec.md`, `docs/wiki/16-Chat-and-AutoReply.md`
- runtime: Cloudflare Workers (`packages/plugin-template/wrangler.toml`), Cloudflare Workers (`apps/worker/wrangler.toml`), Cloudflare Workers (`apps/liff/wrangler.toml`)
- `07_traceability.md` の未確認事項をcloseまたはrisk acceptしてから変更する。

## Doneの定義

- build/type/lint/testのうち存在するgateが通る。
- API/data/UI/runtimeの変更に対応する文書とADRを更新する。
- rollback、秘密情報、外部送信、production影響をreviewで明示する。
