# Changelog

All notable changes to bloodgram. Format follows Keep a Changelog; versions use semantic versioning.

## [Unreleased]

### Fixed

- Aligned `package.blood`, `blood-resource.json`, documentation counts and Blood toolchain references with the `v1.1.0` release on `main`. The already-published `v1.1.0` tag still declares package version `0.1.0`.

## [1.1.0] - 2026-12-28

Additive release (196 tests): Dispatcher.merge for composing router dispatchers, util.parse_command command/args parser, additional bot media/admin/poll helpers, deterministic UTF-16/callback corpus tests.

## [1.0.0] - 2026-12-28

Stable API release on Blood 0.0.25 (194 tests, green CI). Includes the complete Bot API 10.5 generated surface, transport, dispatcher/middleware/filters/FSM (Memory + SQLite), scenes, polling/webhook, formatting/entities, keyboards/media/callback helpers, HMAC validation and examples. See docs/ROADMAP.md for the post-1.0 additive backlog.

### Added

- `unparse_html` and `unparse_markdown_v2` utilities rendering MessageEntity lists with UTF-16 spans, nested/crossing tags, links, pre language and HTML-only blockquote/custom_emoji.
- Telegram Login Widget verification: `AuthWidgetData`, `auth_widget_check_string`, `verify_auth_widget`, `verify_auth_widget_query`.

## [0.1.0] - 2026-12-27

First public pre-alpha release, on Blood 0.0.23.

### Added

- Pinned Telegram Bot API 10.5 schema snapshot (schema/) and deterministic Blood code generator (tools/botapi_gen): 38 enums, 395 structs, 37 unions, 194 method parameter structs, catalog, and 193 typed Bot wrappers.
- Typed errors and token utilities: TelegramError with retry_after/migrate_to_chat_id, BotError, error parsing, bot token validation and redaction.
- HTTP transport on pkg/http: JSON and multipart bodies, uploads/downloads, timeouts, retry classification and exponential backoff; multipart encoder with attach:// handling and quoting.
- Bot client: DefaultBotProperties applied by wrappers, cached getMe/username, typed calls, call_with_files, call_empty, download_file, call_raw.
- Dispatcher: typed handlers for messages, callback/inline queries, chat member, polls, checkout, shipping, join requests, reactions, business connections and generic updates; Skip/Handled/Stop results, actions executed by the bot, middleware chain, EventContext with user/chat/state/fsm_data/data.
- Filters: Command/CommandStart, Text/TextContains, ChatType, UpdateKind, State, Callback Equals/Prefix, Inline QueryPrefix, Custom, and AnyOf/AllOf/NoneOf combinators.
- FSM: FsmStorage service, MemoryStorage and SqliteStorage (pkg/bsqlite), FsmContext helpers, strategies (UserInChat, Chat, ChatTopic, GlobalUser, Global), scene state helpers.
- Long polling (poll_once, run_polling) and webhook handling (handle_webhook, WebhookApp layer with WebhookRouter service for thread-safe dispatcher construction).
- Utilities: UTF-16 length/offset/slice, HTML and MarkdownV2 escaping, entity builders, inline/reply keyboard builders, callback-data pack/unpack, deep links/start payloads, WebApp initData HMAC validation.
- Offline test helpers: update builders, action inspection helpers.
- Examples: echo (smoke), echo_bot (polling), fsm_form (scenes), webhook_bot (WebhookApp + WebhookRouter).
- Documentation: README, docs/GUIDE.md, docs/DESIGN.md, docs/PLAN.md, docs/DEVLOG.md, AGENTS.md, SECURITY.md, blood-resource.json.
- CI: pinned actions, package fetch before lock check, Blood store cache, daily cache pruning keeping newest three entries.

### Known limitations (post-0.1.0 roadmap)

Nested routers and error middleware, ChatMemberUpdatedFilter, media groups, auth widget validation, Redis storage, full HTML/MarkdownV2 parse/unparse, and blueprint/actors test-world APIs remain open items tracked in docs/PLAN.md.
