# bloodgram guide

This guide walks through the public API of bloodgram on Blood 0.0.25.

## Install and build

```sh
blood pkg add github:BlindMaster24/bloodgram@v1.1.0
```

Inside the repository: `blood check`, `blood test`, `blood lint`, and `blood build bloodgram.examples.echo.main -o echo`.

## Bot client

```blood
let bot = bloodgram.bot.Bot.new(token)
let msg = bot.send_message(bloodgram.methods.SendMessage { text: "hi", chat_id: .Some(.Integer(10)) })?
```

- `Bot.new(token)` uses default transport and retry settings; `Bot.from_config(BotConfig { .. })` customizes timeouts, retries, base URL and `DefaultBotProperties`.
- Generated wrappers cover 193 Bot API 10.5 methods (for example `send_message`, `get_updates`, `answer_callback_query`, `send_photo`). They apply `parse_mode`, `disable_notification` and `protect_content` defaults when the method supports them.
- `bot.call_raw(method, params_json, files)` accepts raw JSON and file uploads; `bot.call<P, R>(method, params)` encodes and decodes typed parameters.
- `bot.get_me()` and `bot.username()` cache the bot profile; `bot.download_file(file_path)` fetches a Telegram file.
- Upload methods with `InputFileUnion.File(InputFile { attach_name, filename, data, mime_type })` switch to multipart automatically.

## Dispatcher

```blood
priv fn on_ping(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    bloodgram.dispatcher.HandlerOutput.text(bloodgram.types.ChatIdUnion.Integer(msg.chat.id), "pong")
}

let d = bloodgram.dispatcher.Dispatcher.new()
d.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "ping" }, on_ping)
let report = d.dispatch(bot, update)?
```

- Handlers are plain functions stored as `fn(EventContext, Event) -> HandlerOutput`; they cannot capture or have `needs`/`fails`, so side effects are returned as `Action` values executed by the dispatcher with the bot.
- `HandlerResult`: `Handled` stops after this handler, `Skip` runs its actions and continues to the next matching handler, `Stop` cancels the update.
- `on_message`, `on_callback_query`, `on_inline_query`, `on_chosen_inline_result`, `on_chat_member`, `on_poll`, `on_poll_answer`, `on_pre_checkout_query`, `on_shipping_query`, `on_chat_join_request`, `on_message_reaction`, `on_business_connection` and `on_update` register handlers.
- Middleware is `fn(EventContext, Update) -> MiddlewareOutcome`; return `Continue { ctx, update }` to enrich context or replace the update, or `Stop { ctx }`.
- `EventContext` carries `update_id`, `update_kind`, `bot_id`, `bot_username`, `user`, `chat`, `thread_id`, `state`, `fsm_data` and free-form `data`.
- `dispatch` needs `http.Client`, `std.sys.Clock` and `bloodgram.fsm.FsmStorage`.

### Filters

- Message: `Any`, `Command { name, require_mention }`, `CommandStart`, `Text { exact }`, `TextContains { needle }`, `ChatType { kind }`, `UpdateKind { kind }`, `Custom { func }`.
- Callback: `Any`, `Equals { data }`, `Prefix { prefix }`, `Custom { func }`.
- Inline: `Any`, `QueryPrefix { prefix }`, `Custom { func }`.
- Generic: `UpdateFilter` with `Any`, `Kind { kind }`, `Custom { func }`; typed event kinds use `BasicFilter<T>`.

## FSM and storage

```blood
let ctx = bloodgram.fsm.open_context(key)?
ctx.set_state(.Some("scene:form:name".clone()))?
ctx.set_data("name".clone(), std.json.Value.Str { value: "Ann".clone() })?
```

- `FsmStorage` is a service with `load`, `save`, `clear`, `set_state`, `set_data`, `clear_data`; layers: `MemoryStorage` and `SqliteStorage(path)` (on `pkg/bsqlite`).
- Provide a storage layer: `provide { http.Client.Host, bloodgram.fsm.MemoryStorage }`.
- Dispatcher loads the record selected by `d.set_fsm_strategy(.UserInChat)` (the default; alternatives are `.Chat`, `.ChatTopic`, `.GlobalUser` and `.Global`) into `ctx.state`/`ctx.fsm_data`, then applies `HandlerOutput.fsm` changes (`SetState`, `ClearState`, `SetData`, `ClearData`, `Keep`).
- Scenes are state strings `scene:<scene>:<step>`; helpers: `scene_state`, `parse_scene_state`, `scene_enter`, `scene_leave`, `is_in_scene`.

## Polling and webhooks

- `bloodgram.polling.poll_once(d, bot, cfg, offset)` returns `PollOutcome { reports, errors, next_offset }`; `run_polling(d, bot, cfg, max_batches)` loops (0 = unlimited).
- `bloodgram.webhook.handle_webhook(d, bot, secret, header_secret, body)` returns a status/body reply (403 bad secret, 400 malformed, 500 dispatch failure, 200 ok).
- `bloodgram.webhook.WebhookApp(bot, secret)` is an `http.App` layer serving `POST /webhook` and checking `X-Telegram-Bot-Api-Secret-Token`. Because handler function pointers are not Portable across worker threads, the layer needs a user-provided `bloodgram.webhook.WebhookRouter` service whose stateless layer returns a fresh Dispatcher in `build()`; see `examples/webhook_bot.blood`.

## Utilities

- UTF-16: `utf16_len`, `utf16_to_byte`, `utf16_slice`.
- Escaping/entities: `escape_html`, `escape_markdown_v2`, `entity`, `text_link_entity`.
- Keyboards: `inline_button`, `inline_url_button`, `inline_keyboard`, `reply_button`, `reply_keyboard`, `remove_keyboard`.
- Callback data: `callback_pack(prefix, parts)`, `callback_unpack(prefix, data)` (':' separator, 64-byte limit).
- Deep links: `deep_link(username, payload)`, `valid_start_payload(payload)`.
- WebApp auth: `verify_webapp_init_data(init_data, bot_token)` verifies the HMAC-SHA256 signature and returns typed fields.

## Testing

- `bloodgram.test` provides `message_update`, `chat_message_update`, `callback_update`, `test_context`, and action helpers `action_method`, `action_params_json`, `action_param_str`, `action_param_i64`, `action_files`.
- Offline bot tests use `http.Client.Stub(http.ClientStubConfig.empty())` with `http.ClientStubCtrl.on_post(...)`, `std.sys.Clock.Fixed` and `bloodgram.fsm.MemoryStorage`; SQLite storage tests use `std.sys.SystemFs`, `std.sys.SystemEnv` and `std.r#test.TempDir`.
