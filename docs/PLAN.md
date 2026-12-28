# bloodgram development plan

Status: `v1.1.0` released; active development on Blood 0.0.25. Legend: `[x]` done, `[~]` in progress, `[ ]` pending.

## Done

- [x] Pinned Bot API 10.5 schema and deterministic generator: 38 enums, 395 structs, 37 unions, 194 method parameter structs, 193 typed `Bot` wrappers.
- [x] Typed errors/token utilities, HTTP transport on `pkg/http`, multipart uploads, downloads, retries/backoff, `DefaultBotProperties`.
- [x] Bot convenience helpers (text/media/polls/contacts/dice/chats/members/callbacks/webhooks/long text).
- [x] Dispatcher: typed handlers, `Handled`/`Skip`/`Stop`, middleware, FSM load/apply, auto-answer callbacks, workflow data, `Dispatcher.merge`.
- [x] Filters: commands, text, chat type, update kind, callback/inline, state, scenes, chat member transitions, chat/user ids, custom predicates and combinators.
- [x] FSM: `FsmStorage` contract, `MemoryStorage`, `SqliteStorage`, strategies, typed `FsmContext` helpers, scenes/wizard history.
- [x] Polling, webhook handler and `WebhookApp` + `WebhookRouter` with secret validation.
- [x] Formatting and utilities: HTML/MarkdownV2 escape/parse/unparse, entity builders, UTF-16 helpers, split/truncate, keyboards, media groups, callbacks, deep links, WebApp/Login Widget HMAC, `parse_command`.
- [x] Offline test helpers, four examples, CI pinned to Blood 0.0.25 with cache pruning.
- [x] Documentation suite: README, getting started, API guide, cookbook, testing guide, design notes, roadmap, plan, changelog, security policy, devlog.

## Done on main (unreleased after 1.1.0)

- [x] Optional Redis FSM storage (RESP2 codec, `RedisLink`/`RedisTcp`, `RedisFsmStorage`).
- [x] SQLite FSM schema versioning/migration and `SqliteStorageTtl` sliding TTL.
- [x] Dispatcher error handlers (`ErrorHandler`, `Dispatcher.on_error`) with recovery/propagation tests.
- [x] Payment/game Bot helpers and deterministic property corpus tests (UTF-16, HTML escape/parse, callback codec); fixed `split_text` surrogate progress.
- [x] Merged PR #3 audit fixes (20 bugs, 37 regression tests) on top of main.

## In progress

- [~] Prepare next feature batch (nested router helpers, inline/WebApp helpers, fuzz/parser hardening).

## Pending (post-1.1 backlog)

- [~] Nested routers beyond `Dispatcher.merge` (error handlers done).
- [~] Extra Bot helpers for payments/games done on main; inline/WebApp flows pending.
- [~] Property corpus tests for UTF-16/HTML/callbacks done on main; parser fuzz harness pending.
- [x] Bug-hunt audit fixes from PR #3 merged.

## Gate for every batch

1. `blood check`
2. `blood test` (all tests green)
3. `blood lint --format=compact` (no warnings/errors)
4. `blood build bloodgram.examples.echo.main -o .tmp_build.exe` and remove binary
5. Update `CHANGELOG.md` (Unreleased or version section), docs and `docs/DEVLOG.md`
6. Commit and push; CI green