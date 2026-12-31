# Testing bloodgram bots offline

`bloodgram` is designed to be tested without network access. The suite in `tests/` uses only deterministic stubs and temporary files.

## Running the suite

```sh
blood check
blood test
blood lint --format=compact
blood build bloodgram.examples.echo.main -o .tmp_build.exe
rm .tmp_build.exe
```

`blood test` discovers tests in `tests/` and inline `test "..."` blocks. Each test title is a sentence and each fact has its own `assert`.

## Offline Bot API stubs

Bot and transport tests use `http.Client.Stub` from `pkg/http` with deterministic clock:

```blood
provide { http.Client.Stub(http.ClientStubConfig.empty()), std.sys.Clock.Fixed } {
    http.ClientStubCtrl.on_post("/bot123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11z/sendMessage", 200, r#"{"ok":true,"result":{"message_id":1,"date":1,"chat":{"id":10,"type":"private"}}}"#)
    let bot = bloodgram.bot.Bot.new("123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11z")
    let _ = bot.send_message(bloodgram.methods.SendMessage {
        text: "hi",
        chat_id: Option.Some(bloodgram.types.ChatIdUnion.Integer(10)),
    })?
    assert http.ClientStubCtrl.request_count() == 1u64
}
```

- `http.ClientStubCtrl.on_post(path, status, body)` registers a JSON response; `on_get` covers file downloads; `on_error` simulates transport failures and retries.
- `http.ClientStubCtrl.requests()` returns captured requests for assertions on JSON bodies and multipart payloads.
- Mocked Bot API paths always look like `/bot<token>/<method>`; interpolate a constant token to keep tests readable.

## Helper validation tests

Convenience helpers such as `answer_inline_query_results`, `save_prepared_keyboard_button_of`, `send_paid_media_of` and `create_invoice_link_of` validate Bot API constraints before calling the transport. Tests for rejected input use a stub, expect `BotError.InvalidInput`, and assert `http.ClientStubCtrl.request_count() == 0`; positive stub tests assert method names via `on_post` and inspect JSON bodies through `http.ClientStubCtrl.requests()`.

## Dispatcher tests

`bloodgram.test` builds updates and inspects handler output:

```blood
provide { http.Client.Stub(http.ClientStubConfig.empty()), std.sys.Clock.Fixed, bloodgram.fsm.MemoryStorage } {
    let update = bloodgram.test.message_update(1i64, 10i64, 42i64, "/start")
    let ctx = bloodgram.test.test_context(update)
    assert ctx.chat is .Some(_)
}
```

Helpers:

- `user(id, first_name)`, `private_chat(id)`.
- `message_update(update_id, chat_id, user_id, text)`, `chat_message_update(update_id, chat_id, chat_type, user_id, text)`, `callback_update(update_id, chat_id, user_id, data)`.
- Builders for every other update kind: `edited_message_update`, `channel_post_update`, `edited_channel_post_update`, `business_connection_update`, `business_message_update`, `edited_business_message_update`, `deleted_business_messages_update`, `guest_message_update`, `message_reaction_update`, `message_reaction_count_update`, `inline_query_update`, `chosen_inline_result_update`, `widget_query_update`, `shared_widget_query_update`, `shipping_query_update`, `pre_checkout_query_update`, `purchased_paid_media_update`, `poll_update`, `poll_answer_update`, `my_chat_member_update`, `chat_member_update`, `chat_join_request_update`, `chat_boost_update`, `removed_chat_boost_update`, `managed_bot_update`, `subscription_update`, `stopped_message_generation_update`, `other_update`. `all_update_builders()` returns one deterministic update per `UpdateKind` (30 total) for coverage tables.
- Actor helpers: `command_update` (real `bot_command` entity), `reply_update`, `click_update`, `join_update`, `leave_update`, `promote_update`, `vote_update`, `pay_update`.
- `test_context(update)`.
- Action accessors: `action_method(action)`, `action_params_json(action)`, `action_param_str(action, field)`, `action_param_i64(action, field)`, `action_files(action)`.

## Call-log assertions and fake results

`CallLog` wraps handler actions or captured stub requests for readable assertions:

```blood
let log = bloodgram.test.call_log_from_actions(output.actions)
assert log.methods() == ["sendMessage", "pinChatMessage"]
assert log.call_count("sendMessage") == 1
assert log.has_call("pinChatMessage")
assert log.last_call("sendMessage") is .Some(call) && call.params_json.contains("\"text\":\"hi\"")
// after dispatch against http.Client.Stub:
let stub_log = bloodgram.test.stub_call_log()
assert stub_log.summary().contains("sendMessage")
```

`fake_result_json(method)` is generated from the method catalog return types and returns a deterministic success envelope for all 194 Bot API methods (empty string for unknown methods). `stub_method(token, method)` installs it on the http stub in one line:

```blood
provide { http.Client.Stub(http.ClientStubConfig.empty()), std.sys.Clock.Fixed } {
    bloodgram.test.stub_method(TOKEN, "sendMessage")
    let msg = bot.send_message(params)?
    assert msg.message_id == 1
}
```

## Failure injection

Deterministic Telegram error recipes install with `stub_failure(token, method, failure)`: `blocked_by_user()` (403), `retry_after_failure(seconds)` (429 with `retry_after`), `bad_request(description)`, `unauthorized()` (401), `chat_not_found()`, `message_not_modified()`, `internal_error()` (500, retryable). `perturbed_failure(failure)` deterministically alters the description so tests catch code that string-matches error text instead of codes. `failure_plan([...])` is an ordered queue (`remaining()`, `next()`) for multi-step scenarios; install each taken failure before the call it should affect.

Register handlers on a fresh `Dispatcher` and call `dispatch(bot, update)?`; assert on `DispatchReport` (`handled`, `actions_run`, `kind`) and on captured requests. FSM persistence assertions can read back through `FsmStorage.load(key)?` after dispatch.

Router tests in `tests/router_tests.blood` verify nested `Router.include` handler order, middleware order, error-handler precedence, callback auto-answer propagation and `Dispatcher.include_router` preserving the target `fsm_strategy`.

## SQLite tests

`SqliteStorage` tests provide the real filesystem and environment layers and use a temporary directory:

```blood
provide { std.sys.SystemFs, std.sys.SystemEnv } {
    let dir = std.r#test.TempDir.with_prefix("bloodgram_sqlite")?
    defer std.r#test.TempDir.close_quiet(move dir)
    let path = std.path.join(std.r#test.TempDir.path(dir), "fsm.db")
    provide { bloodgram.fsm.SqliteStorage(path) } {
        // exercise FsmStorage methods here
    }
}
```

Temporary directories are closed with `defer` even when assertions fail.

## Testing WebhookApp routing

`WebhookRouter` can be implemented by a test layer returning a dispatcher with test handlers. Tests cover wrong secret (`403`), malformed JSON (`400`), successful dispatch (`200`) and internal dispatch failure (`500`) through `handle_webhook` directly, avoiding a real socket.

## Deterministic audit tests

`tests/deterministic_audit_tests.blood` (4 tests) verifies:

- A seeded 300-step rate-limiter oracle with mixed valid/invalid rules, six keys, random clock advances and backward jumps matches `RateLimiter.check` decisions on every step (including zero-state invalid rules).
- Generated nested `.attachments()` helpers extract files only from `.File` variants for Story photo/video and profile static/animated unions, and return none for string variants.
- `Bot.download_many_by_id` preserves output order and byte contents across three repeated deterministic batches (30 HTTP calls).
- Story active-period validation accepts exactly `21600`, `43200`, `86400`, `172800` and rejects the 12 boundary/adjacent candidates without requests beyond the 4 accepted calls.

## Throttling and rate-limit tests

`tests/throttle_tests.blood` (4 tests) verifies the fixed-window limiter with `std.sys.Clock.Test` advances (allowed/remaining/retry_after, exact 999/1 ms boundaries, window reset), independent user/chat/pair keys with reset/clear, invalid rules and edge cases (1 ms window, rolling back the clock, saturating expiry near `u64.MAX`), and thread-safety under `std.tasks.PoolTasks` (exactly 50 of 60 concurrent checks allowed).

## Concurrency tests

`tests/concurrency_tests.blood` (4 tests) verifies `Bot.download_many_by_id` with both `std.tasks.PoolTasks` (real OS threads) and `std.tasks.Tasks.Deterministic` (deterministic scheduler), output order and request counts, pre-request validation (`max_concurrency == 0`, blank ids, empty input returns `.Ok([])` with zero requests), and propagation of `BotError.Decode` failures.

## Story, nested upload, ephemeral and remaining 10.5 helper tests

`tests/story_remaining_helpers_tests.blood` (7 tests), plus generator assertions in `tools/generator_tests.blood`, verifies:

- Generator nested file extraction for `InputStoryContent` and `InputProfilePhoto` unions: generated fields are `InputFileUnion`, `.attachments()` extracts both union variants, and wrappers call `call_with_files`; deterministic regeneration leaves generated output stable.
- Story helpers (`post_story_of`, `edit_story_of`, `repost_story_of`, `delete_story_of`): JSON payloads, multipart story photo/video uploads, all four active periods, caption/parse_mode/type/duration/cover/target validation.
- Ephemeral, guest and suggested post helpers: send ephemeral text/callback replies (callback reply omits `chat_id`), edit ephemeral text/rich/caption/media/markup, delete ephemeral message, answer guest query with inline-result validation, approve/decline suggested post payloads and invalid-id/limit tables.
- Scoped command (`1-100` commands, command name/description rules, language code), default administrator rights get/set/clear and my-profile-photo set (including multipart nested upload) and remove helpers.

## Rich message, widget, profile and menu helper tests

`tests/rich_widget_profile_helpers_tests.blood` (7 tests) verifies:

- Rich message and rich/message draft payloads and validation: exactly one non-empty content form, non-zero chat/draft ids, positive thread ids, 0-4096-char draft text and parse_mode coupling.
- Widget helpers (`send_widget_of` with `WidgetOptions`, `send_shared_widget_of` with `SharedWidgetOptions`, `answer_widget_query_of`, `edit_message_widget_data_of`, `edit_shared_widget_data_of`) payloads, 32768-byte/1024-byte/caption boundaries, cache time 5-3600 and zero-request invalid inputs.
- Bot profile/command helpers (`get/setMyName`, `get/setMyDescription`, `get/setMyShortDescription`, `getMyCommands`, `deleteMyCommands`) language-code validation, documented character boundaries and serialized payloads.
- Menu button helpers (`set_chat_menu_button_of`, `get_chat_menu_button_of`) default/chat targets, commands/web_app/default button serialization, ResultMenuButtonUnion decoding and invalid type/text/URL checks.

## New Bot API 10.5 surface helper tests

`tests/new_surfaces_helpers_tests.blood` (6 tests) verifies:

- Gift/Stars helpers (`get_available_gifts_of`, `get_my_star_balance_of`, `get_user_gifts_of`, `get_chat_gifts_of` with typed option structs, convert/upgrade/transfer/delete gift, business Star balance/transfer/gift list) payload serialization, boundaries (`limit=100`, `star_count=10000`) and zero-request invalid-input checks.
- Business account helpers (`get_business_connection_of`, read/delete messages, name/bio/username, static/animated profile photos, gift settings) payloads and validation.
- Checklist helpers (`send_checklist_of`, `edit_message_checklist_of`) payload/keyboard serialization, 255-char title/30-task/100-char task boundaries, unique positive ids, and invalid chat/message targets.
- Managed bot and verification helpers (`get/replaceManagedBotToken`, access settings with at most 10 unique positive ids, chat/user verification, remove verification, emoji status expiry) payloads and zero-request invalid inputs.

## Media, file and sticker helper tests

`tests/media_sticker_helpers_tests.blood` (9 tests) verifies:

- Sticker utility constants and validators (`STICKER_FORMAT_*`, `STICKER_TYPE_*`, `valid_mask_point`, `valid_sticker_set_name`, `valid_new_sticker_set_name`) including 64-character boundary names and invalid patterns.
- Media URL/coordinate/venue validation (zero-request `InvalidInput` tables) and boundary payloads (`http://` URLs, 1024-unit captions, poles/antimeridian, `sendLivePhoto` multipart output).
- File helpers resolving `getFile` and downloading bytes (`download_by_id`, `download_by_id_to` with `MemFs`) plus `Decode` failure when `file_path` is absent.
- Sticker and sticker-set helper payloads (`getStickerSet`, `getCustomEmojiStickers`, multipart `uploadStickerFile`, `createNewStickerSet`, add/delete/replace/position/emoji/keywords/mask/title/thumbnail) including clearing optional fields (`mask_position` omitted, `custom_emoji_id: ""`) and documented boundary sizes (64-char name/title, 20 emojis, 64-unit keyword).

## Administration and topic helper tests

`tests/admin_helpers_tests.blood` (10 tests) verifies:

- `bloodgram.util` permission presets (`chat_permissions_read_only`, `chat_permissions_text_only`, `chat_permissions_full`), `chat_admin_rights_full`, and all six topic icon color constants/validation via JSON serialization and boundary checks.
- Stub payloads for `restrict_member_of`, `set_chat_permissions_of`, `promote_member_of`, `ban_member_of` (until_date/revoke_messages), `unban_member_of` (only_if_banned), `pin_message_of` (disable_notification), `delete_messages_of`, `copy_messages_to`/`forward_messages_to` (bulk ids, thread/topic targets and flags), caption/reply-markup/media edits, invite/subscription link helpers, join request approve/decline, sender-chat bans and the complete forum topic helper family.
- Invalid-input tables asserting `BotError.InvalidInput` and zero HTTP requests for IDs, ordering, limits, UTC/UTF-16 lengths, invite option conflicts, subscription prices/periods, topic names/colors/threads and missing caption when parse_mode is set.

## Transport, multipart and webhook hardening tests

`tests/transport_hardening_tests.blood` and `tests/webhook_app_tests.blood` cover:

- Deterministic multipart boundary selection over collisions, 70-character limit truncation, decoded/nested/escaped JSON boundary markers, file-byte collisions, `build` rejection, 300 KB payload preservation and control/quote injection corpora for filenames, field names, MIME values and captions.
- `retry_delay_ms` arithmetic invariants across zero base/max, large/oversized `retry_after` (honoured up to the sleepable limit), negative/zero hints, monotonic attempts and exponential cap bounds.
- `parse_response` / `parse_error_body` malformed envelopes (non-JSON, arrays, missing `ok`/`result`, sparse/non-object `parameters`, non-2xx with `ok=true`) and Bot-level `Decode`/`BadResponse` mapping.
- Webhook secret precedence (403 before decoding), status codes for malformed bodies, unhandled valid updates, empty-secret mode, action failure propagation and case-insensitive `X-Telegram-Bot-Api-Secret-Token` header names in `WebhookApp`.

## User-experience audit regressions

`tests/audit_regression_tests.blood` (24 tests) covers lazy `getMe` resolution for commands with `@bot` mentions (including error propagation into poll failures, per-update dispatch identity caching, `dispatch_with_identity_mut` cache preservation across failed dispatches, cross-batch polling/`WebhookApp` identity caching and no extra request for plain commands), `max_fetch_errors` stopping on the configured boundary, server `retry_after` longer than `retry_max_ms`, pure `HandlerOutput.long_text` chunk/entity/empty/zero-limit and topic-thread helpers, throttle denial actions and error-handler routing (including matched filter extraction context), `run_polling_outcome` dispatch failures and supplied `start_offset`, and the documented local Bot API provider layer block.

## Generated surface audits

- `tools/generator_tests.blood` reads the pinned schema (`schema/botapi-10.5.json`, `schema/methods.json`, `schema/unions.json`) and generated sources to verify all 194 method parameter structs, required/optional field mappings, attachment helpers with both `.File`/`.String` branches, wrapper signatures/calls, catalog return entries, `DefaultBotProperties` default lines and method counts.
- `tests/generated_surface_tests.blood` exercises new Bot API 10.5 method families (`sendWidget`, `sendSharedWidget`, `sendPaidMedia`, `sendRichMessage`, `sendRichMessageDraft`, `answerWidgetQuery`, `answerGuestQuery`, managed bot, settings, verification, forum topics, gifts, Star balance, files, stories, checklists, message media edits) with `http.Client.Stub`, plus multi-file multipart uploads for `sendLivePhoto`/`sendDocument` and default-versus-explicit `DefaultBotProperties` on `sendVideo`.
- Regeneration check: build `bloodgram.tools.botapi_gen.main`, run it from the repository root and confirm `git diff -- src/generated` is empty.

## End-to-end integration tests

`tests/integration_e2e_tests.blood` exercises complete flows rather than isolated units:

- Memory flow: nested `Router` hierarchy (root -> flow -> signup) with middleware, FSM scene state/data (`SetState`, `SetData`, `ClearState`, `ClearData`), multiple actions (`sendMessage` + `sendChatAction`), auto-answered callback (`editMessageText` + `answerCallbackQuery`), and error-handler recovery (`setMyCommands` 400 -> fallback `sendChatAction` + persisted `last_error` FSM data).
- Webhook/SQLite flow: `WebhookApp` + stateless `WebhookRouter` rebuilds the nested router per request while `SqliteStorage` persists the signup scene across separate webhook requests; covers valid 200, error recovery 200, wrong secret 403 and malformed body 400 without leaking HTTP requests.
- Redis flow: `RedisFsmStorage` (via a mutex-backed `RedisLink` test layer) keeps scene state across independently built dispatcher/router instances and completes the callback confirmation with automatic answer.

## Webhook deployment checks

Before exposing a webhook publicly, verify the same four outcomes in tests and in staging:

- Missing/wrong `X-Telegram-Bot-Api-Secret-Token` returns `403 forbidden` and sends no Bot API request.
- Malformed JSON or invalid UTF-8 body returns `400` without dispatching.
- A failing handler action without an error handler returns `500 error`; with a recovering `on_error` handler it returns `200 ok`.
- Valid updates return `200 ok`; inspect `WebhookInfo` (`pending_update_count`, `last_error_message`) after deployment.

See the production deployment section of [COOKBOOK.md](COOKBOOK.md) for reverse proxy, systemd, storage and secret-rotation examples.

## Deterministic and corpus tests

Current suite: **609 tests** across the workspace (585 in `tests/`, 13 in `tools/`, 1 inline in `src/`, 10 in `examples/`). Use fixed tokens, update ids and timestamps.
Current suite: **548 tests** across the workspace (526 in `tests/`, 13 in `tools/`, 1 inline in `src/lib.blood`, 8 in `examples/`). Use fixed tokens, update ids and timestamps.

- Deterministic seeded generators (fixed LCG seeds in `tests/property_corpus_tests.blood`, `tests/property_expansion_tests.blood`, `tests/parser_fuzz_hardening_tests.blood` and `tests/corpus_hardening_tests.blood`) build text, entity and command corpora without randomness or clock dependence.
- Property expansion corpora (`tests/property_expansion_tests.blood`) cover filter combinator laws and extraction emptiness, `parse_command` roundtrips/rejections, FSM storage against a map model plus strategy isolation, formatted-tree entity bounds and `text_from_parsed` roundtrips, and keyboard `adjust`/callback-length/URL validation oracles. Each corpus carries reach counters in the `pkg/verify` ReachTracker style: both outcomes (match/reject, accept/reject, entity-bearing trees, each FSM operation class) must actually occur, so a degenerate corpus fails instead of passing vacuously. The `verify` package is not a dependency; adopting its engines would need a separate grants decision in PLAN.
- Escape/parse and unparse/parse invariants cover HTML and MarkdownV2 with ASCII reserved characters, Cyrillic, emoji, attributeless/quoted HTML attributes, crossing/nested entities, links, mentions, pre/code blocks and UTF-16 surrogate offsets. Generated entity sets match valid Telegram combinations: code/pre do not overlap other entities, link-like entities do not overlap, and MarkdownV2 corpora avoid overlapping same-type spans and touching italic/underline boundaries where MarkdownV2 markers are ambiguous.
- Malformed HTML and MarkdownV2 tables assert typed `HtmlParseError` / `MarkdownParseError` failures.
- Multipart tests cover boundary validation, conflict detection, deterministic selection, Bot uploads whose file bytes contain the default boundary, filename/header sanitization and empty MIME fallback (`tests/multipart_hardening_tests.blood`).
- Callback codec and `parse_command` corpora verify packing size limits, segment boundaries, numeric boundary values, command/args trimming, mentions and call case-insensitive mention matching.
- `tests/context_coverage_tests.blood` is a table-driven suite over all 30 `UpdateKind` values (29 payloads plus `Other`) and extra variants (channel posts without sender, direct-messages topics, anonymous reactions, giveaway boosts, inline widgets/callbacks, business connections), asserting `update_kind`, `user`, `chat` and `thread_id` for each.
- Callback codec and UTF-16 helper suites verify roundtrips and edge cases across ASCII, Cyrillic and emoji.
- Avoid branching assertions that may skip checks; assert the branch itself (the linter flags `conditional_assert`).
- Lint warnings make `blood lint` exit non-zero; name expected catch arms and avoid clones inside loops to keep it green.

## Lint rules worth knowing

The repository lints with Blood's linter; common findings:

- `needless_clone` — string literals already own their value; pass them directly.
- `unused_local` — prefix intentionally unused bindings with `_`.
- `conditional_assert` — restructure assertions so every path checks something.
- `clone_in_loop` — pass slices or references where possible.

## CI gates

`.github/workflows/ci.yml` runs on pushes to `main`, pull requests and manual dispatch, except that `paths-ignore` skips push/PR runs whose changes are only Markdown (`**/*.md`), `docs/**`, `LICENSE`, `blood-resource.json` or `.gitignore` — so documentation-only changes do not run CI and snippet breakage in docs is not caught there. Code runs use the pinned Blood 0.0.28 `setup-blood` action and a cached Blood store (`BLOOD_DB`), then:

1. `blood pkg fetch`
2. `blood pkg lock --frozen`
3. `blood check`
4. `blood test`
5. `blood lint`
6. `blood build` for every example (`echo`, `echo_bot`, `fsm_form`, `webhook_bot`, `payments_bot`, `inline_bot`, `media_bot`) into `$RUNNER_TEMP`
7. Run `"$RUNNER_TEMP/echo"` and compare its output to `hello from bloodgram (Telegram Bot API 10.5)`.

The Blood package store is cached and pruned daily by the `prune-caches` workflow (`.github/workflows/cache-prune.yml`) to the newest three entries.