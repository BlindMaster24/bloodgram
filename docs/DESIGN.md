# bloodgram design notes

## Data model
- Concrete Bot API types are Blood structs generated from `schema/botapi-10.5.json`. Required fields are plain types; optional fields are `Option<T>` with `.None` defaults and `@std.Json(omit_empty: true)` so requests omit unset fields.
- String enums from Bot API are generated as Blood enums with `@std.Json(rename: ...)` values.
- Union types are generated as Blood enums with payload variants and a hand-written `std.Json` implementation (tagged by the discriminator field where the Bot API defines one, try-decode for untagged object unions, explicit handling for `ChatId`, `InputFileOrString`, `MaybeInaccessibleMessage`, and `RichText`).
- `InputFile` is a handwritten upload descriptor (not a JSON API type).

## Deviations from aiogram
- No runtime introspection or pydantic-style dynamic validation: filtering, DI and middleware are typed Blood constructs.
- Timestamps and durations are integers (Unix time) at the API boundary.
- The generator is a Blood program (`tools/botapi_gen`), not Python codegen.

## Repository layout
- `src/` holds hand-written library code grouped by subsystem (`bot/`, `dispatcher/`, later `fsm/`, `util/`, `test/`).
- `src/types/` holds hand-written additions to the `bloodgram.types` namespace (InputFile, shared union helpers).
- `src/generated/` holds machine-written code from `tools/botapi_gen`: `enums/`, `types/`, `methods/`.
- `schema/` holds the pinned Bot API snapshot and derived metadata; `tools/` the Blood generator; `tests/`, `docs/`, `examples/` as named.
