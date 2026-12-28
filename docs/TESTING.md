# Testing bloodgram bots offline

`bloodgram` is designed to be tested without network access. The suite in `tests/` uses only deterministic stubs and temporary files.

## Running the suite

```sh
blood check
blood test
blood lint
blood build bloodgram.examples.echo.main -o echo
```

`blood test` discovers tests in `tests/` and inline `test "..."` blocks. Each test title is a sentence and each fact has its own `assert`.

## Offline Bot API stubs

Bot and transport tests use `http.Client.Stub` from `pkg/http` with deterministic clock:

```blood
provide { http.Client.Stub(http.ClientStubConfig.empty()), std.sys.Clock.Fixed } {
    http.ClientStubCtrl.on_post("/bot123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11z/sendMessage", 200, r#"{"ok":true,"result":{"message_id":1,"date":1,"chat":{"id":10,"type":"private"}}}"#)
    let bot = bloodgram.bot.Bot.new("123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11z")
    let _ = bot.send_message(bloodgram.methods.SendMessage {
        text: "hi",
        chat_id: Option.Some(bloodgram.types.ChatIdUnion.Integer(10)),
    })?
    assert http.ClientStubCtrl.request_count() == 1u64
}
```

- `http.ClientStubCtrl.on_post(path, status, body)` registers a JSON response; `on_get` covers file downloads; `on_error` simulates transport failures and retries.
- `http.ClientStubCtrl.requests()` returns captured requests for assertions on JSON bodies and multipart payloads.
- Mocked Bot API paths always look like `/bot<token>/<method>`; interpolate a constant token to keep tests readable.

## Helper validation tests

Convenience helpers such as `answer_inline_query_results`, `save_prepared_keyboard_button_of`, `send_paid_media_of` and `create_invoice_link_of` validate Bot API constraints before calling the transport. Tests for rejected input use a stub, expect `BotError.InvalidInput`, and assert `http.ClientStubCtrl.request_count() == 0`; positive stub tests assert method names via `on_post` and inspect JSON bodies through `http.ClientStubCtrl.requests()`.

## Dispatcher tests

`bloodgram.test` builds updates and inspects handler output:

```blood
provide { http.Client.Stub(http.ClientStubConfig.empty()), std.sys.Clock.Fixed, bloodgram.fsm.MemoryStorage } {
    let update = bloodgram.test.message_update(1i64, 10i64, 42i64, "/start")
    let ctx = bloodgram.test.test_context(update)
    assert ctx.chat is .Some(_)
}
```

Helpers:

- `user(id, first_name)`, `private_chat(id)`.
- `message_update(update_id, chat_id, user_id, text)`, `chat_message_update(update_id, chat_id, chat_type, user_id, text)`, `callback_update(update_id, chat_id, user_id, data)`.
- `test_context(update)`.
- Action accessors: `action_method(action)`, `action_params_json(action)`, `action_param_str(action, field)`, `action_param_i64(action, field)`, `action_files(action)`.

Register handlers on a fresh `Dispatcher` and call `dispatch(bot, update)?`; assert on `DispatchReport` (`handled`, `actions_run`, `kind`) and on captured requests. FSM persistence assertions can read back through `FsmStorage.load(key)?` after dispatch.

## SQLite tests

`SqliteStorage` tests provide the real filesystem and environment layers and use a temporary directory:

```blood
provide { std.sys.SystemFs, std.sys.SystemEnv } {
    let dir = std.r#test.TempDir.with_prefix("bloodgram_sqlite")?
    defer std.r#test.TempDir.close_quiet(move dir)
    let path = std.path.join(std.r#test.TempDir.path(dir), "fsm.db")
    provide { bloodgram.fsm.SqliteStorage(path) } {
        // exercise FsmStorage methods here
    }
}
```

Temporary directories are closed with `defer` even when assertions fail.

## Testing WebhookApp routing

`WebhookRouter` can be implemented by a test layer returning a dispatcher with test handlers. Tests cover wrong secret (`403`), malformed JSON (`400`), successful dispatch (`200`) and internal dispatch failure (`500`) through `handle_webhook` directly, avoiding a real socket.

## Deterministic and corpus tests

- Use fixed tokens, update ids and timestamps.
- Keep corpus tests deterministic (fixed input tables, no random generation).
- Callback codec and UTF-16 helper suites verify roundtrips and edge cases across ASCII, Cyrillic and emoji.
- Avoid branching assertions that may skip checks; assert the branch itself (the linter flags `conditional_assert`).

## Lint rules worth knowing

The repository lints with Blood's linter; common findings:

- `needless_clone` — string literals already own their value; pass them directly.
- `unused_local` — prefix intentionally unused bindings with `_`.
- `conditional_assert` — restructure assertions so every path checks something.
- `clone_in_loop` — pass slices or references where possible.

## CI gates

`.github/workflows/ci.yml` runs on pushes and pull requests that touch code:

1. `blood pkg fetch`
2. `blood pkg lock --frozen`
3. `blood check`
4. `blood test`
5. `blood lint`
6. `blood build bloodgram.examples.echo.main`
7. Run the built example and compare its output to `hello from bloodgram (Telegram Bot API 10.5)`.

The Blood package store is cached and pruned daily by `prune-caches.yml` to the newest three entries.