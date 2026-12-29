# bloodgram development plan

Status: `v1.1.0` released; active development on Blood 0.0.26. Legend: `[x]` done, `[~]` in progress, `[ ]` pending.

## Done

- [x] Pinned Bot API 10.5 schema and deterministic generator: 38 enums, 395 structs, 37 unions, 194 method parameter structs, 193 typed `Bot` wrappers.
- [x] Typed errors/token utilities, HTTP transport on `pkg/http`, multipart uploads, downloads, retries/backoff, `DefaultBotProperties`.
- [x] Bot convenience helpers (text/media/polls/contacts/dice/chats/members/callbacks/webhooks/long text).
- [x] Dispatcher: typed handlers, `Handled`/`Skip`/`Stop`, middleware, FSM load/apply, auto-answer callbacks, workflow data, `Dispatcher.merge` and nested `Router` composition (`Router.include`, `Router.to_dispatcher`, `Dispatcher.include_router`).
- [x] Filters: commands, text, chat type, update kind, callback/inline, state, scenes, chat member transitions, chat/user ids, custom predicates and combinators.
- [x] FSM: `FsmStorage` contract, `MemoryStorage`, `SqliteStorage`, strategies, typed `FsmContext` helpers, scenes/wizard history.
- [x] Polling, webhook handler and `WebhookApp` + `WebhookRouter` with secret validation.
- [x] Formatting and utilities: HTML/MarkdownV2 escape/parse/unparse, entity builders, UTF-16 helpers, split/truncate, keyboards, media groups, callbacks, deep links, WebApp/Login Widget HMAC, `parse_command`.
- [x] Offline test helpers, four examples, CI pinned to Blood 0.0.25 at the 1.0/1.1 release baseline, now upgraded to Blood 0.0.26 with cache pruning.
- [x] Documentation suite: README, getting started, API guide, cookbook, testing guide, design notes, roadmap, plan, changelog, security policy, devlog.
- [x] Expanded cookbook production webhook deployment guide (stateless WebhookRouter with nested Router, persistent SQLite/Redis FSM, reverse proxy TLS configs, systemd unit, secret rotation, status codes and staging checks).

## Done on main (unreleased after 1.1.0)

- [x] Optional Redis FSM storage (RESP2 codec, `RedisLink`/`RedisTcp`, `RedisFsmStorage`).
- [x] SQLite FSM schema versioning/migration and `SqliteStorageTtl` sliding TTL.
- [x] Dispatcher error handlers (`ErrorHandler`, `Dispatcher.on_error`) with recovery/propagation tests.
- [x] Payment/game Bot helpers and deterministic property corpus tests (UTF-16, HTML escape/parse, callback codec); fixed `split_text` surrogate progress.
- [x] Nested router composition: named `Router` with full handler registration API, ordered snapshot inclusion of handlers/middleware/error handlers/auto-answer flags, `Router.to_dispatcher`, `Dispatcher.include_router` preserving `fsm_strategy`, and 5 dispatch tests.
- [x] Parser/formatter fuzz hardening: deterministic extended corpora for HTML/MarkdownV2 escape/parse and unparse/parse coverage, malformed input tables, UTF-16 entity spans, multipart boundary/conflict/filename/MIME edge cases and callback/parse_command corpora (20 tests); fixed HTML attribute escaping, MarkdownV2 adjacent-span merging and multipart boundary collisions.
- [x] Inline/WebApp/prepared-message Bot helpers (`answer_web_app_query_of`, `answer_inline_query_results`, `save_prepared_inline_message_of`, `save_prepared_keyboard_button_of`, `send_chat_join_request_web_app_of`, `answer_chat_join_request_query_of`) and Stars/gift/paid-media/invoice-link helpers (`send_gift_to_user`, `send_gift_to_chat`, `gift_premium_subscription_to`, `refund_star_payment_of`, `get_star_transactions_of`, `send_paid_media_of`, `create_invoice_link_of` with `InvoiceLinkSpec`) with pre-flight validation (`BotError.InvalidInput`) and 8 stub-based tests.
- [x] Merged PR #3 audit fixes (20 bugs, 37 regression tests), PR #4 follow-ups (chat boost context, HTML5 numeric entities, `is_file_param` + upload regression test) and PR #5-#8 documentation corrections.
- [x] Integrated agent/gram into main; merged suite: **287 tests** passing on Blood 0.0.25.
- [x] EventContext coverage audit: table-driven test over all 29 Update payload kinds + `Other` and variants; fixed direct-messages topic thread fallback and synthesized business-connection chat (288 tests).
- [x] Generated surface audit: generator tests over pinned schema verify all 194 method structs, field mappings, attachments, wrappers, catalog returns and defaults across all methods; runtime stub tests cover new 10.5 method families, multi-file uploads and default overrides; regeneration verified deterministic (293 tests).
- [x] Transport/multipart/retry hardening: 10 deterministic property/edge tests for multipart boundary selection (70-char truncation fix), JSON-escape conflict detection and build rejection, large payloads and injection corpora, retry arithmetic (zero-base guard), strict response/error envelope validation and webhook secret/status ordering (constant-time secret check); fixed five real bugs (303 tests).
- [x] End-to-end integration tests: Memory, SQLite+WebhookApp and Redis nested-router flows covering scene FSM transitions, middleware, multi-action handlers, static callback auto-answer, error recovery and persisted state across stateless requests (306 tests).
- [x] Rich/widget/profile batch: validated rich messages and rich/message drafts, interactive widgets (`WidgetOptions`/`SharedWidgetOptions`, query answers, message/shared data edits), bot name/description/short-description and command listing/deletion, and chat/default menu button helpers; 7 tests (338 tests).
- [x] New Bot API 10.5 surface batch: validated business account helpers, gift/Stars listing and conversion/transfer helpers with typed `GiftQueryOptions`/`ChatGiftQueryOptions`, checklist send/edit with structural validation, managed-bot token/access helpers and chat/user verification/emoji status helpers; 6 tests (331 tests).
- [x] Media/file/sticker batch: validated existing URL/location helpers (URLs/captions/coordinates), added `send_venue_to`, `send_live_photo_of`, file helpers (`get_file_info_of`, `download_by_id`, `download_by_id_to`), complete sticker/sticker-set helper family and `bloodgram.util` sticker validation constants with 9 tests (325 tests).
- [x] Administration/forum batch: moderation (`restrict_member_of`, `set_chat_permissions_of`, `promote_member_of`, extended ban/unban/pin helpers), bulk message ops (`delete_messages_of`, `copy_messages_to`, `forward_messages_to`), caption/reply-markup/media edits, invite/subscription link and join request helpers, full forum topic helper family, plus `bloodgram.util` permission/admin-rights presets and topic icon constants with validation and 10 tests (316 tests).

## In progress

- [x] Merged PR #11 audit fixes (HTML/MarkdownV2/unparse, SQLite/Redis FSM, RESP/dispatcher fixes; 365 tests) and PR #12 README BloodPkg badge.
- [x] Upgraded pinned toolchain to Blood 0.0.26 (`workspace.blood`, `package.lock`, CI setup-blood pin), added direct `http` dependency to `examples/package.blood`, verified deterministic generators, check/test/lint/build and echo smoke.

- [x] Reviewed and merged PR #9 (auto-answer duplicate fix) and PR #10 (HTML span spoiler + tg-time support) with English comments; merged suite 319 tests, CI green.
- [x] Bounded concurrency batch: optional `Bot.download_many_by_id` via `std.tasks.all_n` with cloned Bot snapshots, input-order results, first-error cancellation, pre-flight validation; PoolTasks and Tasks.Deterministic tests (378 tests).
- [x] Rate limiting batch: fixed-window `bloodgram.util.RateLimiter` service, thread-safe `MemoryRateLimiter`, rule/decision structs, user/chat/pair key helpers and `check_rate_limit` Clock helper with `std.sys.Clock.Test` boundary tests and PoolTasks concurrency test; documented Dispatcher middleware service-capture constraint (382 tests).
- [x] Deterministic audit batch: seeded 300-step fixed-window throttle oracle, generated nested attachment extraction checks, repeated concurrent download order checks and exhaustive story active-period boundaries (386 tests).
- [~] Agent/gram batches ready for lead review: story/profile uploads, remaining 10.5 helpers, bounded concurrent downloads, keyed rate limiting and deterministic audits (386 tests).

## Pending (post-1.1 backlog)

- [x] Nested routers beyond `Dispatcher.merge` (`Router` tree with ordered inclusion, middleware/error propagation) done on main.
- [x] Extra Bot helpers for payments/games, inline/WebApp flows, prepared messages and Stars/gifts/paid media/invoice links with validation done on main.
- [x] Property corpus tests for UTF-16/HTML/callbacks and full parser/formatter/multipart fuzz hardening done on main.
- [x] Bug-hunt audit fixes from PR #3 and follow-ups from PR #4 merged.
- [x] Nested story/profile uploads and remaining 10.5 helpers: generator maps `InputStoryContentPhoto/Video` and `InputProfilePhotoStatic/Animated` file fields to `InputFileUnion`, extracts nested union `.File` attachments for `PostStory`/`EditStory`/`SetMyProfilePhoto`/`SetBusinessAccountProfilePhoto` and regenerates deterministically; added validated story (`post/edit/repost/delete`), ephemeral (send via `sendMessage.ephemeral_message_parameters`, edit text/caption/media/markup, delete), guest query, suggested post approve/decline, scoped commands, default admin rights and profile photo helpers (374 tests).
- Schema finding: pinned Bot API 10.5 has no dedicated `sendEphemeralMessage` method; ephemeral sends go through `sendMessage` with `ephemeral_message_parameters`.
- Remaining gaps: nested `attach://` strings in other generated unions/types (`InputMedia*`, `InputSticker`, paid media) still use plain `str` fields; cleanup/refactor of those would require a broader generator/type migration. Dispatcher `fn` middleware cannot access `RateLimiter`/`Clock` services, so throttling is applied at effectful call sites around dispatch.
- [x] Expanded cookbook examples for production webhook deployment.

## Gate for every batch

1. `blood check`
2. `blood test` (all tests green)
3. `blood lint --format=compact` (no warnings/errors)
4. `blood build bloodgram.examples.echo.main -o .tmp_build.exe` and remove binary
5. Update `CHANGELOG.md` (Unreleased or version section), docs and `docs/DEVLOG.md`
6. Commit and push; CI green