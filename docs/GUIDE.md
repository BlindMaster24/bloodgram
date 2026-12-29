# bloodgram guide

Complete walkthrough of the public API of `bloodgram` on Blood 0.0.26 (Bot API 10.5), i.e. current unreleased `main`; the `@v1.1.0` release predates the post-1.1 helpers below. For installation and a first bot see [GETTING_STARTED.md](GETTING_STARTED.md); for task recipes see [COOKBOOK.md](COOKBOOK.md); for offline testing see [TESTING.md](TESTING.md).

## 1. Bot client

```blood
let bot = bloodgram.bot.Bot.new(token)
let msg = bot.send_message(bloodgram.methods.SendMessage {
    text: "hi",
    chat_id: Option.Some(bloodgram.types.ChatIdUnion.Integer(10)),
})?
```

- `Bot.new(token)` creates a client with default transport, retry settings and defaults.
- `Bot.from_config(BotConfig { token, transport, max_retries, retry_base_ms, retry_max_ms, defaults })` customizes the client.
- `DefaultBotProperties { parse_mode, disable_notification, protect_content, allow_sending_without_reply, link_preview_options, link_preview_is_disabled, link_preview_prefer_small_media, link_preview_prefer_large_media, link_preview_show_above_text, show_caption_above_media }` are applied by generated wrappers when the corresponding method field is unset; explicit per-call values always win. Link preview sub-flag defaults fill unset fields of the composite/explicit `LinkPreviewOptions`. `allow_sending_without_reply` fills `reply_parameters.allow_sending_without_reply` only when `reply_parameters` is present. There is no per-call "clear the bot default" value; use `call_raw` to omit a defaulted field.
- Generated wrappers cover 193 Bot API 10.5 methods (for example `send_message`, `get_updates`, `answer_widget_query`, `send_live_photo`, `send_paid_media`). `getMe` is covered by the handwritten caching `Bot.get_me`. Zero-argument methods take only `b`. Generator audit tests compare all 194 schema methods against the pinned schema (struct fields, required/optional markers, attachment helpers, wrapper signatures, catalog return types and `DefaultBotProperties` lines); multi-file methods such as `sendLivePhoto` and `sendDocument` attach both required and optional `InputFile` parts.
- `bot.call<P, R>(method, params)` encodes typed parameters and decodes a typed result; `bot.call_empty<R>(method)` is for methods without parameters.
- `bot.call_with_files<P, R>(method, params, files)` sends multipart requests. Upload methods with `InputFileUnion.File(InputFile { attach_name, filename, data, mime_type })` switch to multipart automatically.
- `bot.call_raw(method, params_json, files)` returns `std.json.Value` for unmodelled or experimental methods.
- `bot.get_me()` caches the bot profile and `bot.username()` returns the cached username; `bot.download_file(file_path)` and `bot.download_to_file(file_path, dest_path)` fetch files.
- `bloodgram.bot.token_bot_id(token)` extracts the numeric prefix without performing I/O. `valid_token` and `redact_token` live in the root `bloodgram` namespace.

### Convenience helpers on `Bot`

Helpers are thin typed wrappers over generated methods and live mainly in `src/bot/actions.blood`, with long-text sending in `src/bot/send_long.blood` and bounded concurrent downloads in `src/bot/concurrent.blood` (see "Bounded concurrent downloads" below); structured presets/validators and rate limiting live in `src/util/` (`admin.blood`, `stickers.blood`, `throttle.blood`):

- Text and formatting: `send_html`, `send_markdown_v2`, `send_long_text` (splits at UTF-16 boundaries preserving entities).
- Actions: `send_action`, `typing`.
- URLs and media: `send_photo_url`, `send_document_url`, `send_video_url`, `send_voice_url`, `send_audio_url`, `send_animation_url`, `send_sticker_url`, `send_video_note_url`, `send_live_photo_of`, `send_venue_to`, `send_media_group_of`, `send_location_to` (URL helpers validate http/https URLs without whitespace and caption length; coordinates/venue fields are validated; `send_media_group_of` requires 2-10 items with non-empty media and captions of at most 1024 characters, and `edit_message_media_of`/`edit_ephemeral_message_media_of` validate the replacement media the same way).
- Files: `get_file_info_of`, `download_by_id`, `download_by_id_to` (resolve `getFile` and download bytes or save atomically; existing `download_file`/`download_to_file` still take Telegram `file_path`).
- Stickers and sticker sets: `get_sticker_set_of`, `get_custom_emoji_stickers_of`, `upload_sticker_file_of`, `create_new_sticker_set_of`, `add_sticker_to_set_of`, `delete_sticker_from_set_of`, `delete_sticker_set_of`, `replace_sticker_in_set_of`, `set_sticker_position_in_set_of`, `set_sticker_emoji_list_of`, `set_sticker_keywords_of`, `set_sticker_mask_position_of`, `set_sticker_set_title_of`, `set_sticker_set_thumbnail_of`, `set_custom_emoji_sticker_set_thumbnail_of`.
- Stories and nested uploads: `post_story_of`, `edit_story_of`, `repost_story_of`, `delete_story_of`; generator maps every attach-capable nested field to `InputFileUnion` (`InputMedia*`/`InputPaidMedia*` media, thumbnail, cover and live-photo photo, `InputSticker.sticker`, story/profile fields), so media-group, edit-media, paid-media, sticker-set, poll and rich-message wrappers collect nested `.File` attachments and upload them via multipart; use `.String(file_id_or_url)` for existing files and `.File(InputFile { ... })` for new uploads. Story active periods must be one of `21600`, `43200`, `86400` or `172800` seconds; video duration must be 0-60 seconds and cover timestamp non-negative; captions are 0-2048 UTF-16 chars with parse_mode coupling.
- Ephemeral messages, guest queries and suggested posts: `send_ephemeral_text_to`, `send_ephemeral_callback_text_to`, `edit_ephemeral_message_text_of`, `edit_ephemeral_message_caption_of`, `edit_ephemeral_message_media_of`, `edit_ephemeral_message_reply_markup_of`, `delete_ephemeral_message_of`, `answer_guest_query_of`, `approve_suggested_post_of`, `decline_suggested_post_of`. The pinned schema has no dedicated `sendEphemeralMessage` method; ephemeral sending uses `sendMessage` with `ephemeral_message_parameters` (chat + positive receiver id, or callback query id without chat). Ephemeral text edits require text or rich_message (text 1-4096 chars), captions 0-1024 chars, target receiver/ephemeral ids positive; guest query ids non-empty with validated inline results; suggested post messages positive, chat nonzero, decline comments 0-128 chars and send_date non-negative.
- Scoped commands, default rights and profile photo: `set_commands_scoped_of`, `get_my_default_administrator_rights_of`, `set_my_default_administrator_rights_of`, `set_my_profile_photo_of`, `remove_my_profile_photo_of`. Commands accept at most 100 entries with 1-32 lowercase letter/digit/underscore names and 1-256-char descriptions; language codes empty or two letters; profile photos use validated static/animated `InputFileUnion` inputs.
- Rich messages, drafts, widgets, bot profile and menu buttons: `send_rich_message_of`, `send_rich_message_draft_of`, `send_message_draft_of`, `send_widget_of` (options via `WidgetOptions`), `send_shared_widget_of` (via `SharedWidgetOptions`), `answer_widget_query_of`, `edit_message_widget_data_of`, `edit_shared_widget_data_of`, `get_my_name_of`, `set_my_name_of`, `get_my_description_of`, `set_my_description_of`, `get_my_short_description_of`, `set_my_short_description_of`, `get_my_commands_of`, `delete_my_commands_of`, `set_chat_menu_button_of`, `get_chat_menu_button_of`.
- Rich/widget/profile validation: rich messages require exactly one non-empty `blocks`/`html`/`markdown` form; drafts require non-zero `chat_id`/`draft_id`, positive thread ids and text 0-4096 UTF-16 chars with parse_mode coupling; widget HTML 1-32768 bytes, positive width/height, public/chat data 0-1024 bytes, captions 0-1024 UTF-16 chars, answer data 0-1024 bytes, shared widget cache_time 5-3600 seconds and non-empty widget/query ids; profile language codes are empty or two ASCII letters, bot name 0-64, description 0-512, short description 0-120 UTF-16 chars; menu buttons validate type strings, non-empty web-app text and HTTPS URLs without whitespace.
- Business account, gifts/Stars, checklists, managed bots and verification: `get_available_gifts_of`, `get_my_star_balance_of`, `get_user_gifts_of`, `get_chat_gifts_of` (options via `GiftQueryOptions` / `ChatGiftQueryOptions`), `convert_gift_to_stars_of`, `upgrade_gift_of`, `transfer_gift_of`, `delete_business_account_gift_of`, `get_business_connection_of`, `read_business_message_of`, `delete_business_messages_of`, `set_business_account_name_of`, `set_business_account_bio_of`, `set_business_account_username_of`, `set_business_account_profile_photo_of`, `remove_business_account_profile_photo_of`, `set_business_account_gift_settings_of`, `get_business_account_star_balance_of`, `transfer_business_account_stars_of`, `get_business_account_gifts_of`, `send_checklist_of`, `edit_message_checklist_of`, `get_managed_bot_token_of`, `replace_managed_bot_token_of`, `get_managed_bot_access_settings_of`, `set_managed_bot_access_settings_of`, `verify_chat_of`, `verify_user_of`, `remove_chat_verification_of`, `remove_user_verification_of`, `set_user_emoji_status_of`.
- New-surface validation: gift limits 1-100, positive user/chat/message/gift ids, upgrade/transfer star counts non-negative, business transfer stars 1-10000, business first/last name 1-64/0-64, bio 0-140, username 0-32, non-empty profile photos, checklist titles 1-255 UTF-16 chars, 1-30 unique positive task ids with task text 1-100 UTF-16 chars, managed-account `added_user_ids` at most 10 unique positive ids, verification descriptions 0-70 chars with parse_mode requiring a description, and non-negative emoji-status expiry.
- Sticker validation helpers in `bloodgram.util` (`src/util/stickers.blood`): `STICKER_FORMAT_STATIC/ANIMATED/VIDEO`, `STICKER_TYPE_REGULAR/MASK/CUSTOM_EMOJI`, `valid_sticker_format`, `valid_sticker_type`, `valid_mask_point`, `valid_sticker_set_name`, `valid_new_sticker_set_name`.
- Interactive: `send_poll_regular`, `send_quiz`, `send_contact_of`, `send_dice_of`, `answer_callback_text`.
- Payments and games: `send_invoice_of`, `answer_pre_checkout_of`, `answer_shipping_of`, `send_game_to`, `set_game_score_of`, `get_game_high_scores_of`.
- Inline queries, Web Apps and prepared messages: `answer_web_app_query_of`, `answer_inline_query_results`, `save_prepared_inline_message_of`, `save_prepared_keyboard_button_of`, `send_chat_join_request_web_app_of`, `answer_chat_join_request_query_of`.
- Telegram Stars, gifts, paid media and invoice links: `send_gift_to_user`, `send_gift_to_chat`, `gift_premium_subscription_to`, `refund_star_payment_of`, `get_star_transactions_of`, `send_paid_media_of`, `create_invoice_link_of` (takes an `InvoiceLinkSpec`).
- Helpers validate Bot API limits before sending a request: inline result ids must be unique and 1-64 bytes with at most 50 results, `next_offset` at most 64 bytes, prepared keyboard buttons must use one of `request_users`/`request_chat`/`request_managed_bot`, Web App URLs must be HTTPS without whitespace, gift text/caption/payload lengths are checked, premium gifts must be 3/1000, 6/1500 or 12/2500 months/stars, paid media accepts 1-10 items and 1-25000 stars, and XTR invoices require exactly one positive price with optional `subscription_period = 2592000`. Validation failures raise `BotError.InvalidInput` without an HTTP request.
- Management: `forward_message_to`, `copy_message_to`, `edit_message_text_of`, `delete_message_of`, `edit_message_caption_of`, `edit_message_reply_markup_of`, `edit_message_media_of`, `pin_message_of`, `unpin_message_of`, `unpin_all_messages_of`, `ban_member_of`, `unban_member_of`, `set_commands_of`, `get_webhook_info_of`, `set_webhook_url`, `remove_webhook`.
- Chats and moderation: `set_chat_title_of`, `set_chat_description_of`, `leave_chat_of`, `get_chat_member_of`, `restrict_member_of`, `set_chat_permissions_of`, `promote_member_of`, `ban_sender_chat_of`, `unban_sender_chat_of`, `delete_messages_of`, `copy_messages_to`, `forward_messages_to`, `approve_chat_join_request_of`, `decline_chat_join_request_of`.
- Invite links: `create_chat_invite_link_of`, `edit_chat_invite_link_of`, `revoke_chat_invite_link_of`, `export_chat_invite_link_of`, `create_chat_subscription_invite_link_of`, `edit_chat_subscription_invite_link_of`.
- Forum topics: `create_forum_topic_of`, `edit_forum_topic_of`, `close_forum_topic_of`, `reopen_forum_topic_of`, `delete_forum_topic_of`, `edit_general_forum_topic_of`, `close_general_forum_topic_of`, `reopen_general_forum_topic_of`, `hide_general_forum_topic_of`, `unhide_general_forum_topic_of`, `unpin_all_forum_topic_messages_of`, `unpin_all_general_forum_topic_messages_of`, `get_forum_topic_icon_stickers_of`.
- Structured administration helpers in `bloodgram.util` (`src/util/admin.blood`): `chat_permissions_read_only()`, `chat_permissions_text_only()`, `chat_permissions_full()`, `chat_admin_rights_full()`, topic icon constants `TOPIC_ICON_BLUE/YELLOW/PURPLE/GREEN/PINK/RED`, `topic_icon_colors()` and `valid_topic_icon_color(color)`.
- Media/file/sticker validation: media URLs must be `http://`/`https://` without whitespace and captions 0-1024 UTF-16 units; coordinates within -90..90 / -180..180; venue title/address non-empty; `sendLivePhoto` requires non-empty file inputs and caption/parse_mode pairing; file ids/destinations non-empty; sticker formats `static|animated|video`, types `regular|mask|custom_emoji`, mask points `forehead|eyes|mouth|chin`, sticker set names 1-64 ASCII letters/digits/underscores starting with a letter (no `__`, no trailing `_`; new sets must include `_by_<suffix>`), sticker set titles 1-64 UTF-16 chars, `InputSticker` emoji lists 1-20 non-empty emojis, keywords at most 20 entries totaling at most 64 UTF-16 chars, create sets 1-50 stickers, custom emoji lookups at most 200 ids, positions non-negative, `needs_repainting` only for `custom_emoji` sets.
- Moderation/invite/topic validation: `user_id`/`message_id`/`message_thread_id` positive, non-negative `until_date`/`expire_date`, bulk `deleteMessages` 1-100 positive ids, `copyMessages`/`forwardMessages` 1-100 strictly increasing positive ids, invite names 0-32 UTF-16 units, `member_limit` 1-99999, `creates_join_request=true` cannot combine with `member_limit`, HTTPS invite links without whitespace, subscription period `2592000` and price 1-10000, forum names 1-128 (edit 0-128), valid icon colors and at least one edit field, caption 0-1024 UTF-16 units and `parse_mode` requiring caption. Existing `ban_member_of`, `unban_member_of` and `pin_message_of` gained backward-compatible trailing optional flags.

## 2. Transport and errors

- `bloodgram.transport.TransportConfig` controls the API server (`server: ApiServer`), connect/headers/total/idle timeouts and maximum response size. `bloodgram.transport.execute_raw` and `execute_with_retry` implement JSON/multipart requests and retry policy.
- `bloodgram.transport.TransportConfig` controls base URL, connect/headers/total/idle timeouts and maximum API response size (8 MiB) and maximum download size (20 MiB, the Telegram bot download limit). `bloodgram.transport.execute_raw` and `execute_with_retry` implement JSON/multipart requests and retry policy.
- Retryable failures are API `429`/`5xx` responses and transport errors marked retryable; `retry_after` is honoured and delays back off exponentially up to `retry_max_ms`.
- `bloodgram.errors.TelegramError` carries `code`, `description`, `retry_after`, `migrate_to_chat_id` and `method` (the Bot API method that produced the error, filled in by `execute_raw`; empty when parsed from a bare envelope). `TelegramError.kind()` classifies it as `ApiErrorKind` (`BadRequest`, `Unauthorized`, `Forbidden`, `NotFound`, `Conflict`, `TooLarge`, `RetryAfter`, `MigrateToChat`, `Server`, `Restarting`, `Other`), with `retry_after`/`migrate_to_chat_id` parameters taking precedence over the numeric code; `BotError.kind()` and `BotError.method()` expose the same context. `BotError` wraps `Api`, `Transport`, `InvalidToken`, `BadResponse`, `Decode`, `Storage` and `InvalidInput` (pre-flight helper validation) failures.
- Transport errors are token-safe: HTTP client errors embed the request URL, which contains the bot token, so `execute_raw` and `Bot.download_file` redact the token from URLs, detail strings and response bodies via `bloodgram.errors.redact_transport_error` before wrapping in `BotError.Transport`. `BotError.describe()` and `Show` output are safe to log, and `BotConfig` deliberately has no `Show` derive because it carries the token.
- `bloodgram.multipart.build(params_json, files, boundary)` encodes multipart bodies; `bloodgram.multipart.content_type(boundary)` returns the header value.
- Multipart boundaries are validated with `valid_boundary(boundary)` (1-70 chars of `A-Z a-z 0-9 - _ .`); `build` rejects invalid or conflicting boundaries. `boundary_conflicts(params_json, files, boundary)` checks `--boundary` in decoded JSON parameters (including nested values and `\uXXXX` escapes) and file bytes; `choose_boundary(base, params_json, files)` appends `_1`, `_2`, ... with 70-character-safe truncation until no conflict (falling back to `bloodgram` for an invalid base). `Bot.call_raw` uses `choose_boundary` automatically, so params or file payloads containing a would-be boundary cannot corrupt multipart requests. Filenames and field names escape quotes/backslashes and collapse control characters to spaces; MIME types sanitize control characters and fall back to `application/octet-stream` when empty.
- `parse_response(body, status)` requires a JSON object envelope with boolean `ok`; `ok=false` parses `error_code`/`description`/`parameters` into `BotError.Api`, `ok=true` with a non-2xx HTTP status fails `BadResponse`, and missing/malformed `result` fails `BadResponse`. `retry_delay_ms(attempt, retry_after_secs, base_ms, max_ms)` caps retries at `max_ms`, treats zero base/max as zero delay, ignores non-positive `retry_after` hints and never overflows.

### API server presets and local mode

`TransportConfig.server` is a `bloodgram.transport.ApiServer`: `ApiServer.production()` (default), `ApiServer.test()` for the Telegram test environment, `ApiServer.from_base(url)?` for a custom origin, and `ApiServer.local(root)?` / `ApiServer.local_server(url, root)?` for a self-hosted local Bot API server in local mode.

```blood
let bot = bloodgram.bot.Bot.new(token)
bot.transport.server = bloodgram.transport.ApiServer.local("/srv/telegram-bot-api")?
let bytes = bot.download_by_id_any(file_id)?   // needs std.sys.Fs
```

In local mode `getFile` returns an absolute `file_path`; `download_file_any`, `download_by_id_any`, `download_to_file` and `download_by_id_to` read it from disk, requiring the normalized path to stay under `local_file_root`. Downloads are not limited to 20 MB: the default cap becomes 2 GiB unless `max_response_bytes` is set explicitly. Send files by local path with `bloodgram.transport.local_file_uri(path)?` as the file string. `Bot.download_file` stays HTTP-only and rejects absolute local paths; `download_many_by_id` is likewise HTTP-only.

### Bounded concurrent downloads

`Bot.download_many_by_id(file_ids, max_concurrency = 4)` downloads independent files in parallel with `std.tasks.all_n`, preserving input order. It adds the `std.tasks.Tasks` capability to the signature; provide `std.tasks.PoolTasks` in production entry points (real OS-thread pool) or `std.tasks.Tasks.Deterministic` for deterministic scheduler tests.

```blood
let result = bot.download_many_by_id(["file-id-1", "file-id-2", "file-id-3"], 2u64)
match result {
    .Ok(files) => { // files are in input order
    }
    .Err(e) => match e {
        bloodgram.errors.BotError.InvalidInput(msg) => { // max_concurrency == 0 or empty id
    }
        _ => { // first download failure; other in-flight work is cancelled
    }
    }
}
```

- Empty `file_ids` returns `.Ok([])` without HTTP requests; `max_concurrency == 0` or blank ids return `.Err(InvalidInput)` before any request.
- Each worker gets a cloned `Bot` snapshot and uses only immutable fields plus the thread-safe `http.Client`/`Clock` services; downloads are independent, so ordering across files does not matter beyond the returned vector order. No mutable cache (such as `get_me`) is touched by the batch.
- `std.tasks.all_n` returns `.Ok(Vec)` in input order when all downloads succeed, or the first `.Err(BotError)`; the batch is bounded by `max_concurrency` (clamped internally by the task runtime).

### Keyed rate limiting and throttling

`bloodgram.util` provides a thread-safe fixed-window rate limiter service and deterministic-friendly helpers:

```blood
provide { bloodgram.util.MemoryRateLimiter } {
    let rule = bloodgram.util.RateLimitRule { limit: 5u64, window_ms: 10_000u64 }
    let key = bloodgram.util.user_chat_rate_limit_key(chat_id, user_id)
    let decision = bloodgram.util.check_rate_limit(key.clone(), rule) // needs { RateLimiter, std.sys.Clock }
    if !decision.allowed {
        // drop or reply; decision.retry_after_ms tells how long until the next slot
    }
    bloodgram.util.RateLimiter.reset(key) // optional manual reset
    bloodgram.util.RateLimiter.clear()    // clear all keys
}
```

- `RateLimitRule { limit, window_ms }` allows at most `limit` accepted checks per key per fixed window; `limit == 0` or `window_ms == 0` are invalid and denied with `retry_after_ms == 0`.
- `check_rate_limit(key, rule)` reads `std.sys.Clock.now()` nanoseconds and converts to milliseconds; tests can provide `std.sys.Clock.Test` and call `std.sys.Clock.Test.advance(std.time.millis(...))` for deterministic window-boundary checks. `RateLimiter.check(key, rule, now_ms)` accepts an explicit timestamp directly.
- Decisions return `allowed`, `remaining` permits in the current window, and `retry_after_ms` (0 when allowed). Backwards timestamps reset the key's window; expired windows reset on the next check; `MemoryRateLimiter` prunes expired keys once the map exceeds 1024 entries and is protected by `std.sync.Mutex` (safe under `std.tasks.PoolTasks`).
- Key helpers: `user_rate_limit_key(user_id)`, `chat_rate_limit_key(chat_id)`, `user_chat_rate_limit_key(chat_id, user_id)`.
- Middleware constraint: Blood `fn` middleware/handler callbacks capture no ambient services, so Dispatcher `use_middleware` cannot call `Clock`/`RateLimiter` directly. Per-handler throttling is declared as `HandlerMeta` metadata and interpreted by the dispatcher itself (see Dispatcher below); `check_rate_limit` remains available in effectful code around dispatch.
- Middleware: Blood `fn` callbacks capture no ambient services, so middleware returns a declarative `MiddlewareDecision.Throttle { ctx, update, key, rule, on_limit }` and the dispatcher interprets it with its `RateLimiter`/`Clock` services (see Dispatcher below). `check_rate_limit` remains available in effectful code around dispatch.

## 3. Dispatcher

```blood
priv fn on_ping(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    bloodgram.dispatcher.HandlerOutput.text(bloodgram.types.ChatIdUnion.Integer(msg.chat.id), "pong")
}

let d = bloodgram.dispatcher.Dispatcher.new()
d.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "ping" }, on_ping)
let report = d.dispatch(bot, update)?
```

- Handlers are plain functions `fn(EventContext, Event) -> HandlerOutput`; they cannot capture or have `needs`/`fails`, so side effects are returned as `Action` values executed by the dispatcher with the bot.
- `HandlerResult`: `Handled` stops after this handler, `Skip` runs its actions and continues to the next matching handler, `Stop` cancels the update.
- `HandlerOutput` builders: `handled()`, `skip()`, `stop()`, `text(chat_id, text)`, `answer_callback(id, text = .None)`, and `out.with_fsm_changes(changes)` (appends FSM changes to an existing output).
- Actions: `Action.call<P>(method, params)`, `Action.call_with_files`, `Action.answer_callback`, `Action.answer_callback_url`, `Action.chat_action`, `Action.edit_text`, `Action.delete_message`.
- Registration methods cover every Bot API update type: `use_middleware`, `on_message` (all message-like kinds), the specific `on_edited_message`, `on_channel_post`, `on_edited_channel_post`, `on_business_message`, `on_edited_business_message`, `on_guest_message`, `on_deleted_business_messages`, `on_callback_query`, `on_inline_query`, `on_chosen_inline_result`, `on_widget_query`, `on_shared_widget_query`, `on_shipping_query`, `on_pre_checkout_query`, `on_purchased_paid_media`, `on_poll`, `on_poll_answer`, `on_my_chat_member`, `on_chat_member` (both chat-member kinds), `on_chat_join_request`, `on_message_reaction`, `on_message_reaction_count`, `on_business_connection`, `on_chat_boost`, `on_removed_chat_boost`, `on_managed_bot`, `on_subscription`, `on_stopped_message_generation` and generic `on_update`. Specific message/chat-member handlers run before the combined `on_message`/`on_chat_member` handlers.
- `Dispatcher.allowed_updates()` derives the `allowed_updates` list from registered handlers in Update field order (generic `on_update` subscribes to all 29 types), so opt-in types such as `chat_member` and `message_reaction` are requested automatically. Polling uses the derived list when `PollingConfig.allowed_updates` is `.None`; pass `d.allowed_updates()` to `setWebhook` the same way.
- Middleware is `fn(EventContext, Update) -> MiddlewareOutcome`; register it with `d.use_middleware(mw)` and return `Continue { ctx, update }` to enrich context or replace the update, or `Stop { ctx }`.
- Registration methods: `use_middleware`, `use_middleware_entry`, `on_message`, `on_callback_query`, `on_inline_query`, `on_chosen_inline_result`, `on_chat_member`, `on_poll`, `on_poll_answer`, `on_pre_checkout_query`, `on_shipping_query`, `on_chat_join_request`, `on_message_reaction`, `on_business_connection` and `on_update`.
- Legacy middleware is `fn(EventContext, Update) -> MiddlewareOutcome`; register it with `d.use_middleware(mw)` and return `Continue { ctx, update }` to enrich context or replace the update, or `Stop { ctx }`. It runs as an outer, all-updates entry.
- Scoped two-phase middleware: register `MiddlewareEntry.outer(name, scope, before)` / `MiddlewareEntry.inner(name, scope, before)` with `d.use_middleware_entry(entry)` (same on `Router`). Outer entries run before handler matching even when nothing matches; inner entries run only when at least one handler filter matches, wrapping handler execution. `MiddlewareScope` is `.All`, `.Kind { kind }`, or `.Router { name }` (an empty router name passed to `Router.use_middleware_entry` is filled with that router's name; outer router scope applies when the router has a handler for the update kind, inner when a matching handler came from that router).
- Before-functions return `MiddlewareDecision`: `Continue { ctx, update }`, `Stop { ctx, actions }` (actions run, update consumed), or `Throttle { ctx, update, key, rule, on_limit }`. The dispatcher acquires the permit via `bloodgram.util.RateLimiter` + `std.sys.Clock`; denied updates (including invalid rules) run `on_limit` actions and never reach handlers.
- `entry.with_after(after)` attaches `fn(EventContext, MiddlewareOutcomeInfo) -> HandlerOutput`; after-functions of entries that ran execute in reverse order (inner before outer), receiving the pre-handler context and an outcome summary (`handled`, `actions_run`, `throttled`, `stopped`). Their actions and FSM changes are applied; the result field is ignored.
- `EventContext` carries `update_id`, `update_kind`, `bot_id`, `bot_username`, `user`, `chat`, `thread_id`, `state`, `fsm_data` and free-form `data`. `context_for` fills them for every `UpdateKind`: message-like updates use `from`, `chat` and `message_thread_id` (falling back to `direct_messages_topic.topic_id`); callback messages and `stopped_message_generation` carry thread ids; boosts resolve the booster from `boost.source`; `poll_answer` fills `user`/`voter_chat`; `business_connection` synthesizes the private chat from `user_chat_id`; widget, paid-media, subscription, managed-bot and join-request payloads map their sender/chat fields; `poll` and unknown updates leave all three unset.
- `d.set_auto_answer_callbacks(true)` answers handled callback queries automatically with `answerCallbackQuery`.
- Handler metadata (`HandlerMeta`, the typed replacement for aiogram flags): register with `on_<kind>_with_meta(filter, meta, handler)` on `Dispatcher` or `Router`. Build metadata with `HandlerMeta.new(name).with_chat_action("typing").with_callback_answer(text, show_alert).with_throttle(rule, ThrottleKey.User).with_command("start", "Start the bot")`; `.without_callback_answer()` disables auto-answer for one handler even when the global toggle is on, and a per-handler answer text applies even when it is off. The dispatcher sends the chat action before the handler runs (when the update has a chat), skips a handler whose throttle denies (trying the next matching handler), and exposes the matched metadata as `ctx.handler_meta`. Metadata survives `merge`/`include`.
- `bloodgram.dispatcher.sync_commands(bot, d)` (or `router.sync_commands(bot)`) collects commands from handler metadata plus `Command`/`CommandStart` filters, deduplicates by name, and publishes them with validated `setMyCommands`, returning the synced list. A command filter with no description in any metadata fails with `InvalidInput` before HTTP — command text is never invented. Optional scope/language arguments mirror `set_commands_scoped_of`.
- `d.on_error(handler)` registers `fn(EventContext, BotError) -> HandlerOutput` error handlers. When executing handler actions raises `BotError`, error handlers run in order: `Skip` continues to the next error handler, `Handled`/`Stop` swallows the error, and their FSM changes and actions are applied; if none handles it, the original error is re-raised.
- `d.merge(other)` appends every handler list and error handlers from another dispatcher/router into `d` and propagates `auto_answer_callbacks` (source middleware stays on the source dispatcher).
- `bloodgram.dispatcher.Router.new(name)` creates a named router with the same registration methods as `Dispatcher` (`on_message`, `on_callback_query`, `on_inline_query`, `on_chosen_inline_result`, `on_poll`, `on_poll_answer`, `on_pre_checkout_query`, `on_shipping_query`, `on_chat_join_request`, `on_message_reaction`, `on_business_connection`, `on_chat_member`, `on_update`, `use_middleware`, `on_error`, `set_auto_answer_callbacks`).
- `router.include(child)` appends the child router's handlers, middleware entries, error handlers and auto-answer flag in order at the include point (snapshot semantics: later child changes are not tracked). Nested includes flatten recursively in include order, and handlers registered on the parent after an include run after the included child's handlers.
- `router.to_dispatcher()` flattens a router into a standalone `Dispatcher`. `d.include_router(router)` includes a router into an existing dispatcher and preserves the target dispatcher's `fsm_strategy`; middleware runs in inclusion order before handlers.
- `dispatch` needs `http.Client`, `std.sys.Clock`, `bloodgram.fsm.FsmStorage` and `bloodgram.util.RateLimiter` (provide `bloodgram.util.MemoryRateLimiter`); `DispatchReport` reports `update_id`, `kind`, `handled`, `actions_run`, the matched handler metadata `handler` name and `throttled`.
- `dispatch` needs `http.Client`, `std.sys.Clock`, `bloodgram.fsm.FsmStorage` and `bloodgram.util.RateLimiter` (provide `bloodgram.util.MemoryRateLimiter` unless a custom limiter layer is used); polling and webhook entry points carry the same needs row; `DispatchReport` reports `update_id`, `kind`, `handled` and `actions_run`.

### Filters

- Message: `Any`, `Command { name, require_mention }`, `CommandStart`, `Text { exact }`, `TextContains { needle }`, `ChatType { kind }`, `UpdateKind { kind }`, `State { state }`, `ChatId { chat_id }`, `UserId { user_id }`, `Scene { name }`, `SceneStep { name, step }`, `Custom { func }`, and `AnyOf`/`AllOf`/`NoneOf` combinators.
- Callback: `Any`, `Equals { data }`, `Prefix { prefix }`, `State { state }`, `Scene { name }`, `SceneStep { name, step }`, `Custom { func }` and `AnyOf`/`AllOf`/`NoneOf` combinators.
- Inline: `Any`, `QueryPrefix { prefix }`, `State { state }`, `Custom { func }` and combinators.
- Generic: `UpdateFilter` with `Any`, `Kind { kind }`, `State { state }`, `Custom { func }` and combinators; typed event kinds use `BasicFilter<T>` (`Any`, `State` or `Custom`).
- Chat member: `ChatMemberFilter` with `Any`, `State`, `Transition` (status matchers `Any`/`One`/`Many`) and `Custom`; helpers `chat_member_transition` and `chat_member_status`.
- Extraction: matched filters deliver parsed values to the handler, so handlers do not re-parse. A matched `Command`/`CommandStart` fills `ctx.command` (`CommandMatch { name, mention, args }`, e.g. `ctx.command.args` for the deep-link payload); a matched callback `Equals`/`Prefix` fills `ctx.callback` (`CallbackMatch { data, prefix, parts }` with `parts` unpacked after the prefix); scalar captures merge into `ctx.data` (`command_args`, `text`, `query`, `callback_data`). Extraction is handler-scoped: it is re-evaluated per handler and removed before the next handler in a `Skip` chain. `evaluate_message`/`evaluate_callback`/`evaluate_inline`/`evaluate_update` return the full `FilterOutcome`; `matches_*` remain boolean wrappers. Combinators: `AllOf` merges (first command/callback wins, later entries overwrite), `AnyOf` keeps the first matching outcome, `NoneOf` discards inner extractions.

## 4. FSM and storage

```blood
let ctx = bloodgram.fsm.open_context(key)?
ctx.set_state(Option.Some("scene:form:name"))?
ctx.set_data("name", std.json.Value.Str { value: "Ann" })?
```

- `FsmStorage` is a service with `load`, `save`, `clear`, `set_state`, `set_data`, `clear_data`; shipped layers are `MemoryStorage`, `SqliteStorage(path)` (on `pkg/bsqlite`), `SqliteStorageTtl(path, ttl_secs)` (sliding expiry, requires `std.sys.Clock`) and `RedisFsmStorage(prefix)` (requires a `RedisLink` layer such as `RedisTcp(ipv4_bits, port)`, needs `std.sys.Net`).
- `SqliteStorage` migrates legacy `fsm` tables automatically, adds `expires_at` and records `schema_version` in `fsm_meta`.
- Redis storage speaks RESP2 over a new TCP connection per command (no AUTH/TLS/SELECT support; `RedisTcp` takes raw IPv4 bits as `u32`); `encode_resp_command` and `decode_resp_reply` are public for reusable client code. `RedisTcp` sends with a partial-write loop and caps buffered replies at `REDIS_MAX_REPLY_BYTES` (16 MiB), failing closed past it; `RedisTcpCapped(ipv4_bits, port, cap)` sets a tighter bound. Webhook handling rejects bodies over `WEBHOOK_MAX_BODY_BYTES` (1 MiB) with 413 before decoding.
- Provide a storage layer: `provide { http.Client.Host, bloodgram.fsm.MemoryStorage }`.
- Storage keys isolate records by bot, chat, user and thread; `d.set_fsm_strategy(.UserInChat)` selects the default strategy (`UserInChat`), alternatives are `.Chat`, `.ChatTopic`, `.UserInTopic` (per user inside a forum topic), `.GlobalUser` and `.Global`. `StorageKey.destiny` namespaces sub-records under one scope (`key.with_destiny("scenes_history")`, `open_context_destiny(key, destiny)`); the default destiny keeps the historical `bot:chat:user:thread` key text, so existing SQLite/Redis records stay valid, and non-default destinies append `:<destiny>` in every backend. Business, guest and sender-chat events are isolated by extra key dimensions (`StorageKey.business_connection_id`/`sender_chat_id`/`is_guest`, filled from `EventContext` by the dispatcher; default dimensions keep the historical key text). Register scenes with lifecycle hooks via `d.register_scene(SceneDef { name: "reg", on_enter: .Some(hook), on_leave: .Some(hook) })`: hooks are pure `fn(EventContext) -> HandlerOutput` handlers fired leave-then-enter when an FSM change moves between scenes.
- Dispatcher loads the record into `ctx.state`/`ctx.fsm_data`, then applies `HandlerOutput.fsm` changes (`SetState`, `ClearState`, `SetData`, `ClearData`, `Keep`).
- `FsmContext` typed helpers: `set_str`/`get_str`, `set_i64`/`get_i64`, `set_bool`/`get_bool`; it also provides `reload`, `clear_state`, `clear`, `get` and `is`.
- SQLite schema is created automatically on first open and data is stored as JSON.

### Scenes and wizard history

- Scenes are state strings `scene:<name>` or `scene:<name>:<step>`.
- `bloodgram.scenes` provides `scene_state(name)`, `scene_step_state(name, step)`, `parse_scene(state)`, `is_in_scene(ctx, name)`, `current_scene(ctx)`, `current_step(ctx)`, `enter(ctx, name)`, `enter_step(ctx, name, step)`, `step_change(name, step)`, `leave(ctx)`, `enter_changes`, `leave_changes`, `history(ctx)` and `history_from_data(data)`.
- `enter`, `enter_step` and `leave` return `Vec<FsmChange>`; `step_change` returns a single `FsmChange`. `enter_changes`/`leave_changes` are the pure variants.
- `history` and `history_from_data` expose the navigation stack stored under the reserved FSM data key (`bloodgram.scenes.HISTORY_FIELD`).
- Wizard transitions: `goto_changes(state, data, name, step)` moves to another scene remembering the current one, `retake_changes(state, data)` re-enters the current scene root without pushing history, `back_changes(data)` returns to the previous scene, and `exit_changes(data, clear_data)` clears state and history (and all data when `clear_data`). History is capped at `bloodgram.scenes.HISTORY_CAP` (10) entries, oldest dropped first.
- `enter_with_options(state, data, name, step, SceneEnterOptions { reset_data_on_enter, reset_history_on_enter })` applies aiogram-style reset options on entry. `SceneRegistry` collects `SceneDef { name, reset_data_on_enter, reset_history_on_enter, callback_query_without_state }` definitions and rejects duplicate, empty or colon-containing names (`SceneRegistryError`); `lookup(name)`/`names()` read them back. Lifecycle hooks remain declarative `FsmChange` values returned by handlers, not callbacks.
- State groups: `bloodgram.fsm.group_state("Form", "name")` builds `"Form:name"`, `state_in_group(state, "Form")` tests membership, and `MessageFilter.StateGroup { group }` / `CallbackFilter.StateGroup { group }` route any group member.
- `bloodgram.fsm` also exposes step-oriented helpers: `scene_state(scene, step)`, `parse_scene_state(state)`, `is_in_scene(state, scene)`, `scene_enter(scene, step)` and `scene_leave()`.
- Do not confuse the two helper sets: `bloodgram.scenes` is context/history-oriented (`scene_state(name)`, `is_in_scene(ctx, name)`, `enter`/`leave` returning `Vec<FsmChange>`), while `bloodgram.fsm` is state-string/step-oriented (`scene_state(scene, step)`, `is_in_scene(state, scene)`, `scene_enter`/`scene_leave` returning a single `FsmChange`). Always qualify with the namespace.

## 5. Polling and webhooks

- `bloodgram.polling.poll_once(d, bot, cfg, offset)` returns `PollOutcome { reports, errors, next_offset }`; `run_polling(d, bot, cfg, max_batches)` loops (`0` = run until failure).
- `PollingConfig { timeout_secs, limit, allowed_updates }` defaults to 30 seconds, 100 updates and `allowed_updates` derived from the dispatcher's handlers.
- `bloodgram.webhook.handle_webhook(d, bot, secret, header_secret, body)` returns a status/body reply: `403` bad secret (when a secret is configured), `400` malformed update, `500` dispatch failure, `200` ok.
- `bloodgram.polling.poll_once(d, bot, cfg, offset)` returns `PollOutcome { reports, errors, failures, next_offset }`; dispatch failures are routed into `failures` with their update ids and the offset still advances, so a poison update is not redelivered forever.
- `run_polling(d, bot, cfg, max_batches)` loops (`0` = no batch limit); retryable fetch failures (transport, 429, 5xx) back off exponentially instead of killing the loop, non-retryable ones propagate.
- `run_polling_controlled(d, bot, cfg, control, max_batches, start_offset)` adds graceful shutdown through a shared `PollingControl` handle (`duplicate()` for the run) (`request_stop()` / `stop_requested()`, checked between batches and during backoff) and returns `PollRunOutcome` with routed failures, fetch-error count, last fetch error, resume offset and stop reason (`MaxBatches`, `Requested`, `FetchErrors`).
- `PollingConfig { timeout_secs, limit, allowed_updates, drop_pending, backoff_initial_ms, backoff_max_ms, max_fetch_errors }` defaults to 30 seconds, 100 updates, no filter, no drop, 1s→60s backoff and unlimited fetch retries (`max_fetch_errors` counts consecutive failures tolerated). `polling_backoff_ms(cfg, attempt, jitter_permille)` is the pure deterministic delay function.
- Persist the resume offset across restarts with `save_offset(path, offset)` (atomic write) and `load_offset(path)` (`.None` when missing or corrupt); both need `std.sys.Fs`.
- `bloodgram.webhook.handle_webhook(d, bot, secret, header_secret, body)` returns a status/body reply: `403` bad secret (when a secret is configured), `400` malformed update, `500` dispatch failure, `200` ok. An empty secret skips the check there for local development and tests only.
- Production paths fail closed: `handle_webhook_strict` and `WebhookApp(bot, secret)` return `500` when the configured secret is empty or invalid, so a misconfigured deployment never accepts unauthenticated updates. `valid_webhook_secret(secret)` checks the Bot API rule (1-256 chars of `[A-Za-z0-9_-]`), and `set_webhook_url` validates a supplied secret before sending.
- `WebhookApp(bot, secret)` is an `http.App` layer serving `POST /webhook` and checking `X-Telegram-Bot-Api-Secret-Token` in constant time (`secret_matches` scans the full 256-byte secret space, so neither prefix nor length leaks). Replayed update ids are acknowledged `200 duplicate` without redispatch (bounded 1024-id window); `handle_webhook_guarded(d, bot, secret, header, body, mut guard)` exposes the same `UpdateReplayGuard` for custom servers, recording ids only after the secret check passes.
- Sender IP policy: `IpAllowlist.telegram()` (149.154.160.0/20, 91.108.4.0/22) or `IpAllowlist.parse([...])` with IPv4/IPv6 CIDRs (fail-closed parsing). `http.Request` carries no peer address, so `WebhookAppConfigured(bot, secret, WebhookConfig { ip_allowlist, trust_forwarded_for })` checks the last `X-Forwarded-For` entry only when `trust_forwarded_for` is explicitly set behind a trusted proxy; the header is ignored otherwise.
- Because handler function pointers are not Portable across worker threads, the layer needs a user-provided `bloodgram.webhook.WebhookRouter` service whose stateless layer returns a fresh `Dispatcher` in `build()`; see `examples/webhook_bot.blood`.

## 6. Formatting, entities and splitting

- Escaping: `escape_html`, `escape_markdown_v2`.
- UTF-16: `utf16_len`, `utf16_to_byte`, `utf16_slice`.
- Entity builders: `entity(kind, offset, length)`, `text_link_entity`, `bold_entity`, `italic_entity`, `code_entity`, `pre_entity(offset, length, language = .None)` (`language: Option<str>`), `link_entity`, `underline_entity`, `strikethrough_entity`, `spoiler_entity`.
- Formatted-text tree: build `TextNode` values with `plain`, `text_group`, `bold`, `italic`, `underline`, `strikethrough`, `spoiler`, `code`, `pre(language, children)`, `blockquote(expandable, children)`, `text_link(url, children)`, `text_mention(user, children)`, `custom_emoji(id, children)` and `date_time(unix_time, format, children)`, plus layout helpers `as_line` and `key_value`. `render_text(node)` returns `ParsedText` with UTF-16 entity offsets computed from the tree (emoji surrogate pairs included), so no hand-computed offsets; empty formatting nodes emit no entity and formatting inside `code`/`pre` contributes text only. `text_from_parsed(parsed)` rebuilds a tree from properly nested entities; automatic entities (mention, hashtag, url, ...) and spans crossing an earlier span are dropped, keeping the text.
- Parsing formatted text into plain text plus entities: `parse_html(input)` and `parse_markdown_v2(input)` return `ParsedText` and fail with typed errors on malformed markup.
- Rendering plain text plus entities back to markup: `unparse_html(text, entities)` and `unparse_markdown_v2(text, entities)` handle nested/crossing entities, links, mentions, code/pre language, HTML-only blockquote/custom emoji and Telegram `date_time` entities (`<tg-time unix="..." format="...">`, with `r|w?[dD]?[tT]?` format validation; `<span class="tg-spoiler">` parses as spoiler). Adjacent identical entities are merged so consecutive italic/underline markers stay unambiguous, and HTML attribute values (pre language, custom emoji ids, link URLs) escape `&`, `<`, `>` and `"`. MarkdownV2 markers for overlapping same-type spans and touching italic/underline runs are inherently ambiguous in the format itself; keep such entities disjoint when targeting MarkdownV2.
- Splitting: `truncate_text(text, entities, max_utf16)` and `split_text(text, entities, max_utf16)` return `TextChunk` values with entities clipped/shifted; `Bot.send_long_text` sends all chunks. `split_text` never drops text: for a positive `max_utf16`, if the limit is smaller than the next code point (for example 1 with an emoji), that chunk includes the whole surrogate pair.

## 7. Keyboards, media, callbacks and links

- Keyboards: `inline_button`, `inline_url_button`, `inline_web_app_button`, `inline_switch_inline_button`, `inline_keyboard`, `reply_button`, `reply_contact_button`, `reply_location_button`, `reply_keyboard`, `remove_keyboard`. Additional constructors: `inline_pay_button`, `inline_login_url_button`, `inline_copy_text_button`, `inline_switch_inline_current_chat_button`, `inline_switch_inline_chosen_chat_button`, `inline_callback_game_button`, `inline_disabled_button`, `inline_callback_button` (packs prefix/parts with the callback codec, fails when it cannot pack), `inline_button_with_style` / `reply_button_with_style`, `reply_request_users_button`, `reply_request_chat_button`, `reply_request_managed_bot_button`, `reply_request_poll_button`, `reply_web_app_button`.
- Keyboard builders: `InlineKeyboardBuilder` / `ReplyKeyboardBuilder` (from `inline_keyboard_builder()` / `reply_keyboard_builder()` or `from_markup`, which preserves markup options) with `add` (tops up the last row), `row`, `attach`, `adjust(sizes, repeat = false)` (re-chunks all buttons; last size repeats for the tail, `repeat` cycles), `button_count`, and `build()`. `build()` validates Bot API limits before any HTTP request and fails with `BotError.InvalidInput`: inline rows at most 8 buttons / 100 total, reply rows at most 10 / 300 total, non-empty button text and rows, `callback_data` 1-64 bytes, exactly one inline action field (at most one for reply), http/https/`tg://` button URLs and https Web App/login URLs without whitespace, copy text 1-256 characters, placeholder 1-64 characters, style one of `danger`/`success`/`primary`, pay/callback-game buttons first in the first row, request ids within signed 32 bits, `request_users` quantity 1-10, poll type `quiz`/`regular`. Character limits count UTF-16 code units, matching the other helper validators. The plain row constructors above stay unvalidated for compatibility; prefer the builders when limits matter.
- Media: `media_photo`, `media_video`, `media_document`, `media_audio`, `as_input_media`.
- Callback data: `callback_pack(prefix, parts)`, `callback_unpack(prefix, data)` (':' separator, 64-byte limit), `callback_pack_i64`, `callback_unpack_i64`, `callback_parts`, `callback_prefix`, `callback_matches_prefix`.
- Deep links: `deep_link(username, payload)` accepts only ASCII letters, digits and `_` in the username (optionally prefixed with `@`) and validates the payload with `valid_start_payload(payload)`.
- Commands: `bloodgram.util.parse_command("/ban@mybot user 1")` returns `Some(("ban", "user 1"))`, splitting on any whitespace and trimming the argument tail; `bloodgram.dispatcher.parse_command` returns `Option<CommandMatch>` with the mention.

## 8. Internationalization (typed catalog, not gettext)

Translations are ordinary Blood code, not a runtime catalog: define one enum of shipped locales and one function per message key with an exhaustive `match` over that enum, so adding a locale makes every untranslated message a compile error. `bloodgram.util` provides the shared primitives:

- `parse_locale(tag)` parses BCP 47 style tags (`en`, `en-US`, `pt_BR`, `zh-Hans-CN`) into `Locale { language, territory }`; `locale_tag(locale)` renders the normalized tag.
- `resolve_locale(requested, available, default)` resolves a Telegram `language_code`: exact language+territory, then same language, then the default. Missing or malformed codes resolve to the default.
- `plural_category(language, n)` returns the CLDR cardinal category (`Zero`/`One`/`Two`/`Few`/`Many`/`Other`) for Slavic one/few/many rules, Arabic's six forms, French-style zero-or-one, invariant languages (ja/zh/ko/...) and common one/other languages; unknown languages return `Other`.
- `PluralForms { zero, one, two, few, many, other }` holds the forms of one message (`other` is required, the rest fall back to it); `plural_message(locale, n, forms)` selects the form and interpolates `{count}`.
- `format_message(template, args)` substitutes `{name}` placeholders from `MessageArg` values and leaves unknown placeholders untouched.

See `examples/i18n_catalog.blood` for a complete English/Russian catalog with greeting interpolation, pluralized unread counts and `language_code` resolution.

## 9. WebApp and Login Widget verification

- `verify_webapp_init_data(init_data, bot_token)` checks the HMAC-SHA256 signature and returns `Option<WebAppInitData>` (`Some` when valid).
- `auth_widget_check_string(data)` builds the canonical check string from `AuthWidgetData`.
- `verify_auth_widget(data, bot_token)` returns `bool` and verifies an already parsed `AuthWidgetData`; `verify_auth_widget_query(query, bot_token)` returns `Option<AuthWidgetData>`, percent-decodes the raw query string and verifies its HMAC-SHA256 signature. Both check the signature.

## 10. Offline testing

See [TESTING.md](TESTING.md) for the full workflow. At a glance:

- `bloodgram.test` provides `user`, `private_chat`, `message_update`, `chat_message_update`, `callback_update`, `test_context`, and action accessors `action_method`, `action_params_json`, `action_param_str`, `action_param_i64`, `action_files`.
- Provide `http.Client.Stub(http.ClientStubConfig.empty())`, `std.sys.Clock.Fixed` and `bloodgram.fsm.MemoryStorage` for offline bot/dispatcher tests.
- SQLite tests use `std.sys.SystemFs`, `std.sys.SystemEnv` and `std.r#test.TempDir`.
- End-to-end tests combine nested `Router` trees, FSM (`MemoryStorage`, `SqliteStorage`, `RedisFsmStorage`), error handlers and auto-answered callbacks; see `tests/integration_e2e_tests.blood` for a complete `/start` -> scene input -> confirmation callback -> failure-recovery flow through direct dispatch and `WebhookApp`.