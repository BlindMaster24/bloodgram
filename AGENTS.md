# bloodgram agent guide

Telegram Bot API framework for the Blood programming language (Bot API 10.5 baseline). This repository is a Blood workspace: the root package is the `bloodgram` library (sources under `src/`), `examples/` is the runnable `bloodgram.examples` member, and `tools/` is the `bloodgram.tools` generator member.

## Layout

- `src/` — hand-written library sources: `errors.blood`, `token.blood`, `lib.blood`, `polling.blood`, `webhook.blood`.
- `src/bot/` — Bot client, HTTP transport, multipart encoder, convenience helpers, long-text sender, bounded concurrent downloads (`concurrent.blood`).
- `src/dispatcher/` — dispatcher, nested router composition, filters, actions, context, update events, chat-member filter.
- `src/fsm/` — FSM contract/storage, context helpers, scenes, SQLite and Redis backends.
- `src/util/` — text/UTF-16, HTML/MarkdownV2 parse/unparse, keyboards, media, callbacks, links, split, WebApp/Login Widget verification, admin/sticker presets and validators (`admin.blood`, `stickers.blood`), keyed rate limiting (`throttle.blood`), typed i18n catalog primitives (`i18n.blood`).
- `src/types/` — hand-written type extensions (InputFile, union helpers, shared JSON helpers).
- `src/test/` — offline update builders and action inspection helpers.
- `src/generated/` — generated code only (`enums/`, `types/`, `methods/`); regenerate with `tools/botapi_gen.blood`, never edit by hand.
- `schema/` — pinned Bot API 10.5 snapshot plus derived enums/unions/methods metadata and provenance.
- `tools/` — deterministic Blood code generator (`bloodgram.tools.botapi_gen`).
- `tests/` — unit and integration tests.
- `examples/` — runnable examples (`echo`, `echo_bot`, `fsm_form`, `webhook_bot`, `payments_bot`, `inline_bot`, `media_bot`, `keyboard_bot`, `i18n_catalog`); CI builds all of them.
- `examples/` — runnable examples (`echo`, `echo_bot`, `fsm_form`, `webhook_bot`, `payments_bot`, `inline_bot`, `media_bot`, `i18n_catalog`; `doc_snippets` compile-checks GUIDE/COOKBOOK); CI builds all of them.
- `examples/` — runnable examples (`echo`, `echo_bot`, `fsm_form`, `webhook_bot`, `payments_bot`, `inline_bot`, `media_bot`, `i18n_catalog`); CI builds all of them.
- `docs/` — getting-started, guide, cookbook, testing guide, design notes, roadmap, plan and development log.

## Workflow

- Run `blood guide list` and `blood guide` for language syntax and laws; run `blood guide std` for typed standard-library signatures.
- Inner loop: `blood test`. Finish gate (same as `docs/PLAN.md`): `blood check`, `blood test`, `blood lint --format=compact`, then `blood build bloodgram.examples.echo.main -o .tmp_build.exe` and delete the binary; update `CHANGELOG.md`, docs and `docs/DEVLOG.md` for the batch.
- Regenerate after schema changes: `blood build bloodgram.tools.botapi_gen.main -o .tools-gen.exe`, run it from the repository root, then delete the binary.
- The compiler is pinned to `0.0.26` in `workspace.blood`. In non-interactive shells set `BLOOD_TOOLCHAIN_AUTO=1` so Blood can download the pinned toolchain without prompting.
- Do not commit build outputs; `.blood/`, `target/`, `outputs/`, and built binaries are ignored.

## Conventions

- Write all files, comments, docs, and test titles in English.
- No simplifications: implement the complete, correct design; never trade correctness, safety, or coverage for brevity. Defer only with an entry in `docs/PLAN.md`.
- Write `pub` on exported items and `pub struct` fields, and `priv` on hidden items and fields; never leave new helpers bare.
- Zero `unsafe`; no trailing semicolons.
- The namespace is the first word of every path (`bloodgram`, `bloodgram.examples.echo`). Keep library code under the root `bloodgram` package and runnable programs under `examples/`.
- Declare failure and effects in signatures with `fails` and `needs`; keep transforms pure and I/O at the edges.
- Write test titles as sentences with one `assert` per fact.
- aiogram is a design reference only: follow Blood idioms and record intentional deviations in the design docs rather than copying aiogram internals.