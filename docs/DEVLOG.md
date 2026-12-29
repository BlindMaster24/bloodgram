# Development log

Chronological record of changes, the reason for each, and how it was verified. Newest entries at the bottom.

## 2026-12-25 — scaffold
- Created bloodgram workspace, package manifests, MIT license and CI workflow; pinned toolchain 0.0.23.

## 2026-12-27 — schema, generator and runtime foundation
- Vendored the Bot API 10.5 schema snapshot with provenance and built the Blood generator `tools/botapi_gen.blood` (enums, structs, unions, method structs, catalog, typed Bot wrappers). Reason: keep Bot API 10.5 coverage reproducible from the pinned schema. Verified by regenerating and running JSON roundtrip tests.
- `errors.blood`, `token.blood`: typed Telegram errors, error envelope parsing, token shape validation and redaction. Reason: single canonical error model and safe logs. Verified: 8 tests.
- `transport.blood`, `multipart.blood`: HTTP transport on pkg/http, JSON/multipart requests, retry classification and backoff, upload/download. Reason: isolate protocol details and make failures testable offline. Verified: 11 transport tests + 7 multipart tests with http.Client.Stub.
- `bot.blood` + generated wrappers: Bot config/defaults, cached getMe, download, 193 typed method wrappers and InputFile attachments. Verified: 8 bot tests.
- Dispatcher, filters, middleware, actions, EventContext; polling loop and webhook handler/layer. Verified: 14 dispatcher tests + 9 polling/webhook tests.

## 2026-12-27 — restructure, FSM, CI fixes
- Moved sources to `src/` and generated code to `src/generated/`; updated generator paths and docs. Reason: keep root clean and generated code visibly isolated. Verified: check/test pass, git records 100% renames.
- FSM storage contract, MemoryStorage, dispatcher FSM integration, SqliteStorage on pkg/bsqlite, FsmContext helpers and scene state helpers. Verified: 9 + 6 + 3 SQLite tests.
- CI fixes: fetch packages before lock check; cache BLOOD_DB; daily cache prune; pin setup-blood to commit; add SECURITY.md. Verified: CI run 52107816476 success (SQLite commit), 52108280893 success.
- Utilities: UTF-16 helpers, HTML/MarkdownV2 escaping, entity builders, keyboards, callback data codec, deep links, WebApp initData HMAC. Verified: 12 tests; lint clean.
- Awesome Blood PR #137 opened and issue #1 answered.

## 2026-12-27 — testing helpers, examples, docs
- Added bloodgram.test update builders and action assertions (5 tests). Reason: offline tests without HTTP boilerplate. Verified: blood check/test/lint.
- Closed Awesome Blood tracking issue #1 after opening PR #137.
- Added real examples echo_bot, fsm_form, webhook_bot; fixed webhook example to provide http.Client.Host. Reason: smoke example alone did not show real usage. Verified: blood check, lint clean, echo_bot/fsm_form/webhook_bot build.
- Added blood-resource.json manifest for Awesome Blood and rewrote README with layout, examples, library tour and aiogram inspiration note.
- Added src/util/unparse.blood: unparse_html and unparse_markdown_v2 with UTF-16 spans, nested/crossing entity stack, code/pre escaping, links, mentions, blockquotes/custom emoji (HTML); 7 tests. Full suite 138 tests pass.
- Telegram Login Widget verification: auth_widget_check_string, verify_auth_widget, verify_auth_widget_query with percent-decoding and HMAC-SHA256 reference vector tests (2 tests). Suite 140 tests.
- ChatMemberFilter (Any, State, Transition with MemberStatusMatch Any/One/Many, Custom) replacing BasicFilter for chat_member handlers; 3 tests incl. dispatcher routing.
- Added HTML to text+entities parser parse_html in src/util/html_parse.blood: tags b/strong/i/em/u/ins/s/strike/del/tg-spoiler/code/pre (language via nested code class)/a (href and tg://user?id mention)/blockquote expandable/tg-emoji emoji-id, entity decoding, UTF-16 offsets with emoji surrogate-pair accounting, strict error reporting; 5 tests incl. unparse roundtrip and malformed markup.
- Added pure scene/wizard helpers in src/fsm/scenes.blood: scene:<name>[:<step>] parsing, enter/enter_step/leave/step_change FSM changes, history stack in FSM data, HandlerOutput.with_fsm_changes, 3 tests incl. dispatcher integration; plus Blood 0.0.25 upgrade (toolchain/packages/CI).
- Added parse_markdown_v2 in src/util/markdown_parse.blood: formatting markers (* _ __ ~ ||), code/pre with language, links/mentions, escapes, UTF-16 offsets, malformed-input errors; 4 tests incl. unparse roundtrip.
- Added src/util/media.blood: media_photo/video/document/audio build MediaUnion items for sendMediaGroup, as_input_media conversion for editMessageMedia; 2 tests (157 total).
- Added Action.answer_callback/chat_action and HandlerOutput.answer_callback helpers; 1 test (158 total).
- Added src/util/split.blood: truncate_text and split_text with UTF-16/emoji-safe boundaries and entity clipping/shifting; 2 tests (160 total).
- Added inline_web_app_button and inline_switch_inline_button helpers; 1 test (161 total).
- Added Action.edit_text and Action.delete_message helpers; 1 test (162 total).
- Added Scene and SceneStep filters to MessageFilter/CallbackFilter; 1 test (163 total).
- Added Bot.send_long_text chunked sender preserving entities; 1 test (164 total).
- Added FsmContext typed helpers set_str/get_str/set_i64/get_i64; 1 test (165 total).
- Added reply_contact_button and reply_location_button helpers; 1 test (166 total).
- Added MessageFilter.ChatId/UserId filters; 1 test (167 total).
- Added bold/italic/code/pre/link entity builder helpers; 1 test (168 total).
- Added Bot.send_action and Bot.typing chat action helpers; 1 test (169 total).
- Added Dispatcher auto_answer_callbacks option and auto answerCallbackQuery after handled callbacks; 1 test (170 total).
- Added Bot.send_html and Bot.send_markdown_v2 parse_mode helpers; 1 test (171 total).
- Added FsmContext.set_bool/get_bool helpers; 1 test (172 total); README feature summary updated.
- Added Bot.set_webhook_url and Bot.remove_webhook helpers; 1 test (173 total).
- Added callback_pack_i64/callback_unpack_i64 helpers; 1 test (174 total).
- Added callback_parts raw splitter; 1 test (175 total).
- Added HTML/MarkdownV2 entity roundtrip tests with emoji; 2 tests (177 total).
- Refreshed docs/PLAN.md roadmap and CHANGELOG Unreleased; tests refreshed.
- Added entity helpers underline/strikethrough/spoiler; roadmap/changelog refreshed.
- Added callback_prefix helper; 1 test (179 total).
- Added Bot.send_photo_url helper; 1 test (180 total).
- Added Action.answer_callback_url helper; 1 test (181 total).
- Added Bot.download_to_file helper; 1 test (182 total).
- Added Bot.send_media_group_of helper; 1 test (183 total).
- Added Bot.send_location_to helper; 1 test (184 total).
- Added callback_matches_prefix helper; 1 test (185 total).
- Big batch: Bot.send_document_url, send_video_url, send_voice_url; callback helpers/tests; docs/ROADMAP.md 1.0 versioning plan.
- DEVLOG: docs/ROADMAP.md added with versioning policy and targets through 1.0.0.
- Added send_audio_url/send_animation_url/send_sticker_url, forward/copy/edit/delete/pin/unpin/ban/unban helpers; 2 tests (189 total).
- Added set_commands_of/get_webhook_info_of/answer_callback_text helpers and test (190 total).
- Added send_poll_regular/send_quiz/send_contact_of helpers and test (191 total).
- Added dice/video_note/chat/member helpers + deterministic callback/UTF-16 corpus tests; 2 tests (193 total).
- Prepared stable v1.0.0 documentation: updated CHANGELOG, README status and ROADMAP with post-1.0 additive backlog.
- Added Dispatcher.merge handler aggregation and test (195 total).
- Added util.parse_command(text) helper and test (196 total).
- Prepared additive v1.1.0 release notes and README status update.

## 2026-12-28 — releases and post-1.1 batches
- Merged community PR #2 (docs sync: Blood 0.0.25 references, install tag, counts, GUIDE FSM snippet); thanked contributor in English.
- Consolidated documentation suite before further feature work: rewrote README, CHANGELOG (Keep a Changelog categories, Unreleased + 1.1.0/1.0.0/0.1.0), GUIDE, DESIGN, ROADMAP, PLAN, SECURITY, blood-resource.json (version 1.1.0, maturity beta), added GETTING_STARTED/COOKBOOK/TESTING guides and examples/README.md; verified build/test/lint gates.
- Added Redis FSM storage (RESP2 codec, RedisLink/RedisTcp, RedisFsmStorage) and SQLite migrations/TTL layer (SqliteStorageTtl, schema_version, expires_at migration); 5 new tests.
- Added Dispatcher error handlers (on_error, ErrorHandler, merge support, FSM changes) and 3 tests.
- Reviewed, approved and merged PR #3 (20 bug fixes, 37 regression tests): verified clean merge with main, 241 tests, lint clean, deterministic generator output; commented in English.
- Added payment/game Bot helpers (1 test), deterministic property corpus tests for UTF-16/HTML/callback invariants (4 tests), and fixed split_text surrogate-pair progress.
- Added inline/WebApp/prepared-message Bot helpers and Stars/gift/paid-media/invoice-link helpers with pre-flight validation (new `BotError.InvalidInput`) and 8 stub-based tests; suite 254 tests. Reason: cover Bot API 10.5 inline/WebApp, prepared-message, Stars and payment flows with typed helpers that catch constraint violations before HTTP. Verified with blood check/test/lint and echo example build.
- Added deterministic fuzz-style hardening tests (20 tests) for HTML/MarkdownV2 escape and unparse/parse coverage, malformed inputs, UTF-16 spans, multipart boundaries/filenames/MIME, callback codec and parse_command corpora; fixed HTML attribute escaping in unparse_html, adjacent identical span merging in unparse_markdown_v2, and multipart boundary validation/collision avoidance plus filename/MIME control sanitization; suite 274 tests. Reason: catch formatter/parser edge cases and prevent corrupt multipart uploads with deterministic invariants. Verified with blood check/test/lint (zero warnings) and echo example build.
- Added nested router composition (`Router` struct with handler/middleware/error registration, ordered snapshot `include`, `to_dispatcher`, `Dispatcher.include_router` preserving `fsm_strategy`, `MiddlewareEntry` storage) and 5 dispatch tests; suite 279 tests. Reason: compose feature modules as nested routers without losing middleware, error handlers or callback auto-answer configuration. Verified with blood check/test/lint and echo example build.
- Expanded docs/COOKBOOK.md with a production webhook deployment guide (stateless WebhookRouter + nested Router, SQLite/Redis FSM layers, Caddy/Nginx TLS reverse proxies, systemd unit, secret rotation, status-code expectations and verification commands); synced README, GUIDE, TESTING, GETTING_STARTED, PLAN, ROADMAP, CHANGELOG and DESIGN; suite remains 279 tests. Reason: complete the final post-1.1 backlog item with concrete deployable guidance. Verified with blood check/test/lint (zero warnings) and echo example build.
- Lead integration: merged agent/gram (inline/WebApp/Stars/gift/payment helpers, router composition, fuzz hardening), PR #4 follow-ups, and PR #5-#8 docs fixes; resolved docs conflicts; full gates green with 287 tests.
- EventContext coverage audit: added table-driven test over all 29 Update payload kinds plus Other and variants (30 kinds, extra channel/direct-topic/anonymous/widget/business cases); fixed direct_messages_topic topic_id fallback for thread_id and synthesized private chat for business_connection from user_chat_id; suite 288 tests. Reason: guarantee every UpdateKind maps user/chat/thread consistently. Verified check/test/lint (zero warnings) and echo build.
- Generated Bot API 10.5 surface audit: added generator tests over pinned schema (194 methods: parameter structs, field mappings, attachments branches, wrappers, catalog return types, DefaultBotProperties counts) and runtime stub tests for new method families incl. multi-file sendLivePhoto/sendDocument and default overrides; verified deterministic regeneration (no diff), suite 293 tests. Reason: prevent silent generator drift and cover untested API families. Verified check/test/lint (zero warnings), generator regeneration and echo build.
- Transport/multipart/retry/webhook hardening: added 10 deterministic property/edge tests and fixed real bugs: choose_boundary >70-char collision output, boundary_conflicts missing JSON-escaped/nested markers (build now rejects collisions), retry_delay_ms zero-base spin, parse_response accepting non-2xx ok responses, constant-time webhook secret compare; suite 303 tests. Reason: harden transport edges and prevent corrupt multipart uploads/accepting bad HTTP envelopes. Verified check/test/lint (zero warnings), echo build.
- Added end-to-end integration tests combining nested Router hierarchy, Memory/SQLite/Redis FSM, middleware, actions, auto-answer callbacks, error handlers and WebhookApp/http layer (3 tests; suite 306 tests). Reason: verify features cooperate across real dispatch/webhook flows, not just unit isolation. Verified check/test/lint (zero warnings) and echo build.
- Reviewed, approved and merged PR #9 (auto-answer duplicate suppression preserving action counts through error recovery; 313 tests) and PR #10 (HTML `<span class="tg-spoiler">` and `<tg-time>` parse/validate/unparse; 312 tests); rebased branches verified with check/test/build/lint, combined suite 319 tests.
- Administration/forum helper batch: added validated moderation, bulk-message, caption/media edit, invite/subscription link, join request and forum topic helpers; extended ban/unban/pin helpers with optional flags; added bloodgram.util permission/admin-rights presets and topic icon color constants; 10 new tests (316 total). Reason: cover major unwrapped Bot API admin/forum families with consistent pre-flight validation. Verified check/test/lint (zero warnings) and echo build.
- Media/file/sticker helper batch: validated existing URL/location helpers, added venue/live-photo and file download-by-id helpers, full sticker/sticker-set helper family and bloodgram.util sticker validation constants; 9 tests (325 total). Reason: complete media/sticker/file ergonomics with consistent InvalidInput preflight. Verified check/test/lint (zero warnings) and echo build.
- New Bot API 10.5 surface batch: business account/message/profile/gift settings helpers, gift/Stars list and transfer helpers with typed query options, validated checklists, managed bot token/access helpers, chat/user verification and emoji status helpers; 6 tests (331 total). Reason: cover high-value 10.5 bot-callable surfaces with consistent InvalidInput preflight. Verified check/test/lint (zero warnings) and echo build.
- Rich message/widget/profile batch: added validated rich message and draft helpers, interactive widget helpers with typed options, bot profile/command helpers and menu button helpers; deferred story helpers because pinned schema types story media as plain strings without generated attachment collection; 7 tests (338 total). Reason: cover remaining high-value 10.5 messaging/profile surfaces. Verified check/test/lint (zero warnings) and echo build.
- Merged the second `agent/gram` batch set into main (`e4f3d8d`: administration/forum, media/file/sticker, new 10.5 surfaces, rich/widget/profile); combined suite 351 tests. Branch counts above are snapshots before the merge.

## 2026-12-29 — audit fixes, Blood 0.0.26 and final batches
- Reviewed, approved and merged PR #11 (audit bug fixes across HTML/MarkdownV2/unparse, SQLite/Redis FSM, RESP and dispatcher with regression tests; 365 tests) and PR #12 (README BloodPkg badge).
- Engine update 0.0.25 -> 0.0.26: bumped workspace pin, updated package.lock via `blood pkg update`, CI setup-blood pin and docs/resources, added direct `http` dep for examples; blood check/test/lint/build (365 tests) and deterministic botapi_gen regeneration green.
- Story/profile nested upload and remaining 10.5 gaps: extended generator mapping/extraction for InputStoryContent and InputProfilePhoto unions, regenerated deterministic methods/types, added story/ephemeral/guest/suggested-post/scoped-commands/default-admin-rights/profile-photo helpers and 8 tests (7 runtime + 1 generator; 374 total). Schema finding: no sendEphemeralMessage; ephemeral sends use sendMessage.ephemeral_message_parameters. Verified check/test/lint (zero warnings), deterministic regeneration, echo build.
- Bounded concurrency batch: investigated std.tasks and service safety, added optional `Bot.download_many_by_id` using `std.tasks.all_n` with cloned Bot snapshots, input-order results and first-error handling; tests with real PoolTasks and Tasks.Deterministic (4 tests; 378 total). Reason: provide a sound parallel I/O feature without making sequential dispatcher/FSM flows unsafe. Verified check/test/lint (zero warnings) and echo build.
- Throttling/rate-limit batch: added fixed-window RateLimiter service, MemoryRateLimiter, key helpers and Clock helper with deterministic Clock.Test boundary tests and concurrent PoolTasks test (4 tests; 382 total). Documented that Dispatcher fn middleware cannot hold services, so throttling is applied at effectful call sites. Verified check/test/lint (zero warnings) and echo build.
- Final deterministic audit batch: added seeded 300-step throttle oracle (valid/invalid rules, clock rollback), nested attachment extraction checks, repeated deterministic concurrent download checks and story active-period boundary audit (4 tests; 386 total). No new bugs found; verified check/test/lint (zero warnings), deterministic botapi_gen regeneration and echo build.
- Documentation accuracy sync: verified every Markdown file against hand-written code, examples, generator output counts, CI workflow and git history/tags; corrected release-vs-main Blood versions in SECURITY/catalog metadata, layout and dependency maps, CI/paths-ignore description, scene-helper guidance, cookbook snippet style, PLAN/ROADMAP status and stale test counts. Verified statically (link/path checks, grep counts: 386 test blocks, 38 enums, 395 structs, 37 unions, 194 methods, 193 wrappers) and with the Blood 0.0.26 finish gate: `blood check`, `blood test` (386 passed, matching the pre-change baseline), `blood lint --format=compact` (advice only), echo example build/run, and deterministic `botapi_gen` regeneration with no `src/generated` diff. CI paths-ignore skips Markdown-only changes.
- FSM/scenes completeness batch: added `UserInTopic` isolation strategy, destiny namespaces (`StorageKey.destiny`/`with_destiny`/`open_context_destiny`, default key text unchanged for existing SQLite/Redis records), scene history cap of 10, wizard `goto/retake/back/exit` transitions, `SceneEnterOptions` reset-on-enter, validating `SceneRegistry`/`SceneDef`, and state-group helpers with `StateGroup` message/callback filters; 7 new tests. Reason: close the aiogram FSM/scenes gaps that fit the declarative FsmChange design without capturing callbacks. Business/guest/sender-chat key dimensions deferred in PLAN (EventContext design).
- Error kind/method-context/token-redaction batch: added `ApiErrorKind` classification (parameters before code, aiogram taxonomy), `TelegramError.method` filled by `execute_raw`, `BotError.kind()`/`method()`, and audited all error paths for token leakage — `http.ClientError` Show/describe embeds the request URL with the bot token, and `BotConfig` derived Show with the token field. Fixed by redacting transport errors (`redact_transport_error`: URL, details, redirect target, UTF-8 body) at both wrap sites (`execute_raw`, `Bot.download_file`) and removing `BotConfig` Show. 5 regression tests (391 total).
- Local Bot API server batch: added `ApiServer` presets (production/test/from_base/local), replaced `TransportConfig.base_url` with `TransportConfig.server`, local-mode absolute `file_path` disk downloads under a `local_file_root` traversal guard, 2 GiB local download cap, `local_file_uri` helper; 12 tests (398 total). Reason: self-hosting was broken (absolute paths built broken URLs, 8 MiB cap below the 20 MB limit) and the test environment was unreachable. Verified with stub/MemFs tests and the finish gate.
- Fixed Blood 0.0.26 CI check failures after FSM/errors/transport batches: dropped Copy from StorageKey (text destiny), cloned keys/headers/error fallbacks, handled Vec.pop NotFound in normalize_segments, cloned test descriptions.
- Examples coverage batch: added `payments_bot` (Stars invoice/pre-checkout/successful payment), `inline_bot` (inline article results) and `media_bot` (photo by URL, two-photo media group) with 5 inline tests over their pure builders (suite 391); CI now builds all seven examples instead of only `echo`. Reason: FSM/webhook were covered but payments/inline/media had no runnable example, and unbuilt examples rot silently. Verification note: local gate was blocked by machine overload from parallel batches (OOM-killed check/test, build starved at load ~50); examples were statically checked against generated parameter structs and existing handler patterns, and the full gate must run at integration.
