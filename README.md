# bloodgram

Telegram Bot API framework for the Blood programming language.

`bloodgram` is a standalone Blood workspace for building Telegram bots on the Telegram Bot API (targeting Bot API 10.5). Its design is inspired by aiogram 3.x and follows Blood idioms.

## Status

Early scaffold: the workspace, the `bloodgram` library package, and the `echo` example are in place. The Bot API code generator and runtime are under construction.

## Requirements

- Blood 0.0.23, pinned in `workspace.blood` (set `BLOOD_TOOLCHAIN_AUTO=1` in non-interactive shells so Blood can download the pinned toolchain)
- Clang 16+ to build native binaries

## Layout

| Path | Package | Description |
|---|---|---|
| `lib.blood` | `bloodgram` | Library root |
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
