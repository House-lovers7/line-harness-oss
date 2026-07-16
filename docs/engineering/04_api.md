<!-- generated-by: scripts/generate_engineering_docs.py -->
# line-harness — API定義書

> 生成日: 2026-07-16 / 対象: `line-harness` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## 正典とこの文書の関係

> [高] API契約の正典は `docs/wiki/20-API-Reference.md`。以下の自動検出台帳は実装探索と差分発見の補助であり、別の契約正典として扱わない。

- 正典から抽出: 134 method/path
- 実装から静的検出: 7 method/path
- 正典のみ: `POST /webhook`, `GET /docs`, `GET /openapi.json`, `POST /api/affiliates/click`, `GET /t/{linkId}`, `GET /POST`, `POST /api/integrations/stripe/webhook`, `POST /api/webhooks/incoming/{id}/receive`, `POST /api/forms/{id}/submit`, `GET /api/forms/{id}`, `GET /api/friends`, `GET /api/friends/count`, `GET /api/friends/{id}`, `POST /api/friends/{id}/tags`, `DELETE /api/friends/{id}/tags/{tagId}`, `PUT /api/friends/{id}/metadata`, `POST /api/friends/{id}/messages`, `POST /api/friends/{id}/rich-menu`, `DELETE /api/friends/{id}/rich-menu`, `GET /api/friends/{id}/score`, `POST /api/friends/{id}/score`, `GET /api/friends/{friendId}/reminders`, `GET /api/tags`, `POST /api/tags`, `DELETE /api/tags/{id}`, `GET /api/scenarios`, `GET /api/scenarios/{id}`, `POST /api/scenarios`, `PUT /api/scenarios/{id}`, `DELETE /api/scenarios/{id}`, `POST /api/scenarios/{id}/steps`, `PUT /api/scenarios/{id}/steps/{stepId}`, `DELETE /api/scenarios/{id}/steps/{stepId}`, `POST /api/scenarios/{id}/enroll/{friendId}`, `GET /api/broadcasts`, `GET /api/broadcasts/{id}`, `POST /api/broadcasts`, `PUT /api/broadcasts/{id}`, `DELETE /api/broadcasts/{id}`, `POST /api/broadcasts/{id}/send`, `POST /api/broadcasts/{id}/send-segment`, `GET /api/rich-menus`, `POST /api/rich-menus`, `DELETE /api/rich-menus/{id}`, `POST /api/rich-menus/{id}/default`, `POST /api/rich-menus/{id}/image`, `GET /api/tracked-links`, `GET /api/tracked-links/{id}`, `POST /api/tracked-links`, `DELETE /api/tracked-links/{id}`, `GET /api/forms`, `POST /api/forms`, `PUT /api/forms/{id}`, `DELETE /api/forms/{id}`, `GET /api/forms/{id}/submissions`, `GET /api/reminders`, `GET /api/reminders/{id}`, `POST /api/reminders`, `PUT /api/reminders/{id}`, `DELETE /api/reminders/{id}`, `POST /api/reminders/{id}/steps`, `DELETE /api/reminders/{reminderId}/steps/{stepId}`, `POST /api/reminders/{id}/enroll/{friendId}`, `DELETE /api/friend-reminders/{id}`, `GET /api/scoring-rules`, `GET /api/scoring-rules/{id}`, `POST /api/scoring-rules`, `PUT /api/scoring-rules/{id}`, `DELETE /api/scoring-rules/{id}`, `GET /api/automations`, `GET /api/automations/{id}`, `POST /api/automations`, `PUT /api/automations/{id}`, `DELETE /api/automations/{id}`, `GET /api/automations/{id}/logs`, `GET /api/webhooks/incoming`, `POST /api/webhooks/incoming`, `PUT /api/webhooks/incoming/{id}`, `DELETE /api/webhooks/incoming/{id}`, `GET /api/webhooks/outgoing`, `POST /api/webhooks/outgoing`, `PUT /api/webhooks/outgoing/{id}`, `DELETE /api/webhooks/outgoing/{id}`, `GET /api/notifications`, `GET /api/notifications/rules`, `GET /api/notifications/rules/{id}`, `POST /api/notifications/rules`, `PUT /api/notifications/rules/{id}`, `DELETE /api/notifications/rules/{id}`, `GET /api/chats`, `GET /api/chats/{id}`, `POST /api/chats`, `PUT /api/chats/{id}`, `POST /api/chats/{id}/send`, `GET /api/operators`, `POST /api/operators`, `PUT /api/operators/{id}`, `DELETE /api/operators/{id}`, `GET /api/conversions/points`, `POST /api/conversions/points`, `DELETE /api/conversions/points/{id}`, `POST /api/conversions/track`, `GET /api/conversions/events`, `GET /api/conversions/report`, `GET /api/affiliates`, `GET /api/affiliates/{id}`, `POST /api/affiliates`, `PUT /api/affiliates/{id}`, `DELETE /api/affiliates/{id}`, `GET /api/affiliates/{id}/report`, `GET /api/affiliates-report`, `GET /api/users`, `GET /api/users/{id}`, `POST /api/users`, `PUT /api/users/{id}`, `DELETE /api/users/{id}`, `POST /api/users/{id}/link`, `GET /api/users/{id}/accounts`, `POST /api/users/match`, `GET /api/line-accounts`, `GET /api/line-accounts/{id}`, `POST /api/line-accounts`, `PUT /api/line-accounts/{id}`, `DELETE /api/line-accounts/{id}`, `GET /api/accounts/{id}/health`, `GET /api/accounts/migrations`, `GET /api/accounts/migrations/{migrationId}`, `POST /api/accounts/{id}/migrate`, `GET /api/templates`, `GET /api/templates/{id}`, `POST /api/templates`, `PUT /api/templates/{id}`, `DELETE /api/templates/{id}`, `GET /api/integrations/stripe/events`
- 実装検出のみ: `POST /api/meet-callback`, `GET /history`, `GET /manifest`, `POST /start`, `GET /status/{id}`, `GET /stream/{id}`, `GET /version`
- 差分がある場合は、正典を先に読み、route登録・mount/prefix・動的生成を確認してから更新する。


## Public interface inventory

- CLI/script: CLI script未検出
- entrypoint: `scripts/benchmark-create-database.ts`, `scripts/check-migrations.ts`, `scripts/release/update-manifest.ts`, `scripts/release/build-bundle.ts`, `apps/worker/scripts/inject-version.ts`, `apps/worker/src/client/main.ts`, `apps/worker/src/client/event-booking/main.tsx`, `apps/worker/src/client/salon-booking/main.tsx`, `apps/worker/src/client/affiliate/main.tsx`, `apps/liff/src/main.tsx`
- HTTP endpoints: 7

## 検出したAPI

| Method | Path | Purpose signal | Auth signal | Input signal | Response status signal | Implementation |
|---|---|---|---|---|---|---|
| `POST` | `/api/meet-callback` | POST meet-callback | 未確認 | なし/未確認 | 400, 404, 100 | `apps/worker/src/routes/meet-callback.ts` |
| `GET` | `/history` | GET history | 未確認 | なし/未確認 | handler return型を要確認 | `apps/worker/src/routes/admin-update.ts` |
| `GET` | `/manifest` | GET manifest | 未確認 | なし/未確認 | 502 | `apps/worker/src/routes/admin-version.ts` |
| `POST` | `/start` | POST start | 未確認 | なし/未確認 | 500, 409, 200, 202 | `apps/worker/src/routes/admin-update.ts` |
| `GET` | `/status/{id}` | GET status | 未確認 | なし/未確認 | 404 | `apps/worker/src/routes/admin-update.ts` |
| `GET` | `/stream/{id}` | GET stream | 未確認 | なし/未確認 | 800 | `apps/worker/src/routes/admin-update.ts` |
| `GET` | `/version` | GET version | 未確認 | なし/未確認 | handler return型を要確認 | `apps/worker/src/routes/admin-version.ts` |

## API所有境界

- `apps/worker/src/routes`

## 実装から確認できた追加契約

- `apps/worker/src/routes/meet-callback.ts`: request上限=await c.req.json<{

## CLI契約

- argparse/commander等のsubcommand・exit-code契約は静的検出できず。

## 変更時の実務チェック

- caller: apps/web/src/app/page.tsx, apps/web/src/app/pools/page.tsx, apps/web/src/app/broadcasts/page.tsx, apps/web/src/app/conversions/page.tsx, apps/web/src/app/friend-add-settings/page.tsx, apps/web/src/app/booking/bookings/page.tsx, apps/web/src/app/booking/menus/page.tsx, apps/web/src/app/booking/menus/staff/page.tsx, apps/web/src/app/booking/staff/page.tsx, apps/web/src/app/booking/staff/shifts/page.tsx
- schema: route内inline validationだけでなく共有schema・型・OpenAPIの有無を確認する。
- auth: `未確認` のendpointは公開を意味しない。middleware、gateway、provider側設定も確認する。
- error: 表中にstatus signalがないhandlerは、成功/入力/権限/依存障害の契約をtestで固定する。
- write: POST/PUT/PATCH/DELETEは冪等性、重複retry、監査ログ、rollbackを確認する。

## 未確認

- 動的に登録されるroute、gateway rewrite、provider callback、production側rate limit。
- request/responseの完全なfield定義は、表の実装pathと共有schemaを正典として確認する。
