# Examples

Each example is a runnable Blood program under the `bloodgram.examples` package.

| Example | Build | Description |
|---|---|---|
| `echo` | `blood build bloodgram.examples.echo.main -o echo` | Smoke build that prints the pinned Bot API version. |
| `echo_bot` | `blood build bloodgram.examples.echo_bot.main -o echo_bot` | Long polling bot replying with `echo: <text>`. Requires `TELEGRAM_BOT_TOKEN`. |
| `fsm_form` | `blood build bloodgram.examples.fsm_form.main -o fsm_form` | Scene-based name/age form using FSM state and data. Requires `TELEGRAM_BOT_TOKEN`. |
| `webhook_bot` | `blood build bloodgram.examples.webhook_bot.main -o webhook_bot` | `WebhookApp` + `WebhookRouter` serving `POST /webhook` on port 8080; optional `TELEGRAM_WEBHOOK_SECRET`. |

The `echo` example needs no token and is used by CI as a smoke test.
