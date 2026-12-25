# bloodgram agent guide

Telegram Bot API framework for the Blood programming language (Bot API 10.5 baseline). This repository is a Blood workspace: the root package is the `bloodgram` library and `examples/` is the runnable `bloodgram.examples` member.

## Workflow

- Run `blood guide list` and `blood guide` for language syntax and laws; run `blood guide std` for typed standard-library signatures.
- Inner loop: `blood test`. Finish gate: `blood check`, `blood test`, `blood lint`, then `blood build bloodgram.examples.echo.main -o echo`.
- The compiler is pinned to `0.0.23` in `workspace.blood`. In non-interactive shells set `BLOOD_TOOLCHAIN_AUTO=1` so Blood can download the pinned toolchain without prompting.
- Do not commit build outputs; `.blood/`, `target/`, `outputs/`, and built binaries are ignored.

## Conventions

- Write all files, comments, docs, and test titles in English.
- Write `pub` on exported items and `pub struct` fields, and `priv` on hidden items and fields; never leave new helpers bare.
- Zero `unsafe`; no trailing semicolons.
- The namespace is the first word of every path (`bloodgram`, `bloodgram.examples.echo`). Keep library code under the root `bloodgram` package and runnable programs under `examples/`.
- Declare failure and effects in signatures with `fails` and `needs`; keep transforms pure and I/O at the edges.
- Write test titles as sentences with one `assert` per fact.
- aiogram is a design reference only: follow Blood idioms and record intentional deviations in the design docs rather than copying aiogram internals.
