# bloodgram

[![bloodgram on BloodPkg](https://bloodpkg.org/badge/blindmaster24/bloodgram.svg)](https://bloodpkg.org/pkg/blindmaster24/bloodgram/)

Telegram Bot API framework for the [Blood](https://github.com/anomalyco/blood) programming language, pinned to **Bot API 10.5** and built on **Blood 0.0.26**.

`bloodgram` is a standalone Blood workspace for building Telegram bots. Its API is inspired by [aiogram](https://github.com/aiogram/aiogram) 3.x and adapted to Blood: compile-time typing, explicit effects, no runtime introspection and no `std.Unsafe`.

## Status

`v1.1.0` latest release — stable core, **196 tests** at release; current `main` adds Redis FSM, SQLite TTL/migrations, dispatcher error handlers, payment/game helpers, inline/WebApp and Stars/gift/payment helpers, property/fuzz corpus tests, multipart boundary hardening, nested router composition, PR #3 audit fixes, PR #4 follow-ups, EventContext/generated-surface audits, transport/multipart hardening, end-to-end integration tests, PR #11 audit fixes, PR #12 BloodPkg badge, moderation/topic, media/sticker, business/Stars/checklist/managed-bot/verification and rich-message/widget/profile helper batches, nested story/profile uploads, remaining 10.5 helper gaps and bounded concurrent downloads, keyed rate limiting, deterministic audit tests and local Bot API server / test-environment presets with **548 tests** passing on Blood `0.0.26` with a pinned Bot API `10.5` schema and reproducible generator.
- Latest release: `v1.1.0`, stable core, **196 tests** at release.
- Current `main` adds Redis FSM, SQLite TTL/migrations, dispatcher error handlers, payment/game, inline/WebApp, Stars/gift and rich-message helpers, moderation/topic and media/sticker batches, nested uploads, bounded concurrent downloads, keyed rate limiting, and local Bot API server / test-environment presets.
- Current `main`: **398 tests** passing on Blood `0.0.26`, pinned Bot API `10.5` schema, reproducible generator.
`v1.1.0` latest release — stable core, **196 tests** at release; current `main` adds Redis FSM, SQLite TTL/migrations, dispatcher error handlers, payment/game helpers, inline/WebApp and Stars/gift/payment helpers, property/fuzz corpus tests, multipart boundary hardening, nested router composition, PR #3 audit fixes, PR #4 follow-ups, EventContext/generated-surface audits, transport/multipart hardening, end-to-end integration tests, PR #11 audit fixes, PR #12 BloodPkg badge, moderation/topic, media/sticker, business/Stars/checklist/managed-bot/verification and rich-message/widget/profile helper batches, nested story/profile uploads, remaining 10.5 helper gaps and bounded concurrent downloads, keyed rate limiting and deterministic audit tests with **396 tests** passing on Blood `0.0.26` with a pinned Bot API `10.5` schema and reproducible generator.
`v1.1.0` is the latest release (Blood 0.0.25, **196 tests** at release). Current unreleased `main` targets Blood `0.0.26`, pins Bot API `10.5`, and passes **609 tests**; it adds the post-1.1 dispatcher, FSM, helper, transport, webhook and testing work recorded under [Unreleased](CHANGELOG.md#unreleased). The API described below is `main`, not the `@v1.1.0` install.
`v1.1.0` latest release — stable core, **196 tests** at release; current `main` adds Redis FSM, SQLite TTL/migrations, dispatcher error handlers, payment/game helpers, inline/WebApp and Stars/gift/payment helpers, property/fuzz corpus tests, multipart boundary hardening, nested router composition, PR #3 audit fixes, PR #4 follow-ups, EventContext/generated-surface audits, transport/multipart hardening, end-to-end integration tests, PR #11 audit fixes, PR #12 BloodPkg badge, moderation/topic, media/sticker, business/Stars/checklist/managed-bot/verification and rich-message/widget/profile helper batches, nested story/profile uploads, remaining 10.5 helper gaps and bounded concurrent downloads, keyed rate limiting, deterministic audit tests, local Bot API server / test-environment presets, typed registration for all update types, scoped middleware, handler metadata, filter extraction, message shortcuts, keyboard/formatted-text builders, nested attach:// uploads, complete DefaultBotProperties, polling/webhook robustness, offline test toolkit and typed i18n with **548 tests** passing on Blood `0.0.26` with a pinned Bot API `10.5` schema and reproducible generator.

The public API follows Semantic Versioning (see [the roadmap](docs/ROADMAP.md)); the Awesome Blood catalog still lists maturity as `beta` because the library depends on Blood's pre-alpha HTTP/TLS packages, whose cryptography is unaudited; review [the security policy](SECURITY.md) before deploying to production.

## Features

### Generated Bot API 10.5 surface
- Pinned schema snapshot (`schema/`) plus a deterministic Blood generator (`tools/botapi_gen.blood`).
- 38 enums, 395 structs, 37 unions, 194 method parameter structs, a method catalog and 193 typed `Bot` wrappers.
- Generator audit tests verify every schema method produces its parameter struct, field mappings, attachment helper, typed wrapper, catalog return type and `DefaultBotProperties` application; runtime stub tests cover new 10.5 method families and multi-file uploads.
- `InputFile` attachment support (`attach://`) and typed `MessageOrBoolUnion` / `ChatIdUnion` / media helpers.

### Bot client and transport
- `bloodgram.bot.Bot` with `call`, `call_with_files`, `call_empty`, `call_raw`, cached `get_me`/`username`, `download_file` and `download_to_file`.
- `BotConfig` and complete `DefaultBotProperties` (`parse_mode`, `disable_notification`, `protect_content`, `allow_sending_without_reply`, `link_preview_options` plus its four sub-flags, `show_caption_above_media`), each wired into every generated wrapper that supports the field.
- `bloodgram.transport` on `pkg/http`: JSON and multipart requests, timeouts, retry classification, exponential backoff with zero/cap/overflow guards, strict response envelope/HTTP-status validation and typed errors.
- Built-in helpers for sending text, HTML, MarkdownV2, photos/documents/video/audio/voice/animation/stickers by URL, media groups, locations, contacts, polls/quizzes, dice, video notes, chat actions, long split text, webhooks, chat/member management, callback answers, payments and games, inline queries/WebApp/prepared messages, Telegram Stars/gifts/paid media and invoice links.
- Convenience helpers validate Bot API constraints before sending a request and fail with `BotError.InvalidInput` (for example inline result limits, HTTPS Web App URLs, invite-link option combinations, bulk message id ordering, forum topic names/colors, premium gift price pairs, Stars ranges and XTR invoice rules).
- Structured helpers in `bloodgram.util` cover chat permission presets (`chat_permissions_read_only`, `chat_permissions_full`, `chat_permissions_text_only`), full administrator rights (`chat_admin_rights_full`), forum topic icon color constants/validation (`TOPIC_ICON_*`, `topic_icon_colors`, `valid_topic_icon_color`) and sticker format/type/mask/name validation (`STICKER_FORMAT_*`, `STICKER_TYPE_*`, `valid_sticker_*`).

### Dispatcher, filters and actions
- Typed handlers for messages, callback/inline queries, chosen inline results, polls, poll answers, checkout, shipping, join requests, reactions, business connections, chat member updates and generic updates.
- Error handlers (`Dispatcher.on_error`) catch action failures (`BotError`), with FSM changes applied and `Skip`/`Handled`/`Stop` semantics.
- Middleware chain, `Handled`/`Skip`/`Stop` results, declarative actions, automatic callback answering, `Dispatcher.merge` and nested `Router` composition (`Router.include`, `Router.to_dispatcher`, `Dispatcher.include_router`) carrying handlers, middleware, error handlers and auto-answer flags.
- Rich filters: commands, command start, text, chat type, update kind, callback data, inline prefixes, state, scenes, chat member transitions, chat/user ids and combinators.

### FSM and scenes
- `FsmStorage` service with `MemoryStorage`, SQLite-backed `SqliteStorage` with TTL/migrations (`pkg/bsqlite`) and optional Redis-backed `RedisFsmStorage` (`RedisLink` / `RedisTcp`).
- Isolation strategies: `UserInChat`, `Chat`, `ChatTopic`, `UserInTopic`, `GlobalUser`, `Global`, plus `StorageKey.destiny` sub-record namespacing.
- Typed `FsmContext` helpers and scene/wizard helpers with navigation history.

### Polling, webhooks and deployment
- Long polling (`poll_once`, `run_polling`, `run_polling_controlled`) with derived allowed updates, drop-pending, exponential fetch-error backoff, graceful shutdown and atomic offset persistence.
- Webhook handling with constant-time secret-token validation before JSON decoding (`handle_webhook`) and `WebhookApp` / `WebhookRouter` for `pkg/http` with typed `200`/`400`/`403`/`404`/`500` handling.
- Long polling (`poll_once`, `run_polling`, `run_polling_controlled`) with configurable timeout, limit and allowed updates, fetch-error backoff, graceful shutdown and offset persistence. Dispatch failures are routed to `failures` and the offset still advances (at-most-once for a failing update); a long run accumulates every report/failure in memory, so bound `max_batches` or restart periodically.
- Webhook handling with constant-time secret-token validation before JSON decoding. Production paths (`handle_webhook_strict`, `handle_webhook_guarded`, `WebhookApp`) fail closed without a valid secret; plain `handle_webhook` with an empty secret skips the check and is for local development/tests only. `IpAllowlist` and `UpdateReplayGuard` are available; `X-Forwarded-For` is honoured only with explicit `trust_forwarded_for`.
- Webhook setup/removal helpers on `Bot`, including a production deployment recipe (TLS reverse proxy, systemd, persistent FSM storage, secret rotation and status-code checks) in the cookbook.

### Utilities and formatting
- UTF-16 offsets, slicing and splitting with entity preservation; `truncate_text`, `split_text`.
- HTML and MarkdownV2 escaping, entity builders, parsers and unparsers (`parse_html`, `parse_markdown_v2`, `unparse_html`, `unparse_markdown_v2`) with deterministic fuzz corpora for escape/parse and unparse/parse coverage invariants.
- Multipart boundary validation, deterministic collision avoidance (`valid_boundary`, `boundary_conflicts`, `choose_boundary` checking decoded JSON values and file bytes, 70-char truncation-safe suffixes), `build` collision rejection, filename/MIME/field-name sanitization and empty-MIME fallback.
- Inline/reply keyboard builders, media group helpers, callback-data codec, deep links and start payload validation.
- WebApp `initData` HMAC validation and Telegram Login Widget verification.

### Testing and examples
- Offline update builders and action inspection helpers in `bloodgram.test`.
- Runnable examples: `echo` (smoke), `echo_bot` (polling), `fsm_form` (scenes + in-memory FSM), `webhook_bot` (`WebhookApp`), `payments_bot` (Stars), `inline_bot` (inline mode), `media_bot` (media groups), `keyboard_bot` (inline keyboard + callbacks + middleware), `i18n_catalog` (typed i18n).
- Runnable examples: `echo` (smoke), `echo_bot` (polling), `fsm_form` (scenes + in-memory FSM), `webhook_bot` (`WebhookApp`), `payments_bot` (Stars), `inline_bot`, `media_bot`, `i18n_catalog` (typed translations, no token needed).
- Runnable examples: `echo`, `echo_bot`, `fsm_form`, `webhook_bot`, `payments_bot`, `inline_bot`, `media_bot`, `i18n_catalog`; `doc_snippets` compile-checks the GUIDE/COOKBOOK snippets.

### Tooling and CI
- CI pinned to Blood `0.0.26`, `blood check`, `blood test`, `blood lint`, smoke example build and run, cache pruning.

## Known limitations

- Handlers and middleware are plain `fn` pointers: no captures, no `needs`/`fails`, no calling the Bot inside a handler and branching on the result. Side effects are declarative `Action`s executed by the dispatcher; shared state goes through services (`FsmStorage`, `RateLimiter`) or `ctx.data`.
- Retries are on by default (`max_retries = 2`) for API `429`/`5xx` and retryable transport failures, for every method including non-idempotent ones (`sendMessage`, payments): a timeout after Telegram processed the request can therefore duplicate it. Set `max_retries = 0` where duplicates are worse than failures. A server `retry_after` longer than `retry_max_ms` (default 5 s) is capped, so a retry can happen earlier than Telegram asked.
- Polling is at-most-once per update (see above) and `run_polling` accumulates reports in memory for the whole run.
- WebApp/Login verification checks the HMAC signature only; freshness (`auth_date`) and authorization are the caller's job (see [SECURITY.md](SECURITY.md)).
- Redis FSM speaks plain RESP2 over TCP with no AUTH or TLS; run it only on a trusted network.
- Blood's HTTP/TLS/crypto packages are pre-alpha and unaudited.

## Requirements

- Blood `0.0.26` (pinned in `workspace.blood`; set `BLOOD_TOOLCHAIN_AUTO=1` in non-interactive shells so Blood can download the pinned toolchain)
- Clang 16+ to build native binaries

## Install

Create a package and enter it:

```sh
blood new app
cd app
```

Replace its `package.blood` with:

```blood
Package {
    name: "app"
    version: "0.1.0"
    entry: "app.main"
    grants: [
        Grant { via: ["bloodgram", "bsqlite"], caps: [.Clock, .Fs, .Stdio] },
        Grant { via: ["bloodgram", "http"], caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] },
        Grant { via: ["bloodgram", "http", "schedule"], caps: [.Clock] },
        Grant { via: ["bloodgram", "http", "tls"], caps: [.Fs] },
        Grant { via: ["bloodgram", "http", "tls.io"], caps: [.Fs, .Net] },
    ]
}
```

Then add the latest release (the `--caps` flags grant `bloodgram` its clock, filesystem and networking needs). Note: `@v1.1.0` is the Blood 0.0.25-era release; the Blood 0.0.26 API described in this README is unreleased `main` until the next minor release:

```sh
blood pkg add github:BlindMaster24/bloodgram@v1.1.0 --caps .Clock --caps .Fs --caps .Net
```

The repository also carries a `blood-resource.json` manifest for the Awesome Blood catalog.

## Quick start

Inside the repository:

```sh
blood check
blood test
blood lint
blood build bloodgram.examples.echo.main -o echo
./echo
```

The smoke example prints:

```text
hello from bloodgram (Telegram Bot API 10.5)
```

A minimal polling bot:

```blood
namespace app

priv fn on_ping(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    bloodgram.dispatcher.HandlerOutput.text(bloodgram.types.ChatIdUnion.Integer(msg.chat.id), "pong")
}

pub fn main() needs { std.sys.Env, std.sys.Stdio } fails { std.sys.IoError, bloodgram.errors.BotError } {
    let token = std.sys.Env.var_non_empty("TELEGRAM_BOT_TOKEN") ?? ""
    provide { http.Client.Host, bloodgram.fsm.MemoryStorage, bloodgram.util.MemoryRateLimiter } {
        let bot = bloodgram.bot.Bot.new(token)
        let d = bloodgram.dispatcher.Dispatcher.new()
        d.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "ping" }, on_ping)
        let _ = bloodgram.polling.run_polling(d, bot, bloodgram.polling.PollingConfig {}, 0)?
    }
}
```

## Examples

```sh
export TELEGRAM_BOT_TOKEN="123456:your-token"
blood build bloodgram.examples.echo_bot.main -o echo_bot
./echo_bot
```

| Example | Demonstrates |
|---|---|
| `echo` | Smoke build that prints the targeted Bot API version |
| `echo_bot` | Long polling with a text handler |
| `fsm_form` | Scene-based form using FSM state and data |
| `webhook_bot` | `WebhookApp` + stateless `WebhookRouter` service serving `POST /webhook` |
| `payments_bot` | Telegram Stars invoice, pre-checkout and successful-payment handlers |
| `inline_bot` | Inline mode article results |
| `media_bot` | Photo by URL and media groups |
| `keyboard_bot` | Inline vote keyboard, callback answers, logging middleware |
| `i18n_catalog` | Exhaustive typed message catalog with CLDR plurals |
| `payments_bot` | Telegram Stars invoice, pre-checkout and successful-payment handling |
| `inline_bot` | Inline mode article results echoing the query |
| `media_bot` | Photo by URL and two-photo media group |
| `i18n_catalog` | Exhaustive English/Russian catalog with CLDR plurals (no token needed) |
| `webhook_bot` | `WebhookApp` + stateless `WebhookRouter` service serving `POST /webhook` (requires `TELEGRAM_WEBHOOK_SECRET`) |
| `payments_bot` | Telegram Stars invoice, pre-checkout answer, successful-payment confirmation |
| `inline_bot` | Inline article results echoing the query |
| `media_bot` | Photo by URL and two-photo media group |
| `i18n_catalog` | Exhaustive English/Russian typed message catalog (no token needed) |

## Repository layout

| Path | Package | Description |
|---|---|---|
| `src/` | `bloodgram` | Hand-written library sources: root modules (`lib`, `errors`, `token`, `polling`, `webhook`) plus `bot/`, `dispatcher/`, `fsm/`, `util/`, `test/`, `types/` |
| `src/generated/` | `bloodgram` | Generated Bot API enums, types, unions, method structs, catalog and Bot wrappers |
| `schema/` | — | Pinned Bot API 10.5 snapshot and derived enums/unions/methods metadata |
| `tools/` | `bloodgram.tools` | Deterministic Bot API 10.5 code generator (`botapi_gen`) |
| `tests/` | `bloodgram` | Unit, integration and offline HTTP/dispatcher/FSM tests |
| `examples/` | `bloodgram.examples` | Runnable examples |
| `docs/` | — | Guides, design notes, roadmap, plan, testing notes and development log |

## Documentation

| Document | Contents |
|---|---|
| [Getting started](docs/GETTING_STARTED.md) | Installation, environment, first bot, polling vs webhook, troubleshooting |
| [Guide](docs/GUIDE.md) | Complete public API walkthrough |
| [Cookbook](docs/COOKBOOK.md) | Task-oriented recipes for common bot features and production webhook deployment |
| [Testing](docs/TESTING.md) | Offline testing with stubs, fake updates, temp SQLite and CI gates |
| [Design](docs/DESIGN.md) | Architecture, data model and design decisions |
| [Roadmap](docs/ROADMAP.md) | Release scope, semantic versioning policy and post-1.1 backlog |
| [Plan](docs/PLAN.md) | Current development status and checklist |
| [Development log](docs/DEVLOG.md) | Chronological development log |
| [Changelog](CHANGELOG.md) | Release notes in Keep a Changelog format |
| [Security](SECURITY.md) | Security policy and caveats |

## Development

The workspace pins Blood `0.0.26` in `workspace.blood`. GitHub CI fetches locked packages, checks the lock, runs `blood check`, `blood test`, `blood lint`, builds the smoke example, runs it and keeps the Blood store cache pruned daily to the newest three entries at 09:00 UTC.

Regenerate the Bot API code after changing the schema:

```sh
blood build bloodgram.tools.botapi_gen.main -o .tools-gen.exe
./.tools-gen.exe
rm .tools-gen.exe
```

Regeneration is deterministic: running the generator on the pinned schema reproduces `src/generated/` byte-for-byte.

## Inspiration and design

API design is inspired by [aiogram](https://github.com/aiogram/aiogram) (Telegram Bot API framework for Python). The implementation is idiomatic Blood with compile-time typing and no runtime introspection; intentional deviations are recorded in [Design](docs/DESIGN.md).

## License

MIT — see [LICENSE](LICENSE).
