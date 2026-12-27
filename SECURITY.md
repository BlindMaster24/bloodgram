# Security Policy

## Supported versions

bloodgram is pre-alpha software. Security fixes are applied to the latest release and the `main` branch only.

## Reporting a vulnerability

Please report security issues privately through GitHub Security Advisories:

https://github.com/BlindMaster24/bloodgram/security/advisories/new

Do not open a public issue for a vulnerability. Include the affected version or commit, a minimal reproduction, and the impact you observed.

## Scope and caveats

- bloodgram uses Blood's pre-alpha HTTP/TLS and cryptography packages. Blood's own documentation marks its TLS and cryptography as early pre-alpha and unaudited; do not treat them as production-grade without an independent review.
- Bot tokens are secrets. Never paste real tokens into issues or pull requests; redact them in logs. bloodgram rejects malformed tokens and provides `redact_token` for logs, but the caller is responsible for keeping tokens out of its own output.
- Webhook deployments must configure Telegram's `secret_token` and run behind HTTPS.
- `std.Unsafe` is not used in this repository. Report any finding that would require memory unsafety as a security issue.
