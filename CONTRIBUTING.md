# Contributing to bloodgram

Telegram Bot API framework for the Blood programming language (pinned Blood 0.0.27, Bot API 10.5).

## Setup
Install Blood 0.0.27. In non-interactive shells set `BLOOD_TOOLCHAIN_AUTO=1`.
See `AGENTS.md` for layout and `docs/GETTING_STARTED.md` to run examples.

## Gate before every push
Run on the exact tree being pushed, sequentially under load (`BLOOD_JOBS=1`):
`blood check`, `blood test`, `blood lint --format=compact`, and build the echo example
(`blood build bloodgram.examples.echo.main -o .tmp_build.exe`, then delete the binary).
Never push unverified work relying on CI. If the gate cannot complete (OOM/load), wait and retry.

## Changes
- Small commits, one batch per commit. Regression test for every bug fix.
- Generated code in `src/generated/` is never edited by hand; regenerate via `tools/botapi_gen.blood`.
- Update `CHANGELOG.md`, `docs/DEVLOG.md` and affected docs in the same commit; one truth for test counts/status.
- English for code, comments, docs and test titles. Zero `unsafe`; explicit `needs`/`fails`.
- aiogram is a design reference only; record deviations in the design docs.
- Never commit bot tokens or build outputs.
