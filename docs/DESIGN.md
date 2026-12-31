# bloodgram design notes

## Goals

- Provide a complete, typed Telegram Bot API 10.5 client and runtime for Blood.
- Keep I/O at the edges and make protocol logic deterministic and testable offline.
- Match aiogram's concepts without copying Python runtime introspection.
- Zero `std.Unsafe`; explicit `needs`/`fails` in signatures.

## Layering

```
examples/          runnable programs
tests/             offline unit/integration suites
src/test/          fake updates and action accessors
src/util/          pure text, entities, keyboards, links, admin/sticker presets and validators, rate limiting, webapp crypto helpers
src/dispatcher/    handlers, filters, middleware, actions, update events
src/fsm/           FsmStorage contract, MemoryStorage, SQLite/TTL, Redis, scenes, context
src/polling.blood  getUpdates loop
src/webhook.blood  webhook handler + http.App layer
src/bot/           Bot client, transport, multipart, convenience helpers, concurrent downloads
src/types/         handwritten InputFile and union helpers
src/generated/     generated code only (enums, types, methods)
tools/             deterministic generator
schema/            pinned Bot API 10.5 snapshot + metadata
```

Dependencies point downward: `util` is pure apart from service-backed rate limiting (`RateLimiter`/`MemoryRateLimiter`); `fsm` depends on std, `pkg/bsqlite` for SQLite storage and `std.sys.Net` for the Redis TCP transport; `dispatcher` depends on types/fsm/util; `polling`/`webhook` compose dispatcher and bot; `bot` depends on transport, generated methods and util validators/presets, with `std.tasks.Tasks` only for bounded concurrent downloads.

## Generated data model

- Concrete Bot API types are Blood structs generated from `schema/botapi-10.5.json`. Required fields are plain types; optional fields are `Option<T>` with `.None` defaults and `@std.Json(omit_empty: true)` so requests omit unset fields.
- String enums from Bot API are generated as Blood enums with `@std.Json(rename: ...)` values.
- Union types are generated as Blood enums with payload variants and a handwritten `std.Json` implementation: tagged by the discriminator field where the Bot API defines one, try-decode for untagged object unions, and explicit handling for `ChatId`, `InputFileOrString`, `MaybeInaccessibleMessage` and `RichText`.
- `InputFile` is a handwritten upload descriptor (`attach_name`, `filename`, `data`, `mime_type`) serialized as `attach://<name>` with multipart file parts.
- The generator is a deterministic Blood program (`tools/botapi_gen.blood`); regenerating from the pinned schema reproduces `src/generated/` byte-for-byte.

## Bot client and transport

- `Bot` owns token, transport configuration, retry policy, defaults and cached profile. Generated wrappers apply `DefaultBotProperties` for fields the method supports and route requests with files through `call_with_files`.
- `transport.execute_with_retry` classifies failures: retryable API statuses (`429`, `5xx`) and retryable transport failures use exponential backoff bounded by `retry_max_ms`; a positive server `retry_after` hint is honoured as the requested wait (clamped only to the largest sleepable delay). Retries apply to every method by default (`max_retries = 2`), including non-idempotent ones, so a post-processing timeout can duplicate a request; callers who cannot tolerate duplicates set `max_retries = 0`. This is a known limitation, not idempotency safety.
- `multipart.build` turns top-level `attach://` fields into file parts and sends remaining files by `attach_name`. Boundaries are validated (`valid_boundary`) and `choose_boundary` appends `_N` with 70-character-safe stem truncation until `--boundary` does not appear in decoded JSON parameter values (recursive scan incl. escapes/arrays/objects) or file bytes; `build` rejects invalid or conflicting boundaries and `Bot.call_raw` selects safely automatically. Filenames, field names and MIME headers sanitize control characters; empty MIME falls back to `application/octet-stream`.
- `parse_response` validates the JSON envelope and rejects `ok=true` responses paired with non-2xx HTTP statuses; `retry_delay_ms` guards zero base/max and overflow, using positive server `retry_after` hints as-is (clamped only to the largest sleepable delay) and bounding only exponential backoff by `max_ms`.
- `handle_webhook` compares the secret token in constant time before decoding JSON; `WebhookApp` maps missing/wrong secrets to 403, malformed/invalid UTF-8 bodies to 400, unknown routes to 404, recovered/unhandled valid updates to 200 and dispatch failures to 500.
- Multipart/filename sanitization collapses CRLF to a single space and other C0/DEL controls to spaces to prevent header injection.
- A command `@mention` on a fresh `Bot` resolves the username lazily through `getMe` before matching, so group commands work without callers prefetching `getMe`; plain commands make no extra request. Polling caches the identity across batches and `WebhookApp` caches it in shared state, so later updates reuse it; a manual loop can call `get_me` once, carry the cache returned by `dispatch_with_identity`, or pass a mutable cache to `dispatch_with_identity_mut` (updated before dispatch so it survives failures). Concurrent first webhook requests may both resolve the identity once before the shared cache is filled.
- Errors are typed: `TelegramError` preserves code, description, `retry_after`, `migrate_to_chat_id`; `BotError` wraps API, transport, token, response, decode, storage and pre-flight input validation (`InvalidInput`) failures.
- Rate limiting is a keyed fixed-window utility (`bloodgram.util.RateLimiter` / `MemoryRateLimiter`) protected by `std.sync.Mutex` in `Shared`, accepting explicit milliseconds or `std.sys.Clock`; decisions include `allowed`/`remaining`/`retry_after_ms`, invalid rules are denied without state, and stale buckets are pruned past 1024 entries. Dispatcher middleware callbacks cannot hold services, so they return declarative `MiddlewareDecision.Throttle` effect requests that the dispatcher interprets with its `RateLimiter`/`Clock` services; `check_rate_limit` remains for effectful call sites around dispatch.
- Bounded concurrency uses `std.tasks.Tasks` explicitly: `Bot.download_many_by_id` runs independent download workers through `std.tasks.all_n` (cloned immutable `Bot` snapshots, thread-safe `http.Client`/`Clock`, input-order results, first-error cancellation, bounded `max_concurrency`) and leaves single-file operations task-free. Dispatcher/FSM batch concurrency is intentionally not provided because handler side effects and middleware ordering are sequential; FSM backends already expose concurrency-safe single operations where supported.
- Convenience helpers validate documented Bot API constraints locally before sending a request (result ids/count, prepared button request kinds, HTTPS Web App URLs, invite option conflicts and limits, bulk message id ordering/count, forum topic names/colors/threads, media URL/caption/coordinates/venue fields, file ids, sticker set names/formats/types/emoji/keyword/mask/count limits, gift list limits, business name/bio/username/profile limits, checklist title/task structure and limits, managed-bot added-user limits, verification description limits, story content types/active periods/duration, profile photo inputs, ephemeral target/text/caption limits, guest query results, suggested post ids/comments, bot command syntax/limits, rich-message content form exclusivity, widget HTML/data/caption/size/cache limits, language-code and profile name/description limits, menu-button type/text/URL rules, caption limits/parse_mode coupling, gift text limits, premium price pairs, paid-media Star/media ranges, XTR invoice rules); the generated method wrappers remain thin and unvalidated.
- `bloodgram.util` exposes structured presets/constants (`chat_permissions_*`, `chat_admin_rights_full`, `TOPIC_ICON_*`, `topic_icon_colors`, `valid_topic_icon_color`, `STICKER_FORMAT_*`, `STICKER_TYPE_*`, `valid_sticker_format`, `valid_sticker_type`, `valid_mask_point`, `valid_sticker_set_name`, `valid_new_sticker_set_name`) so callers construct valid Bot API payloads without repeating flags or magic strings.

## Dispatcher and actions

- Handlers are plain function pointers with no capture, no effects and no Bot access; they cannot branch on a Bot call result as aiogram handlers can. They return `HandlerOutput` containing result, declarative `Action`s and FSM changes. This keeps dispatch deterministic and handlers trivially testable, at the cost of expressiveness recorded here as a deliberate limitation.
- `dispatch` loads FSM record before middleware, runs matching handlers in registration order, applies FSM changes after each handler, executes returned actions through the bot and stops according to `Handled`/`Stop`/`Skip` semantics.
- `Skip` executes its actions then continues to later matching handlers; `Stop` cancels the update; `Handled` stops after actions.
- Callback auto-answering is opt-in via `Dispatcher.auto_answer_callbacks` and only answers when the handler did not already answer. Per-handler `HandlerMeta.callback_answer` overrides the global toggle in both directions (`Disabled`, or `Answer { text, show_alert }`).
- Handler metadata is typed data declared at registration (`HandlerMeta`: name, chat action, callback-answer policy, throttle rule/key, bot commands) instead of aiogram's arbitrary flags stapled to function objects — a deliberate deviation: illegal metadata is unrepresentable and the dispatcher, not middleware, interprets it. `sync_commands` collects metadata commands and command-filter names and publishes them via validated `setMyCommands`; a filter command without a metadata description is an `InvalidInput`, never an invented description.
- `Dispatcher.merge` appends handler lists and error handlers from another dispatcher and propagates `auto_answer_callbacks`; middleware stays on the source dispatcher.
- `Router` is a named dispatcher builder whose `include(child)` snapshots the child's handlers, middleware, error handlers and auto-answer flag at the include point, preserving parent/child interleaving order. Nested routers flatten depth-first into the parent at inclusion time (later child edits are not tracked). `Router.to_dispatcher()` returns a standalone dispatcher and `Dispatcher.include_router(router)` merges into an existing dispatcher while preserving the target's `fsm_strategy`.
- Middlewares are stored as `MiddlewareEntry` values (name, phase, scope, optional legacy `run`, declarative `before`, optional `after`): wrapping function pointers in a struct allows router inclusion to clone entries safely, while `Dispatcher.use_middleware(fn)` keeps the legacy ergonomic registration API as an outer all-updates entry.
- Two-phase scoped middleware (deviation from aiogram's around-advice onion, recorded intentionally): pure before-functions return `MiddlewareDecision` values (`Continue`/`Stop` with actions/`Throttle` effect request) instead of wrapping a `call_next`; the dispatcher interprets effects with services it holds. Outer entries run pre-match even when unhandled; inner entries run only when a handler filter matches (pre-scan of the same pure filters), wrapping handler execution; after-functions unwind in reverse order with an outcome summary. Scopes are all updates, one update kind, or one router (handlers carry their registering router's name through snapshot-flattening).
- Filters are enums of pure predicates (`matches_message`, etc.) with combinators (`AnyOf`, `AllOf`, `NoneOf`). Chat member filters inspect status transitions with `MemberStatusMatch`.
- Filters are enums evaluated to a typed `FilterOutcome` (`evaluate_message`, etc.; `matches_*` are boolean wrappers) with combinators (`AnyOf`, `AllOf`, `NoneOf`). Matched filters extract parsed values into the handler context (`ctx.command`, `ctx.callback`, scalar captures in `ctx.data`) instead of aiogram's untyped kwargs dict; extraction is handler-scoped and re-evaluated per handler. Chat member filters inspect status transitions with `MemberStatusMatch`.

## FSM and scenes

- `FsmStorage` is a shareable service with six operations (`load`, `save`, `clear`, `set_state`, `set_data`, `clear_data`). `MemoryStorage` uses a shared mutex map; `SqliteStorage` opens the database file per operation with `pkg/bsqlite`, stores state nullable and data as JSON, migrates legacy tables and records `schema_version`; `SqliteStorageTtl` adds sliding expiry; `RedisFsmStorage` speaks RESP2 over a `RedisLink` layer (`RedisTcp` in production) with atomic per-field updates, but with no AUTH and no TLS: trusted networks only.
- `FsmStrategy` determines the key layout through `key_for`: user-in-chat (default), chat-wide, forum-topic, global-user and global.
- Scenes are encoded in the FSM state string as `scene:<name>` or `scene:<name>:<step>`. Navigation history lives in FSM data and pure helpers return `Vec<FsmChange>` so handlers stay effect-free.

## Polling semantics

- `poll_once` advances the offset past every fetched update, including ones whose dispatch failed; failures are returned in `PollOutcome.failures` with update ids. Delivery is therefore at-most-once for a failing update (no poison-update redelivery loop), and callers who need retry must re-drive from `failures` themselves.
- `run_polling`/`run_polling_controlled` accumulate all reports and failures in memory for the whole run; there is no streaming callback. Long-lived bots should bound `max_batches`, restart periodically, or drive `poll_once` directly. Fetch errors back off exponentially; `PollingControl` gives graceful shutdown between batches and during backoff.

## Webhooks and threading

- `http.App` layers may serve requests on worker threads. Handler function pointers are not Portable across threads, so `WebhookApp` does not store a dispatcher. Instead it requires a user-provided `WebhookRouter` service layer whose `build()` returns a fresh dispatcher per request inside the worker. Shared bot/secret state is held in a mutex-protected snapshot cloned per request.
- Secret comparison is constant-time and returns `403` on mismatch; malformed JSON returns `400`; dispatch failure returns `500`. Production paths (`handle_webhook_strict`, `handle_webhook_guarded`, `WebhookApp`) fail closed (`500`) without a valid secret; plain `handle_webhook` with an empty secret skips the check and is development/test only. Replayed update ids are acknowledged without redispatch (`UpdateReplayGuard`, bounded window); sender-IP allowlisting checks `X-Forwarded-For` only under explicit `trust_forwarded_for`, because `http.Request` has no peer address. The cookbook documents the production topology: TLS reverse proxy in front of the private `WebhookApp` port, systemd service, persistent FSM storage and secret rotation.

## Utilities

- UTF-16 helpers convert between Telegram entity offsets and Blood byte indexes, accounting for UTF-16 surrogate pairs (emoji).
- HTML/MarkdownV2 parsers produce `ParsedText { text, entities }` with strict error reporting; unparsers rebuild markup with a stack that handles nested and crossing entities and HTML-only blocks. Unparsers merge adjacent identical spans (avoiding ambiguous `__` runs in MarkdownV2) and escape HTML attributes for pre languages and custom emoji ids. MarkdownV2 itself cannot disambiguate overlapping same-type spans or touching italic/underline runs; tests restrict generated corpora to representable valid entity sets.
- Callback data uses `:`-separated parts with a 64-byte budget, checked at pack time.
- WebApp `initData` and Login Widget verification implement Telegram HMAC-SHA256 algorithms with reference vectors in tests.

## Deviations from aiogram

- No runtime introspection or pydantic-style dynamic validation: filtering, dependency injection and middleware are typed Blood constructs.
- Timestamps and durations are integers (Unix time) at the API boundary.
- The generator is a Blood program (`tools/botapi_gen.blood`), not Python codegen.
- Webhook layer requires a router service layer because Blood function pointers cannot cross worker threads.
- Error handling uses Blood `fails` rows (`BotError`) rather than exception classes.
- Internationalization is a typed message catalog, not gettext: one locale enum plus exhaustive `match` per message key makes a missing translation a compile error; `bloodgram.util` i18n helpers provide locale parsing/resolution, CLDR plural categories and named-argument interpolation. No `.po`/`.mo` files, lazy proxies, or ambient locale context.

## Testing strategy

- Protocol logic is tested offline with `http.Client.Stub`, fixed clocks and in-memory/temp SQLite storage.
- Generated codecs are covered by JSON roundtrip tests.
- Entity parsers/unparsers use reference and roundtrip corpora.
- Every feature batch adds meaningful assertions; lint flags tests that cannot fail.
- End-to-end suites rebuild routers per webhook request and assert state, action ordering, callback auto-answers and error recovery across Memory, SQLite and Redis FSM backends.