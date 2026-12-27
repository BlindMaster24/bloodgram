# bloodgram roadmap

Status legend: [x] done, [~] in progress, [ ] pending.

## Phase 1 — Foundation and Bot API 10.5 codegen
- [x] 1.1 Workspace scaffold: Blood library, examples member, CI, tests, build.
- [x] 1.2 Pinned Bot API 10.5 schema snapshot (`schema/botapi-10.5.json`, `schema/enums.json`, `schema/unions.json`) and deterministic generator `tools/botapi_gen`.
- [x] 1.3 Generate string enums, structs and unions under `src/generated/enums/` and `src/generated/types/` with JSON roundtrip tests (38 enums, 393 structs, 37 unions; 20 tests).
- [x] 1.4 Generate 194 Bot API method parameter structs and catalog (return types, ALL_METHODS); 12 new tests cover catalog, encoding, required fields, InputFile attach URIs.

## Phase 2 — Transport and Bot client
- [x] 2.1 Typed Telegram API errors (TelegramError with code/description/retry_after/migrate_to_chat_id), BotError, token validation and redaction; 8 tests.
- [x] 2.2 HTTP transport on `pkg/http` (HTTP/2 + TLS): JSON and multipart bodies, upload/download, timeouts, retry classification and backoff with stub/fault tests.
- [x] 2.3 `Bot`: DefaultBotProperties applied by wrappers, cached getMe/username, 193 generated typed wrappers, InputFile attachments, file download, raw call.

## Phase 3 — Dispatcher, filters, middleware
- [x] 3.1 Update model helpers: UpdateKind, kind_of, message_of, unknown updates fall through to generic handlers.
- [~] 3.2 Dispatcher: typed handlers, Skip/Stop bubbling, middleware chain, workflow data on EventContext; nested routers and error handlers pending.
- [~] 3.3 Filters: Command/CommandStart, Text, ChatType, UpdateKind, Callback Equals/Prefix, Inline QueryPrefix, Custom predicates; StateFilter, CallbackData Equals/Prefix, ChatMemberUpdatedFilter transitions, combinators done.
- [~] 3.4 Middleware chain and typed EventContext (user/chat/state/data); error middleware pending.
- [x] 3.5 Long polling (`poll_once`, `run_polling`), `handle_webhook` with secret-token validation and `WebhookApp` layer with `WebhookRouter` service; 12 tests.

## Phase 4 — FSM, scenes, storage
- [x] 4.1 FSM: EventContext.state/fsm_data, FsmChange on HandlerOutput, strategies, dispatcher load/apply, FsmContext API; 6 tests.
- [x] 4.2 FSM storage contract (`FsmStorage` service), keys/strategies, `MemoryStorage`; 9 tests.
- [~] 4.3 Sqlite storage on `pkg/bsqlite` implemented in src/fsm/sqlite.blood (open/create table, load/save/clear/set_state/set_data/clear_data); 3 tests; TTL/migrations pending.
- [ ] 4.4 Optional Redis storage on `pkg/redis`.
- [~] 4.5 Scenes: pure enter/enter_step/leave/step_change, history stack in FSM data, HandlerOutput.with_fsm_changes, dispatcher integration; 3 tests; scene actions/wizard builders pending.

## Phase 5 — Utilities and test world
- [x] 5.1 Formatting: UTF-16 helpers, escaping, entity builders, unparse_html/unparse_markdown_v2, parse_html and parse_markdown_v2 to text+entities (9 formatting parser tests); 22+ formatting tests.
- [~] 5.2 Keyboards, callback-data codec, media groups, deep links, WebApp initData HMAC validation, Login Widget auth validation (raw query + struct), backoff; callback-answer/chat-action middleware pending.
- [ ] 5.3 `bloodgram.test`: fake Telegram world (updates, call log, overrides, actors), offline run through real dispatcher.

## Phase 6 — Docs, examples, release
- [ ] 6.1 Examples (echo bot, FSM bot, webhook bot), docs, CHANGELOG; tests compile examples.
- [ ] 6.2 Hardening: fuzz/property/differential tests, audit unsafe/caps/secrets, CI matrix, tag `v0.1.0`, git dependency check.

## Principles
- Zero `std.Unsafe`; explicit `pub`/`priv`; English code, docs, commits; no placeholders.
- Every feature has meaningful tests (behavior, edge cases, failures, roundtrips).
- aiogram is a design reference; Blood-specific redesigns are recorded in `docs/DESIGN.md`.
- Separate `bloodmt` (MTProto) repository follows after bloodgram foundation.
