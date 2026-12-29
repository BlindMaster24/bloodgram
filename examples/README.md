# Examples

Each example is a runnable Blood program under the `bloodgram.examples` package.

| Example | Build | Description |
|---|---|---|
| `echo` | `blood build bloodgram.examples.echo.main -o echo` | Smoke build that prints the pinned Bot API version. |
| `echo_bot` | `blood build bloodgram.examples.echo_bot.main -o echo_bot` | Long polling bot replying with `echo: <text>`. Requires `TELEGRAM_BOT_TOKEN`. |
| `fsm_form` | `blood build bloodgram.examples.fsm_form.main -o fsm_form` | Scene-based name/age form with age validation and /cancel, using FSM state and data. Requires `TELEGRAM_BOT_TOKEN`. |
| `webhook_bot` | `blood build bloodgram.examples.webhook_bot.main -o webhook_bot` | `WebhookApp` + `WebhookRouter` serving `POST /webhook` on port 8080, echo + callback answer; requires `TELEGRAM_WEBHOOK_SECRET`. |
| `payments_bot` | `blood build bloodgram.examples.payments_bot.main -o payments_bot` | Telegram Stars invoice on `/buy`, pre-checkout answer and successful-payment confirmation. Requires `TELEGRAM_BOT_TOKEN`. |
| `inline_bot` | `blood build bloodgram.examples.inline_bot.main -o inline_bot` | Inline mode article results echoing the query, plus chosen-inline-result handler. Enable inline mode in BotFather; requires `TELEGRAM_BOT_TOKEN`. |
| `fsm_form` | `blood build bloodgram.examples.fsm_form.main -o fsm_form` | Scene-based name/age form using FSM state and data. Requires `TELEGRAM_BOT_TOKEN`. |
| `webhook_bot` | `blood build bloodgram.examples.webhook_bot.main -o webhook_bot` | `WebhookApp` + `WebhookRouter` serving `POST /webhook` on port 8080; optional `TELEGRAM_WEBHOOK_SECRET`. |
| `payments_bot` | `blood build bloodgram.examples.payments_bot.main -o payments_bot` | Telegram Stars catalog invoices on `/buy` and `/buy_pro`, catalog-validated pre-checkout, shipping decline for digital goods, successful/refunded payment receipts. Requires `TELEGRAM_BOT_TOKEN`. |
| `webhook_bot` | `blood build bloodgram.examples.webhook_bot.main -o webhook_bot` | `WebhookApp` + `WebhookRouter` serving `POST /webhook` on port 8080; requires `TELEGRAM_WEBHOOK_SECRET`. |
| `payments_bot` | `blood build bloodgram.examples.payments_bot.main -o payments_bot` | Telegram Stars invoice on `/buy`, pre-checkout answer and successful-payment confirmation. Requires `TELEGRAM_BOT_TOKEN`. |
| `inline_bot` | `blood build bloodgram.examples.inline_bot.main -o inline_bot` | Inline mode article results echoing the query. Enable inline mode in BotFather; requires `TELEGRAM_BOT_TOKEN`. |
| `media_bot` | `blood build bloodgram.examples.media_bot.main -o media_bot` | `/photo` sends one photo by URL, `/album` sends a two-photo media group. Requires `TELEGRAM_BOT_TOKEN`. |
| `keyboard_bot` | `blood build bloodgram.examples.keyboard_bot.main -o keyboard_bot` | `/menu` inline vote keyboard, callback-query answers and a logging middleware. Requires `TELEGRAM_BOT_TOKEN`. |
| `perf_smoke` | `blood build bloodgram.examples.perf_smoke.main -o perf_smoke` | Offline dispatcher/filter/context perf smoke (100k iters each, ns/op + checksum). No token needed. |
| `i18n_catalog` | `blood build bloodgram.examples.i18n_catalog.main -o i18n_catalog` | Exhaustive English/Russian message catalog: missing translations are compile errors, CLDR plurals, `language_code` resolution. No token needed. |
| `i18n_catalog` | `blood build bloodgram.examples.i18n_catalog.main -o i18n_catalog` | Exhaustive English/Russian/Arabic message catalog: missing translations are compile errors, CLDR plurals (including Arabic six forms), `language_code` resolution, locale codes/names. No token needed. |
| `i18n_bot` | `blood build bloodgram.examples.i18n_bot.main -o i18n_bot` | Localized polling bot on the catalog: answers in the sender's `language_code`, `/language` inline keyboard switches locale via `lang:<code>` callbacks. Requires `TELEGRAM_BOT_TOKEN`. |

`doc_snippets.blood` is not a runnable bot: it mirrors every GUIDE/COOKBOOK snippet so `blood check` proves the documented code compiles against the API. Keep it in sync when editing those docs.
Build any example with `blood build bloodgram.examples.<name>.main -o <name>`, replacing `<name>` with the example name from the table.

| Example | Description |
|---|---|
| `echo` | Smoke build that prints the pinned Bot API version. |
| `echo_bot` | Long polling bot replying with `echo: <text>`. Requires `TELEGRAM_BOT_TOKEN`. |
| `fsm_form` | Scene-based name/age form using FSM state and data. Requires `TELEGRAM_BOT_TOKEN`. |
| `webhook_bot` | `WebhookApp` + `WebhookRouter` serving `POST /webhook` on port 8080; optional `TELEGRAM_WEBHOOK_SECRET`. |
| `payments_bot` | Telegram Stars invoice on `/buy`, pre-checkout answer and successful-payment confirmation. Requires `TELEGRAM_BOT_TOKEN`. |
| `inline_bot` | Inline mode article results echoing the query. Enable inline mode in BotFather; requires `TELEGRAM_BOT_TOKEN`. |
| `media_bot` | `/photo` sends one photo by URL, `/album` sends a two-photo media group. Requires `TELEGRAM_BOT_TOKEN`. |
| `i18n_catalog` | Exhaustive English/Russian message catalog: missing translations are compile errors, CLDR plurals, `language_code` resolution. No token needed. |

The `echo` example needs no token and is used by CI as a smoke test. CI builds
every example so the whole set stays compilable; the token-requiring examples
print a hint and exit when `TELEGRAM_BOT_TOKEN` is unset.
