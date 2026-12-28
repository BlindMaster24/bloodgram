# bloodgram

Telegram Bot API framework for the Blood programming language (Bot API 10.5 baseline).

`bloodgram` is a standalone Blood workspace for building Telegram bots. Its API is inspired by [aiogram](https://github.com/aiogram/aiogram) 3.x and adapted to Blood: compile-time typing, explicit effects, no runtime introspection and no `std.Unsafe`.

## Status

`v1.1.0` (stable core): the Bot API 10.5 code generator (38 enums, 395 structs, 37 unions, 194 method parameter structs), typed `Bot` client with 193 generated method wrappers, HTTP transport with multipart uploads and retries, long polling, webhook `WebhookApp` layer, typed dispatcher with filters/middleware/actions, FSM with Memory and SQLite storage, scene helpers, formatting/keyboard/callback/deep-link/WebApp utilities and offline testing helpers are implemented and covered by tests.

## Requirements

- Blood 0.0.25, pinned in `workspace.blood` (set `BLOOD_TOOLCHAIN_AUTO=1` in non-interactive shells so Blood can download the pinned toolchain)
- Clang 16+ to build native binaries

## Layout

| Path | Package | Description |
|---|---|---|
| `src/` | `bloodgram` | Hand-written library sources: `bot/`, `dispatcher/`, `fsm/`, `util/`, `test/`, `types/` |
| `src/generated/` | `bloodgram` | Generated Bot API enums, types, unions, method structs, catalog and Bot wrappers |
| `schema/` | — | Pinned Bot API 10.5 snapshot and derived enums/unions/methods metadata |
| `tools/` | `bloodgram.tools` | Deterministic Bot API 10.5 code generator (`botapi_gen`) |
| `tests/` | `bloodgram` | Unit and integration tests |
| `docs/` | — | Roadmap (`PLAN.md`), design notes (`DESIGN.md`), guide (`GUIDE.md`), development log (`DEVLOG.md`) |
| `examples/` | `bloodgram.examples` | Runnable examples: `echo` (smoke), `echo_bot`, `fsm_form`, `webhook_bot` |

## Quick start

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

## Examples

```sh
export TELEGRAM_BOT_TOKEN="123456:your-token"
blood build bloodgram.examples.echo_bot.main -o echo_bot
./echo_bot
```

- `echo_bot` — long polling with a single text handler.
- `fsm_form` — a scene-based form using FSM state and data.
- `webhook_bot` — serves `POST /webhook` through the `WebhookApp` layer and a stateless `WebhookRouter` service; optional `TELEGRAM_WEBHOOK_SECRET` enables the secret-token header check.

## Library tour

```blood
namespace app

priv fn on_ping(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    bloodgram.dispatcher.HandlerOutput.text(bloodgram.types.ChatIdUnion.Integer(msg.chat.id), "pong")
}

pub fn main() needs { std.sys.Env, std.sys.Stdio } fails { std.sys.IoError, bloodgram.errors.BotError } {
    let token = std.sys.Env.var_non_empty("TELEGRAM_BOT_TOKEN") ?? ""
    provide { http.Client.Host, bloodgram.fsm.MemoryStorage } {
        let bot = bloodgram.bot.Bot.new(token)
        let d = bloodgram.dispatcher.Dispatcher.new()
        d.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "ping" }, on_ping)
        let _ = bloodgram.polling.run_polling(d, bot, bloodgram.polling.PollingConfig {}, 0)?
    }
}
```

- **Bot client:** `bloodgram.bot.Bot` with typed calls such as `bot.send_message(...)`, cached `get_me`, file `download_file` and direct `call_raw`. Generated wrappers apply `DefaultBotProperties`.
- **Transport:** `bloodgram.transport` on `pkg/http` with JSON/multipart, timeouts, retry classification and backoff; `bloodgram.multipart` builds upload bodies.
- **Dispatcher:** typed handlers for messages, callback/inline queries, chat member, poll, checkout, shipping, join requests, reactions, business connections and generic updates; `Skip`/`Handled`/`Stop` results, actions executed by the bot, middleware chain and FSM state loading.
- **FSM:** `bloodgram.fsm.FsmStorage` service with `MemoryStorage` and `SqliteStorage`; `FsmChange` values returned in handler output; `FsmContext` helpers; scene state naming.
- **Webhook:** `bloodgram.webhook.handle_webhook` logic and `WebhookApp` layer; requires a `WebhookRouter` service layer that builds the dispatcher per request so non-Portable function pointers never cross worker threads.
- **Utilities:** UTF-16 offset helpers, HTML/MarkdownV2 escaping, keyboard builders, callback-data codec, deep links, WebApp initData HMAC validation.
- **Testing:** `bloodgram.test` update builders and action assertions; HTTP, dispatcher and `WebhookApp` tests run offline with `http.Client.Stub`, `std.sys.Clock.Fixed`, `http.call` and `bloodgram.fsm.MemoryStorage`.

## Using bloodgram in your project

```sh
blood pkg add github:BlindMaster24/bloodgram@v1.1.0
```

The `v1.1.0` tag predates the package-manifest version sync: its `package.blood` still declares `0.1.0`, while `main` and future releases declare `1.1.0`.

The repository also carries a `blood-resource.json` manifest for the Awesome Blood catalog.

## Development

The workspace pins Blood 0.0.25 in `workspace.blood`. GitHub CI fetches locked packages, runs `blood check`, `blood test`, `blood lint`, builds the smoke example and keeps the Blood store in a cache pruned daily to the newest three entries at 09:00 UTC (12:00 Europe/Minsk).

Regenerate the Bot API code after changing the schema:

```sh
blood build bloodgram.tools.botapi_gen.main -o .tools-gen.exe
./.tools-gen.exe
rm .tools-gen.exe
```

## Inspiration

API design is inspired by [aiogram](https://github.com/aiogram/aiogram) (Telegram Bot API framework for Python). The implementation is idiomatic Blood with compile-time typing and no runtime introspection; intentional deviations are recorded in [docs/DESIGN.md](docs/DESIGN.md). See [CHANGELOG.md](CHANGELOG.md) for release notes and [docs/PLAN.md](docs/PLAN.md) for open items.

## License

MIT — see [LICENSE](LICENSE).
