<!-- generated-by: scripts/generate_engineering_docs.py -->
# line-harness — アーキテクチャ・システム構成

> 生成日: 2026-07-16 / 対象: `line-harness` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## 論理アーキテクチャ

```mermaid
flowchart LR
    User["利用者 / Operator"]
    User --> System["Project boundary"]
    System --> C1_line_oss_crm["line-oss-crm\n."]
    System --> C2__line_harness_plugin_myservice["@line-harness/plugin-myservice\npackages/plugin-template"]
    System --> C3__line_harness_mcp_server["@line-harness/mcp-server\npackages/mcp-server"]
    System --> C4__line_crm_shared["@line-crm/shared\npackages/shared"]
    System --> C5__line_harness_sdk["@line-harness/sdk\npackages/sdk"]
    System --> C6__line_crm_db["@line-crm/db\npackages/db"]
    System --> C7_create_line_harness["create-line-harness\npackages/create-line-harness"]
    System --> C8__line_crm_line_sdk["@line-crm/line-sdk\npackages/line-sdk"]
    System --> Data[("71 entities\npackages/db/schema.sql")]
    System -.-> E1["Stripe"]
    System -.-> E2["LINE"]
    Tests["Tests: 100 files"] -. verifies .-> System
```

## 配備・実行構成

```mermaid
flowchart TB
    Source["Source + manifests"] --> Build["Build / validation"]
    Build --> R1["Cloudflare Workers (`packages/plugin-template/wrangler.toml`)"]
    Build --> R2["Cloudflare Workers (`apps/worker/wrangler.toml`)"]
    Build --> R3["Cloudflare Workers (`apps/liff/wrangler.toml`)"]
    Gate["Human approval: deploy / migration / external send"] -. controls .-> Build
```

## コンポーネント責務

| Component | Path | 責務 |
|---|---|---|
| `line-oss-crm` | `.` | 責務は実装と既存READMEを確認 |
| `@line-harness/plugin-myservice` | `packages/plugin-template` | 共有ライブラリ、型、再利用可能な機能 |
| `@line-harness/mcp-server` | `packages/mcp-server` | 共有ライブラリ、型、再利用可能な機能 |
| `@line-crm/shared` | `packages/shared` | 共有ライブラリ、型、再利用可能な機能 |
| `@line-harness/sdk` | `packages/sdk` | 共有ライブラリ、型、再利用可能な機能 |
| `@line-crm/db` | `packages/db` | 共有ライブラリ、型、再利用可能な機能 |
| `create-line-harness` | `packages/create-line-harness` | 共有ライブラリ、型、再利用可能な機能 |
| `@line-crm/line-sdk` | `packages/line-sdk` | 共有ライブラリ、型、再利用可能な機能 |
| `@line-harness/update-engine` | `packages/update-engine` | 共有ライブラリ、型、再利用可能な機能 |
| `web` | `apps/web` | 利用者向けUIとWebアプリケーション境界 |
| `worker` | `apps/worker` | 利用者向けUIとWebアプリケーション境界 |
| `liff` | `apps/liff` | 利用者向けUIとWebアプリケーション境界 |
| `scripts` | `scripts` | CLI・バッチ・運用入口 |
| `benchmark-create-database` | `scripts/benchmark-create-database.ts` | 実行entrypoint |
| `check-migrations` | `scripts/check-migrations.ts` | 実行entrypoint |
| `update-manifest` | `scripts/release/update-manifest.ts` | 実行entrypoint |
| `build-bundle` | `scripts/release/build-bundle.ts` | 実行entrypoint |
| `inject-version` | `apps/worker/scripts/inject-version.ts` | 実行entrypoint |
| `main` | `apps/worker/src/client/main.ts` | 実行entrypoint |
| `main` | `apps/worker/src/client/event-booking/main.tsx` | 実行entrypoint |
| `main` | `apps/worker/src/client/salon-booking/main.tsx` | 実行entrypoint |
| `main` | `apps/worker/src/client/affiliate/main.tsx` | 実行entrypoint |
| `main` | `apps/liff/src/main.tsx` | 実行entrypoint |

### 検出したruntime / service

- `Cloudflare Workers (`packages/plugin-template/wrangler.toml`)`
- `Cloudflare Workers (`apps/worker/wrangler.toml`)`
- `Cloudflare Workers (`apps/liff/wrangler.toml`)`

## 実装境界

- UI/入口: `apps/web/src/app/page.tsx`, `apps/web/src/app/pools/page.tsx`, `apps/web/src/app/broadcasts/page.tsx`, `apps/web/src/app/conversions/page.tsx`, `apps/web/src/app/friend-add-settings/page.tsx`, `apps/web/src/app/booking/bookings/page.tsx`, `apps/web/src/app/booking/menus/page.tsx`, `apps/web/src/app/booking/menus/staff/page.tsx`, `apps/web/src/app/booking/staff/page.tsx`, `apps/web/src/app/booking/staff/shifts/page.tsx`
- API: `apps/worker/src/routes/meet-callback.ts`, `apps/worker/src/routes/admin-update.ts`, `apps/worker/src/routes/admin-version.ts`
- Data: `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/035_rich_menu_groups.sql`, `packages/db/migrations/019_pool_accounts.sql`, `packages/db/migrations/001_round2.sql`, `packages/db/migrations/024_form_opens.sql`, `packages/db/migrations/013_broadcast_insights.sql`, `packages/db/migrations/007_forms.sql`, `packages/db/migrations/029_account_management_v2.sql`, `packages/db/migrations/046_affiliate_links.sql`
- External: Stripe, LINE

## セキュリティ境界

- 認証・回復性の実装シグナル: auth/session (`packages/plugin-template/src/external-api.ts`), auth/session (`packages/mcp-server/src/tools/account-summary.ts`), auth/session (`packages/mcp-server/src/tools/manage-message-templates.ts`), auth/session (`packages/mcp-server/src/tools/get-friend-detail.ts`), auth/session (`packages/mcp-server/src/tools/manage-traffic-pools.ts`), auth/session (`packages/sdk/tests/http.test.ts`), resilience (`packages/sdk/tests/http.test.ts`), resilience (`packages/sdk/tests/resources/images.test.ts`), auth/session (`packages/sdk/src/http.ts`), resilience (`packages/sdk/src/http.ts`), resilience (`packages/sdk/src/types.ts`), auth/session (`packages/sdk/src/client.ts`)
- 設定名: API_KEY, LINE_CHANNEL_ACCESS_TOKEN, LINE_CHANNEL_SECRET, LINE_LOGIN_CHANNEL_ID, LINE_LOGIN_CHANNEL_SECRET, WORKER_URL, LIFF_URL, STRIPE_WEBHOOK_SECRET, ADMIN_ORIGIN, ADMIN_ALLOW_CROSS_SITE, X_HARNESS_URL, NEXT_PUBLIC_API_URL, LINE_HARNESS_API_URL, LINE_HARNESS_API_KEY, LINE_HARNESS_ACCOUNT_ID, LINE_CHANNEL_SECRET, LINE_CHANNEL_ACCESS_TOKEN, API_KEY, NEXT_PUBLIC_API_URL, LINE_HARNESS_API_URL（値は収集していない）
- deploy、migration、外部送信、課金はHuman Approval Gate対象。
