# bloodgram roadmap

## 1.0.0 — released 2026-12-28

Stable public API for the Bot API 10.5 generated surface and the runtime helpers documented in README:

- Generated types/methods (38 enums, 395 structs, 37 unions, 194 method param structs, 193 Bot wrappers) + pinned schema/generator.
- Transport: HTTP/2 + TLS 1.3, JSON/multipart, upload/download, retries/backoff, typed errors, token validation/redaction.
- Runtime: Dispatcher with middleware, typed handlers, Skip/Stop bubbling, filters + combinators, FSM (Memory, SQLite), strategies, scenes/wizard, polling and webhook app with secret validation, workflow data.
- Utilities: UTF-16 helpers, HTML/MarkdownV2 parse+unparse, entity builders, keyboards, media groups, callback codecs, deep-link/start payloads, Login Widget/WebApp HMAC.
- Examples, offline test helpers, CI pinned to Blood 0.0.25, 194 meaningful tests.

Policy: Semantic Versioning. 1.x releases add backward-compatible features or fixes; breaking changes require 2.0.0.

## Post-1.0 backlog (additive, 1.x)

- Optional Redis FSM storage, SQLite TTL/migrations.
- Nested routers and error middleware/handlers.
- Extra Bot UX convenience helpers (polls/quizzes/payments/games/admin) and fuzz/property harnesses.
