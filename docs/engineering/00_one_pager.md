<!-- generated-by: scripts/generate_engineering_docs.py -->
# line-harness — One Pager / オンボーディング概要

> 生成日: 2026-07-16 / 対象: `line-harness` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## コンセプト

LINE Harness

## 誰の何を解くか

- 対象領域: 未分類 / 要確認
- 想定利用者: 実装・既存資料から未特定
- 価値仮説: 実装証拠を増やして具体化する必要がある。

## 現在地

| 項目 | 観測結果 |
|---|---|
| 技術スタック | TypeScript, Next.js, React, Tailwind CSS, Hono |
| API | 7 endpoint signal |
| データモデル | 71 unique entity signal |
| 画面 | 50 route/screen signal |
| 実行基盤 | Cloudflare Workers (`packages/plugin-template/wrangler.toml`), Cloudflare Workers (`apps/worker/wrangler.toml`), Cloudflare Workers (`apps/liff/wrangler.toml`) |
| package / module | 23 component signal |
| tests | 100 file signal |

## ソースマップ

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

## 最初に使うコマンド

| 目的 | Command |
|---|---|
| `dev` | `npm run dev  # wrangler dev` |
| `start` | `npm run start  # next start` |
| `build` | `npm run build  # pnpm -r build` |
| `typecheck` | `npm run typecheck  # tsc --noEmit` |
| `test` | `npm run test  # vitest run` |

## 変更箇所の入口

| 変更対象 | 最初に読むpath | 同時に確認するもの |
|---|---|---|
| 画面・導線 | `apps/web/src/app/page.tsx` | 関連API、認可、loading/error状態 |
| API・業務処理 | `apps/worker/src/routes/meet-callback.ts` | request/response schema、呼出元、外部依存 |
| データモデル | `packages/db/schema.sql` | migration、制約、seed、API型 |
| 実行・配備 | `packages/plugin-template/wrangler.toml` | 環境変数、service依存、rollback |
| 回帰検査 | `vitest.config.ts` | 変更対象に近いtestと全体check |

## 引継ぎ時の未解決ギャップ

| Priority | Requirement | 状態・理由 | Evidence |
|---|---|---|---|
| P1 | `migration_readme_drift` | partial: READMEから 56 migrationを確認できない。適用順と必須性をschema正典で確認。 | `packages/db/migrations/012_alt_text.sql` |

## スコープ境界

- [高] productionの稼働、外部provider設定、secret値は未確認。
- [高] API・DB・画面が未検出の場合は推測せず、実装入口の追加を課題として残す。
- [中] 初回変更前に `07_traceability.md` の根拠と未確認事項を確認する。
