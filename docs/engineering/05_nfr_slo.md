<!-- generated-by: scripts/generate_engineering_docs.py -->
# line-harness — 非機能要件・SLO/SLI

> 生成日: 2026-07-16 / 対象: `line-harness` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## 現在コード化されている品質ゲート

| Gate | Command | 根拠 |
|---|---|---|
| dev | `npm run dev  # wrangler dev` | manifest script |
| start | `npm run start  # next start` | manifest script |
| build | `npm run build  # pnpm -r build` | manifest script |
| typecheck | `npm run typecheck  # tsc --noEmit` | manifest script |
| test | `npm run test  # vitest run` | manifest script |

- test files: 100（`vitest.config.ts`, `scripts/update-banner-toggle.test.ts`, `scripts/inflow-link-tag-ui.test.ts`, `scripts/check-migrations.test.ts`, `scripts/release/build-bundle.test.ts`, `scripts/release/update-manifest.test.ts`, `packages/sdk/tests/errors.test.ts`, `packages/sdk/tests/http.test.ts`, `packages/sdk/tests/delay.test.ts`, `packages/sdk/tests/workflows.test.ts`, `packages/sdk/tests/resources/broadcasts.test.ts`, `packages/sdk/tests/resources/friends.test.ts`, `packages/sdk/tests/resources/images.test.ts`, `packages/sdk/tests/resources/tags.test.ts`, `packages/sdk/tests/resources/tracked-links.test.ts`）
- quality/CI config: `vitest.config.ts`, `pnpm-workspace.yaml`, `packages/plugin-template/tsconfig.json`, `packages/mcp-server/tsconfig.json`, `packages/shared/tsconfig.json`, `packages/sdk/tsconfig.json`, `packages/db/tsconfig.json`, `packages/db/vitest.config.ts`, `packages/create-line-harness/tsconfig.json`, `packages/create-line-harness/vitest.config.ts`, `packages/line-sdk/tsconfig.json`, `packages/update-engine/tsconfig.json`, `packages/update-engine/vitest.config.ts`, `.github/workflows/deploy-cloudflare-admin.yml`, `.github/workflows/release.yml`, `.github/workflows/worker-ci.yml`, `.github/workflows/deploy-cloudflare-worker.yml`, `.github/workflows/deploy-pages.yml`, `.github/workflows/update-from-upstream.yml`, `apps/web/tsconfig.json`
- security/resilience signal: auth/session (`packages/plugin-template/src/external-api.ts`), auth/session (`packages/mcp-server/src/tools/account-summary.ts`), auth/session (`packages/mcp-server/src/tools/manage-message-templates.ts`), auth/session (`packages/mcp-server/src/tools/get-friend-detail.ts`), auth/session (`packages/mcp-server/src/tools/manage-traffic-pools.ts`), auth/session (`packages/sdk/tests/http.test.ts`), resilience (`packages/sdk/tests/http.test.ts`), resilience (`packages/sdk/tests/resources/images.test.ts`), auth/session (`packages/sdk/src/http.ts`), resilience (`packages/sdk/src/http.ts`), resilience (`packages/sdk/src/types.ts`), auth/session (`packages/sdk/src/client.ts`), resilience (`packages/sdk/src/client.ts`), resilience (`packages/db/test/affiliate-create-random.test.ts`), resilience (`packages/db/src/tracked-links.ts`), resilience (`packages/db/src/broadcasts.ts`), resilience (`packages/db/src/affiliates.ts`), auth/session (`packages/db/src/friends.ts`), resilience (`packages/db/src/affiliate-links.ts`), auth/session (`packages/create-line-harness/src/steps/mcp-config.ts`)

## 計測すべきSLI

| Boundary | SLI | 最初の計測根拠 |
|---|---|---|
| API | 主要endpointの成功率・p95 latency・5xx率 | `apps/worker/src/routes/meet-callback.ts` |
| UI | 主要導線完了率・client error・表示時間 | `apps/web/src/app/page.tsx` |
| Data | migration成功・constraint違反・鮮度/欠損 | `packages/db/schema.sql` |

## SLOの状態

[高] 合意済みSLO数値はrepository内の実装・資料から確認できていない。任意の99%や2秒を現在要件として記載しない。利用者、運用時間帯、障害コスト、予算を確認してから、上記SLIごとにtarget/window/error budgetを決める。

## 運用境界

- runtime/config: Cloudflare Workers (`packages/plugin-template/wrangler.toml`), Cloudflare Workers (`apps/worker/wrangler.toml`), Cloudflare Workers (`apps/liff/wrangler.toml`)
- required config names: API_KEY, LINE_CHANNEL_ACCESS_TOKEN, LINE_CHANNEL_SECRET, LINE_LOGIN_CHANNEL_ID, LINE_LOGIN_CHANNEL_SECRET, WORKER_URL, LIFF_URL, STRIPE_WEBHOOK_SECRET, ADMIN_ORIGIN, ADMIN_ALLOW_CROSS_SITE, X_HARNESS_URL, NEXT_PUBLIC_API_URL, LINE_HARNESS_API_URL, LINE_HARNESS_API_KEY, LINE_HARNESS_ACCOUNT_ID, LINE_CHANNEL_SECRET, LINE_CHANNEL_ACCESS_TOKEN, API_KEY, NEXT_PUBLIC_API_URL, LINE_HARNESS_API_URL, LINE_HARNESS_API_KEY, LINE_HARNESS_ACCOUNT_ID, LINE_HARNESS_API_URL, LINE_HARNESS_API_KEY, LINE_HARNESS_API_URL, LINE_HARNESS_API_KEY, LINE_HARNESS_API_URL, LINE_HARNESS_API_KEY, LINE_HARNESS_API_URL, LINE_HARNESS_API_KEY
- 外部integration: Stripe, LINE
- rollbackはcode、schema、generated artifact、provider設定を分ける。production操作は人間承認後に行う。
