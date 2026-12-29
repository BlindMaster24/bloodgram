# bloodgram development plan

<<<<<<< HEAD
Status: `v1.1.0` released (Blood 0.0.25, 196 tests); `main` carries unreleased post-1.1 work on Blood 0.0.26 with **428 tests**. Legend: `[x]` done, `[~]` in progress, `[ ]` pending. Test counts in individual batch entries are snapshots from parallel branches at merge time, so they are not monotonic; the current total is 428.
Status: `v1.1.0` released (Blood 0.0.25, 196 tests); `main` carries unreleased post-1.1 work on Blood 0.0.26 with **396 tests**. Legend: `[x]` done, `[~]` in progress, `[ ]` pending. Test counts in individual batch entries are snapshots from parallel branches at merge time, so they are not monotonic; the current total is 386.
Status: `v1.1.0` released (Blood 0.0.25, 196 tests); `main` carries unreleased post-1.1 work on Blood 0.0.26 with **393 tests**. Legend: `[x]` done, `[~]` in progress, `[ ]` pending. Test counts in individual batch entries are snapshots from parallel branches at merge time, so they are not monotonic; the current total is 393.
Status: `v1.1.0` released (Blood 0.0.25, 196 tests); `main` carries unreleased post-1.1 work on Blood 0.0.26 with **391 tests**. Legend: `[x]` done, `[~]` in progress, `[ ]` pending. Test counts in individual batch entries are snapshots from parallel branches at merge time, so they are not monotonic; the current total is 391.
Status: `v1.1.0` released (Blood 0.0.25, 196 tests); `main` carries unreleased post-1.1 work on Blood 0.0.26 with **396 tests**. Legend: `[x]` done, `[~]` in progress, `[ ]` pending. Test counts in individual batch entries are snapshots from parallel branches at merge time, so they are not monotonic; the current total is 396.
Status: `v1.1.0` released (Blood 0.0.25, 196 tests); `main` carries unreleased post-1.1 work on Blood 0.0.26 with **609 tests**. Legend: `[x]` done, `[~]` in progress, `[ ]` pending. Test counts in individual batch entries below are historical snapshots from parallel branches at merge time, so they are not monotonic; the current total is 609.
=======
>>>>>>> c2b2eea (docs: prepare 1.2.0 release section and sync counts)
Status: `v1.1.0` released (Blood 0.0.25, 196 tests); `main` carries unreleased post-1.1 work on Blood 0.0.26 with **548 tests**. Legend: `[x]` done, `[~]` in progress, `[ ]` pending. Test counts in individual batch entries are snapshots from parallel branches at merge time, so they are not monotonic; the current total is 548.

## Done

- [x] Pinned Bot API 10.5 schema and deterministic generator: 38 enums, 395 structs, 37 unions, 194 method parameter structs, 193 typed `Bot` wrappers.
- [x] Typed errors/token utilities, HTTP transport on `pkg/http`, multipart uploads, downloads, retries/backoff, `DefaultBotProperties`.
- [x] Bot convenience helpers (text/media/polls/contacts/dice/chats/members/callbacks/webhooks/long text).
- [x] Dispatcher: typed handlers, `Handled`/`Skip`/`Stop`, middleware, FSM load/apply, auto-answer callbacks, workflow data, `Dispatcher.merge` and nested `Router` composition (`Router.include`, `Router.to_dispatcher`, `Dispatcher.include_router`).
- [x] Filters: commands, text, chat type, update kind, callback/inline, state, scenes, chat member transitions, chat/user ids, custom predicates and combinators.
- [x] FSM: `FsmStorage` contract, `MemoryStorage`, `SqliteStorage`, strategies, typed `FsmContext` helpers, scenes/wizard history.
- [x] Polling, webhook handler and `WebhookApp` + `WebhookRouter` with secret validation.
- [x] Webhook security: constant-time secret compare, CIDR IP allowlist with explicit XFF trust, bounded replay guard.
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
- [x] Administration/forum batch: moderation (`restrict_member_of`, `set_chat_permissions_of`, `promote_member_of`, extended ban/unban/pin helpers), bulk message ops (`delete_messages_of`, `copy_messages_to`, `forward_messages_to`), caption/reply-markup/media edits, invite/subscription link and join request helpers, full forum topic helper family, plus `bloodgram.util` permission/admin-rights presets and topic icon constants with validation and 10 tests (316 tests).
- [x] Media/file/sticker batch: validated existing URL/location helpers (URLs/captions/coordinates), added `send_venue_to`, `send_live_photo_of`, file helpers (`get_file_info_of`, `download_by_id`, `download_by_id_to`), complete sticker/sticker-set helper family and `bloodgram.util` sticker validation constants with 9 tests (325 tests).
- [x] New Bot API 10.5 surface batch: validated business account helpers, gift/Stars listing and conversion/transfer helpers with typed `GiftQueryOptions`/`ChatGiftQueryOptions`, checklist send/edit with structural validation, managed-bot token/access helpers and chat/user verification/emoji status helpers; 6 tests (331 tests).
- [x] Rich/widget/profile batch: validated rich messages and rich/message drafts, interactive widgets (`WidgetOptions`/`SharedWidgetOptions`, query answers, message/shared data edits), bot name/description/short-description and command listing/deletion, and chat/default menu button helpers; 7 tests (338 tests).
- [x] Merged the second `agent/gram` batch set into main (`e4f3d8d`); combined suite: **351 tests**.

## Done on main (latest batches)

- [x] Reviewed and merged PR #9 (auto-answer duplicate fix) and PR #10 (HTML span spoiler + tg-time support); combined suite 319 tests.
- [x] Merged PR #11 audit fixes (HTML/MarkdownV2/unparse, SQLite/Redis FSM, RESP/dispatcher fixes; 365 tests) and PR #12 README BloodPkg badge.
- [x] Upgraded pinned toolchain to Blood 0.0.26 (`workspace.blood`, `package.lock`, CI setup-blood pin), added direct `http` dependency to `examples/package.blood`, verified deterministic generators, check/test/lint/build and echo smoke.
- [x] Nested story/profile uploads and remaining 10.5 helpers: generator maps `InputStoryContentPhoto/Video` and `InputProfilePhotoStatic/Animated` file fields to `InputFileUnion`, extracts nested union `.File` attachments for `PostStory`/`EditStory`/`SetMyProfilePhoto`/`SetBusinessAccountProfilePhoto` and regenerates deterministically; added validated story (`post/edit/repost/delete`), ephemeral (send via `sendMessage.ephemeral_message_parameters`, edit text/caption/media/markup, delete), guest query, suggested post approve/decline, scoped commands, default admin rights and profile photo helpers (374 tests).
- [x] Bounded concurrency batch: optional `Bot.download_many_by_id` via `std.tasks.all_n` with cloned Bot snapshots, input-order results, first-error cancellation, pre-flight validation; PoolTasks and Tasks.Deterministic tests (378 tests).
- [x] Rate limiting batch: fixed-window `bloodgram.util.RateLimiter` service, thread-safe `MemoryRateLimiter`, rule/decision structs, user/chat/pair key helpers and `check_rate_limit` Clock helper with `std.sys.Clock.Test` boundary tests and PoolTasks concurrency test; documented Dispatcher middleware service-capture constraint (382 tests).
- [x] Nested attach:// typed uploads: generator maps InputMedia*/InputPaidMedia*/InputSticker attach fields to InputFileUnion, collect_files walkers feed generated attachments() for media-group/edit-media/paid-media/sticker/poll/rich-message methods, deterministic regeneration (392 tests).
- [x] Formatted-text tree batch: `TextNode` tree with `render_text` computing UTF-16 entity offsets into `ParsedText`, `text_from_parsed` inverse for nested entities, layout helpers, 10 tests incl. seeded generated-tree property test (396 tests).
- [x] Deterministic audit batch: seeded 300-step fixed-window throttle oracle, generated nested attachment extraction checks, repeated concurrent download order checks and exhaustive story active-period boundaries (386 tests).
- [x] Local Bot API server + TEST preset batch: `ApiServer` production/test/from_base/local presets, local-mode absolute `file_path` downloads from disk under a root guard, 2 GiB local download cap, `file://` local-path sending helper (398 tests).
- [x] Handler metadata batch: typed `HandlerMeta` (name/chat action/callback-answer policy/throttle/commands) via `on_<kind>_with_meta`, dispatcher-interpreted chat action, per-handler callback answer over the global toggle, throttling with `DispatchReport.handler`/`throttled`, and `sync_commands` collecting metadata + command-filter names into validated `setMyCommands` (395 tests).
- [x] Keyboard builder batch: Inline/ReplyKeyboardBuilder with add/row/attach/adjust/from_markup, validating build() and missing button constructors (428 tests).
- [x] Deterministic audit batch: seeded 300-step fixed-window throttle oracle, generated nested attachment extraction checks, repeated concurrent download order checks and exhaustive story active-period boundaries (396 tests).
- [x] Polling/webhook robustness batch: routed dispatch failures with update ids, controlled polling with graceful shutdown, exponential fetch-error backoff with bounded jitter, drop_pending, atomic offset persistence, fail-closed webhook secret enforcement in production paths (396 tests).
- [x] Offline test toolkit batch: `bloodgram.test` builders for all 29 update kinds + `Other`, actor helpers, `CallLog` assertions over actions/stub requests, failure-injection recipes with `FailurePlan`, and generated `fake_result_json` for all 194 methods (393 tests).
- [x] Filter extraction batch: `FilterOutcome`/`CallbackMatch`, `evaluate_*` filter evaluation, `ctx.command`/`ctx.callback`/scalar captures delivered to matched handlers with combinator merge semantics and skip-chain isolation (399 tests).
- [x] Chat-action keep-alive + deep-link utilities batch: `Bot.with_chat_action` sender with cancellation/join and sender-error surfacing, action validation, startgroup/startapp links, payload codec, member-status predicates (555 tests).
- [x] Typed i18n catalog batch: `bloodgram.util` locale parsing/resolution with territory fallback, CLDR cardinal plural categories, `PluralForms`/`plural_message` and named-argument `format_message`; exhaustive-match catalog design (missing translation = compile error, no gettext) with runnable English/Russian `i18n_catalog` example (396 tests).
- [x] Forward-compatible decoding batch: generated string enums carry `Unrecognized(str)` with `as_str()`, tagged/untagged/rich-text unions carry `Unrecognized(std.json.Value)` preserving raw JSON; synthetic future-value tests (396 tests).
- [x] FSM/scenes completeness batch: `UserInTopic`, destiny namespaces, scene history cap, wizard transitions, `SceneRegistry`, state groups (7 tests).
- [x] Error taxonomy batch: `ApiErrorKind`, `TelegramError.method`, token redaction in transport errors, `BotConfig` Show removed (5 tests).
- [x] Examples batch: `payments_bot`, `inline_bot`, `media_bot`, `i18n_catalog`; CI builds every example.
- [x] Typed registration batch: typed `on_*` for all 29 update types, `Dispatcher.allowed_updates()` derivation in polling; media-group validation and 20 MiB download cap (10 tests).
- [x] Complete DefaultBotProperties batch: link preview, caption-above-media, allow-sending-without-reply wired through generated catalog (6 tests).
- [x] Two-phase scoped middleware batch: outer/inner scoped entries, declarative `.Throttle`/`.Stop` interpreted via `RateLimiter`+`Clock` (5 tests).
- [x] Audit hardening batch: RESP overflow/depth cap, saturating polling offset, download path escape validation, retry delay cap (5 tests).
- [x] Integration repair: dispatcher/router/filters/defaults/polling/webhook merge artifacts fixed; full gate green at 548 tests.

Schema finding: pinned Bot API 10.5 has no dedicated `sendEphemeralMessage` method; ephemeral sends go through `sendMessage` with `ephemeral_message_parameters`.

- [x] FSM key dimensions and scene lifecycle hooks: `business_connection_id`/`sender_chat_id`/`is_guest` dimensions on `StorageKey` (default dimensions keep historical key text), `EventContext` carries them from message/business/guest updates, dispatcher keys FSM by them; `SceneDef.on_enter`/`on_leave` hooks registered via `Dispatcher.register_scene`/`Router.register_scene` fire on scene changes during dispatch (3 tests).

## Next

- [ ] Lead review of the unreleased post-1.1 batches now on `main`, then decide and prepare the next minor release (package version is still `1.1.0`): bump `package.blood`/`blood-resource.json`, move CHANGELOG Unreleased into a dated release section, and update README/ROADMAP status.

## Remaining gaps

- [x] FSM/scenes completeness batch: `UserInTopic` strategy, destiny namespaces with back-compatible key text, scene history cap (10), wizard goto/retake/back/exit transitions, enter reset options, validating `SceneRegistry`, state-group helpers and filters (7 tests).

- [ ] Nested `attach://` strings in other generated unions/types (`InputMedia*`, `InputSticker`, paid media) still use plain `str` fields; cleanup requires a broader generator/type migration so nested file attachments are extracted like story/profile uploads.
- [ ] Dispatcher `fn` middleware cannot access `RateLimiter`/`Clock` services; per-handler throttling is covered by `HandlerMeta`, but arbitrary service-aware middleware still needs effectful/capturing callbacks or a scoped two-phase middleware design.
- [ ] Dispatcher `fn` middleware cannot access `RateLimiter`/`Clock` services, so throttling is applied at effectful call sites around dispatch; revisit only if Blood gains effectful/capturing middleware callbacks or a service-aware dispatcher hook is designed.
- [ ] FSM key dimensions for `business_connection_id`/`is_guest`/`sender_chat` and scene lifecycle hook dispatch (needs EventContext/dispatcher design).
- [ ] Live Telegram integration tests (opt-in, test environment) — suite is fully offline today.
- [ ] Blood HTTP/TLS stack is pre-alpha and unaudited upstream; revisit maturity wording at release.

## Gate for every batch

1. `blood check`
2. `blood test` (all tests green)
3. `blood lint --format=compact` (no warnings/errors)
4. `blood build bloodgram.examples.echo.main -o .tmp_build.exe` and remove binary
5. Update `CHANGELOG.md` (Unreleased or version section), docs and `docs/DEVLOG.md`
6. Commit the batch; push and confirm CI green when the release workflow calls for it
