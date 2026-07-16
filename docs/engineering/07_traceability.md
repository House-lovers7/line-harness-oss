<!-- generated-by: scripts/generate_engineering_docs.py -->
# line-harness — 実装トレーサビリティ

> 生成日: 2026-07-16 / 対象: `line-harness` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## 根拠台帳

| 種別 | Path | 状態 |
|---|---|---|
| manifest | `package.json` | 静的確認済み |
| manifest | `packages/plugin-template/package.json` | 静的確認済み |
| manifest | `packages/mcp-server/package.json` | 静的確認済み |
| manifest | `packages/shared/package.json` | 静的確認済み |
| manifest | `packages/sdk/package.json` | 静的確認済み |
| manifest | `packages/db/package.json` | 静的確認済み |
| manifest | `packages/create-line-harness/package.json` | 静的確認済み |
| manifest | `packages/line-sdk/package.json` | 静的確認済み |
| manifest | `packages/update-engine/package.json` | 静的確認済み |
| manifest | `apps/web/package.json` | 静的確認済み |
| manifest | `apps/worker/package.json` | 静的確認済み |
| manifest | `apps/liff/package.json` | 静的確認済み |
| entrypoint | `scripts/benchmark-create-database.ts` | 静的確認済み |
| entrypoint | `scripts/check-migrations.ts` | 静的確認済み |
| entrypoint | `scripts/release/update-manifest.ts` | 静的確認済み |
| entrypoint | `scripts/release/build-bundle.ts` | 静的確認済み |
| entrypoint | `apps/worker/scripts/inject-version.ts` | 静的確認済み |
| entrypoint | `apps/worker/src/client/main.ts` | 静的確認済み |
| entrypoint | `apps/worker/src/client/event-booking/main.tsx` | 静的確認済み |
| entrypoint | `apps/worker/src/client/salon-booking/main.tsx` | 静的確認済み |
| entrypoint | `apps/worker/src/client/affiliate/main.tsx` | 静的確認済み |
| entrypoint | `apps/liff/src/main.tsx` | 静的確認済み |
| package/source | `package.json` | 静的確認済み |
| package/source | `packages/plugin-template/package.json` | 静的確認済み |
| package/source | `packages/mcp-server/package.json` | 静的確認済み |
| package/source | `packages/shared/package.json` | 静的確認済み |
| package/source | `packages/sdk/package.json` | 静的確認済み |
| package/source | `packages/db/package.json` | 静的確認済み |
| package/source | `packages/create-line-harness/package.json` | 静的確認済み |
| package/source | `packages/line-sdk/package.json` | 静的確認済み |
| package/source | `packages/update-engine/package.json` | 静的確認済み |
| package/source | `apps/web/package.json` | 静的確認済み |
| package/source | `apps/worker/package.json` | 静的確認済み |
| package/source | `apps/liff/package.json` | 静的確認済み |
| package/source | `scripts` | 静的確認済み |
| package/source | `packages/plugin-template` | 静的確認済み |
| package/source | `packages/mcp-server` | 静的確認済み |
| package/source | `packages/shared` | 静的確認済み |
| package/source | `packages/sdk` | 静的確認済み |
| package/source | `packages/db` | 静的確認済み |
| package/source | `packages/create-line-harness` | 静的確認済み |
| package/source | `packages/line-sdk` | 静的確認済み |
| package/source | `packages/update-engine` | 静的確認済み |
| package/source | `apps/web` | 静的確認済み |
| package/source | `apps/worker` | 静的確認済み |
| package/source | `apps/liff` | 静的確認済み |
| API | `apps/worker/src/routes/meet-callback.ts` | 静的確認済み |
| API | `apps/worker/src/routes/admin-update.ts` | 静的確認済み |
| API | `apps/worker/src/routes/admin-version.ts` | 静的確認済み |
| data | `packages/db/schema.sql` | 静的確認済み |
| data | `packages/db/bootstrap.sql` | 静的確認済み |
| data | `packages/db/migrations/035_rich_menu_groups.sql` | 静的確認済み |
| data | `packages/db/migrations/019_pool_accounts.sql` | 静的確認済み |
| data | `packages/db/migrations/001_round2.sql` | 静的確認済み |
| data | `packages/db/migrations/024_form_opens.sql` | 静的確認済み |
| data | `packages/db/migrations/013_broadcast_insights.sql` | 静的確認済み |
| data | `packages/db/migrations/007_forms.sql` | 静的確認済み |
| data | `packages/db/migrations/029_account_management_v2.sql` | 静的確認済み |
| data | `packages/db/migrations/046_affiliate_links.sql` | 静的確認済み |
| data | `packages/db/migrations/025_account_settings.sql` | 静的確認済み |
| data | `packages/db/migrations/011_staff_members.sql` | 静的確認済み |
| data | `packages/db/migrations/037_event_booking.sql` | 静的確認済み |
| data | `packages/db/migrations/041_update_history.sql` | 静的確認済み |
| data | `packages/db/migrations/010_ad_conversions.sql` | 静的確認済み |
| data | `packages/db/migrations/016_traffic_pools.sql` | 静的確認済み |
| data | `packages/db/migrations/002_round3.sql` | 静的確認済み |
| data | `packages/db/migrations/027_dedup_delivery.sql` | 静的確認済み |
| data | `packages/db/migrations/018_message_templates.sql` | 静的確認済み |
| data | `packages/db/migrations/036_booking.sql` | 静的確認済み |
| data | `packages/db/migrations/047_affiliate_offers.sql` | 静的確認済み |
| data | `packages/db/migrations/006_tracked_links.sql` | 静的確認済み |
| data | `packages/db/migrations/003_entry_routes.sql` | 静的確認済み |
| UI | `apps/web/src/app/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/pools/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/broadcasts/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/conversions/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/friend-add-settings/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/booking/bookings/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/booking/menus/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/booking/menus/staff/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/booking/staff/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/booking/staff/shifts/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/health/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/rich-menus/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/rich-menus/edit/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/rich-menus/new/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/emergency/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/updates/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/accounts/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/users/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/scenarios/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/scenarios/detail/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/inflow-links/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/inflow-links/detail/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/affiliates/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/scoring/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/templates/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/chats/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/automations/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/staff/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/auto-replies/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/friends/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/events/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/events/bookings/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/events/edit/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/events/new/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/form-submissions/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/webhooks/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/affiliate-offers/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/notifications/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/duplicates/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/login/page.tsx` | 静的確認済み |
| UI | `apps/web/src/app/reminders/page.tsx` | 静的確認済み |
| UI | `apps/worker/src/client/salon-booking/pages/BookingHistory.tsx` | 静的確認済み |
| UI | `apps/worker/src/client/salon-booking/pages/Booking.tsx` | 静的確認済み |
| UI | `apps/liff/src/pages/BookingHistory.tsx` | 静的確認済み |
| UI | `apps/liff/src/pages/Booking.tsx` | 静的確認済み |
| UI | `apps/liff/src/pages/Event.tsx` | 静的確認済み |
| UI | `apps/liff/src/pages/EventDone.tsx` | 静的確認済み |
| UI | `apps/liff/src/pages/EventConfirm.tsx` | 静的確認済み |
| UI | `apps/liff/src/pages/EventBookings.tsx` | 静的確認済み |
| UI | `apps/liff/src/pages/Affiliate.tsx` | 静的確認済み |
| test | `vitest.config.ts` | 静的確認済み |
| test | `scripts/update-banner-toggle.test.ts` | 静的確認済み |
| test | `scripts/inflow-link-tag-ui.test.ts` | 静的確認済み |
| test | `scripts/check-migrations.test.ts` | 静的確認済み |
| test | `scripts/release/build-bundle.test.ts` | 静的確認済み |
| test | `scripts/release/update-manifest.test.ts` | 静的確認済み |
| test | `packages/sdk/tests/errors.test.ts` | 静的確認済み |
| test | `packages/sdk/tests/http.test.ts` | 静的確認済み |
| test | `packages/sdk/tests/delay.test.ts` | 静的確認済み |
| test | `packages/sdk/tests/workflows.test.ts` | 静的確認済み |
| test | `packages/sdk/tests/resources/broadcasts.test.ts` | 静的確認済み |
| test | `packages/sdk/tests/resources/friends.test.ts` | 静的確認済み |
| test | `packages/sdk/tests/resources/images.test.ts` | 静的確認済み |
| test | `packages/sdk/tests/resources/tags.test.ts` | 静的確認済み |
| test | `packages/sdk/tests/resources/tracked-links.test.ts` | 静的確認済み |
| test | `packages/sdk/tests/resources/scenarios.test.ts` | 静的確認済み |
| test | `packages/sdk/tests/resources/conversations.test.ts` | 静的確認済み |
| test | `packages/db/vitest.config.ts` | 静的確認済み |
| test | `packages/db/migrations/026_delivery_type_test.sql` | 静的確認済み |
| test | `packages/db/test/affiliate-offers.test.ts` | 静的確認済み |
| test | `packages/db/test/affiliate-report.test.ts` | 静的確認済み |
| test | `packages/db/test/048_chats_friend_unique.test.ts` | 静的確認済み |
| test | `packages/db/test/conversion-approval-queue.test.ts` | 静的確認済み |
| test | `packages/db/test/041_update_history.test.ts` | 静的確認済み |
| test | `packages/db/test/046_affiliate_links.test.ts` | 静的確認済み |
| test | `packages/db/test/affiliate-create-random.test.ts` | 静的確認済み |
| test | `packages/db/test/047_affiliate_offers.test.ts` | 静的確認済み |
| test | `packages/db/test/ref-tracking-last-touch.test.ts` | 静的確認済み |
| test | `packages/db/test/bootstrap.test.ts` | 静的確認済み |
| test | `packages/db/test/affiliate-links.test.ts` | 静的確認済み |
| quality/CI | `vitest.config.ts` | 静的確認済み |
| quality/CI | `pnpm-workspace.yaml` | 静的確認済み |
| quality/CI | `packages/plugin-template/tsconfig.json` | 静的確認済み |
| quality/CI | `packages/mcp-server/tsconfig.json` | 静的確認済み |
| quality/CI | `packages/shared/tsconfig.json` | 静的確認済み |
| quality/CI | `packages/sdk/tsconfig.json` | 静的確認済み |
| quality/CI | `packages/db/tsconfig.json` | 静的確認済み |
| quality/CI | `packages/db/vitest.config.ts` | 静的確認済み |
| quality/CI | `packages/create-line-harness/tsconfig.json` | 静的確認済み |
| quality/CI | `packages/create-line-harness/vitest.config.ts` | 静的確認済み |
| quality/CI | `packages/line-sdk/tsconfig.json` | 静的確認済み |
| quality/CI | `packages/update-engine/tsconfig.json` | 静的確認済み |
| quality/CI | `packages/update-engine/vitest.config.ts` | 静的確認済み |
| quality/CI | `.github/workflows/deploy-cloudflare-admin.yml` | 静的確認済み |
| quality/CI | `.github/workflows/release.yml` | 静的確認済み |
| quality/CI | `.github/workflows/worker-ci.yml` | 静的確認済み |
| quality/CI | `.github/workflows/deploy-cloudflare-worker.yml` | 静的確認済み |
| quality/CI | `.github/workflows/deploy-pages.yml` | 静的確認済み |
| quality/CI | `.github/workflows/update-from-upstream.yml` | 静的確認済み |
| quality/CI | `apps/web/tsconfig.json` | 静的確認済み |
| quality/CI | `apps/web/vitest.config.ts` | 静的確認済み |
| quality/CI | `apps/worker/tsconfig.json` | 静的確認済み |
| quality/CI | `apps/worker/vitest.config.ts` | 静的確認済み |
| quality/CI | `apps/worker/src/client/event-booking/tsconfig.json` | 静的確認済み |
| quality/CI | `apps/worker/src/client/salon-booking/tsconfig.json` | 静的確認済み |
| quality/CI | `apps/worker/src/client/affiliate/tsconfig.json` | 静的確認済み |
| quality/CI | `apps/liff/tsconfig.json` | 静的確認済み |
| existing docs | `README.en.md` | 静的確認済み |
| existing docs | `README.es.md` | 静的確認済み |
| existing docs | `README.md` | 静的確認済み |
| existing docs | `README.zh-CN.md` | 静的確認済み |
| existing docs | `README.ko.md` | 静的確認済み |
| existing docs | `docs/CREATE_LINE_HARNESS_SANDBOX.md` | 静的確認済み |
| existing docs | `docs/OSS-SYNC-CHARTER.md` | 静的確認済み |
| existing docs | `docs/OSS-SANDBOX-MERGE-GATE.md` | 静的確認済み |
| existing docs | `docs/FORK_CLOUDFLARE_WORKFLOW.md` | 静的確認済み |
| existing docs | `docs/ADMIN-AUTH.md` | 静的確認済み |
| existing docs | `docs/ad-conversion-spec.md` | 静的確認済み |
| existing docs | `docs/wiki/16-Chat-and-AutoReply.md` | 静的確認済み |
| existing docs | `docs/wiki/22-Operations.md` | 静的確認済み |
| existing docs | `docs/wiki/Broadcasts.md` | 静的確認済み |
| existing docs | `docs/wiki/Architecture.md` | 静的確認済み |
| existing docs | `docs/wiki/Release-Notes.md` | 静的確認済み |
| existing docs | `docs/wiki/09-Rich-Menus.md` | 静的確認済み |
| existing docs | `docs/wiki/19-SDK-Reference.md` | 静的確認済み |
| existing docs | `docs/wiki/15-Webhooks-and-Notifications.md` | 静的確認済み |
| existing docs | `docs/wiki/14-Automation.md` | 静的確認済み |
| existing docs | `docs/wiki/20-API-Reference.md` | 静的確認済み |
| existing docs | `docs/wiki/26-Manual-Update.md` | 静的確認済み |
| existing docs | `docs/wiki/Getting-Started.md` | 静的確認済み |
| existing docs | `docs/wiki/Home.md` | 静的確認済み |
| existing docs | `docs/wiki/11-Forms-and-LIFF.md` | 静的確認済み |
| existing docs | `docs/wiki/Friends.md` | 静的確認済み |
| existing docs | `docs/wiki/21-Deployment.md` | 静的確認済み |
| existing docs | `docs/wiki/24-MCP-Server.md` | 静的確認済み |
| existing docs | `docs/wiki/27-Affiliate-ASP.md` | 静的確認済み |
| existing docs | `docs/wiki/Configuration.md` | 静的確認済み |

## 検出した検証command

- **dev**: `npm run dev  # wrangler dev`
- **start**: `npm run start  # next start`
- **build**: `npm run build  # pnpm -r build`
- **typecheck**: `npm run typecheck  # tsc --noEmit`
- **test**: `npm run test  # vitest run`

## 設定契約（名前のみ）

- `API_KEY` — `.env.example`
- `LINE_CHANNEL_ACCESS_TOKEN` — `.env.example`
- `LINE_CHANNEL_SECRET` — `.env.example`
- `LINE_LOGIN_CHANNEL_ID` — `.env.example`
- `LINE_LOGIN_CHANNEL_SECRET` — `.env.example`
- `WORKER_URL` — `.env.example`
- `LIFF_URL` — `.env.example`
- `STRIPE_WEBHOOK_SECRET` — `.env.example`
- `ADMIN_ORIGIN` — `.env.example`
- `ADMIN_ALLOW_CROSS_SITE` — `.env.example`
- `X_HARNESS_URL` — `.env.example`
- `NEXT_PUBLIC_API_URL` — `.env.example`
- `LINE_HARNESS_API_URL` — `.env.example`
- `LINE_HARNESS_API_KEY` — `.env.example`
- `LINE_HARNESS_ACCOUNT_ID` — `.env.example`
- `LINE_CHANNEL_SECRET` — `docs/.env.example`
- `LINE_CHANNEL_ACCESS_TOKEN` — `docs/.env.example`
- `API_KEY` — `docs/.env.example`
- `NEXT_PUBLIC_API_URL` — `docs/.env.example`
- `LINE_HARNESS_API_URL` — `packages/mcp-server/src/client.ts`
- `LINE_HARNESS_API_KEY` — `packages/mcp-server/src/client.ts`
- `LINE_HARNESS_ACCOUNT_ID` — `packages/mcp-server/src/client.ts`
- `LINE_HARNESS_API_URL` — `packages/mcp-server/src/tools/account-summary.ts`
- `LINE_HARNESS_API_KEY` — `packages/mcp-server/src/tools/account-summary.ts`
- `LINE_HARNESS_API_URL` — `packages/mcp-server/src/tools/manage-message-templates.ts`
- `LINE_HARNESS_API_KEY` — `packages/mcp-server/src/tools/manage-message-templates.ts`
- `LINE_HARNESS_API_URL` — `packages/mcp-server/src/tools/get-friend-detail.ts`
- `LINE_HARNESS_API_KEY` — `packages/mcp-server/src/tools/get-friend-detail.ts`
- `LINE_HARNESS_API_URL` — `packages/mcp-server/src/tools/manage-traffic-pools.ts`
- `LINE_HARNESS_API_KEY` — `packages/mcp-server/src/tools/manage-traffic-pools.ts`
- `LINE_HARNESS_ALLOW_SOURCE_PUBLISH` — `packages/create-line-harness/scripts/guard-source-publish.mjs`
- `HOME` — `packages/create-line-harness/src/index.ts`
- `USERPROFILE` — `packages/create-line-harness/src/index.ts`
- `LINE_HARNESS_REPO_URL` — `packages/create-line-harness/src/steps/clone-repo.ts`
- `HOME` — `packages/create-line-harness/src/steps/clone-repo.ts`
- `USERPROFILE` — `packages/create-line-harness/src/steps/clone-repo.ts`
- `CLOUDFLARE_API_TOKEN` — `packages/create-line-harness/src/steps/ensure-subdomain.ts`
- `CLOUDFLARE_API_TOKEN` — `packages/create-line-harness/src/commands/update.ts`
- `ADMIN_API_KEY` — `packages/create-line-harness/src/commands/update.ts`
- `APP_COMMIT_SHA` — `apps/web/next.config.ts`
- `GITHUB_SHA` — `apps/web/next.config.ts`
- `CF_PAGES_COMMIT_SHA` — `apps/web/next.config.ts`
- `APP_BUILD_TIME` — `apps/web/next.config.ts`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/app/pools/page.tsx`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/app/booking/bookings/page.tsx`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/app/booking/menus/page.tsx`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/app/updates/page.tsx`
- `NEXT_PUBLIC_ADMIN_API_KEY` — `apps/web/src/app/updates/page.tsx`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/app/inflow-links/page.tsx`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/app/inflow-links/detail/page.tsx`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/app/affiliates/page.tsx`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/app/login/page.tsx`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/components/auth-guard.tsx`
- `NEXT_PUBLIC_UPDATE_BANNER_ENABLED` — `apps/web/src/components/update/update-banner.tsx`
- `APP_VERSION` — `apps/web/src/components/layout/sidebar.tsx`
- `APP_COMMIT_SHA` — `apps/web/src/components/layout/sidebar.tsx`
- `APP_BUILD_TIME` — `apps/web/src/components/layout/sidebar.tsx`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/components/layout/sidebar.tsx`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/components/accounts/account-setup-urls.tsx`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/components/events/event-form.tsx`
- `APP_VERSION` — `apps/web/src/hooks/use-update-notification.ts`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/lib/update-client.ts`
- `NEXT_PUBLIC_ADMIN_API_KEY` — `apps/web/src/lib/update-client.ts`
- `NEXT_PUBLIC_API_URL` — `apps/web/src/lib/api.ts`

値、credential、顧客データは収集していない。設定のrequired/optional、format、取得元は各entrypointとruntimeで確認する。

## 既存文書との関係

- `README.en.md`
- `README.es.md`
- `README.md`
- `README.zh-CN.md`
- `README.ko.md`
- `docs/CREATE_LINE_HARNESS_SANDBOX.md`
- `docs/OSS-SYNC-CHARTER.md`
- `docs/OSS-SANDBOX-MERGE-GATE.md`
- `docs/FORK_CLOUDFLARE_WORKFLOW.md`
- `docs/ADMIN-AUTH.md`
- `docs/ad-conversion-spec.md`
- `docs/wiki/16-Chat-and-AutoReply.md`
- `docs/wiki/22-Operations.md`
- `docs/wiki/Broadcasts.md`
- `docs/wiki/Architecture.md`
- `docs/wiki/Release-Notes.md`
- `docs/wiki/09-Rich-Menus.md`
- `docs/wiki/19-SDK-Reference.md`
- `docs/wiki/15-Webhooks-and-Notifications.md`
- `docs/wiki/14-Automation.md`
- `docs/wiki/20-API-Reference.md`
- `docs/wiki/26-Manual-Update.md`
- `docs/wiki/Getting-Started.md`
- `docs/wiki/Home.md`
- `docs/wiki/11-Forms-and-LIFF.md`
- `docs/wiki/Friends.md`
- `docs/wiki/21-Deployment.md`
- `docs/wiki/24-MCP-Server.md`
- `docs/wiki/27-Affiliate-ASP.md`
- `docs/wiki/Configuration.md`
- `docs/wiki/Tags.md`
- `docs/wiki/Scenarios.md`
- `docs/wiki/10-Tracked-Links.md`
- `docs/wiki/23-Claude-Code-Integration.md`
- `docs/wiki/12-Reminders.md`
- `docs/wiki/25-Staff-Management.md`
- `docs/wiki/13-Scoring.md`
- `docs/wiki/17-CV-Tracking-and-Affiliates.md`
- `docs/wiki/18-Multi-Account-and-BAN.md`
- `docs/manual/01-intro.md`

既存ADR・公式schema・運用runbookがある場合はそれらを正典とし、generated docsは発見用索引として扱う。矛盾を見つけたら実装・正式文書・生成器のどれを直すかをreviewで決める。

## 未確認事項

- 動的route/schema/plugin、external gateway、mobile native設定。
- secret manager、provider console、production runtimeの値と適用version。
- migration適用状態、SLO実績、実データ量、owner/on-call。

## 更新ルール

- route/schema/screen/runtime構成を変更した差分では、対応する文書を同時更新する。
- 生成し直す前に手書き文書を正典へ昇格するか、生成対象外へ分離する。
- このディレクトリの `generated-by` marker付きファイルは本スクリプトで再生成できる。
