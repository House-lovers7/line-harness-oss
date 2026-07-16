<!-- generated-by: scripts/generate_engineering_docs.py -->
# line-harness — ADR-0001 現行アーキテクチャ選択

> 生成日: 2026-07-16 / 対象: `line-harness` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## Status

Observed / Accepted as current implementation baseline — 2026-07-16

## Context

`line-harness` の後発担当者が、現行コードに埋め込まれた選択を暗黙知のまま変更しないよう、観測できる選択と境界を記録する。当時の会議・採用理由が既存ADRにない項目は「Observed」として扱う。

## Decision

| Decision area | Current decision | Evidence |
|---|---|---|
| Runtime / framework | TypeScript, Next.js, React, Tailwind CSS, Hono | `package.json, packages/plugin-template/package.json, packages/mcp-server/package.json, packages/shared/package.json, packages/sdk/package.json, packages/db/package.json` |
| Code boundary | line-oss-crm, @line-harness/plugin-myservice, @line-harness/mcp-server, @line-crm/shared, @line-harness/sdk, @line-crm/db, create-line-harness, @line-crm/line-sdk | `package/source layout` |
| Data boundary | 71 entitiesをschema/migrationで管理 | `packages/db/schema.sql, packages/db/bootstrap.sql, packages/db/migrations/035_rich_menu_groups.sql, packages/db/migrations/019_pool_accounts.sql, packages/db/migrations/001_round2.sql, packages/db/migrations/024_form_opens.sql` |
| Integration boundary | Stripe, LINE | `dependency/config filename signal` |
| Quality gate | 100 test files / 27 quality configs | `vitest.config.ts, pnpm-workspace.yaml, packages/plugin-template/tsconfig.json, packages/mcp-server/tsconfig.json, packages/shared/tsconfig.json, packages/sdk/tsconfig.json` |

- 上表を次の設計変更までのbaselineとする。
- 既存ADRがある場合はそちらを優先し、このADRは索引・現況記録として扱う。
- framework、schema、配備単位、外部providerを変更する際は新しいADRで代替案と移行・rollbackを記録する。

## Consequences

- 変更影響: `scripts, packages/plugin-template, packages/mcp-server, packages/shared, packages/sdk, packages/db, packages/create-line-harness, packages/line-sdk, packages/update-engine, apps/web, apps/worker, apps/liff` の境界を跨ぐ変更はAPI/data/UI文書を同時更新する。
- 運用影響: `Cloudflare Workers (`packages/plugin-template/wrangler.toml`), Cloudflare Workers (`apps/worker/wrangler.toml`), Cloudflare Workers (`apps/liff/wrangler.toml`)` の変更は検証とrollback確認が必要。
- 未確認: production設定、動的route、外部console、secret値、当初の比較検討理由。

## Evidence

- `package.json`
- `packages/plugin-template/package.json`
- `packages/mcp-server/package.json`
- `packages/shared/package.json`
- `packages/sdk/package.json`
- `packages/db/package.json`
- `packages/create-line-harness/package.json`
- `packages/line-sdk/package.json`
- `packages/update-engine/package.json`
- `apps/web/package.json`
- `apps/worker/package.json`
- `apps/liff/package.json`
- `apps/worker/src/routes/meet-callback.ts`
- `apps/worker/src/routes/admin-update.ts`
- `apps/worker/src/routes/admin-version.ts`
- `packages/db/schema.sql`
- `packages/db/bootstrap.sql`
- `packages/db/migrations/035_rich_menu_groups.sql`
- `packages/db/migrations/019_pool_accounts.sql`
- `packages/db/migrations/001_round2.sql`
