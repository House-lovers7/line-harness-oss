<!-- generated-by: scripts/generate_engineering_docs.py -->
# line-harness — データモデル・ER図

> 生成日: 2026-07-16 / 対象: `line-harness` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## ER / データフロー

```mermaid
erDiagram
    friends {
        TEXT id
        TEXT line_user_id
        TEXT display_name
        TEXT picture_url
        TEXT status_message
        INTEGER is_following
        TEXT user_id
        TEXT ig_igsid
    }
    tags {
        TEXT id
        TEXT name
        TEXT color
        TEXT created_at
    }
    friend_tags {
        TEXT friend_id
        TEXT tag_id
        TEXT assigned_at
    }
    scenarios {
        TEXT id
        TEXT name
        TEXT description
        TEXT trigger_type
        TEXT trigger_tag_id
        INTEGER is_active
        TEXT delivery_mode
        TEXT created_at
    }
    scenario_steps {
        TEXT id
        TEXT scenario_id
        INTEGER step_order
        INTEGER delay_minutes
        TEXT message_type
        TEXT message_content
        INTEGER offset_days
        INTEGER offset_minutes
    }
    friend_scenarios {
        TEXT id
        TEXT friend_id
        TEXT scenario_id
        INTEGER current_step_order
        TEXT status
        TEXT started_at
        TEXT next_delivery_at
        TEXT updated_at
    }
    broadcasts {
        TEXT id
        TEXT title
        TEXT message_type
        TEXT message_content
        TEXT target_type
        TEXT target_tag_id
        TEXT status
        TEXT scheduled_at
    }
    account_settings {
        TEXT id
        TEXT line_account_id
        TEXT key
        TEXT value
        TEXT created_at
        TEXT updated_at
    }
    broadcast_insights {
        TEXT id
        TEXT broadcast_id
        INTEGER delivered
        INTEGER unique_impression
        INTEGER unique_click
        INTEGER unique_media_played
        REAL open_rate
        REAL click_rate
    }
    messages_log {
        TEXT id
        TEXT friend_id
        TEXT direction
        TEXT message_type
        TEXT content
        TEXT broadcast_id
        TEXT scenario_step_id
        TEXT template_id_at_send
    }
    auto_replies {
        TEXT id
        TEXT keyword
        TEXT match_type
        TEXT response_type
        TEXT response_content
        TEXT template_id
        TEXT line_account_id
        INTEGER is_active
    }
    admin_users {
        TEXT id
        TEXT email
        TEXT password_hash
        TEXT created_at
    }
    users {
        TEXT id
        TEXT email
        TEXT phone
        TEXT external_id
        TEXT display_name
        TEXT created_at
        TEXT updated_at
    }
    line_accounts {
        TEXT id
        TEXT channel_id
        TEXT name
        TEXT channel_access_token
        TEXT channel_secret
        INTEGER is_active
        TEXT country
        TEXT role
    }
    conversion_points {
        TEXT id
        TEXT name
        TEXT event_type
        REAL value
        TEXT created_at
    }
    conversion_events {
        TEXT id
        TEXT conversion_point_id
        TEXT friend_id
        TEXT user_id
        TEXT affiliate_code
        TEXT metadata
        TEXT affiliate_id
        TEXT attributed_ref_code
    }
    affiliates {
        TEXT id
        TEXT name
        TEXT code
        REAL commission_rate
        INTEGER is_active
        TEXT friend_id
        TEXT created_at
    }
    affiliate_offers {
        TEXT id
        TEXT name
        TEXT description
        INTEGER reward_amount
        TEXT line_account_id
        TEXT tag_id
        TEXT scenario_id
        INTEGER is_active
    }
    affiliate_links {
        TEXT id
        TEXT affiliate_id
        TEXT ref_code
        TEXT label
        TEXT line_account_id
        TEXT offer_id
        INTEGER is_active
        TEXT created_at
    }
    affiliate_clicks {
        TEXT id
        TEXT affiliate_id
        TEXT url
        TEXT ip_address
        TEXT created_at
    }
    incoming_webhooks {
        TEXT id
        TEXT name
        TEXT source_type
        TEXT secret
        INTEGER is_active
        TEXT created_at
        TEXT updated_at
    }
    outgoing_webhooks {
        TEXT id
        TEXT name
        TEXT url
        TEXT event_types
        TEXT secret
        INTEGER is_active
        TEXT created_at
        TEXT updated_at
    }
    google_calendar_connections {
        TEXT id
        TEXT calendar_id
        TEXT access_token
        TEXT refresh_token
        TEXT api_key
        TEXT auth_type
        INTEGER is_active
        TEXT created_at
    }
    calendar_bookings {
        TEXT id
        TEXT connection_id
        TEXT friend_id
        TEXT event_id
        TEXT title
        TEXT start_at
        TEXT end_at
        TEXT status
    }
    reminders {
        TEXT id
        TEXT name
        TEXT description
        INTEGER is_active
        TEXT created_at
        TEXT updated_at
    }
    reminder_steps {
        TEXT id
        TEXT reminder_id
        INTEGER offset_minutes
        TEXT message_type
        TEXT message_content
        TEXT created_at
    }
    friend_reminders {
        TEXT id
        TEXT friend_id
        TEXT reminder_id
        TEXT target_date
        TEXT status
        TEXT created_at
        TEXT updated_at
    }
    friend_reminder_deliveries {
        TEXT id
        TEXT friend_reminder_id
        TEXT reminder_step_id
        TEXT delivered_at
    }
    scoring_rules {
        TEXT id
        TEXT name
        TEXT event_type
        INTEGER score_value
        INTEGER is_active
        TEXT created_at
        TEXT updated_at
    }
    friend_scores {
        TEXT id
        TEXT friend_id
        TEXT scoring_rule_id
        INTEGER score_change
        TEXT reason
        TEXT created_at
    }
    templates {
        TEXT id
        TEXT name
        TEXT category
        TEXT message_type
        TEXT message_content
        TEXT created_at
        TEXT updated_at
    }
    operators {
        TEXT id
        TEXT name
        TEXT email
        TEXT role
        INTEGER is_active
        TEXT created_at
        TEXT updated_at
    }
    chats {
        TEXT id
        TEXT friend_id
        TEXT operator_id
        TEXT status
        TEXT notes
        TEXT last_message_at
        TEXT created_at
        TEXT updated_at
    }
    notification_rules {
        TEXT id
        TEXT name
        TEXT event_type
        TEXT conditions
        TEXT channels
        INTEGER is_active
        TEXT created_at
        TEXT updated_at
    }
    notifications {
        TEXT id
        TEXT rule_id
        TEXT event_type
        TEXT title
        TEXT body
        TEXT channel
        TEXT status
        TEXT metadata
    }
    stripe_events {
        TEXT id
        TEXT stripe_event_id
        TEXT event_type
        TEXT friend_id
        REAL amount
        TEXT currency
        TEXT metadata
        TEXT processed_at
    }
    account_health_logs {
        TEXT id
        TEXT line_account_id
        INTEGER error_code
        INTEGER error_count
        TEXT check_period
        TEXT risk_level
        TEXT created_at
    }
    account_migrations {
        TEXT id
        TEXT from_account_id
        TEXT to_account_id
        TEXT status
        INTEGER migrated_count
        INTEGER total_count
        TEXT created_at
        TEXT completed_at
    }
    automations {
        TEXT id
        TEXT name
        TEXT description
        TEXT event_type
        TEXT conditions
        TEXT actions
        INTEGER is_active
        INTEGER priority
    }
    automation_logs {
        TEXT id
        TEXT automation_id
        TEXT friend_id
        TEXT event_data
        TEXT actions_result
        TEXT status
        TEXT created_at
    }
    ad_platforms {
        TEXT id
        TEXT name
        TEXT display_name
        TEXT config
        INTEGER is_active
        TEXT created_at
        TEXT updated_at
    }
    ad_conversion_logs {
        TEXT id
        TEXT ad_platform_id
        TEXT friend_id
        TEXT conversion_point_id
        TEXT event_name
        TEXT click_id
        TEXT click_id_type
        TEXT status
    }
    staff_members {
        TEXT id
        TEXT name
        TEXT email
        TEXT role
        TEXT api_key
        INTEGER is_active
        TEXT created_at
        TEXT updated_at
    }
    message_templates {
        TEXT id
        TEXT name
        TEXT message_type
        TEXT message_content
        TEXT created_at
        TEXT updated_at
    }
    pool_accounts {
        TEXT id
        TEXT pool_id
        TEXT line_account_id
        INTEGER is_active
        TEXT created_at
    }
    menus {
        TEXT id
        TEXT line_account_id
        TEXT name
        TEXT category_label
        TEXT description
        INTEGER duration_minutes
        INTEGER buffer_after_minutes
        INTEGER base_price
    }
    staff {
        TEXT id
        TEXT line_account_id
        TEXT name
        TEXT display_name
        TEXT role
        TEXT profile_image_url
        TEXT bio
        INTEGER sort_order
    }
    staff_menus {
        TEXT staff_id
        TEXT menu_id
        INTEGER is_offered
        INTEGER override_duration_minutes
        INTEGER override_price
    }
    staff_shifts {
        TEXT id
        TEXT staff_id
        TEXT work_date
        TEXT start_time
        TEXT end_time
        TEXT created_at
        TEXT updated_at
    }
    bookings {
        TEXT id
        TEXT line_account_id
        TEXT friend_id
        TEXT staff_id
        TEXT menu_id
        TEXT starts_at
        TEXT ends_at
        TEXT block_ends_at
    }
    booking_idempotency_keys {
        TEXT key
        TEXT line_account_id
        TEXT friend_id
        INTEGER response_status
        TEXT response_body
        TEXT created_at
        TEXT expires_at
    }
    booking_reminders {
        TEXT id
        TEXT booking_id
        TEXT kind
        TEXT scheduled_at
        TEXT sent_at
        TEXT status
        INTEGER retry_count
        TEXT last_error
    }
    rich_menu_groups {
        TEXT id
        TEXT account_id
        TEXT name
        TEXT chat_bar_text
        TEXT size
        TEXT default_page_id
        INTEGER is_default_for_all
        TEXT status
    }
    rich_menu_pages {
        TEXT id
        TEXT group_id
        INTEGER order_index
        TEXT name
        TEXT alias_id
        TEXT line_richmenu_id
        TEXT image_r2_key
        TEXT image_content_type
    }
    rich_menu_areas {
        TEXT id
        TEXT page_id
        INTEGER bounds_x
        INTEGER bounds_y
        INTEGER bounds_width
        INTEGER bounds_height
        TEXT action_type
        TEXT action_data
    }
    entry_routes {
        TEXT id
        TEXT ref_code
        TEXT name
        TEXT tag_id
        TEXT scenario_id
        TEXT redirect_url
        INTEGER is_active
        TEXT created_at
    }
    event_booking_idempotency_keys {
        TEXT key
        TEXT line_account_id
        TEXT friend_id
        INTEGER response_status
        TEXT response_body
        TEXT created_at
        TEXT expires_at
    }
    event_booking_reminders {
        TEXT id
        TEXT booking_id
        TEXT kind
        TEXT scheduled_at
        TEXT sent_at
        TEXT status
        INTEGER retry_count
        TEXT last_error
    }
    event_bookings {
        TEXT id
        TEXT line_account_id
        TEXT event_id
        TEXT slot_id
        TEXT friend_id
        TEXT status
        TEXT customer_note
        TEXT internal_note
    }
    event_slots {
        TEXT id
        TEXT event_id
        TEXT starts_at
        TEXT ends_at
        INTEGER capacity
        INTEGER is_active
        INTEGER sort_order
        TEXT deleted_at
    }
    events {
        TEXT id
        TEXT line_account_id
        TEXT name
        TEXT venue_name
        TEXT venue_url
        TEXT image_url
        TEXT description
        INTEGER description_centered
    }
    form_opens {
        TEXT id
        TEXT form_id
        TEXT friend_id
        TEXT friend_name
        TEXT opened_at
    }
    form_submissions {
        TEXT id
        TEXT form_id
        TEXT friend_id
        TEXT data
        TEXT created_at
    }
    forms {
        TEXT id
        TEXT name
        TEXT description
        TEXT fields
        TEXT on_submit_tag_id
        TEXT on_submit_scenario_id
        INTEGER save_to_metadata
        INTEGER is_active
    }
    link_clicks {
        TEXT id
        TEXT tracked_link_id
        TEXT friend_id
        TEXT clicked_at
    }
    ref_tracking {
        TEXT id
        TEXT ref_code
        TEXT friend_id
        TEXT entry_route_id
        TEXT source_url
        TEXT created_at
    }
    tracked_links {
        TEXT id
        TEXT name
        TEXT original_url
        TEXT tag_id
        TEXT scenario_id
        INTEGER is_active
        INTEGER click_count
        TEXT created_at
    }
    traffic_pools {
        TEXT id
        TEXT slug
        TEXT name
        TEXT active_account_id
        INTEGER is_active
        TEXT created_at
        TEXT updated_at
    }
    update_history {
        TEXT id
        INTEGER started_at
        INTEGER completed_at
        TEXT from_version
        TEXT to_version
        TEXT status
        TEXT snapshot_worker_url
        TEXT snapshot_admin_deployment
    }
    broadcasts_new {
        TEXT id
        TEXT title
        TEXT message_type
        TEXT message_content
        TEXT target_type
        TEXT target_tag_id
        TEXT status
        TEXT scheduled_at
    }
    friend_scenarios_new {
        TEXT id
        TEXT friend_id
        TEXT scenario_id
        INTEGER current_step_order
        TEXT status
        TEXT started_at
        TEXT next_delivery_at
        TEXT updated_at
    }
    friend_tags }o--|| friends : "references"
    friend_tags }o--|| tags : "references"
    scenarios }o--|| tags : "references"
    scenario_steps }o--|| scenarios : "references"
    scenario_steps }o--|| templates : "references"
    scenario_steps }o--|| tags : "references"
    friend_scenarios }o--|| friends : "references"
    friend_scenarios }o--|| scenarios : "references"
    broadcasts }o--|| tags : "references"
    broadcast_insights }o--|| broadcasts : "references"
    messages_log }o--|| friends : "references"
    messages_log }o--|| broadcasts : "references"
    messages_log }o--|| scenario_steps : "references"
    auto_replies }o--|| templates : "references"
    conversion_events }o--|| conversion_points : "references"
    conversion_events }o--|| friends : "references"
    conversion_events }o--|| affiliates : "references"
    affiliates }o--|| friends : "references"
    affiliate_offers }o--|| line_accounts : "references"
    affiliate_offers }o--|| tags : "references"
    affiliate_offers }o--|| scenarios : "references"
    affiliate_links }o--|| affiliates : "references"
    affiliate_links }o--|| line_accounts : "references"
    affiliate_links }o--|| affiliate_offers : "references"
    affiliate_clicks }o--|| affiliates : "references"
    calendar_bookings }o--|| google_calendar_connections : "references"
    calendar_bookings }o--|| friends : "references"
    reminder_steps }o--|| reminders : "references"
    friend_reminders }o--|| friends : "references"
    friend_reminders }o--|| reminders : "references"
    friend_reminder_deliveries }o--|| friend_reminders : "references"
    friend_reminder_deliveries }o--|| reminder_steps : "references"
    friend_scores }o--|| friends : "references"
    friend_scores }o--|| scoring_rules : "references"
    chats }o--|| friends : "references"
    chats }o--|| operators : "references"
    notifications }o--|| notification_rules : "references"
    stripe_events }o--|| friends : "references"
    automation_logs }o--|| automations : "references"
    automation_logs }o--|| friends : "references"
    pool_accounts }o--|| traffic_pools : "references"
    pool_accounts }o--|| line_accounts : "references"
    menus }o--|| line_accounts : "references"
    menus }o--|| tags : "references"
    staff }o--|| line_accounts : "references"
    staff_menus }o--|| staff : "references"
    staff_menus }o--|| menus : "references"
    staff_shifts }o--|| staff : "references"
    bookings }o--|| line_accounts : "references"
    bookings }o--|| friends : "references"
    bookings }o--|| staff : "references"
    bookings }o--|| menus : "references"
    booking_reminders }o--|| bookings : "references"
    rich_menu_groups }o--|| line_accounts : "references"
    rich_menu_pages }o--|| rich_menu_groups : "references"
    rich_menu_areas }o--|| rich_menu_pages : "references"
    affiliate_clicks }o--|| affiliates : "references"
    affiliate_links }o--|| affiliates : "references"
    affiliate_links }o--|| line_accounts : "references"
    affiliate_links }o--|| affiliate_offers : "references"
    affiliate_offers }o--|| line_accounts : "references"
    affiliate_offers }o--|| tags : "references"
    affiliate_offers }o--|| scenarios : "references"
    affiliates }o--|| friends : "references"
    auto_replies }o--|| templates : "references"
    automation_logs }o--|| automations : "references"
    automation_logs }o--|| friends : "references"
    booking_reminders }o--|| bookings : "references"
    bookings }o--|| line_accounts : "references"
    bookings }o--|| friends : "references"
    bookings }o--|| staff : "references"
    bookings }o--|| menus : "references"
    broadcast_insights }o--|| broadcasts : "references"
    broadcasts }o--|| tags : "references"
    calendar_bookings }o--|| google_calendar_connections : "references"
    calendar_bookings }o--|| friends : "references"
    chats }o--|| friends : "references"
    chats }o--|| operators : "references"
    conversion_events }o--|| conversion_points : "references"
    conversion_events }o--|| friends : "references"
    conversion_events }o--|| affiliates : "references"
    entry_routes }o--|| tags : "references"
    entry_routes }o--|| scenarios : "references"
    entry_routes }o--|| traffic_pools : "references"
    entry_routes }o--|| message_templates : "references"
    event_booking_reminders }o--|| event_bookings : "references"
    event_bookings }o--|| line_accounts : "references"
    event_bookings }o--|| events : "references"
    event_bookings }o--|| event_slots : "references"
    event_bookings }o--|| friends : "references"
    event_slots }o--|| events : "references"
    events }o--|| line_accounts : "references"
    form_submissions }o--|| forms : "references"
    form_submissions }o--|| friends : "references"
    forms }o--|| tags : "references"
    forms }o--|| scenarios : "references"
    friend_reminder_deliveries }o--|| friend_reminders : "references"
    friend_reminder_deliveries }o--|| reminder_steps : "references"
    friend_reminders }o--|| friends : "references"
    friend_reminders }o--|| reminders : "references"
    friend_scenarios }o--|| friends : "references"
    friend_scenarios }o--|| scenarios : "references"
    friend_scores }o--|| friends : "references"
    friend_scores }o--|| scoring_rules : "references"
    friend_tags }o--|| friends : "references"
    friend_tags }o--|| tags : "references"
    friends }o--|| line_accounts : "references"
    friends }o--|| tracked_links : "references"
    link_clicks }o--|| tracked_links : "references"
    link_clicks }o--|| friends : "references"
    menus }o--|| line_accounts : "references"
    menus }o--|| tags : "references"
    messages_log }o--|| friends : "references"
    messages_log }o--|| broadcasts : "references"
    messages_log }o--|| scenario_steps : "references"
    notifications }o--|| notification_rules : "references"
    pool_accounts }o--|| traffic_pools : "references"
    pool_accounts }o--|| line_accounts : "references"
    ref_tracking }o--|| friends : "references"
    ref_tracking }o--|| entry_routes : "references"
    reminder_steps }o--|| reminders : "references"
    rich_menu_areas }o--|| rich_menu_pages : "references"
    rich_menu_groups }o--|| line_accounts : "references"
    rich_menu_pages }o--|| rich_menu_groups : "references"
    scenario_steps }o--|| scenarios : "references"
    scenario_steps }o--|| templates : "references"
    scenario_steps }o--|| tags : "references"
    scenarios }o--|| tags : "references"
    staff }o--|| line_accounts : "references"
    staff_menus }o--|| staff : "references"
    staff_menus }o--|| menus : "references"
    staff_shifts }o--|| staff : "references"
    stripe_events }o--|| friends : "references"
    tracked_links }o--|| tags : "references"
    tracked_links }o--|| scenarios : "references"
    tracked_links }o--|| message_templates : "references"
    tracked_links }o--|| line_accounts : "references"
    traffic_pools }o--|| line_accounts : "references"
    rich_menu_groups }o--|| line_accounts : "references"
    rich_menu_pages }o--|| rich_menu_groups : "references"
    rich_menu_areas }o--|| rich_menu_pages : "references"
    pool_accounts }o--|| traffic_pools : "references"
    pool_accounts }o--|| line_accounts : "references"
    conversion_events }o--|| conversion_points : "references"
    conversion_events }o--|| friends : "references"
    affiliate_clicks }o--|| affiliates : "references"
    broadcast_insights }o--|| broadcasts : "references"
    forms }o--|| tags : "references"
    forms }o--|| scenarios : "references"
    form_submissions }o--|| forms : "references"
    form_submissions }o--|| friends : "references"
    broadcasts_new }o--|| tags : "references"
    affiliate_links }o--|| affiliates : "references"
    affiliate_links }o--|| line_accounts : "references"
    events }o--|| line_accounts : "references"
    event_slots }o--|| events : "references"
    event_bookings }o--|| line_accounts : "references"
    event_bookings }o--|| events : "references"
    event_bookings }o--|| event_slots : "references"
    event_bookings }o--|| friends : "references"
    event_booking_reminders }o--|| event_bookings : "references"
    traffic_pools }o--|| line_accounts : "references"
    calendar_bookings }o--|| google_calendar_connections : "references"
    calendar_bookings }o--|| friends : "references"
    reminder_steps }o--|| reminders : "references"
    friend_reminders }o--|| friends : "references"
    friend_reminders }o--|| reminders : "references"
    friend_reminder_deliveries }o--|| friend_reminders : "references"
    friend_reminder_deliveries }o--|| reminder_steps : "references"
    friend_scores }o--|| friends : "references"
    friend_scores }o--|| scoring_rules : "references"
    chats }o--|| friends : "references"
    chats }o--|| operators : "references"
    notifications }o--|| notification_rules : "references"
    stripe_events }o--|| friends : "references"
    automation_logs }o--|| automations : "references"
    automation_logs }o--|| friends : "references"
    friend_scenarios_new }o--|| friends : "references"
    friend_scenarios_new }o--|| scenarios : "references"
    menus }o--|| line_accounts : "references"
    staff }o--|| line_accounts : "references"
    staff_menus }o--|| staff : "references"
    staff_menus }o--|| menus : "references"
    staff_shifts }o--|| staff : "references"
    bookings }o--|| line_accounts : "references"
    bookings }o--|| friends : "references"
    bookings }o--|| staff : "references"
    bookings }o--|| menus : "references"
    booking_reminders }o--|| bookings : "references"
    affiliate_offers }o--|| line_accounts : "references"
    affiliate_offers }o--|| tags : "references"
    affiliate_offers }o--|| scenarios : "references"
    tracked_links }o--|| tags : "references"
    tracked_links }o--|| scenarios : "references"
    link_clicks }o--|| tracked_links : "references"
    link_clicks }o--|| friends : "references"
    entry_routes }o--|| tags : "references"
    entry_routes }o--|| scenarios : "references"
    ref_tracking }o--|| friends : "references"
    ref_tracking }o--|| entry_routes : "references"
```

> [中] entity名はschema/migrationから直接検出。属性・関係は誤推測を避けるため、正典schemaで確認できないものを補完していない。

## Entity台帳

| Entity | 検出field | 根拠 | 未確認事項 |
|---|---|---|---|
| `friends` | `id: TEXT`, `line_user_id: TEXT`, `display_name: TEXT`, `picture_url: TEXT`, `status_message: TEXT`, `is_following: INTEGER`, `user_id: TEXT`, `ig_igsid: TEXT`, `score: INTEGER`, `last_ref_code: TEXT`, `last_ref_at: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql` | constraint/retention確認 |
| `tags` | `id: TEXT`, `name: TEXT`, `color: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql` | constraint/retention確認 |
| `friend_tags` | `friend_id: TEXT`, `tag_id: TEXT`, `assigned_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql` | constraint/retention確認 |
| `scenarios` | `id: TEXT`, `name: TEXT`, `description: TEXT`, `trigger_type: TEXT`, `trigger_tag_id: TEXT`, `is_active: INTEGER`, `delivery_mode: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql` | constraint/retention確認 |
| `scenario_steps` | `id: TEXT`, `scenario_id: TEXT`, `step_order: INTEGER`, `delay_minutes: INTEGER`, `message_type: TEXT`, `message_content: TEXT`, `offset_days: INTEGER`, `offset_minutes: INTEGER`, `delivery_time: TEXT`, `template_id: TEXT`, `on_reach_tag_id: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql` | constraint/retention確認 |
| `friend_scenarios` | `id: TEXT`, `friend_id: TEXT`, `scenario_id: TEXT`, `current_step_order: INTEGER`, `status: TEXT`, `started_at: TEXT`, `next_delivery_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql` | constraint/retention確認 |
| `broadcasts` | `id: TEXT`, `title: TEXT`, `message_type: TEXT`, `message_content: TEXT`, `target_type: TEXT`, `target_tag_id: TEXT`, `status: TEXT`, `scheduled_at: TEXT`, `sent_at: TEXT`, `total_count: INTEGER`, `success_count: INTEGER`, `line_request_id: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql` | constraint/retention確認 |
| `account_settings` | `id: TEXT`, `line_account_id: TEXT`, `key: TEXT`, `value: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/025_account_settings.sql` | constraint/retention確認 |
| `broadcast_insights` | `id: TEXT`, `broadcast_id: TEXT`, `delivered: INTEGER`, `unique_impression: INTEGER`, `unique_click: INTEGER`, `unique_media_played: INTEGER`, `open_rate: REAL`, `click_rate: REAL`, `raw_response: TEXT`, `status: TEXT`, `retry_count: INTEGER`, `fetched_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/013_broadcast_insights.sql` | constraint/retention確認 |
| `messages_log` | `id: TEXT`, `friend_id: TEXT`, `direction: TEXT`, `message_type: TEXT`, `content: TEXT`, `broadcast_id: TEXT`, `scenario_step_id: TEXT`, `template_id_at_send: TEXT`, `delivery_type: TEXT`, `source: TEXT`, `line_account_id: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql` | constraint/retention確認 |
| `auto_replies` | `id: TEXT`, `keyword: TEXT`, `match_type: TEXT`, `response_type: TEXT`, `response_content: TEXT`, `template_id: TEXT`, `line_account_id: TEXT`, `is_active: INTEGER`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql` | constraint/retention確認 |
| `admin_users` | `id: TEXT`, `email: TEXT`, `password_hash: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/001_round2.sql` | constraint/retention確認 |
| `users` | `id: TEXT`, `email: TEXT`, `phone: TEXT`, `external_id: TEXT`, `display_name: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/001_round2.sql` | constraint/retention確認 |
| `line_accounts` | `id: TEXT`, `channel_id: TEXT`, `name: TEXT`, `channel_access_token: TEXT`, `channel_secret: TEXT`, `is_active: INTEGER`, `country: TEXT`, `role: TEXT`, `display_order: INTEGER`, `og_site_name: TEXT`, `og_default_image_url: TEXT`, `og_default_description: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/001_round2.sql` | constraint/retention確認 |
| `conversion_points` | `id: TEXT`, `name: TEXT`, `event_type: TEXT`, `value: REAL`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/001_round2.sql` | constraint/retention確認 |
| `conversion_events` | `id: TEXT`, `conversion_point_id: TEXT`, `friend_id: TEXT`, `user_id: TEXT`, `affiliate_code: TEXT`, `metadata: TEXT`, `affiliate_id: TEXT`, `attributed_ref_code: TEXT`, `approval_status: TEXT`, `approved_at: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/001_round2.sql` | constraint/retention確認 |
| `affiliates` | `id: TEXT`, `name: TEXT`, `code: TEXT`, `commission_rate: REAL`, `is_active: INTEGER`, `friend_id: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/001_round2.sql` | constraint/retention確認 |
| `affiliate_offers` | `id: TEXT`, `name: TEXT`, `description: TEXT`, `reward_amount: INTEGER`, `line_account_id: TEXT`, `tag_id: TEXT`, `scenario_id: TEXT`, `is_active: INTEGER`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/047_affiliate_offers.sql` | constraint/retention確認 |
| `affiliate_links` | `id: TEXT`, `affiliate_id: TEXT`, `ref_code: TEXT`, `label: TEXT`, `line_account_id: TEXT`, `offer_id: TEXT`, `is_active: INTEGER`, `created_at: TEXT`, `click_count: INTEGER` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/046_affiliate_links.sql` | constraint/retention確認 |
| `affiliate_clicks` | `id: TEXT`, `affiliate_id: TEXT`, `url: TEXT`, `ip_address: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/001_round2.sql` | constraint/retention確認 |
| `incoming_webhooks` | `id: TEXT`, `name: TEXT`, `source_type: TEXT`, `secret: TEXT`, `is_active: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `outgoing_webhooks` | `id: TEXT`, `name: TEXT`, `url: TEXT`, `event_types: TEXT`, `secret: TEXT`, `is_active: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `google_calendar_connections` | `id: TEXT`, `calendar_id: TEXT`, `access_token: TEXT`, `refresh_token: TEXT`, `api_key: TEXT`, `auth_type: TEXT`, `is_active: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `calendar_bookings` | `id: TEXT`, `connection_id: TEXT`, `friend_id: TEXT`, `event_id: TEXT`, `title: TEXT`, `start_at: TEXT`, `end_at: TEXT`, `status: TEXT`, `metadata: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `reminders` | `id: TEXT`, `name: TEXT`, `description: TEXT`, `is_active: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `reminder_steps` | `id: TEXT`, `reminder_id: TEXT`, `offset_minutes: INTEGER`, `message_type: TEXT`, `message_content: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `friend_reminders` | `id: TEXT`, `friend_id: TEXT`, `reminder_id: TEXT`, `target_date: TEXT`, `status: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `friend_reminder_deliveries` | `id: TEXT`, `friend_reminder_id: TEXT`, `reminder_step_id: TEXT`, `delivered_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `scoring_rules` | `id: TEXT`, `name: TEXT`, `event_type: TEXT`, `score_value: INTEGER`, `is_active: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `friend_scores` | `id: TEXT`, `friend_id: TEXT`, `scoring_rule_id: TEXT`, `score_change: INTEGER`, `reason: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `templates` | `id: TEXT`, `name: TEXT`, `category: TEXT`, `message_type: TEXT`, `message_content: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `operators` | `id: TEXT`, `name: TEXT`, `email: TEXT`, `role: TEXT`, `is_active: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `chats` | `id: TEXT`, `friend_id: TEXT`, `operator_id: TEXT`, `status: TEXT`, `notes: TEXT`, `last_message_at: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `notification_rules` | `id: TEXT`, `name: TEXT`, `event_type: TEXT`, `conditions: TEXT`, `channels: TEXT`, `is_active: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `notifications` | `id: TEXT`, `rule_id: TEXT`, `event_type: TEXT`, `title: TEXT`, `body: TEXT`, `channel: TEXT`, `status: TEXT`, `metadata: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `stripe_events` | `id: TEXT`, `stripe_event_id: TEXT`, `event_type: TEXT`, `friend_id: TEXT`, `amount: REAL`, `currency: TEXT`, `metadata: TEXT`, `processed_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `account_health_logs` | `id: TEXT`, `line_account_id: TEXT`, `error_code: INTEGER`, `error_count: INTEGER`, `check_period: TEXT`, `risk_level: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `account_migrations` | `id: TEXT`, `from_account_id: TEXT`, `to_account_id: TEXT`, `status: TEXT`, `migrated_count: INTEGER`, `total_count: INTEGER`, `created_at: TEXT`, `completed_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `automations` | `id: TEXT`, `name: TEXT`, `description: TEXT`, `event_type: TEXT`, `conditions: TEXT`, `actions: TEXT`, `is_active: INTEGER`, `priority: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `automation_logs` | `id: TEXT`, `automation_id: TEXT`, `friend_id: TEXT`, `event_data: TEXT`, `actions_result: TEXT`, `status: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/002_round3.sql` | constraint/retention確認 |
| `ad_platforms` | `id: TEXT`, `name: TEXT`, `display_name: TEXT`, `config: TEXT`, `is_active: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/010_ad_conversions.sql` | constraint/retention確認 |
| `ad_conversion_logs` | `id: TEXT`, `ad_platform_id: TEXT`, `friend_id: TEXT`, `conversion_point_id: TEXT`, `event_name: TEXT`, `click_id: TEXT`, `click_id_type: TEXT`, `status: TEXT`, `request_body: TEXT`, `response_body: TEXT`, `error_message: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/010_ad_conversions.sql` | constraint/retention確認 |
| `staff_members` | `id: TEXT`, `name: TEXT`, `email: TEXT`, `role: TEXT`, `api_key: TEXT`, `is_active: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/011_staff_members.sql` | constraint/retention確認 |
| `message_templates` | `id: TEXT`, `name: TEXT`, `message_type: TEXT`, `message_content: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/018_message_templates.sql` | constraint/retention確認 |
| `pool_accounts` | `id: TEXT`, `pool_id: TEXT`, `line_account_id: TEXT`, `is_active: INTEGER`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/019_pool_accounts.sql` | constraint/retention確認 |
| `menus` | `id: TEXT`, `line_account_id: TEXT`, `name: TEXT`, `category_label: TEXT`, `description: TEXT`, `duration_minutes: INTEGER`, `buffer_after_minutes: INTEGER`, `base_price: INTEGER`, `sort_order: INTEGER`, `is_active: INTEGER`, `deleted_at: TEXT`, `auto_tag_id: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/036_booking.sql` | constraint/retention確認 |
| `staff` | `id: TEXT`, `line_account_id: TEXT`, `name: TEXT`, `display_name: TEXT`, `role: TEXT`, `profile_image_url: TEXT`, `bio: TEXT`, `sort_order: INTEGER`, `is_designation_optional: INTEGER`, `is_active: INTEGER`, `deleted_at: TEXT`, `created_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/036_booking.sql` | constraint/retention確認 |
| `staff_menus` | `staff_id: TEXT`, `menu_id: TEXT`, `is_offered: INTEGER`, `override_duration_minutes: INTEGER`, `override_price: INTEGER` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/036_booking.sql` | constraint/retention確認 |
| `staff_shifts` | `id: TEXT`, `staff_id: TEXT`, `work_date: TEXT`, `start_time: TEXT`, `end_time: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/036_booking.sql` | constraint/retention確認 |
| `bookings` | `id: TEXT`, `line_account_id: TEXT`, `friend_id: TEXT`, `staff_id: TEXT`, `menu_id: TEXT`, `starts_at: TEXT`, `ends_at: TEXT`, `block_ends_at: TEXT`, `status: TEXT`, `customer_note: TEXT`, `internal_note: TEXT`, `price_at_booking: INTEGER` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/036_booking.sql` | constraint/retention確認 |
| `booking_idempotency_keys` | `key: TEXT`, `line_account_id: TEXT`, `friend_id: TEXT`, `response_status: INTEGER`, `response_body: TEXT`, `created_at: TEXT`, `expires_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/036_booking.sql` | constraint/retention確認 |
| `booking_reminders` | `id: TEXT`, `booking_id: TEXT`, `kind: TEXT`, `scheduled_at: TEXT`, `sent_at: TEXT`, `status: TEXT`, `retry_count: INTEGER`, `last_error: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/036_booking.sql` | constraint/retention確認 |
| `rich_menu_groups` | `id: TEXT`, `account_id: TEXT`, `name: TEXT`, `chat_bar_text: TEXT`, `size: TEXT`, `default_page_id: TEXT`, `is_default_for_all: INTEGER`, `status: TEXT`, `publishing_at: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/035_rich_menu_groups.sql` | constraint/retention確認 |
| `rich_menu_pages` | `id: TEXT`, `group_id: TEXT`, `order_index: INTEGER`, `name: TEXT`, `alias_id: TEXT`, `line_richmenu_id: TEXT`, `image_r2_key: TEXT`, `image_content_type: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/035_rich_menu_groups.sql` | constraint/retention確認 |
| `rich_menu_areas` | `id: TEXT`, `page_id: TEXT`, `bounds_x: INTEGER`, `bounds_y: INTEGER`, `bounds_width: INTEGER`, `bounds_height: INTEGER`, `action_type: TEXT`, `action_data: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/035_rich_menu_groups.sql` | constraint/retention確認 |
| `entry_routes` | `id: TEXT`, `ref_code: TEXT`, `name: TEXT`, `tag_id: TEXT`, `scenario_id: TEXT`, `redirect_url: TEXT`, `is_active: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/003_entry_routes.sql` | constraint/retention確認 |
| `event_booking_idempotency_keys` | `key: TEXT`, `line_account_id: TEXT`, `friend_id: TEXT`, `response_status: INTEGER`, `response_body: TEXT`, `created_at: TEXT`, `expires_at: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/037_event_booking.sql` | constraint/retention確認 |
| `event_booking_reminders` | `id: TEXT`, `booking_id: TEXT`, `kind: TEXT`, `scheduled_at: TEXT`, `sent_at: TEXT`, `status: TEXT`, `retry_count: INTEGER`, `last_error: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/037_event_booking.sql` | constraint/retention確認 |
| `event_bookings` | `id: TEXT`, `line_account_id: TEXT`, `event_id: TEXT`, `slot_id: TEXT`, `friend_id: TEXT`, `status: TEXT`, `customer_note: TEXT`, `internal_note: TEXT`, `requested_at: TEXT`, `decided_at: TEXT`, `decided_by_staff_id: TEXT`, `cancelled_at: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/037_event_booking.sql` | constraint/retention確認 |
| `event_slots` | `id: TEXT`, `event_id: TEXT`, `starts_at: TEXT`, `ends_at: TEXT`, `capacity: INTEGER`, `is_active: INTEGER`, `sort_order: INTEGER`, `deleted_at: TEXT`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/037_event_booking.sql` | constraint/retention確認 |
| `events` | `id: TEXT`, `line_account_id: TEXT`, `name: TEXT`, `venue_name: TEXT`, `venue_url: TEXT`, `image_url: TEXT`, `description: TEXT`, `description_centered: INTEGER`, `max_bookings_per_friend: INTEGER`, `requires_approval: INTEGER`, `cancel_deadline_hours_before: INTEGER`, `reminder_day_before_enabled: INTEGER` | `packages/db/bootstrap.sql`, `packages/db/migrations/037_event_booking.sql` | constraint/retention確認 |
| `form_opens` | `id: TEXT`, `form_id: TEXT`, `friend_id: TEXT`, `friend_name: TEXT`, `opened_at: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/024_form_opens.sql` | constraint/retention確認 |
| `form_submissions` | `id: TEXT`, `form_id: TEXT`, `friend_id: TEXT`, `data: TEXT`, `created_at: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/007_forms.sql` | constraint/retention確認 |
| `forms` | `id: TEXT`, `name: TEXT`, `description: TEXT`, `fields: TEXT`, `on_submit_tag_id: TEXT`, `on_submit_scenario_id: TEXT`, `save_to_metadata: INTEGER`, `is_active: INTEGER`, `submit_count: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/007_forms.sql` | constraint/retention確認 |
| `link_clicks` | `id: TEXT`, `tracked_link_id: TEXT`, `friend_id: TEXT`, `clicked_at: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/006_tracked_links.sql` | constraint/retention確認 |
| `ref_tracking` | `id: TEXT`, `ref_code: TEXT`, `friend_id: TEXT`, `entry_route_id: TEXT`, `source_url: TEXT`, `created_at: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/003_entry_routes.sql` | constraint/retention確認 |
| `tracked_links` | `id: TEXT`, `name: TEXT`, `original_url: TEXT`, `tag_id: TEXT`, `scenario_id: TEXT`, `is_active: INTEGER`, `click_count: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/006_tracked_links.sql` | constraint/retention確認 |
| `traffic_pools` | `id: TEXT`, `slug: TEXT`, `name: TEXT`, `active_account_id: TEXT`, `is_active: INTEGER`, `created_at: TEXT`, `updated_at: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/016_traffic_pools.sql` | constraint/retention確認 |
| `update_history` | `id: TEXT`, `started_at: INTEGER`, `completed_at: INTEGER`, `from_version: TEXT`, `to_version: TEXT`, `status: TEXT`, `snapshot_worker_url: TEXT`, `snapshot_admin_deployment: TEXT`, `snapshot_liff_deployment: TEXT`, `events_jsonl: TEXT`, `error: TEXT`, `rollback_of: TEXT` | `packages/db/bootstrap.sql`, `packages/db/migrations/041_update_history.sql` | constraint/retention確認 |
| `broadcasts_new` | `id: TEXT`, `title: TEXT`, `message_type: TEXT`, `message_content: TEXT`, `target_type: TEXT`, `target_tag_id: TEXT`, `status: TEXT`, `scheduled_at: TEXT`, `sent_at: TEXT`, `total_count: INTEGER`, `success_count: INTEGER`, `created_at: TEXT` | `packages/db/migrations/029_account_management_v2.sql` | constraint/retention確認 |
| `friend_scenarios_new` | `id: TEXT`, `friend_id: TEXT`, `scenario_id: TEXT`, `current_step_order: INTEGER`, `status: TEXT`, `started_at: TEXT`, `next_delivery_at: TEXT`, `updated_at: TEXT` | `packages/db/migrations/027_dedup_delivery.sql` | constraint/retention確認 |

## Relation台帳

- `friend_tags` → `friends` (`packages/db/schema.sql`)
- `friend_tags` → `tags` (`packages/db/schema.sql`)
- `scenarios` → `tags` (`packages/db/schema.sql`)
- `scenario_steps` → `scenarios` (`packages/db/schema.sql`)
- `scenario_steps` → `templates` (`packages/db/schema.sql`)
- `scenario_steps` → `tags` (`packages/db/schema.sql`)
- `friend_scenarios` → `friends` (`packages/db/schema.sql`)
- `friend_scenarios` → `scenarios` (`packages/db/schema.sql`)
- `broadcasts` → `tags` (`packages/db/schema.sql`)
- `broadcast_insights` → `broadcasts` (`packages/db/schema.sql`)
- `messages_log` → `friends` (`packages/db/schema.sql`)
- `messages_log` → `broadcasts` (`packages/db/schema.sql`)
- `messages_log` → `scenario_steps` (`packages/db/schema.sql`)
- `auto_replies` → `templates` (`packages/db/schema.sql`)
- `conversion_events` → `conversion_points` (`packages/db/schema.sql`)
- `conversion_events` → `friends` (`packages/db/schema.sql`)
- `conversion_events` → `affiliates` (`packages/db/schema.sql`)
- `affiliates` → `friends` (`packages/db/schema.sql`)
- `affiliate_offers` → `line_accounts` (`packages/db/schema.sql`)
- `affiliate_offers` → `tags` (`packages/db/schema.sql`)
- `affiliate_offers` → `scenarios` (`packages/db/schema.sql`)
- `affiliate_links` → `affiliates` (`packages/db/schema.sql`)
- `affiliate_links` → `line_accounts` (`packages/db/schema.sql`)
- `affiliate_links` → `affiliate_offers` (`packages/db/schema.sql`)
- `affiliate_clicks` → `affiliates` (`packages/db/schema.sql`)
- `calendar_bookings` → `google_calendar_connections` (`packages/db/schema.sql`)
- `calendar_bookings` → `friends` (`packages/db/schema.sql`)
- `reminder_steps` → `reminders` (`packages/db/schema.sql`)
- `friend_reminders` → `friends` (`packages/db/schema.sql`)
- `friend_reminders` → `reminders` (`packages/db/schema.sql`)
- `friend_reminder_deliveries` → `friend_reminders` (`packages/db/schema.sql`)
- `friend_reminder_deliveries` → `reminder_steps` (`packages/db/schema.sql`)
- `friend_scores` → `friends` (`packages/db/schema.sql`)
- `friend_scores` → `scoring_rules` (`packages/db/schema.sql`)
- `chats` → `friends` (`packages/db/schema.sql`)
- `chats` → `operators` (`packages/db/schema.sql`)
- `notifications` → `notification_rules` (`packages/db/schema.sql`)
- `stripe_events` → `friends` (`packages/db/schema.sql`)
- `automation_logs` → `automations` (`packages/db/schema.sql`)
- `automation_logs` → `friends` (`packages/db/schema.sql`)
- `pool_accounts` → `traffic_pools` (`packages/db/schema.sql`)
- `pool_accounts` → `line_accounts` (`packages/db/schema.sql`)
- `menus` → `line_accounts` (`packages/db/schema.sql`)
- `menus` → `tags` (`packages/db/schema.sql`)
- `staff` → `line_accounts` (`packages/db/schema.sql`)
- `staff_menus` → `staff` (`packages/db/schema.sql`)
- `staff_menus` → `menus` (`packages/db/schema.sql`)
- `staff_shifts` → `staff` (`packages/db/schema.sql`)
- `bookings` → `line_accounts` (`packages/db/schema.sql`)
- `bookings` → `friends` (`packages/db/schema.sql`)
- `bookings` → `staff` (`packages/db/schema.sql`)
- `bookings` → `menus` (`packages/db/schema.sql`)
- `booking_reminders` → `bookings` (`packages/db/schema.sql`)
- `rich_menu_groups` → `line_accounts` (`packages/db/schema.sql`)
- `rich_menu_pages` → `rich_menu_groups` (`packages/db/schema.sql`)
- `rich_menu_areas` → `rich_menu_pages` (`packages/db/schema.sql`)
- `affiliate_clicks` → `affiliates` (`packages/db/bootstrap.sql`)
- `affiliate_links` → `affiliates` (`packages/db/bootstrap.sql`)
- `affiliate_links` → `line_accounts` (`packages/db/bootstrap.sql`)
- `affiliate_links` → `affiliate_offers` (`packages/db/bootstrap.sql`)
- `affiliate_offers` → `line_accounts` (`packages/db/bootstrap.sql`)
- `affiliate_offers` → `tags` (`packages/db/bootstrap.sql`)
- `affiliate_offers` → `scenarios` (`packages/db/bootstrap.sql`)
- `affiliates` → `friends` (`packages/db/bootstrap.sql`)
- `auto_replies` → `templates` (`packages/db/bootstrap.sql`)
- `automation_logs` → `automations` (`packages/db/bootstrap.sql`)
- `automation_logs` → `friends` (`packages/db/bootstrap.sql`)
- `booking_reminders` → `bookings` (`packages/db/bootstrap.sql`)
- `bookings` → `line_accounts` (`packages/db/bootstrap.sql`)
- `bookings` → `friends` (`packages/db/bootstrap.sql`)
- `bookings` → `staff` (`packages/db/bootstrap.sql`)
- `bookings` → `menus` (`packages/db/bootstrap.sql`)
- `broadcast_insights` → `broadcasts` (`packages/db/bootstrap.sql`)
- `broadcasts` → `tags` (`packages/db/bootstrap.sql`)
- `calendar_bookings` → `google_calendar_connections` (`packages/db/bootstrap.sql`)
- `calendar_bookings` → `friends` (`packages/db/bootstrap.sql`)
- `chats` → `friends` (`packages/db/bootstrap.sql`)
- `chats` → `operators` (`packages/db/bootstrap.sql`)
- `conversion_events` → `conversion_points` (`packages/db/bootstrap.sql`)
- `conversion_events` → `friends` (`packages/db/bootstrap.sql`)
- `conversion_events` → `affiliates` (`packages/db/bootstrap.sql`)
- `entry_routes` → `tags` (`packages/db/bootstrap.sql`)
- `entry_routes` → `scenarios` (`packages/db/bootstrap.sql`)
- `entry_routes` → `traffic_pools` (`packages/db/bootstrap.sql`)
- `entry_routes` → `message_templates` (`packages/db/bootstrap.sql`)
- `event_booking_reminders` → `event_bookings` (`packages/db/bootstrap.sql`)
- `event_bookings` → `line_accounts` (`packages/db/bootstrap.sql`)
- `event_bookings` → `events` (`packages/db/bootstrap.sql`)
- `event_bookings` → `event_slots` (`packages/db/bootstrap.sql`)
- `event_bookings` → `friends` (`packages/db/bootstrap.sql`)
- `event_slots` → `events` (`packages/db/bootstrap.sql`)
- `events` → `line_accounts` (`packages/db/bootstrap.sql`)
- `form_submissions` → `forms` (`packages/db/bootstrap.sql`)
- `form_submissions` → `friends` (`packages/db/bootstrap.sql`)
- `forms` → `tags` (`packages/db/bootstrap.sql`)
- `forms` → `scenarios` (`packages/db/bootstrap.sql`)
- `friend_reminder_deliveries` → `friend_reminders` (`packages/db/bootstrap.sql`)
- `friend_reminder_deliveries` → `reminder_steps` (`packages/db/bootstrap.sql`)
- `friend_reminders` → `friends` (`packages/db/bootstrap.sql`)
- `friend_reminders` → `reminders` (`packages/db/bootstrap.sql`)
- `friend_scenarios` → `friends` (`packages/db/bootstrap.sql`)
- `friend_scenarios` → `scenarios` (`packages/db/bootstrap.sql`)
- `friend_scores` → `friends` (`packages/db/bootstrap.sql`)
- `friend_scores` → `scoring_rules` (`packages/db/bootstrap.sql`)
- `friend_tags` → `friends` (`packages/db/bootstrap.sql`)
- `friend_tags` → `tags` (`packages/db/bootstrap.sql`)
- `friends` → `line_accounts` (`packages/db/bootstrap.sql`)
- `friends` → `tracked_links` (`packages/db/bootstrap.sql`)
- `link_clicks` → `tracked_links` (`packages/db/bootstrap.sql`)
- `link_clicks` → `friends` (`packages/db/bootstrap.sql`)
- `menus` → `line_accounts` (`packages/db/bootstrap.sql`)
- `menus` → `tags` (`packages/db/bootstrap.sql`)
- `messages_log` → `friends` (`packages/db/bootstrap.sql`)
- `messages_log` → `broadcasts` (`packages/db/bootstrap.sql`)
- `messages_log` → `scenario_steps` (`packages/db/bootstrap.sql`)
- `notifications` → `notification_rules` (`packages/db/bootstrap.sql`)
- `pool_accounts` → `traffic_pools` (`packages/db/bootstrap.sql`)
- `pool_accounts` → `line_accounts` (`packages/db/bootstrap.sql`)
- `ref_tracking` → `friends` (`packages/db/bootstrap.sql`)
- `ref_tracking` → `entry_routes` (`packages/db/bootstrap.sql`)
- `reminder_steps` → `reminders` (`packages/db/bootstrap.sql`)
- `rich_menu_areas` → `rich_menu_pages` (`packages/db/bootstrap.sql`)
- `rich_menu_groups` → `line_accounts` (`packages/db/bootstrap.sql`)
- `rich_menu_pages` → `rich_menu_groups` (`packages/db/bootstrap.sql`)
- `scenario_steps` → `scenarios` (`packages/db/bootstrap.sql`)
- `scenario_steps` → `templates` (`packages/db/bootstrap.sql`)
- `scenario_steps` → `tags` (`packages/db/bootstrap.sql`)
- `scenarios` → `tags` (`packages/db/bootstrap.sql`)
- `staff` → `line_accounts` (`packages/db/bootstrap.sql`)
- `staff_menus` → `staff` (`packages/db/bootstrap.sql`)
- `staff_menus` → `menus` (`packages/db/bootstrap.sql`)
- `staff_shifts` → `staff` (`packages/db/bootstrap.sql`)
- `stripe_events` → `friends` (`packages/db/bootstrap.sql`)
- `tracked_links` → `tags` (`packages/db/bootstrap.sql`)
- `tracked_links` → `scenarios` (`packages/db/bootstrap.sql`)
- `tracked_links` → `message_templates` (`packages/db/bootstrap.sql`)
- `tracked_links` → `line_accounts` (`packages/db/bootstrap.sql`)
- `traffic_pools` → `line_accounts` (`packages/db/bootstrap.sql`)
- `update_history` → `update_history` (`packages/db/bootstrap.sql`)
- `rich_menu_groups` → `line_accounts` (`packages/db/migrations/035_rich_menu_groups.sql`)
- `rich_menu_pages` → `rich_menu_groups` (`packages/db/migrations/035_rich_menu_groups.sql`)
- `rich_menu_areas` → `rich_menu_pages` (`packages/db/migrations/035_rich_menu_groups.sql`)
- `pool_accounts` → `traffic_pools` (`packages/db/migrations/019_pool_accounts.sql`)
- `pool_accounts` → `line_accounts` (`packages/db/migrations/019_pool_accounts.sql`)
- `conversion_events` → `conversion_points` (`packages/db/migrations/001_round2.sql`)
- `conversion_events` → `friends` (`packages/db/migrations/001_round2.sql`)
- `affiliate_clicks` → `affiliates` (`packages/db/migrations/001_round2.sql`)
- `broadcast_insights` → `broadcasts` (`packages/db/migrations/013_broadcast_insights.sql`)
- `forms` → `tags` (`packages/db/migrations/007_forms.sql`)
- `forms` → `scenarios` (`packages/db/migrations/007_forms.sql`)
- `form_submissions` → `forms` (`packages/db/migrations/007_forms.sql`)
- `form_submissions` → `friends` (`packages/db/migrations/007_forms.sql`)
- `broadcasts_new` → `tags` (`packages/db/migrations/029_account_management_v2.sql`)
- `affiliate_links` → `affiliates` (`packages/db/migrations/046_affiliate_links.sql`)
- `affiliate_links` → `line_accounts` (`packages/db/migrations/046_affiliate_links.sql`)
- `events` → `line_accounts` (`packages/db/migrations/037_event_booking.sql`)
- `event_slots` → `events` (`packages/db/migrations/037_event_booking.sql`)
- `event_bookings` → `line_accounts` (`packages/db/migrations/037_event_booking.sql`)
- `event_bookings` → `events` (`packages/db/migrations/037_event_booking.sql`)
- `event_bookings` → `event_slots` (`packages/db/migrations/037_event_booking.sql`)
- `event_bookings` → `friends` (`packages/db/migrations/037_event_booking.sql`)
- `event_booking_reminders` → `event_bookings` (`packages/db/migrations/037_event_booking.sql`)
- `update_history` → `update_history` (`packages/db/migrations/041_update_history.sql`)
- `traffic_pools` → `line_accounts` (`packages/db/migrations/016_traffic_pools.sql`)
- `calendar_bookings` → `google_calendar_connections` (`packages/db/migrations/002_round3.sql`)
- `calendar_bookings` → `friends` (`packages/db/migrations/002_round3.sql`)
- `reminder_steps` → `reminders` (`packages/db/migrations/002_round3.sql`)
- `friend_reminders` → `friends` (`packages/db/migrations/002_round3.sql`)
- `friend_reminders` → `reminders` (`packages/db/migrations/002_round3.sql`)
- `friend_reminder_deliveries` → `friend_reminders` (`packages/db/migrations/002_round3.sql`)
- `friend_reminder_deliveries` → `reminder_steps` (`packages/db/migrations/002_round3.sql`)
- `friend_scores` → `friends` (`packages/db/migrations/002_round3.sql`)
- `friend_scores` → `scoring_rules` (`packages/db/migrations/002_round3.sql`)
- `chats` → `friends` (`packages/db/migrations/002_round3.sql`)
- `chats` → `operators` (`packages/db/migrations/002_round3.sql`)
- `notifications` → `notification_rules` (`packages/db/migrations/002_round3.sql`)
- `stripe_events` → `friends` (`packages/db/migrations/002_round3.sql`)
- `automation_logs` → `automations` (`packages/db/migrations/002_round3.sql`)
- `automation_logs` → `friends` (`packages/db/migrations/002_round3.sql`)
- `friend_scenarios_new` → `friends` (`packages/db/migrations/027_dedup_delivery.sql`)
- `friend_scenarios_new` → `scenarios` (`packages/db/migrations/027_dedup_delivery.sql`)
- `menus` → `line_accounts` (`packages/db/migrations/036_booking.sql`)
- `staff` → `line_accounts` (`packages/db/migrations/036_booking.sql`)
- `staff_menus` → `staff` (`packages/db/migrations/036_booking.sql`)
- `staff_menus` → `menus` (`packages/db/migrations/036_booking.sql`)
- `staff_shifts` → `staff` (`packages/db/migrations/036_booking.sql`)
- `bookings` → `line_accounts` (`packages/db/migrations/036_booking.sql`)
- `bookings` → `friends` (`packages/db/migrations/036_booking.sql`)
- `bookings` → `staff` (`packages/db/migrations/036_booking.sql`)
- `bookings` → `menus` (`packages/db/migrations/036_booking.sql`)
- `booking_reminders` → `bookings` (`packages/db/migrations/036_booking.sql`)
- `affiliate_offers` → `line_accounts` (`packages/db/migrations/047_affiliate_offers.sql`)
- `affiliate_offers` → `tags` (`packages/db/migrations/047_affiliate_offers.sql`)
- `affiliate_offers` → `scenarios` (`packages/db/migrations/047_affiliate_offers.sql`)
- `tracked_links` → `tags` (`packages/db/migrations/006_tracked_links.sql`)
- `tracked_links` → `scenarios` (`packages/db/migrations/006_tracked_links.sql`)
- `link_clicks` → `tracked_links` (`packages/db/migrations/006_tracked_links.sql`)
- `link_clicks` → `friends` (`packages/db/migrations/006_tracked_links.sql`)
- `entry_routes` → `tags` (`packages/db/migrations/003_entry_routes.sql`)
- `entry_routes` → `scenarios` (`packages/db/migrations/003_entry_routes.sql`)
- `ref_tracking` → `friends` (`packages/db/migrations/003_entry_routes.sql`)
- `ref_tracking` → `entry_routes` (`packages/db/migrations/003_entry_routes.sql`)

## 変更時の実務チェック

- schema/migration正典: `packages/db/schema.sql`, `packages/db/bootstrap.sql`, `packages/db/migrations/035_rich_menu_groups.sql`, `packages/db/migrations/019_pool_accounts.sql`, `packages/db/migrations/001_round2.sql`, `packages/db/migrations/024_form_opens.sql`, `packages/db/migrations/013_broadcast_insights.sql`, `packages/db/migrations/007_forms.sql`, `packages/db/migrations/029_account_management_v2.sql`, `packages/db/migrations/046_affiliate_links.sql`, `packages/db/migrations/025_account_settings.sql`, `packages/db/migrations/011_staff_members.sql`, `packages/db/migrations/037_event_booking.sql`, `packages/db/migrations/041_update_history.sql`, `packages/db/migrations/010_ad_conversions.sql`, `packages/db/migrations/016_traffic_pools.sql`, `packages/db/migrations/002_round3.sql`, `packages/db/migrations/027_dedup_delivery.sql`, `packages/db/migrations/018_message_templates.sql`, `packages/db/migrations/036_booking.sql`, `packages/db/migrations/047_affiliate_offers.sql`, `packages/db/migrations/006_tracked_links.sql`, `packages/db/migrations/003_entry_routes.sql`, `packages/db/migrations/012_alt_text.sql`, `packages/db/migrations/044_forms_og.sql`, `packages/db/migrations/030_dedup_progress.sql`, `packages/db/migrations/032_messages_log_line_account_id.sql`, `packages/db/migrations/031_batch_lock_at.sql`, `packages/db/migrations/033_auto_replies_template_id.sql`, `packages/db/migrations/034_webhook_secret_required.sql`
- API影響: `apps/worker/src/routes/meet-callback.ts`, `apps/worker/src/routes/admin-update.ts`, `apps/worker/src/routes/admin-version.ts`
- tenant/user境界、主キー、一意制約、外部キー、削除方式、seed/fixtureをmigrationと照合する。
- migration/apply前にbackup、forward/backward compatibility、rollback可否をレビューする。
