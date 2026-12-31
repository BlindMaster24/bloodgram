# Changelog

All notable changes to `bloodgram` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Patch releases contain backward-compatible fixes, minor releases add backward-compatible features, and major releases are reserved for breaking changes.

## [Unreleased]

### Fixed
- User-experience audit fixes: commands with an explicit `@botusername` mention resolve the bot identity lazily through `getMe` when unknown (plain commands make no extra request; polling and `WebhookApp` cache it across updates); `max_fetch_errors` now stops on the configured boundary (`>=`); positive server `retry_after` is honoured as-is up to the sleepable limit instead of being capped at `retry_max_ms` (which now bounds only exponential backoff). Added pure `Action.send_text`, `HandlerOutput.text_in_thread`, `HandlerOutput.long_text`/`long_text_in_thread`, `HandlerMeta.with_throttle_actions` for resilient throttle notices, and `run_polling_outcome` exposing dispatch failures, stop reason and final offset from an optional `start_offset`. README/GETTING_STARTED install manifests now declare direct `http`/`tls` deps and valid grants, and quick starts provide `tls.Unaudited`; added the local HTTP Bot API provider recipe and documented manual polling for file/result-dependent flows. Throttle notices route failures through `on_error` (propagating the updated context and matched filter extraction), and polling/`WebhookApp` cache the resolved bot identity; `Dispatcher.dispatch_with_identity` returns the resolved cache for manual loops and `dispatch_with_identity_mut` updates a mutable cache before dispatch so it survives a failed dispatch. Suite: 755 tests.
- Merged PR #13 bug-hunt batch: constant-time secret comparison for secrets longer than 256 bytes, guarded webhook body cap and replay recording only after successful dispatch, WebhookApp authenticates before reading/parsing the body, middleware scopes cover all typed handler lists, FSM loaded once before middleware phases, SQLite TTL compares u64 nanoseconds, local-file traversal/symlink canonicalization and full URI percent-encoding, formatted/unparse/webapp/i18n/polling overflow and payload guards, bot helper validation, and HTML5 test-failure perturbation. Suite: 728 tests.
- Follow-up to PR #13 review: local downloads preserve the `/` filesystem-root allowlist and reject backslash separators only on Windows; `format_message` caches the next closing brace so template scanning stays linear. Suite: 730 tests.

- Upgraded pinned Blood toolchain to 0.0.28: workspace.blood, package.lock at commit c3b7430d145ebedb7248e0b92a86780d14c8c211, CI setup-blood pin; no OpenSSL backend usage (tls.Unaudited remains), docs and resource metadata synced; check/test/lint/build green.

### Changed
- Upgraded pinned Blood toolchain to 0.0.27: `workspace.blood`, `package.lock` at commit `635fdfc3b31d20361847ba01d5da6d3fd8193937`, CI `setup-blood` pin, `source: .Blood` on root Grants, direct `tls` dependency with `tls.Unaudited` in examples, `bsqlite` `.Random` capability, and removal of the obsolete transitive `http`/`tls` Grant. Suite 709 tests.

### Added
#### Dispatch routing test coverage
- Added 12 tests routing every typed update kind (all 29 payload kinds plus `Other`) through its dispatcher handler, `BasicFilter.State`/`Custom` rejection, `with_meta` handler names, Skip fall-through (channel post to message handlers, my_chat_member to chat_member handlers), router include of typed handlers, exact `allowed_updates` ordering, builder payload fields and `error_from_value` parsing. Suite: 621 tests.

### Fixed
#### Security audit: auth freshness, webhook body cap, Redis reply cap
- WebApp `initData` and Login Widget verification reject duplicate/empty keys and oversized payloads; WebApp now requires a positive `auth_date`. New `auth_date_fresh`, `verify_webapp_init_data_fresh`, `verify_auth_widget_query_fresh` and `verify_auth_widget_fresh` enforce `auth_date` age so signed payloads are not replayable forever.
- Webhook bodies over `MAX_WEBHOOK_BODY_BYTES` (4 MiB) are rejected with 413 before JSON decoding in all handler paths.
- Redis TCP replies are capped at 16 MiB instead of buffering unboundedly.
- Added 4 security regression tests.

### Performance
- `escape_html` / `escape_markdown_v2` are single-pass with bulk run copies (was three full `replace` scans / byte-by-byte pushes); `utf16_slice` locates both boundaries in one scan; formatted-text entity sort is a stable in-place insertion sort and span placement writes by index instead of rebuilding the entity vector per swap/placement (was cubic in entity count).
Test totals in individual entries below are snapshots from the batch that added them; the current suite total is **755 tests** (see README/PLAN/TESTING).

### Documentation
- Single source of truth for status/test counts: removed duplicated, contradictory status lines from README, `docs/PLAN.md` and `docs/TESTING.md` (now 609 tests: 585 in `tests/`, 13 in `tools/`, 1 in `src/`, 10 in `examples/`); README now states plainly that the documented API is unreleased `main`, not the `@v1.1.0` install.
- Fixed the README/GETTING_STARTED quick-start snippets, which did not compile against `main` (missing `MemoryRateLimiter` provider); completed the README example list/table and corrected `examples/README.md` (`webhook_bot` requires, not optionally uses, `TELEGRAM_WEBHOOK_SECRET`).
- Deduplicated merge-duplicated paragraphs in GUIDE, DESIGN and AGENTS.
- Documented known limitations honestly in README, GUIDE, DESIGN, COOKBOOK and SECURITY: `fn` handlers with no captures/Bot access, default retries for non-idempotent methods and capped `retry_after`, at-most-once polling with in-memory report accumulation, empty-secret `handle_webhook` as development-only, WebApp/Login `auth_date` freshness being the caller's job, and Redis FSM having no AUTH/TLS.


### Fixed
#### Transport security audit
- `execute_raw` now rejects method names that are not plain Bot API identifiers (`bloodgram.transport.valid_method_name`), so a crafted `call_raw` method cannot escape the `/bot<token>/` endpoint via slashes, dot segments, query/fragment delimiters or whitespace.
- API server origins reject userinfo and backslashes (`https://api.telegram.org@evil.example` no longer silently sends the token to another host), and `execute_raw` / `Bot.download_file` re-validate directly constructed `ApiServer` values before sending.
- Transport error redaction now covers response headers (for example a `Location` echoing the token URL) and non-UTF-8 bodies at the byte level; Api error descriptions are token-redacted before they can reach logs.
- Download cap precedence fixed: an explicit `max_download_bytes` wins in local mode too (previously the 2 GiB local raise ignored it), and the production default is the documented 20 MiB instead of the 8 MiB API response cap. Local-mode downloads enforce the cap from file metadata before reading and reject non-regular files.
- Added 7 transport security regression tests.
### Fixed
#### FSM storage robustness
- RESP decoder rejects bulk/array lengths below -1 and non-canonical integers (leading zeros, `-0`); Redis storage fails closed on unexpected reply shapes instead of treating them as empty records or successful writes.
- `clear_data` and `set_state(None)` on an absent record no longer create an empty record in Memory, SQLite or Redis storage, so `load` consistently returns `None` across backends. Added 4 regression tests.
#### i18n examples expansion
- Expanded `examples/i18n_catalog.blood` to three locales (English/Russian/Arabic, Arabic covering all six CLDR plural forms) with help, language-picker, locale name/code and language-switched message keys.
- Added `examples/i18n_bot.blood`: localized polling bot resolving the sender `language_code` per update, `/start` greeting with language keyboard, `/language` picker and `lang:<code>` callback switching with confirmation in the new locale.
#### Dispatcher and polling coverage
- Added 17 tests (`tests/dispatcher_polling_coverage_tests.blood`) for previously uncovered branches: backoff clamping/jitter edges, corrupt offset files, `PollingControl` duplicate/close semantics, empty and out-of-order `poll_once` batches, explicit `allowed_updates`/timeout/limit propagation, fetch and `drop_pending` failure propagation, `HandlerOutput`/`Action` constructors, `is_message_kind`/`kind_of`/`message_of` classification, `Stop` handler results and unhandled dispatch reports. No library code changed; the audit found no defects.
#### Dispatcher perf smoke
- Added `examples/perf_smoke.blood`: offline 100k-iteration timings for `parse_command`, `matches_message` (command and AllOf-3) and `context_for`, with checksums so work cannot be optimized away. First run under heavy parallel load: parse_command ~61 us/op, command filter ~98 us/op, AllOf-3 ~40 us/op, context_for ~19 us/op (clone overhead included; re-measure on a quiet machine before optimizing).

### Changed
- Lint cleanup: removed 130 needless clones in validation calls, fixed shadowed parameters in error redaction, and used `for ... else` in multipart boundary search. No API or behavior change.

### Changed
#### Documentation accessibility
- README/examples docs are screen-reader friendlier: descriptive BloodPkg badge alt text, Status split into short bullets (duplicate paragraph removed), descriptive documentation link text instead of raw paths, and examples table without per-row build commands (build pattern stated once).
#### Payments example and flow tests
- `payments_bot` example now sells a two-item Stars catalog (`/buy`, `/buy_pro`), validates pre-checkout queries against the catalog (payload, `XTR`, exact price), declines shipping for digital goods, and sends receipt/refund lines with the Telegram charge id.
- Test toolkit builders `successful_payment_update` / `refunded_payment_update`; 5 dispatcher flow tests (pre-checkout accept/reject, shipping decline, successful and refunded payment messages) plus 3 new example tests.
Prepared as the 1.2.0 release candidate section below; version bump and tag are pending the maintainer decision, so `package.blood` remains `1.1.0`.

## [1.2.0] - unreleased

### Changed
#### Nested attach:// typed uploads
- Breaking (unreleased main): every schema `String` field documenting `attach://` uploads is now generated as `InputFileUnion` instead of plain `str`: `InputMedia*` media/thumbnail/cover/live-photo photo, `InputPaidMedia*` media/thumbnail/cover/photo and `InputSticker.sticker` (story/profile fields already were). Use `.String(file_id_or_url)` for existing files/URLs and `.File(InputFile { ... })` to upload; JSON encoding is unchanged (`attach://<name>` for files).
- Generated `attachments()` helpers now collect nested files for `sendMediaGroup`, `editMessageMedia`, `editEphemeralMessageMedia`, `sendPaidMedia`, sticker-set methods, `sendPoll` media/options and rich-message methods, so wrappers upload them as multipart parts automatically. Added `media_photo_file`/`media_video_file`/`media_document_file`/`media_audio_file` builders; existing `media_*` string helpers keep their signatures.
- Added 5 nested-attach runtime tests and 1 generator audit test (392 total).

### Added
#### Examples: keyboard/callback bot and complete index
- New `examples/keyboard_bot.blood`: `/menu` inline vote keyboard, callback-query prefix filter with answers, logging middleware; includes a keyboard-shape test.
- README and `examples/README.md` indexes now list every example (`payments_bot`, `inline_bot`, `media_bot`, `keyboard_bot`, `i18n_catalog` were missing from the README table).

#### Webhook security: constant-time secret, IP allowlist, replay guard
- `secret_matches` compares webhook secrets in constant time over the full 256-byte secret space (length folded in, empty configured secret never matches).
- `IpAllowlist` with IPv4/IPv6 CIDR prefix math, `IpAllowlist.telegram()` sender ranges and fail-closed parsing; `WebhookAppConfigured` + `WebhookConfig` enforce it against the last `X-Forwarded-For` entry only when `trust_forwarded_for` is explicitly set (the header is spoofable and `http.Request` has no peer address).
- `UpdateReplayGuard` bounded update-id window; `handle_webhook_guarded` and both app layers acknowledge replays with `200 duplicate` without redispatch, recording ids only after the secret check passes. Added 7 webhook security tests.
#### FSM key dimensions and scene lifecycle hooks
- `StorageKey` gained `business_connection_id`, `sender_chat_id` and `is_guest` dimensions (`bloodgram.fsm.key_for_event`); default dimensions keep the historical key text so existing records stay valid, non-default dimensions append `:biz=<id>`, `:sender=<id>` and/or `:guest`. `EventContext` now carries `business_connection_id`, `sender_chat` and `is_guest`, and the dispatcher keys FSM state by them, so business, guest and anonymous-sender events never share state with regular ones.
- Scene lifecycle hooks: `SceneDef.on_enter`/`on_leave` pure handlers registered via `Dispatcher.register_scene` / `Router.register_scene`; the dispatcher fires leave-then-enter when an FSM change moves between scenes (step changes inside one scene do not fire). Hook outputs may carry actions and FSM changes; nested scene changes from hooks do not fire further hooks.
- Added 3 tests covering dimension isolation, context extraction and hook dispatch on enter/leave.
#### Widget production fallback
- Telegram blocks `sendWidget`/`sendSharedWidget` in production for general bots (`INPUT_MEDIA_WIDGET_NOT_ALLOWED`, even in private chats; test server only, no return date announced). Docs and helper doc comments now say so instead of implying production use.
- Added `Bot.send_widget_with_fallback` / `Bot.send_shared_widget_with_fallback` with `WidgetFallback` (explicit text or reused widget caption, parse mode, inline buttons) returning `WidgetSendOutcome { message, used_fallback }`; only the production-block error falls back, other errors propagate, and the fallback is validated before sending. Added `bloodgram.errors.WIDGET_NOT_ALLOWED` plus `TelegramError.is_widget_not_allowed()` / `BotError.is_widget_not_allowed()`. 6 regression tests.
#### Chat-action keep-alive and deep-link utilities
- Added `Bot.with_chat_action(chat, action, ChatActionConfig) { work }`: a background task re-sends the chat action every `interval_ms` (default 4500, optional `initial_delay_ms`) while work runs, then is cancelled and joined so nothing is sent afterwards; a sender failure surfaces as `BotError` when work succeeds (aiogram ChatActionSender analogue, without its unretrieved worker exception). `Bot.send_action` now validates the eleven Bot API actions and the chat id before any request (`valid_chat_action`).
- Added `startgroup_link`, `startapp_link` (512-char payload), `encode_payload`/`decode_payload` unpadded base64url start-payload codec, and `is_chat_member_status`/`is_chat_admin_status` predicates.
- Added 7 tests (555 total).

#### Property/fuzz expansion
- Added 8 seeded corpus tests (`tests/property_expansion_tests.blood`): filter combinator laws, command parsing, FSM storage model and key isolation, formatted-tree entity bounds, keyboard adjust and validation oracles, each with reach counters so corpora cannot pass vacuously (556 total).
### Added

#### FSM/scenes completeness
- Added `FsmStrategy.UserInTopic` (per user inside a forum topic) and destiny namespaces: `StorageKey.destiny` (default keeps historical key text), `StorageKey.with_destiny`, `open_context_destiny`; destiny isolation works identically in Memory, SQLite and Redis backends.
- Scene history is capped at 10 entries (`bloodgram.scenes.HISTORY_CAP`, oldest dropped first). Added wizard transitions `goto_changes`, `retake_changes`, `back_changes`, `exit_changes`, reset options via `SceneEnterOptions`/`enter_with_options`, and a validating `SceneRegistry`/`SceneDef` (duplicate, empty and colon names rejected).
- Added state-group helpers `bloodgram.fsm.group_state`/`state_in_group` and `StateGroup` message/callback filters.
- Added 7 tests covering strategy keys, destiny isolation, history cap, wizard transitions, reset options, registry validation and state-group filters.

#### Error kind, method context and token-safe transport errors
- Added `bloodgram.errors.ApiErrorKind` with `TelegramError.kind()` / `BotError.kind()` classification (retry_after/migrate parameters take precedence over the numeric code, mirroring aiogram's exception taxonomy) and a `method` field on `TelegramError` populated by `execute_raw`, exposed via `BotError.method()` and included in `BotError.describe()`.

### Fixed
#### Keyboard/formatted edge cases
- Keyboard `build()` now rejects boolean action flags set to `false` (`pay`, `request_contact`, `request_location`) instead of counting them as the button's action and sending a meaningless flag to Telegram.
- `text_from_parsed` now drops entities missing their required payload (text-link URL, text-mention user, custom-emoji id, date-time timestamp) instead of fabricating empty/zero payloads on render; the text is kept.
- Added 45 keyboard/formatted edge tests: exact 100/300 button limits, empty rows, adjust failure atomicity and flattening, copy-text/placeholder UTF-16 boundaries, URL host/control-character edges, every button style, pay/game first position, signed-32-bit request-id boundaries, request quantity/poll edges, packed callback at exactly 64 bytes, equal-span/duplicate/adjacent/unsorted entities, out-of-bounds and surrogate-splitting spans, code/pre suppression nesting, layout-helper empties, and combining-mark/ZWJ UTF-16 offsets (593 total).
- GUIDE/COOKBOOK snippets are now compile-checked: `examples/doc_snippets.blood` mirrors every `blood` block in `docs/GUIDE.md` and `docs/COOKBOOK.md` with the assumed setup, so `blood check` catches documentation drift. Fixed drift found by the check: `/* */` comments (not Blood syntax), one-line enum, `Option<bool>` arguments in `copy_messages_to`/`send_rich_message_of`, `ChatIdUnion` argument in `verify_chat_of`, and missing `MemoryRateLimiter`/duplicate providers in the webhook `provide` blocks.
- Hardened Redis and webhook edges against hostile input: `RedisTcp` now sends with a partial-write loop (`Net.send_from`, no-progress fails closed) and buffers replies only up to `REDIS_MAX_REPLY_BYTES` (16 MiB; `RedisTcpCapped` for a tighter bound), and webhook handling rejects bodies over `WEBHOOK_MAX_BODY_BYTES` (1 MiB) with 413 before JSON decoding. Added 6 regression tests including loopback Redis exchange and deeply nested webhook JSON returning 400.
- Docs/API drift audit: removed stale union-merge duplicate lines in GUIDE (pre-`ApiServer` `TransportConfig.base_url`, old middleware/registration/dispatch/polling/webhook descriptions contradicting current source) and README (duplicate status line with a stale test count); README now lists all eight examples, the `UserInTopic` FSM strategy with destiny namespacing, and current polling features. Verified GUIDE/README identifiers and counts (38 enums, 37 unions, 194 methods, 548 tests) against source and the pinned Bot API 10.5 schema.
- Repaired merge artifacts in dispatcher, router, filters, bot defaults, polling/webhook and tests after the metadata/filter-extraction/i18n/typed-registration batches; restored `RateLimiter`/`InputFileUnion` wiring and full 548-test / check / lint / build gates.
- Fixed integration issues in the new examples, handler metadata, and nested attach uploads: `MemoryRateLimiter` wiring in examples/tests/WebhookApp, typed `InputFileUnion` media fixtures, error propagation in metadata helpers, polling report cloning, and handler metadata HTTP assertion URLs.
- Transport errors no longer leak the bot token: HTTP client errors embed the request URL (`/bot<token>/<method>`), so `execute_raw` and `Bot.download_file` now redact the token from URLs, detail strings and UTF-8 response bodies (`bloodgram.errors.redact_transport_error`) before wrapping in `BotError.Transport`; `BotError.describe()` includes the redacted transport detail. Removed the `Show` derive from `BotConfig`, which carries the token. Regression tests cover redaction of request/response errors and token absence in stubbed transport failures.
#### Local Bot API server and test environment
- Added `bloodgram.transport.ApiServer` with `production()`, `test()` (Telegram test environment `/test/` segment), `from_base(url)` (validated, trailing-slash normalized) and `local(root)` / `local_server(url, root)` presets for a self-hosted local Bot API server in local mode. `TransportConfig.base_url` is replaced by `TransportConfig.server`.
- Local mode: `getFile` absolute `file_path` values are read from disk via `Bot.download_local_file` / `Bot.download_file_any` / `Bot.download_by_id_any` (and automatically by `download_to_file` / `download_by_id_to`), guarded to stay under `local_file_root` after normalization; `Bot.download_file` rejects absolute local paths instead of building a broken URL. The default download cap is raised to 2 GiB in local mode (no 20 MB limit); an explicit `max_response_bytes` is honored. `bloodgram.transport.local_file_uri(path)` builds `file://` URIs for sending by local path.
- Added 12 tests: preset URLs, origin validation, local path resolution/traversal table, stub test-environment call, MemFs local download with zero HTTP requests, download-cap behavior.

#### Examples coverage
- Added `payments_bot` (Telegram Stars invoice, pre-checkout answer, successful-payment confirmation), `inline_bot` (inline article results) and `media_bot` (photo by URL and two-photo media group) examples with inline tests for their pure builders; CI now builds every example instead of only `echo`.

#### Handler metadata and command sync
- Added typed `HandlerMeta` per-handler metadata (name, chat action, callback-answer policy, throttle rule/key, bot commands) declared via `on_<kind>_with_meta` on `Dispatcher` and `Router`, replacing aiogram-style flags. The dispatcher sends the chat action before the handler, applies per-handler callback answers over the global toggle in both directions, skips throttled handlers, and exposes `ctx.handler_meta`; `DispatchReport` gains `handler` and `throttled`. `dispatch`/polling/webhook now need `bloodgram.util.RateLimiter` (provide `MemoryRateLimiter`).
- Added `sync_commands(bot, dispatcher)` / `Router.sync_commands(bot)` collecting metadata commands and `Command`/`CommandStart` filter names, deduplicated, published via validated `setMyCommands`; a filter command without a metadata description fails with `InvalidInput` before HTTP.
- Added 9 handler-metadata tests (builders, per-handler answer on/off, chat-action ordering, throttling, context visibility, command sync, missing-description rejection, router include).

#### Keyboard builders with adjust and validation
- Added `bloodgram.util.InlineKeyboardBuilder` and `ReplyKeyboardBuilder` with `add` (tops up the last row), `row`, `attach`, `adjust(sizes, repeat)` row re-chunking, `from_markup` option-preserving seeding, `button_count`, and validating `build()` (`BotError.InvalidInput` on row/total limits, empty text/rows, `callback_data` outside 1-64 bytes, wrong action-field count, bad URL schemes, copy-text/placeholder lengths, unknown style, misplaced pay/callback-game buttons, out-of-range request ids/quantities and poll types).
- Added missing button constructors: pay, login URL, copy text, switch-inline current/chosen chat, callback game, disabled, packed `inline_callback_button`, style/icon helpers, and request users/chat/managed bot/poll plus Web App reply buttons. Existing plain constructors are unchanged.
- Added 42 keyboard builder tests covering adjust modes and edge cases, builder composition, constructor encoding, and validation boundaries.

#### Formatted-text tree
- Added `bloodgram.util.TextNode` composable formatted-text tree (`plain`, `text_group`, `bold`, `italic`, `underline`, `strikethrough`, `spoiler`, `code`, `pre`, `blockquote`, `text_link`, `text_mention`, `custom_emoji`, `date_time`, layout helpers `as_line`/`key_value`): `render_text` computes UTF-16 entity offsets automatically and returns `ParsedText`, composing with `unparse_html`/`unparse_markdown_v2`/`split_text`; `text_from_parsed` rebuilds a tree from properly nested entities, dropping automatic/crossing spans. Empty formatting nodes emit no entity; formatting inside code/pre contributes text only.
- Added 10 tests: emoji/Cyrillic offsets, nesting, empty children, all entity kinds, code suppression, HTML round-trip, `text_from_parsed` inverse and crossing-drop, layout helpers, and a seeded generated-tree property test (span bounds, UTF-16 sliceability, render/from_parsed round-trip).

#### Typed registration for all update types
- Added typed registration for the remaining update kinds (`on_edited_message`, `on_channel_post`, `on_edited_channel_post`, `on_business_message`, `on_edited_business_message`, `on_guest_message`, `on_deleted_business_messages`, `on_message_reaction_count`, `on_widget_query`, `on_shared_widget_query`, `on_purchased_paid_media`, `on_my_chat_member`, `on_chat_boost`, `on_removed_chat_boost`, `on_managed_bot`, `on_subscription`, `on_stopped_message_generation`) on both `Dispatcher` and `Router`, with specific handlers running before combined message/chat-member handlers.
- Added `Dispatcher.allowed_updates()` deriving the subscription list from registered handlers; polling uses it automatically when `PollingConfig.allowed_updates` is `.None`, so opt-in types (chat_member, reactions, boosts) no longer silently stay unsubscribed.

#### Complete DefaultBotProperties
- Added `link_preview_options`, its sub-flag defaults (`link_preview_is_disabled`, `link_preview_prefer_small_media`, `link_preview_prefer_large_media`, `link_preview_show_above_text`), `show_caption_above_media` and `allow_sending_without_reply` to `DefaultBotProperties`; the generator now emits fill lines for every method supporting each field (link preview 3 methods, caption-above-media 10, reply parameters 24) and the generator audit test counts them, so no declared default is silently inert. Sub-flag defaults fill unset composite fields; `allow_sending_without_reply` fills `reply_parameters` only when present.
- Wiring audit fix: convenience helpers that hard-coded `disable_notification`/`protect_content` to `false` (`copy_messages_to`, `forward_messages_to`, `send_rich_message_of`, `post_story_of`, `repost_story_of`, `WidgetOptions`, `SharedWidgetOptions`) now take `Option<bool> = .None`, so bot defaults reach them when the flag is omitted. `BotConfig` no longer derives `Show` (it carries the token).
- Added 6 tests proving each new default reaches the request body and explicit values win, including the dispatcher action path: handler actions carry pre-encoded JSON, so the dispatcher now applies defaults via `apply_to_params_json` gated by the generated `defaultable_fields` catalog.

#### Offline test toolkit
- Added `bloodgram.test` update builders for all 29 Bot API update payload kinds plus `Other` (`all_update_builders()` returns one of each), actor helpers (`command_update` with a real `bot_command` entity, `reply_update`, `click_update`, `join_update`, `leave_update`, `promote_update`, `vote_update`, `pay_update`), and `CallLog` assertions over handler actions and captured stub requests (`methods`, `call_count`, `has_call`, `last_call`, `summary`).
- Added deterministic failure-injection recipes (`blocked_by_user`, `retry_after_failure`, `bad_request`, `unauthorized`, `chat_not_found`, `message_not_modified`, `internal_error`, `perturbed_failure`, `FailurePlan` queue, `stub_failure`) and generated `fake_result_json(method)` success envelopes for all 194 catalog methods with one-line `stub_method(token, method)` stubbing; 6 toolkit tests plus 1 generator test. Deliberately no stateful fake-Telegram world: actions and stub requests are already inspectable data.

#### Two-phase scoped middleware with declarative effects
- Added `MiddlewareEntry.outer/inner(name, scope, before)` with `MiddlewareScope.All/.Kind/.Router`, `MiddlewareDecision.Continue/.Stop` (with actions) and `.Throttle { key, rule, on_limit }` interpreted by the dispatcher via `bloodgram.util.RateLimiter` + `std.sys.Clock`, plus `with_after` post-processing in reverse order with `MiddlewareOutcomeInfo`. Outer entries run pre-match even when unhandled; inner entries run only when a handler filter matches; router scope uses the registering router name carried on handlers through snapshot-flattening. Legacy `use_middleware(fn)` remains as an outer all-updates entry.
- `Dispatcher.dispatch`, polling and webhook entry points now need `bloodgram.util.RateLimiter` (provide `bloodgram.util.MemoryRateLimiter` by default). 5 middleware tests (throttle deny/on-limit/clock recovery, outer/inner order and kind scope, unhandled outer-after, router scope, stop actions).

#### Filter extraction into handler context
- Added `FilterOutcome`, `CallbackMatch` and `evaluate_message`/`evaluate_callback`/`evaluate_inline`/`evaluate_update`; `matches_*` remain boolean wrappers with unchanged verdicts.
- Matched `Command`/`CommandStart` filters fill `ctx.command` (`name`/`mention`/`args`), matched callback `Equals`/`Prefix` fill `ctx.callback` (`data`/`prefix`/unpacked `parts`), and scalar captures (`command_args`, `text`, `query`, `callback_data`) merge into `ctx.data` for the matched handler only, so handlers no longer re-parse command args or callback data.
- Combinator semantics: `AllOf` merges inner outcomes (first command/callback wins, later entries overwrite), `AnyOf` keeps the first matching outcome, `NoneOf` discards inner extractions; a non-match extracts nothing and extraction does not leak across a `Skip` chain.
- Added 13 extraction tests (outcome contents, combinator merge/precedence, handler-visible `ctx.command.args`/`ctx.callback.parts`, no-extraction and skip-chain isolation).

#### Typed i18n catalog primitives
- Added `bloodgram.util` i18n helpers (`src/util/i18n.blood`): `Locale`, `parse_locale`/`locale_tag` (BCP 47 style tags with script skipping), `resolve_locale` (exact territory, then language, then default) for Telegram `language_code`, CLDR cardinal `plural_category` (Slavic one/few/many, Arabic six forms, French zero-or-one, invariant ja/zh/ko and common one/other languages), `PluralForms`/`plural_form`/`plural_message` with `{count}` interpolation, and `format_message` named-argument substitution.
- Translations stay ordinary Blood code: one locale enum plus exhaustive `match` per message key makes a missing translation a compile error instead of a gettext runtime fallback. Added runnable `examples/i18n_catalog.blood` English/Russian catalog (no token needed) and 10 tests.
#### Forward-compatible enum and union decoding
- Generated string enums now carry `Unrecognized(str)`: a value from a newer Bot API version decodes as `Unrecognized(raw)` instead of failing, `as_str()` returns the wire string for every variant, and re-encoding preserves the raw value. String enums are no longer `Copy` (the payload owns its string).
- Generated tagged, untagged and rich-text unions now carry `Unrecognized(std.json.Value)`: an unrecognized variant is preserved as raw JSON and re-encodes verbatim, so a new Bot API variant inside an update no longer breaks decoding of the whole update. Closed primitive unions (`ChatIdUnion`, `InputFileUnion`, `MaybeInaccessibleMessageUnion`) are unchanged. Exhaustive matches over these enums/unions need an `Unrecognized` arm.
- Added 10 forward-compatibility tests with synthetic future values (unknown enum, tagged/rich-text/untagged union variants, unknown forward origin inside a message, roundtrip preservation, malformed JSON still rejected).

#### Deterministic audit tests
- Added 4 deterministic audit tests: seeded 300-step fixed-window throttle oracle with clock rollback and invalid rules, nested generated attachment extraction for story/profile unions, repeated concurrent download order/request-count checks under `Tasks.Deterministic`, and exhaustive story active-period boundary validation.

#### Keyed rate limiting / throttling
- Added `bloodgram.util.RateLimiter` shareable service and thread-safe `MemoryRateLimiter` layer implementing fixed-window limits (`RateLimitRule`, `RateLimitDecision`) with `check`, `reset`, `clear`; `check_rate_limit` uses `std.sys.Clock`, while explicit `now_ms` checks are deterministic without a clock.
- Added user/chat/pair key helpers, invalid-rule denial, expiry/back-clock reset semantics, saturating window expiry and stale-bucket pruning beyond 1024 entries; 4 tests including `std.sys.Clock.Test.advance` and `PoolTasks` concurrency.

#### Bounded concurrent downloads
- Added `Bot.download_many_by_id(file_ids, max_concurrency = 4)` returning `Result<Vec<Vec<u8>>, BotError>` using `std.tasks.all_n` with cloned read-only `Bot` snapshots, order-preserving output, first-error cancellation and pre-flight validation (`max_concurrency == 0`, empty ids). Requires `std.tasks.Tasks`; works with `PoolTasks` and `Tasks.Deterministic`.
- Added 4 concurrency tests and documented thread-safety/capability constraints (sequential handler dispatch intentionally not made concurrent).

#### Story/profile nested uploads and remaining 10.5 helpers
- Generator now maps `InputStoryContentPhoto.photo`, `InputStoryContentVideo.video`, `InputProfilePhotoStatic.photo` and `InputProfilePhotoAnimated.animation` to `InputFileUnion`, extracts nested `.File` attachments for `postStory`, `editStory`, `setMyProfilePhoto` and `setBusinessAccountProfilePhoto`, and regenerated deterministic output; `InputSticker`/`InputMedia*` string fields were migrated later (see Nested attach:// typed uploads).
- Added validated story helpers `post_story_of`, `edit_story_of`, `repost_story_of`, `delete_story_of` (active periods 6/12/24/48 hours, video duration/cover checks, 0-2048 captions, nested multipart uploads).
- Added ephemeral helpers `send_ephemeral_text_to`, `send_ephemeral_callback_text_to`, `edit_ephemeral_message_text_of`, `edit_ephemeral_message_caption_of`, `edit_ephemeral_message_media_of`, `edit_ephemeral_message_reply_markup_of`, `delete_ephemeral_message_of` (ephemeral sending uses `sendMessage` with `ephemeral_message_parameters`; no `sendEphemeralMessage` exists in pinned schema).
- Added `answer_guest_query_of`, `approve_suggested_post_of`, `decline_suggested_post_of`, `set_commands_scoped_of`, `get_my_default_administrator_rights_of`, `set_my_default_administrator_rights_of`, `set_my_profile_photo_of`, `remove_my_profile_photo_of` with pre-flight validation and 7 runtime tests plus generator coverage.

#### Rich messages, widgets, bot profile and menu buttons
- Added rich/draft helpers: `send_rich_message_of`, `send_rich_message_draft_of`, `send_message_draft_of` with content-form, draft-id, thread-id and 4096-char text validation.
- Added widget helpers: `send_widget_of` (`WidgetOptions`), `send_shared_widget_of` (`SharedWidgetOptions`), `answer_widget_query_of`, `edit_message_widget_data_of`, `edit_shared_widget_data_of` with HTML/data/caption/dimension/cache-time validation.
- Added bot profile/command helpers: `get_my_name_of`, `set_my_name_of`, `get_my_description_of`, `set_my_description_of`, `get_my_short_description_of`, `set_my_short_description_of`, `get_my_commands_of`, `delete_my_commands_of` and menu button helpers `set_chat_menu_button_of`, `get_chat_menu_button_of` with language-code, length, type and Web App URL validation.
- Added 7 stub/validation tests covering payloads, documented boundaries and zero-request `BotError.InvalidInput` failures.

#### Business, gift/Stars, checklist, managed-bot and verification helpers
- Added gift/Stars helpers: `get_available_gifts_of`, `get_my_star_balance_of`, `get_user_gifts_of`, `get_chat_gifts_of` (typed `GiftQueryOptions`/`ChatGiftQueryOptions`), `convert_gift_to_stars_of`, `upgrade_gift_of`, `transfer_gift_of`, `delete_business_account_gift_of`, `get_business_account_star_balance_of`, `transfer_business_account_stars_of`, `get_business_account_gifts_of`.
- Added business account helpers: `get_business_connection_of`, `read_business_message_of`, `delete_business_messages_of`, `set_business_account_name_of`, `set_business_account_bio_of`, `set_business_account_username_of`, `set_business_account_profile_photo_of`, `remove_business_account_profile_photo_of`, `set_business_account_gift_settings_of`.
- Added checklist helpers (`send_checklist_of`, `edit_message_checklist_of`) with title/task validation and keyboard support.
- Added managed bot helpers (`get_managed_bot_token_of`, `replace_managed_bot_token_of`, `get_managed_bot_access_settings_of`, `set_managed_bot_access_settings_of`) and verification/emoji status helpers (`verify_chat_of`, `verify_user_of`, `remove_chat_verification_of`, `remove_user_verification_of`, `set_user_emoji_status_of`).
- Added 6 stub/validation tests covering payloads, documented boundaries and zero-request `BotError.InvalidInput` failures.

#### Media, file and sticker helpers
- Hardened existing URL/location helpers with local validation (`http`/`https` URLs without whitespace, captions 0-1024 UTF-16 units, chat ids, latitude -90..90 and longitude -180..180) and added `send_venue_to` and `send_live_photo_of`.
- Added file helpers `get_file_info_of`, `download_by_id` and `download_by_id_to` resolving `getFile` before downloading/saving bytes.
- Added sticker and sticker-set helpers: `get_sticker_set_of`, `get_custom_emoji_stickers_of`, `upload_sticker_file_of`, `create_new_sticker_set_of`, `add_sticker_to_set_of`, `delete_sticker_from_set_of`, `delete_sticker_set_of`, `replace_sticker_in_set_of`, `set_sticker_position_in_set_of`, `set_sticker_emoji_list_of`, `set_sticker_keywords_of`, `set_sticker_mask_position_of`, `set_sticker_set_title_of`, `set_sticker_set_thumbnail_of`, `set_custom_emoji_sticker_set_thumbnail_of`.
- Added `src/util/stickers.blood`: format/type constants, mask points, sticker-set name validation (including `_by_<suffix>` for new sets) and 9 tests covering validation boundaries, payloads and empty-string clearing flags.

#### Administration and forum helpers
- Added validated Bot helpers for moderation and chat administration: `restrict_member_of`, `set_chat_permissions_of`, `promote_member_of`, `delete_messages_of`, `copy_messages_to`, `forward_messages_to`, `edit_message_caption_of`, `edit_message_reply_markup_of`, `edit_message_media_of`, `unpin_all_messages_of`, `ban_sender_chat_of`, `unban_sender_chat_of`, and backward-compatible optional flags on `ban_member_of` (`until_date`, `revoke_messages`), `unban_member_of` (`only_if_banned`) and `pin_message_of` (`disable_notification`).
- Added invite/join-request helpers: `create_chat_invite_link_of`, `edit_chat_invite_link_of`, `revoke_chat_invite_link_of`, `export_chat_invite_link_of`, `create_chat_subscription_invite_link_of`, `edit_chat_subscription_invite_link_of`, `approve_chat_join_request_of`, `decline_chat_join_request_of`.
- Added forum topic helpers: `create_forum_topic_of`, `edit_forum_topic_of`, `close_forum_topic_of`, `reopen_forum_topic_of`, `delete_forum_topic_of`, `edit/close/reopen/hide/unhide_general_forum_topic_of`, `unpin_all_forum_topic_messages_of`, `unpin_all_general_forum_topic_messages_of`, `get_forum_topic_icon_stickers_of`.
- Added `src/util/admin.blood`: chat permission presets (`chat_permissions_read_only`, `chat_permissions_text_only`, `chat_permissions_full`), `chat_admin_rights_full`, forum topic icon color constants (`TOPIC_ICON_*`), `topic_icon_colors` and `valid_topic_icon_color`.
- Added 10 stub/validation tests covering payload serialization, boundary values and zero-request `BotError.InvalidInput` failures.

- Optional Redis-backed FSM storage: `RedisLink` service, `RedisTcp` transport layer, RESP2 command encoder/reply decoder and `RedisFsmStorage(prefix)` FSM layer.
- SQLite FSM schema versioning and automatic migration of legacy `fsm` tables to add `expires_at`, plus `SqliteStorageTtl(path, ttl_secs)` sliding-TTL layer with expiry checks and refresh on writes.
- Tests for RESP encoding/decoding, Redis FSM semantics, legacy SQLite migration and TTL expiry/refresh using `std.sys.Clock.Test`.
- Dispatcher error handlers: `ErrorHandler`, `Dispatcher.on_error` invoked when handler actions fail with a `BotError`; `Skip` tries the next error handler, `Handled`/`Stop` swallows the failure, error-handler FSM changes are persisted, and unresolved failures re-raise the original error.
- Tests for error-handler recovery, propagation without handlers and persisted error-handler FSM changes.
- Payment and game helpers on `Bot`: `send_invoice_of`, `answer_pre_checkout_of`, `answer_shipping_of`, `send_game_to`, `set_game_score_of` and `get_game_high_scores_of`.
- Deterministic property corpus tests for UTF-16 splitting/truncation, HTML escape/parse roundtrips and callback-data packing, including a fix so `split_text` never drops a code point when a positive `max_utf16` is smaller than the next surrogate pair.
- Inline/WebApp/prepared-message helpers on `Bot`: `answer_web_app_query_of`, `answer_inline_query_results`, `save_prepared_inline_message_of`, `save_prepared_keyboard_button_of`, `send_chat_join_request_web_app_of` and `answer_chat_join_request_query_of`, validating result ids, the 50-result/cache/offset limits, prepared button request kinds, HTTPS Web App URLs and join-request results.
- Telegram Stars, gift, paid-media and invoice-link helpers on `Bot`: `send_gift_to_user`, `send_gift_to_chat`, `gift_premium_subscription_to`, `refund_star_payment_of`, `get_star_transactions_of`, `send_paid_media_of` and `create_invoice_link_of` with `InvoiceLinkSpec`; helpers validate targets, character/byte limits, premium price pairs, Star ranges, XTR invoice rules and subscription periods.
- `BotError.InvalidInput` for pre-flight helper validation failures, formatted by `BotError.describe`.
- Stub-based tests for inline/WebApp/gift/Stars/payment helper requests and invalid-input rejection (8 tests).
- Nested router composition: `bloodgram.dispatcher.Router` with the full handler registration surface, `Router.include(child)` for ordered snapshot inclusion of handlers, middleware, error handlers and callback auto-answer flags, `Router.to_dispatcher()`, and `Dispatcher.include_router(router)` preserving the target dispatcher's `fsm_strategy`. Middleware is stored as `MiddlewareEntry` values so router inclusion can copy it safely alongside handler lists.
- `EventContext` coverage audit: table-driven test covering all 29 Update payload kinds plus unknown updates and variants; `context_for` now falls back to `DirectMessagesTopic.topic_id` for `thread_id` when `message_thread_id` is absent and synthesizes the private `Chat` for `business_connection` from `user_chat_id`.
- Generated surface audit tests: generator-level checks over the pinned schema for all 194 method structs, required/optional fields, attachment helpers (`.File`/`.String` branches), wrapper signatures and calls, catalog return types and `DefaultBotProperties` application; runtime stub tests for Bot API 10.5 method families (widgets, paid media, rich messages, guest queries, managed bots, verification, forums, gifts, Star balance, files, stories, checklists, message media) plus multi-file `sendLivePhoto`/`sendDocument` uploads and explicit default overrides (5 tests).
- Verified deterministic regeneration of `src/generated/` from the pinned schema (no generator output changes required).
- Transport/multipart/retry/webhook hardening tests (10 tests): boundary selection under collisions/70-char limits, decoded JSON escape conflict detection, build rejection, 300 KB payload preservation, filename/field-name/MIME/caption injection corpora, retry arithmetic invariants, malformed response/error envelope tables, Bot typed decode errors, webhook secret/status precedence and case-insensitive secret header names in `WebhookApp`.
- End-to-end integration tests (3 tests): nested Router hierarchy with memory FSM scene flow, multi-action handlers, auto-answered callback, error-handler recovery; stateless `WebhookApp` + `WebhookRouter` backed by `SqliteStorage` persisting scenes across requests; `RedisFsmStorage` state across rebuilt routers.
- Tests for nested router handler ordering, middleware order, error-handler precedence, callback auto-answer propagation and `include_router` behavior (5 tests).
- Extended deterministic fuzz-style corpus tests (20 tests): HTML/MarkdownV2 escape and unparse/parse coverage invariants across Unicode/emoji texts, malformed markup tables, UTF-16 surrogate span alignment, multipart boundary/filename/MIME edge cases, callback codec size/segment corpora and `parse_command` corpora.

### Changed

#### Nested attach:// typed uploads
- Breaking (unreleased main): every schema `String` field documenting `attach://` uploads is now generated as `InputFileUnion` instead of plain `str`: `InputMedia*` media/thumbnail/cover/live-photo photo, `InputPaidMedia*` media/thumbnail/cover/photo and `InputSticker.sticker` (story/profile fields already were). Use `.String(file_id_or_url)` for existing files/URLs and `.File(InputFile { ... })` to upload; JSON encoding is unchanged (`attach://<name>` for files).
- Generated `attachments()` helpers now collect nested files for `sendMediaGroup`, `editMessageMedia`, `editEphemeralMessageMedia`, `sendPaidMedia`, sticker-set methods, `sendPoll` media/options and rich-message methods, so wrappers upload them as multipart parts automatically. Added `media_photo_file`/`media_video_file`/`media_document_file`/`media_audio_file` builders; existing `media_*` string helpers keep their signatures.
- Added 5 nested-attach runtime tests and 1 generator audit test.

- Upgraded the pinned Blood toolchain to 0.0.26: `workspace.blood`, `package.lock` (all Blood packages at commit `5e39bf1df33b6f948a10ad29dc8060682bf0233d`, `refs/tags/v0.0.26`), CI `setup-blood` pin, `blood-resource.json` metadata and current docs. Added the direct `http` dependency required by 0.0.26's undeclared-package-reference check in `examples/package.blood`.

### Fixed

- Repaired merge artifacts in dispatcher, router, filters, bot defaults, polling/webhook and tests after the metadata/filter-extraction/i18n/typed-registration batches; restored `RateLimiter`/`InputFileUnion` wiring and full 548-test / check / lint / build gates.
- Fixed integration issues in the new examples, handler metadata, and nested attach uploads: `MemoryRateLimiter` wiring in examples/tests/WebhookApp, typed `InputFileUnion` media fixtures, error propagation in metadata helpers, polling report cloning, and handler metadata HTTP assertion URLs.
- Transport errors no longer leak the bot token: HTTP client errors embed the request URL (`/bot<token>/<method>`), so `execute_raw` and `Bot.download_file` now redact the token from URLs, detail strings and UTF-8 response bodies (`bloodgram.errors.redact_transport_error`) before wrapping in `BotError.Transport`; `BotError.describe()` includes the redacted transport detail. Removed the `Show` derive from `BotConfig`, which carries the token. Regression tests cover redaction of request/response errors and token absence in stubbed transport failures.

#### Media-group validation and download cap
- `Bot.send_media_group_of` now validates 2-10 items, non-empty media, caption length (1024) and parse_mode coupling before HTTP, matching the other helpers; `edit_message_media_of` and `edit_ephemeral_message_media_of` validate replacement media the same way.
- File downloads use a separate `TransportConfig.max_download_bytes` cap defaulting to 20 MiB (the Telegram bot download limit) instead of the 8 MiB API response cap, which rejected legitimate large files.

#### Polling and webhook robustness
- Polling dispatch failures are routed into `PollOutcome.failures` / `PollRunOutcome.failures` with update ids; the offset still advances past poison updates.
- Added `run_polling_controlled` with shared `PollingControl` handle (`duplicate()` for the run) graceful shutdown, exponential fetch-error backoff (`polling_backoff_ms`, bounded jitter), `max_fetch_errors`, `drop_pending`, and atomic offset persistence (`save_offset` / `load_offset`). `run_polling` now backs off on retryable fetch failures instead of dying on the first one.
- Webhook production paths fail closed: `handle_webhook_strict` and `WebhookApp` return 500 without a valid secret; added `valid_webhook_secret` and pre-flight secret validation in `set_webhook_url`. The webhook example now requires `TELEGRAM_WEBHOOK_SECRET`.
- Added 10 polling/webhook robustness tests.

- Audit hardening: RESP decoder rejects oversized bulk lengths and arrays nested deeper than 128 without trapping; `poll_once` saturates the next offset at the largest update id; `Bot.download_file` rejects file paths that escape the file endpoint (`..`, absolute, query/fragment, encoded or empty segments) with `InvalidInput` before any request; `retry_delay_ms` caps delays at the largest sleepable millisecond value.
- Merged PR #11 audit fixes: CR/LF and case-insensitive HTML attributes, escaped backtick MarkdownV2 fences, overflow-safe adjacent entity merge, saturated SQLite TTL with transactional serialized writes/busy timeout, full i64 RESP decoding/CRLF validation and atomic per-field Redis updates, generic-handler callback auto-answer tracking and error-handler FSM context propagation; regression tests added.
- PR #10: `parse_html` now supports `<span class="tg-spoiler">` and `<tg-time unix="..." format="...">`, validates time formats against `r|w?[dD]?[tT]?`, rejects invalid unix/format/span classes, and `unparse_html` renders `date_time` entities with escaped attributes.
- PR #9: `auto_answer_callbacks` no longer sends a duplicate `answerCallbackQuery` when a callback handler or error handler already answered the same callback id; completed action counts and answered state survive partial action failures and error-handler recovery.
- Fixed `choose_boundary` producing an invalid >70-character boundary when a 70-character base collided; suffixes now truncate the stem to fit the limit.
- Fixed `boundary_conflicts` missing boundary markers hidden in JSON escapes (`\uXXXX`) or nested parameter values; it now scans decoded JSON recursively, and `build` rejects conflicting boundaries.
- Fixed `retry_delay_ms` spinning `attempt` iterations when `base_ms` was zero; zero base or max now returns 0 immediately.
- Fixed `parse_response` accepting `ok=true` bodies on non-2xx HTTP statuses; such responses now fail with `BadResponse`.
- Hardened webhook secret comparison to constant time and kept 403 secret checks ahead of JSON decoding.
- Fixed EventContext thread/chat gaps found by the coverage audit (direct-messages topic thread fallback and business-connection private chat synthesis).
- Hardened multipart encoding: `valid_boundary` rejects invalid boundary tokens, `build` refuses invalid boundaries, `boundary_conflicts`/`choose_boundary` prevent boundary collisions with parameters and file bytes, `Bot.call_raw` selects a non-colliding boundary automatically, MIME headers sanitize control characters and empty MIME falls back to `application/octet-stream`, and filenames/field names collapse control characters.
- Fixed `unparse_html` to escape attribute quotes in pre language and custom emoji ids.
- Fixed `unparse_markdown_v2` to merge adjacent identical entities so consecutive italic/underline markers are not reinterpreted as the wrong entity type.
- PR #4 follow-ups merged: `EventContext` fills `user` from chat boost/removed boost sources; HTML5 numeric character reference rules (NUL, surrogates and out-of-range map to U+FFFD; C1 controls use the Windows-1252 mapping table); generator `is_file_param` helper and `uploadStickerFile` multipart regression test.
- Imported the audit fixes from PR #3 (merged): safe `retry_after` cap without integer overflow; MIME header CRLF sanitization; `InputFile` attachment collection for `setChatPhoto`, `setWebhook` and `uploadStickerFile`; `RichTextMention` uses the `mention` tag while `text_mention` stays for user mentions; venue variants decode before location subsets; `EventContext` fills user/chat/thread for all update payloads; case-insensitive command mentions; root scene detection in `is_in_scene`; accurate `scene_leave` docs; UTF-16 slice overflow guard; strict deep-link username validation; whitespace-aware `parse_command` trimming; HTML quoted-attribute tag ends and numeric character references; MarkdownV2 pre escapes, link labels with formatting/code spans/escapes, identical-span closing order and missing-user mentions; LivePhoto media conversion.
- Fixed `split_text` to include the next whole code point when a positive `max_utf16` cannot fit it instead of stopping early and dropping remaining text.

### Documentation

- PR #5-#8 documentation and doc-comment corrections merged: fresh-project install/grants steps, compiling cookbook snippets, API reference/comment fixes, release-history/test-count/workflow-path/provenance fixes.
- Added a production webhook deployment guide to `docs/COOKBOOK.md`: stateless `WebhookRouter` with nested `Router`, persistent SQLite/Redis FSM storage, Caddy/Nginx TLS reverse proxy configs, systemd unit, secret rotation, status-code behavior and staging verification commands.
- Synchronized README, GUIDE, COOKBOOK, TESTING, GETTING_STARTED, PLAN, ROADMAP, DESIGN, SECURITY, AGENTS and DEVLOG with the post-1.1 batches on `main`, the Blood 0.0.26 pin and the 386-test suite; corrected layout maps, CI description, scene-helper guidance and cookbook snippet style.
- Added the BloodPkg README badge (PR #12).
- Final release sync of CHANGELOG/PLAN: Unreleased regrouped by change type, stale totals removed, PLAN status and remaining gaps reconciled with `main` (548 tests).

## [1.1.0] - 2026-12-28

Additive release on Blood 0.0.25. Suite: **196 tests**.

### Added
- `Dispatcher.merge` combines handlers from another dispatcher/router into an existing dispatcher (middleware remains on the source dispatcher).
- `util.parse_command` parses `/command@username args` into the command name and argument tail.
- Tests for dispatcher merging and command parsing.

### Changed
- Documentation, toolchain references and package metadata synchronized across `README.md`, `docs/GUIDE.md`, `AGENTS.md`, `package.blood`, `blood-resource.json`, `docs/PLAN.md`, `docs/ROADMAP.md` and `CHANGELOG.md`.
- Package version on `main` is `1.1.0`; install commands reference `@v1.1.0`.
- Expanded the documentation set with getting-started, cookbook and testing guides plus consolidated release notes.

### Fixed
- Corrected generated type count from 393 to 395 structs (plus 37 unions, 38 enums, 194 method parameter structs and 193 typed `Bot` wrappers).
- Fixed the non-compiling FSM strategy example in `docs/GUIDE.md`.
- Reordered changelog entries newest-first and moved stale `Unreleased` items into the `1.0.0` release where they shipped.
- Removed stale Blood `0.0.23` references in favor of the pinned `0.0.25` toolchain.

### Documentation
- Restored consistent status, version, install tag, test count and feature descriptions across all documents.

## [1.0.0] - 2026-12-28

First stable release on Blood 0.0.25, pinned to Telegram Bot API 10.5. Suite: **194 tests** at the release commit.

### Added

#### Generated Bot API 10.5 surface
- Pinned Bot API 10.5 schema snapshot under `schema/` and deterministic Blood generator under `tools/botapi_gen`.
- 38 enums, 395 structs, 37 unions, 194 method parameter structs, method catalog and 193 typed `Bot` wrappers generated under `src/generated/`.

#### Bot client and transport
- `bloodgram.bot.Bot` with typed calls, raw calls, file uploads/downloads, cached `get_me`/`username` and `DefaultBotProperties` application.
- HTTP transport on `pkg/http` with JSON and multipart bodies, timeouts, retry classification, exponential backoff, response-size limits and typed `TelegramError`/`BotError`.
- Token validation and redaction helpers, multipart encoder with `attach://` handling and file quoting.
- Convenience helpers for text/HTML/MarkdownV2 messages, URL media of all kinds, media groups, locations, contacts, polls/quizzes, dice, video notes, long messages, chat actions, webhook setup/removal, message forwarding/copy/edit/delete/pin, chat management, member moderation and callback answers.

#### Dispatcher, filters and actions
- Dispatcher with typed handlers for messages, callbacks, inline queries, chosen inline results, polls, poll answers, pre-checkout, shipping, join requests, reactions, business connections, chat member updates and generic updates.
- Handler results (`Handled`, `Skip`, `Stop`), declarative actions, middleware chain with `Continue`/`Stop`, workflow data, FSM loading/applying and automatic callback answering.
- Filters for commands, command start, text, chat type, update kind, callback data, inline query prefixes, state, scenes, chat member transitions, chat/user ids, custom predicates and `AnyOf`/`AllOf`/`NoneOf` combinators.

#### FSM and scenes
- `FsmStorage` service contract, `MemoryStorage` and SQLite-backed `SqliteStorage` on `pkg/bsqlite`.
- `FsmStrategy` isolation modes, typed `FsmContext` helpers and scene/wizard state helpers with history.

#### Polling and webhooks
- Long polling with `poll_once` and `run_polling`.
- Webhook handler with secret-token validation and `WebhookApp` layer using `WebhookRouter` to build a stateless dispatcher per request.

#### Utilities and formatting
- UTF-16 length/to-byte/slice helpers, `truncate_text`, `split_text`, HTML and MarkdownV2 escaping.
- Entity builders, `parse_html`, `parse_markdown_v2`, `unparse_html` and `unparse_markdown_v2` with nested/crossing entity support.
- Inline/reply keyboard builders including WebApp, switch-inline, contact and location buttons; media group builders.
- Callback-data pack/unpack helpers, deep-link and start-payload helpers.
- WebApp `initData` HMAC validation and Telegram Login Widget verification.

#### Testing, examples and tooling
- Offline update builders and action inspection helpers in `bloodgram.test`.
- Runnable examples: `echo`, `echo_bot`, `fsm_form`, `webhook_bot`.
- CI workflow pinned to Blood 0.0.25 with lock check, check/test/lint, smoke example build/run and daily cache pruning.
- Documentation set (`README`, guides, design notes, roadmap, plan, security policy, development log) and Awesome Blood manifest.

### Fixed
- Restored passing lint/check/test gates after Blood 0.0.25 upgrade and documentation corrections.

## [0.1.0] - 2026-12-27

First public pre-alpha preview on Blood 0.0.23.

### Added
- Initial Bot API 10.5 schema snapshot and code generator.
- Typed errors, token utilities, HTTP transport, multipart uploads and typed `Bot` client.
- Dispatcher core with typed handlers, filters, actions, middleware and `EventContext`.
- FSM storage contract with in-memory and SQLite backends, scene helpers.
- Long polling, webhook handling and `WebhookApp`.
- Initial formatting, keyboard, callback, deep-link and WebApp utilities.
- Offline test helpers, examples, CI workflow and initial documentation.

[Unreleased]: https://github.com/BlindMaster24/bloodgram/compare/v1.1.0...HEAD
[1.2.0]: https://github.com/BlindMaster24/bloodgram/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/BlindMaster24/bloodgram/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/BlindMaster24/bloodgram/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/BlindMaster24/bloodgram/releases/tag/v0.1.0
- Examples: webhook callback answer + /start reply, FSM age validation + /cancel, inline chosen-result handler, with unit tests in the examples.
