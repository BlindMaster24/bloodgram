# Security Policy

## Supported versions

The latest release is `1.1.0`, built and tested on Blood `0.0.25`. Current `main` is unreleased post-1.1 work pinned to Blood `0.0.26`. Security fixes are applied to the latest release line and the `main` branch.

## Reporting a vulnerability

Please report security issues privately through GitHub Security Advisories:

https://github.com/BlindMaster24/bloodgram/security/advisories/new

Do not open a public issue for a vulnerability. Include the affected version or commit, a minimal reproduction, and the impact you observed.

## Scope and caveats

- `bloodgram` uses Blood's pre-alpha HTTP/TLS packages. Blood's own documentation marks its TLS and cryptography as early pre-alpha and unaudited; do not treat them as production-grade without an independent review.
- Bot tokens are secrets. Never paste real tokens into issues or pull requests; redact them in logs. `bloodgram` rejects malformed tokens and provides `redact_token` for logs, but the caller is responsible for keeping tokens out of its own output.
- Webhook deployments must configure Telegram's `secret_token` and run behind HTTPS. `WebhookApp` validates `X-Telegram-Bot-Api-Secret-Token` when a secret is configured; always configure a non-empty secret in production.
- WebApp `initData` and Login Widget verification helpers validate HMAC-SHA256 signatures, but prefer the `*_fresh` variants, which enforce `auth_date` age; callers must still perform authorization checks for their application.
- `std.Unsafe` is not used in this repository. Report any finding that would require memory unsafety as a security issue.