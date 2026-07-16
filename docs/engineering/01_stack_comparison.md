<!-- generated-by: scripts/generate_engineering_docs.py -->
# line-harness — 技術スタック比較

> 生成日: 2026-07-16 / 対象: `line-harness` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## 観測された採用スタック

TypeScript ^5.7.0, Next.js ^15.1.0, React ^19.0.0, Tailwind CSS ^4.0.0, Hono ^4.6.0

## Package / workspace

| Package | Manifest |
|---|---|
| `line-oss-crm` | `package.json` |
| `@line-harness/plugin-myservice` | `packages/plugin-template/package.json` |
| `@line-harness/mcp-server` | `packages/mcp-server/package.json` |
| `@line-crm/shared` | `packages/shared/package.json` |
| `@line-harness/sdk` | `packages/sdk/package.json` |
| `@line-crm/db` | `packages/db/package.json` |
| `create-line-harness` | `packages/create-line-harness/package.json` |
| `@line-crm/line-sdk` | `packages/line-sdk/package.json` |
| `@line-harness/update-engine` | `packages/update-engine/package.json` |
| `web` | `apps/web/package.json` |
| `worker` | `apps/worker/package.json` |
| `liff` | `apps/liff/package.json` |

## トレードオフ

| 対象 | 現在 | 比較候補 | 現在案の利点 | 注意点 |
|---|---|---|---|---|
| Web framework | Next.js | React SPA + 独立API | UI/API統合と配備単位を減らせる | server/client境界の複雑化 |

> [中] 比較候補は現行実装を理解するための対照であり、移行提案ではない。当時の採用理由は既存ADRがあればそちらを正典とする。

## 判断を更新する条件

- manifest: `package.json`, `packages/plugin-template/package.json`, `packages/mcp-server/package.json`, `packages/shared/package.json`, `packages/sdk/package.json`, `packages/db/package.json`, `packages/create-line-harness/package.json`, `packages/line-sdk/package.json`, `packages/update-engine/package.json`, `apps/web/package.json`, `apps/worker/package.json`, `apps/liff/package.json`
- quality config: `vitest.config.ts`, `pnpm-workspace.yaml`, `packages/plugin-template/tsconfig.json`, `packages/mcp-server/tsconfig.json`, `packages/shared/tsconfig.json`, `packages/sdk/tsconfig.json`, `packages/db/tsconfig.json`, `packages/db/vitest.config.ts`, `packages/create-line-harness/tsconfig.json`, `packages/create-line-harness/vitest.config.ts`, `packages/line-sdk/tsconfig.json`, `packages/update-engine/tsconfig.json`, `packages/update-engine/vitest.config.ts`, `.github/workflows/deploy-cloudflare-admin.yml`, `.github/workflows/release.yml`, `.github/workflows/worker-ci.yml`, `.github/workflows/deploy-cloudflare-worker.yml`, `.github/workflows/deploy-pages.yml`, `.github/workflows/update-from-upstream.yml`, `apps/web/tsconfig.json`
- framework更新時はlockfile、build、typecheck、主要test、runtime smokeを同じ変更で確認する。
