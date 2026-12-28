# bloodgram roadmap

Status: v1.1.0 released; active development on Blood 0.0.25. [x] done, [~] partial, [ ] pending.

## Done
- Bot API 10.5 pinned schema, deterministic generator (38 enums, 395 structs, 37 unions, 194 method param structs, 193 Bot wrappers).
- Typed TelegramError/BotError, token validation/redaction, HTTP/2+TLS transport, multipart uploads, downloads, retries/backoff, DefaultBotProperties.
- Dispatcher: typed handlers, Skip/Stop bubbling, middleware, FSM load/apply, auto-answer callbacks, workflow data.
- Filters: Command/CommandStart, Text, ChatType, UpdateKind, Callback equals/prefix, Inline query prefix, State, ChatMember transitions, Scene/SceneStep, ChatId/UserId, Custom, combinators.
- FSM: FsmStorage contract, MemoryStorage, SqliteStorage, strategies, typed FsmContext helpers, scenes/wizard history.
- Polling and WebhookApp + webhook set/remove helpers; formatting HTML/MarkdownV2 parse/unparse, entity builders, UTF-16 split/truncate, media/keyboard/callback helpers, Login Widget/WebApp HMAC.
- Test world, examples, CI pinned to Blood v0.0.25, cache prune.

## Next
- [ ] Nested routers and error middleware/handlers.
- [ ] Optional Redis FSM storage.
- [ ] SQLite FSM TTL/migrations.
- [ ] Scene actions/wizard builders and more media helpers.
