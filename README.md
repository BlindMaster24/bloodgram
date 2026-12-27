# bloodgram

Telegram Bot API framework for the Blood programming language.

`bloodgram` is a standalone Blood workspace for building Telegram bots on the Telegram Bot API (targeting Bot API 10.5). Its design is inspired by aiogram 3.x and follows Blood idioms.

## Status

Work in progress toward `v0.1.0`: the pinned Bot API 10.5 code generator (38 enums, 393 structs, 37 unions, 194 method parameter structs), typed Bot client with generated method wrappers, HTTP transport with multipart uploads and retries, and the typed dispatcher with filters, middleware and actions are in place and tested. FSM, storages, scenes, formatting utilities and the fake Telegram test world are next.

## Requirements

- Blood 0.0.23, pinned in `workspace.blood` (set `BLOOD_TOOLCHAIN_AUTO=1` in non-interactive shells so Blood can download the pinned toolchain)
- Clang 16+ to build native binaries

## Layout

| Path | Package | Description |
|---|---|---|
| `src/` | `bloodgram` | Hand-written library sources (bot, dispatcher, types, generators output under `src/generated/`) |
| `schema/` | — | Pinned Bot API 10.5 snapshot and derived enums/unions/methods metadata |
| `tools/` | `bloodgram.tools` | Deterministic Bot API 10.5 code generator (`botapi_gen`) |
| `tests/` | `bloodgram` | Unit and integration tests |
| `docs/` | — | Roadmap (`PLAN.md`) and design notes (`DESIGN.md`) |
| `examples/` | `bloodgram.examples` | Runnable example programs; default entry `bloodgram.examples.echo.main` |

## Quick start

```sh
blood check
blood test
blood lint
blood build bloodgram.examples.echo.main -o echo
./echo
```

The example prints:

```text
hello from bloodgram (Telegram Bot API 10.5)
```

## Using bloodgram in your project

Install the library from GitHub (the package tag `v0.1.0` is published once the first release is tagged):

```sh
blood pkg add github:BlindMaster24/bloodgram@v0.1.0
```

Validate the workspace and build the echo example entry point:

```sh
blood check && blood test && blood lint
blood build bloodgram.examples.echo.main -o echo
```

## Development

The workspace pins Blood 0.0.23 in `workspace.blood`. GitHub CI sets up the toolchain with the pinned `anomalyco/blood/.github/actions/setup-blood@v0.0.23` action and verifies the lockfile with `blood pkg lock --frozen`.

## License

MIT, see [LICENSE](LICENSE).
