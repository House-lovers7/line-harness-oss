<!-- generated-by: scripts/generate_engineering_docs.py -->
# line-harness — Engineering Handbook / Start Here

> 生成日: 2026-07-16 / 対象: `line-harness` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## 60分で把握する

1. コンセプト: LINE Harness
2. classification: `project` / stack: TypeScript ^5.7.0, Next.js ^15.1.0, React ^19.0.0, Tailwind CSS ^4.0.0, Hono ^4.6.0
3. install: `pnpm install --frozen-lockfile`
4. run/check: `npm run dev  # wrangler dev`, `npm run start  # next start`, `npm run build  # pnpm -r build`, `npm run typecheck  # tsc --noEmit`, `npm run test  # vitest run`
5. entrypoint: `scripts/benchmark-create-database.ts`, `scripts/check-migrations.ts`, `scripts/release/update-manifest.ts`, `scripts/release/build-bundle.ts`, `apps/worker/scripts/inject-version.ts`, `apps/worker/src/client/main.ts`, `apps/worker/src/client/event-booking/main.tsx`, `apps/worker/src/client/salon-booking/main.tsx`

## 実装スナップショット

| 項目 | 現在値 | 最初に読むpath |
|---|---:|---|
| package/component | 23 | `.` |
| API | 7 | `apps/worker/src/routes/meet-callback.ts` |
| entity | 71 | `packages/db/schema.sql` |
| screen/entry UI | 50 | `apps/web/src/app/page.tsx` |
| test files | 100 | `vitest.config.ts` |

## 最初に確認する既存の正典候補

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

既存ADR、OpenAPI、schema、運用runbookがある場合は、下記generated docsより先に読む。

## 引継ぎblocking / partial

| Priority | Requirement | 状態・理由 | Evidence |
|---|---|---|---|
| P1 | `migration_readme_drift` | partial: READMEから 56 migrationを確認できない。適用順と必須性をschema正典で確認。 | `packages/db/migrations/012_alt_text.sql` |

## 読む順番

1. [One Pager](./00_one_pager.md)
2. [技術スタック比較](./01_stack_comparison.md)
3. [アーキテクチャ・システム構成](./02_architecture.md)
4. [ADR](./03_adrs/ADR-0001-current-implementation-baseline.md)
5. [API定義](./04_api.md)
6. [データモデル・ER図](./05_data_model.md)
7. [非機能要件・SLO/SLI](./05_nfr_slo.md)
8. [画面設計](./06_screen_design.md)
9. [P50/P90見積り](./06_estimation.md)
10. [実装トレーサビリティ](./07_traceability.md)
11. [学習・保守ロードマップ](./08_learning_roadmap.md)

## 使い方

- generated docsは実装発見用handbook。既存ADR、OpenAPI、schema、runbookがある場合は既存正典を優先する。
- path・数・versionは静的検出した事実。目的やpath由来の責務は `[中]` の推定を含む。
- production、external console、secret値、migration適用状態は未確認。
