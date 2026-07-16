<!-- generated-by: scripts/generate_engineering_docs.py -->
# line-harness — 画面設計書

> 生成日: 2026-07-16 / 対象: `line-harness` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## 画面・入口一覧

| Route / Screen | Component | 目的（pathから推定） | 実装interaction | 必須状態 | 実装根拠 |
|---|---|---|---|---|---|
| `/` | `DashboardPage` | トップ/入口 | button | default, error/permission要確認 | `apps/web/src/app/page.tsx` |
| `/pools` | `PoolsPage` | pools | form, button, input | initial, validation, submitting, success/error | `apps/web/src/app/pools/page.tsx` |
| `/broadcasts` | `BroadcastsPage` | broadcasts | button, navigation | default, error/permission要確認 | `apps/web/src/app/broadcasts/page.tsx` |
| `/conversions` | `ConversionsPage` | conversions | form, button, input | initial, validation, submitting, success/error | `apps/web/src/app/conversions/page.tsx` |
| `/friend-add-settings` | `FriendAddSettingsPage` | friend / add / settings | button, navigation | default, error/permission要確認 | `apps/web/src/app/friend-add-settings/page.tsx` |
| `/booking/bookings` | `BookingsPage` | booking / bookings | button, input | initial, validation, submitting, success/error | `apps/web/src/app/booking/bookings/page.tsx` |
| `/booking/menus` | `MenusPage` | booking / menus | button, input | initial, validation, submitting, success/error | `apps/web/src/app/booking/menus/page.tsx` |
| `/booking/menus/staff` | `MenuStaffMatrix` | booking / menus / staff | button, input, navigation | initial, validation, submitting, success/error | `apps/web/src/app/booking/menus/staff/page.tsx` |
| `/booking/staff` | `BookingStaffPage` | booking / staff | button, input | initial, validation, submitting, success/error | `apps/web/src/app/booking/staff/page.tsx` |
| `/booking/staff/shifts` | `StaffShiftsPage` | booking / staff / shifts | button, input, navigation | initial, validation, submitting, success/error | `apps/web/src/app/booking/staff/shifts/page.tsx` |
| `/health` | `HealthPage` | health | form, button | initial, validation, submitting, success/error | `apps/web/src/app/health/page.tsx` |
| `/rich-menus` | `RichMenusListPage` | rich / menus | button | default, error/permission要確認 | `apps/web/src/app/rich-menus/page.tsx` |
| `/rich-menus/edit` | `RichMenuEditPage` | rich / menus / edit | button, input, navigation | initial, validation, submitting, success/error | `apps/web/src/app/rich-menus/edit/page.tsx` |
| `/rich-menus/new` | `NewRichMenuPage` | rich / menus / new | form, button, input, navigation | initial, validation, submitting, success/error | `apps/web/src/app/rich-menus/new/page.tsx` |
| `/emergency` | `EmergencyPage` | emergency | button | default, error/permission要確認 | `apps/web/src/app/emergency/page.tsx` |
| `/updates` | `UpdatesPage` | updates | button, data access | loading, empty, error, success | `apps/web/src/app/updates/page.tsx` |
| `/accounts` | `AccountsPage` | accounts | form, button, input | initial, validation, submitting, success/error | `apps/web/src/app/accounts/page.tsx` |
| `/users` | `UsersPage` | users | button | default, error/permission要確認 | `apps/web/src/app/users/page.tsx` |
| `/scenarios` | `ScenariosPage` | scenarios | button, navigation | default, error/permission要確認 | `apps/web/src/app/scenarios/page.tsx` |
| `/scenarios/detail` | `ScenarioDetailPage` | scenarios / detail | navigation | default, error/permission要確認 | `apps/web/src/app/scenarios/detail/page.tsx` |
| `/inflow-links` | `InflowLinksPage` | inflow / links | button | default, error/permission要確認 | `apps/web/src/app/inflow-links/page.tsx` |
| `/inflow-links/detail` | `InflowLinkDetailPage` | inflow / links / detail | navigation | default, error/permission要確認 | `apps/web/src/app/inflow-links/detail/page.tsx` |
| `/affiliates` | `AffiliatesPage` | affiliates | button, input | initial, validation, submitting, success/error | `apps/web/src/app/affiliates/page.tsx` |
| `/scoring` | `ScoringPage` | scoring | button, input | initial, validation, submitting, success/error | `apps/web/src/app/scoring/page.tsx` |
| `/templates` | `TemplatesPage` | templates | button, input | initial, validation, submitting, success/error | `apps/web/src/app/templates/page.tsx` |
| `/chats` | `ChatsPage` | chats | button, input | initial, validation, submitting, success/error | `apps/web/src/app/chats/page.tsx` |
| `/automations` | `AutomationsPage` | automations | button, input | initial, validation, submitting, success/error | `apps/web/src/app/automations/page.tsx` |
| `/staff` | `StaffPage` | staff | form, button, input | initial, validation, submitting, success/error | `apps/web/src/app/staff/page.tsx` |
| `/auto-replies` | `AutoRepliesPage` | auto / replies | button | default, error/permission要確認 | `apps/web/src/app/auto-replies/page.tsx` |
| `/friends` | `FriendsPage` | friends | form, button, input | initial, validation, submitting, success/error | `apps/web/src/app/friends/page.tsx` |
| `/events` | `EventsListPage` | events | 表示/操作は実装参照 | default, error/permission要確認 | `apps/web/src/app/events/page.tsx` |
| `/events/bookings` | `EventBookingsPage` | events / bookings | button, navigation | default, error/permission要確認 | `apps/web/src/app/events/bookings/page.tsx` |
| `/events/edit` | `EditEventPage` | events / edit | navigation | default, error/permission要確認 | `apps/web/src/app/events/edit/page.tsx` |
| `/events/new` | `NewEventPage` | events / new | 表示/操作は実装参照 | default, error/permission要確認 | `apps/web/src/app/events/new/page.tsx` |
| `/form-submissions` | `FormSubmissionsPage` | form / submissions | form, button | initial, validation, submitting, success/error | `apps/web/src/app/form-submissions/page.tsx` |
| `/webhooks` | `WebhooksPage` | webhooks | form, button, input | initial, validation, submitting, success/error | `apps/web/src/app/webhooks/page.tsx` |
| `/affiliate-offers` | `AffiliateOffersRedirectPage` | affiliate / offers | navigation | default, error/permission要確認 | `apps/web/src/app/affiliate-offers/page.tsx` |
| `/notifications` | `InboxPage` | notifications | 表示/操作は実装参照 | default, error/permission要確認 | `apps/web/src/app/notifications/page.tsx` |
| `/duplicates` | `DuplicatesPage` | duplicates | button | default, error/permission要確認 | `apps/web/src/app/duplicates/page.tsx` |
| `/login` | `LoginPage` | login | form, button, data access, input, navigation | loading, empty, error, success, initial, validation, submitting, success/error | `apps/web/src/app/login/page.tsx` |
| `/reminders` | `RemindersPage` | reminders | button, input | initial, validation, submitting, success/error | `apps/web/src/app/reminders/page.tsx` |
| `BookingHistory` | `BookingHistory` | BookingHistory | button | default, error/permission要確認 | `apps/worker/src/client/salon-booking/pages/BookingHistory.tsx` |
| `Booking` | `Booking` | Booking | button | default, error/permission要確認 | `apps/worker/src/client/salon-booking/pages/Booking.tsx` |
| `BookingHistory` | `BookingHistory` | BookingHistory | button | default, error/permission要確認 | `apps/liff/src/pages/BookingHistory.tsx` |
| `Booking` | `Booking` | Booking | button | default, error/permission要確認 | `apps/liff/src/pages/Booking.tsx` |
| `Event` | `Event` | Event | button | default, error/permission要確認 | `apps/liff/src/pages/Event.tsx` |
| `EventDone` | `EventDone` | EventDone | 表示/操作は実装参照 | default, error/permission要確認 | `apps/liff/src/pages/EventDone.tsx` |
| `EventConfirm` | `EventConfirm` | EventConfirm | button | default, error/permission要確認 | `apps/liff/src/pages/EventConfirm.tsx` |
| `EventBookings` | `EventBookings` | EventBookings | button | default, error/permission要確認 | `apps/liff/src/pages/EventBookings.tsx` |
| `Affiliate` | `Affiliate` | Affiliate | button, data access, input | loading, empty, error, success, initial, validation, submitting, success/error | `apps/liff/src/pages/Affiliate.tsx` |

## 基本導線

```mermaid
flowchart LR
    Entry["利用者入口"]
    Entry --> Screen_1["/\nDashboardPage"]
    Entry --> Screen_2__pools["/pools\nPoolsPage"]
    Entry --> Screen_3__broadcasts["/broadcasts\nBroadcastsPage"]
    Entry --> Screen_4__conversions["/conversions\nConversionsPage"]
    Entry --> Screen_5__friend_add_settings["/friend-add-settings\nFriendAddSettingsPage"]
    Entry --> Screen_6__booking_bookings["/booking/bookings\nBookingsPage"]
    Entry --> Screen_7__booking_menus["/booking/menus\nMenusPage"]
    Entry --> Screen_8__booking_menus_staff["/booking/menus/staff\nMenuStaffMatrix"]
    Entry --> Screen_9__booking_staff["/booking/staff\nBookingStaffPage"]
    Entry --> Screen_10__booking_staff_shifts["/booking/staff/shifts\nStaffShiftsPage"]
    Entry --> Screen_11__health["/health\nHealthPage"]
    Entry --> Screen_12__rich_menus["/rich-menus\nRichMenusListPage"]
    Entry --> Screen_13__rich_menus_edit["/rich-menus/edit\nRichMenuEditPage"]
    Entry --> Screen_14__rich_menus_new["/rich-menus/new\nNewRichMenuPage"]
```

## 変更時の実務チェック

- API候補: `apps/worker/src/routes/meet-callback.ts`, `apps/worker/src/routes/admin-update.ts`, `apps/worker/src/routes/admin-version.ts`
- schema候補: `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/035_rich_menu_groups.sql`, `packages/db/migrations/019_pool_accounts.sql`, `packages/db/migrations/001_round2.sql`, `packages/db/migrations/024_form_opens.sql`, `packages/db/migrations/013_broadcast_insights.sql`, `packages/db/migrations/007_forms.sql`
- 認証/認可、loading、empty、validation、依存障害、permission状態を実装とtestで確認する。
- responsive/accessibilityの対象viewportと操作方法はproject固有の利用者・platformに合わせる。
