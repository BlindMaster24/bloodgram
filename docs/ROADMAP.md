# bloodgram roadmap

## Release status

### 1.1.0 — 2026-12-28

Current stable core release, 196 tests on Blood 0.0.25:

- Everything shipped in 1.0.0.
- `Dispatcher.merge` for composing routers.
- `util.parse_command` command/argument parser.
- Synchronized documentation, guides, metadata and package version.

### 1.0.0 — 2026-12-28

First stable release, 194 tests at the release commit:

- Pinned Bot API 10.5 schema, deterministic generator (38 enums, 395 structs, 37 unions, 194 method parameter structs, 193 typed `Bot` wrappers).
- Transport: `pkg/http` client with JSON/multipart, uploads/downloads, timeouts, retry classification/backoff, typed errors, token validation/redaction, `DefaultBotProperties`.
- Runtime: dispatcher with typed handlers, `Handled`/`Skip`/`Stop`, middleware, declarative actions, automatic callback answering and workflow data.
- Filters for commands, text, chat type, update kind, callbacks, inline queries, state, scenes, chat member transitions, chat/user ids, custom predicates and combinators.
- FSM: `FsmStorage` service, `MemoryStorage`, `SqliteStorage`, isolation strategies, typed `FsmContext` helpers, scene/wizard helpers with history.
- Polling (`poll_once`, `run_polling`) and webhooks (`handle_webhook`, `WebhookApp` + `WebhookRouter` with secret validation).
- Utilities: UTF-16 helpers, HTML/MarkdownV2 escaping, parsers/unparsers, entity builders, keyboards, media groups, callback codecs, deep links/start payloads, WebApp and Login Widget HMAC verification, text splitting.
- Bot convenience helpers for text, media, polls/quizzes, contacts, locations, dice, chat actions, webhooks, chat/member management, callback answers.
- Offline test helpers, four examples, CI pinned to Blood 0.0.25, complete documentation.

### 0.1.0 — 2026-12-27

Initial pre-alpha preview on Blood 0.0.23 (schema, generator, client, dispatcher, FSM, polling/webhooks, initial utilities).

## Versioning policy

`bloodgram` follows Semantic Versioning:

- **Patch (1.1.x)** — backward-compatible bug fixes and documentation corrections.
- **Minor (1.x.0)** — backward-compatible additions (new helpers, optional fields with defaults, new modules).
- **Major (x.0.0)** — breaking changes (removed/renamed public APIs, changed required fields, changed semantics).

Every release updates `CHANGELOG.md`, `package.blood`, `blood-resource.json`, README status and this roadmap.

## Post-1.1 backlog (additive, 1.x)

All items below are done on `main` and unreleased; the package version is still `1.1.0` and the next minor release has not been cut yet. Remaining known gaps are tracked in [PLAN.md](PLAN.md).

- [x] Optional Redis FSM storage (RESP2 codec + `FsmStorage` layer) — on main, unreleased.
- [x] SQLite FSM TTL and schema migrations — on main, unreleased.
- [x] Dispatcher error handlers and nested `Router` composition (`include`, `to_dispatcher`, `include_router`) done on main (unreleased).
- [x] Payment/game, inline/WebApp/prepared-message and Stars/gift/paid-media/invoice-link Bot helpers with pre-flight validation done on main (unreleased).
- [x] Deterministic property corpus tests and full parser/formatter/multipart fuzz hardening done on main (unreleased).
- [x] Expanded cookbook examples for production webhook deployment (reverse proxy TLS, systemd, persistent storage, secret rotation, status checks) — done on main, unreleased.
- [x] EventContext coverage audit over every UpdateKind and variant (direct-messages topic thread fallback, business-connection chat synthesis) — on main, unreleased.
- [x] Generated Bot API 10.5 surface audit over all 194 schema methods (generator field/wrapper/return/default/attachment tests and runtime stub tests for new method families) — on main, unreleased.
- [x] Transport/multipart/retry/webhook hardening (boundary selection/conflict fixes, zero-base backoff guard, strict response status handling, constant-time webhook secret compare, deterministic property corpora) — on main, unreleased.
- [x] End-to-end integration tests for nested routers + Memory/SQLite/Redis FSM + error handlers + auto-answer callbacks + WebhookApp — on main, unreleased.
- [x] Administration/forum helper batch: moderation, bulk messages, caption/media edits, invite/subscription links, join requests, forum topics, permission/admin-rights presets and topic icon colors — on main, unreleased.
- [x] Media/file/sticker helper batch: media URL/coordinate/venue/live-photo validation, download-by-id helpers, full sticker/sticker-set helper family and sticker validation constants — on main, unreleased.
- [x] New 10.5 surface helper batch: business accounts, gift/Stars queries and transfers, checklists, managed bots, verification and emoji status — on main, unreleased.
- [x] Rich message/widget/profile helper batch: rich messages/drafts, interactive widgets, bot profile/commands, chat/default menu buttons — on main, unreleased.
- [x] Nested story/profile upload extraction in generator plus validated story, ephemeral, guest, suggested-post, scoped-command, default-admin-rights and profile-photo helpers - on main, unreleased.
- [x] Optional bounded concurrent download batch via `std.tasks.all_n` with PoolTasks and deterministic scheduler tests - on main, unreleased.
- [x] Per-chat/user fixed-window rate limiter (`RateLimiter`/`MemoryRateLimiter`) with Clock.Test deterministic tests - on main, unreleased.
- [x] Deterministic audit tests for throttling, nested attachment extraction, concurrent download ordering and story period boundaries - on main, unreleased.
- [x] Local Bot API server and Telegram test environment presets (`ApiServer`), local-mode disk downloads with root guard and raised cap - on branch, unreleased.

New items move into `docs/PLAN.md` when actively scheduled.