# bloodgram cookbook

Task-oriented recipes built on the public API. Each snippet shows the relevant exported calls and assumes surrounding setup such as `bot`, `d` and handler variables unless defined in the snippet.

## Commands with arguments

```blood
priv fn on_ban(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    match bloodgram.util.parse_command(msg.text ?? "") {
        .Some(parsed) => bloodgram.dispatcher.HandlerOutput.text(
            bloodgram.types.ChatIdUnion.Integer(msg.chat.id),
            "banning: ${parsed.1}",
        ),
        .None => bloodgram.dispatcher.HandlerOutput.handled(),
    }
}

d.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "ban" }, on_ban)
```

Use `MessageFilter.CommandStart` for `/start`; to require an explicit `@botusername` (for example in groups), use `MessageFilter.Command { name: "start", require_mention: true }`.

## Callback buttons

```blood
d.set_auto_answer_callbacks(true)

priv fn on_page(_ctx: bloodgram.dispatcher.EventContext, cq: bloodgram.types.CallbackQuery) -> bloodgram.dispatcher.HandlerOutput {
    let out = bloodgram.dispatcher.HandlerOutput.handled()
    out.actions.push(bloodgram.dispatcher.Action.edit_text(
        bloodgram.types.ChatIdUnion.Integer(10),
        5i64,
        "page 2",
    ))
    out
}

d.on_callback_query(bloodgram.dispatcher.CallbackFilter.Prefix { prefix: "page:" }, on_page)
```

Pack and unpack callback payloads with `bloodgram.util.callback_pack("page", parts)` and `callback_unpack("page", data)`; values are capped at 64 bytes.

## Keyboards

```blood
let markup = bloodgram.util.inline_keyboard([
    [bloodgram.util.inline_button("Yes", "answer:yes"), bloodgram.util.inline_button("No", "answer:no")],
    [bloodgram.util.inline_url_button("Docs", "https://core.telegram.org/bots/api")],
])
```

Reply keyboards: `reply_keyboard(rows, resize, one_time)`, `reply_contact_button`, `reply_location_button`, `remove_keyboard()`.
WebApp and switch-inline buttons: `inline_web_app_button`, `inline_switch_inline_button`.

For larger keyboards use the builders. `add` tops up the last row, `row`
appends a whole row, `attach` appends another builder's rows, and `adjust`
re-chunks every button into the given row sizes (the last size repeats for
the tail; pass `true` to cycle through the sizes). `build()` validates Bot
API limits (row/total button counts, non-empty text, `callback_data` 1-64
bytes, exactly one inline action field, URL schemes, copy-text and
placeholder lengths) and fails with `BotError.InvalidInput` before any HTTP
request:

```blood
let builder = bloodgram.util.inline_keyboard_builder()
for i in 1..=7 {
    builder.add(bloodgram.util.inline_callback_button("Page ${i}", "page", ["${i}"])?)
}
builder.adjust([2u64, 3u64])?
let markup = builder.build()?
```

`ReplyKeyboardBuilder` works the same way (`reply_keyboard_builder()`,
options such as `resize_keyboard` and `input_field_placeholder` are builder
fields), and `InlineKeyboardBuilder.from_markup` /
`ReplyKeyboardBuilder.from_markup` seed a builder from existing markup
without losing its options. Extra constructors cover pay, login URL, copy
text, switch-inline current/chosen chat, callback game and disabled inline
buttons, plus request users/chat/managed bot/poll and Web App reply buttons.

## Formatting text safely

```blood
let text = bloodgram.util.escape_html("1 < 2 & 3 > 2")
let entities = bloodgram.util.parse_html("<b>hello</b> <a href=\"https://example.com\">world</a>")?
let rendered = bloodgram.util.unparse_markdown_v2(entities.text, entities.entities)
```

Or build the message as a formatted-text tree and let `render_text` compute the UTF-16 offsets:

```blood
let node = bloodgram.util.text_group([
    bloodgram.util.plain("Hi 😀 "),
    bloodgram.util.bold([bloodgram.util.plain("world")]),
])
let parsed = bloodgram.util.render_text(node)
```

`parse_html` / `parse_markdown_v2` produce UTF-16 offsets with emoji surrogate-pair accounting. `unparse_html` / `unparse_markdown_v2` handle nested and crossing entities. Use `Bot.send_long_text` to send text longer than 4096 UTF-16 units while keeping entities intact.

## Sending media groups

```blood
let media: Vec<bloodgram.types.MediaUnion> = [
    bloodgram.util.media_photo("https://example.com/1.jpg", Option.Some("One")),
    bloodgram.util.media_photo("https://example.com/2.jpg", Option.Some("Two")),
]
let messages = bot.send_media_group_of(bloodgram.types.ChatIdUnion.Integer(10), media)?
```

Edit existing media with `as_input_media(media_item)`.

## Polls and quizzes

```blood
let options: Vec<str> = ["Red", "Blue"]
let poll = bot.send_poll_regular(bloodgram.types.ChatIdUnion.Integer(10), "Pick a color", options)?
let quiz = bot.send_quiz(bloodgram.types.ChatIdUnion.Integer(10), "2 + 2?", options, 1i64)?
```

## Scenes and multi-step forms

```blood
priv fn on_start(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    let out = bloodgram.dispatcher.HandlerOutput.text(bloodgram.types.ChatIdUnion.Integer(msg.chat.id), "What is your name?")
    out.fsm.push(bloodgram.fsm.scene_enter("form", "name"))
    out
}

d.on_message(bloodgram.dispatcher.MessageFilter.Scene { name: "form" }, on_step)
```

Use `MessageFilter.SceneStep { name: "form", step: "name" }` to route exact steps, `bloodgram.fsm.scene_leave()` to clear the state, and `bloodgram.scenes.leave(ctx)` to return to the previous scene from history; read stored answers with `ctx.fsm_data` (or `FsmContext` helpers).

## Stateful data helpers

```blood
let key = bloodgram.fsm.key_for(.UserInChat, 123482, 10i64, 42i64, 0i64)
let fctx = bloodgram.fsm.open_context(key)?
fctx.set_str("name", "Ann")?
let name = fctx.get_str("name") ?? ""
```

`StorageKey` can also be built directly; `StorageKey.text()` produces the canonical key used by storage backends.

## Webhooks with WebhookRouter

```blood
priv layer AppRouter: bloodgram.webhook.WebhookRouter {
    fn build() -> bloodgram.dispatcher.Dispatcher {
        let d = bloodgram.dispatcher.Dispatcher.new()
        d.on_message(bloodgram.dispatcher.MessageFilter.Any, on_any)
        d
    }
}

provide { http.Client.Host, bloodgram.fsm.MemoryStorage, bloodgram.util.MemoryRateLimiter, AppRouter, bloodgram.webhook.WebhookApp(bot, secret) } {
    http.serve(8080)?
}
```

`handle_webhook` returns `403` for a wrong secret (when a secret is configured), `400` for a malformed update, `500` for dispatch errors and `200` on success. `WebhookApp` and `handle_webhook_strict` additionally fail closed with `500` when the configured secret is empty or invalid, so production deployments must set a valid `TELEGRAM_WEBHOOK_SECRET` (1-256 chars of `[A-Za-z0-9_-]`).

## Validating WebApp and Login Widget data

```blood
match bloodgram.util.verify_webapp_init_data(init_data, bot_token) {
    .Some(data) => { // trust data.user, data.auth_date, data.fields after checking freshness
    }
    .None => { // reject the request
    }
}
let login = bloodgram.util.verify_auth_widget_query(query, bot_token)
```

Always verify signatures on the server before trusting user fields.

## Composing dispatchers and nested routers

```blood
let app = bloodgram.dispatcher.Dispatcher.new()
let admin = bloodgram.dispatcher.Dispatcher.new()
admin.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "ban" }, on_ban)
app.merge(admin)
```

`merge` appends all handler lists, error handlers and the callback auto-answer flag from `admin` into `app`; middleware stays on the source dispatcher.

For nested routers with their own middleware and error handlers use `Router`:

```blood
let moderation = bloodgram.dispatcher.Router.new("moderation")
moderation.use_middleware(admin_only)
moderation.on_error(on_moderation_error)
moderation.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "ban" }, on_ban)

let admin = bloodgram.dispatcher.Router.new("admin")
admin.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "stats" }, on_stats)
admin.include(moderation)

let app = bloodgram.dispatcher.Router.new("app")
app.use_middleware(logging)
app.on_message(bloodgram.dispatcher.MessageFilter.Any, on_any)
app.include(admin)
app.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "help" }, on_help)

let d = app.to_dispatcher()
// Or include into an existing dispatcher; its fsm_strategy is preserved:
let existing = bloodgram.dispatcher.Dispatcher.new()
existing.set_fsm_strategy(.Chat)
existing.include_router(app)
```

Inclusion is ordered and snapshot-based: handlers, middleware and error handlers run in the order they were included, and handlers registered on the parent after `include(child)` run after the child's handlers. Later changes to a child router are not tracked.

## Handling errors and retries

- Catch `bloodgram.errors.BotError`; inspect `TelegramError.retry_after` and `migrate_to_chat_id` for API failures.
- The transport already retries `429`/`5xx` and retryable transport failures when retry budget remains, for every method including non-idempotent ones; tune via `BotConfig.max_retries` (set `0` where a duplicate send/payment is worse than a failure), `retry_base_ms` and `retry_max_ms`. A positive server `retry_after` is honoured as the wait; `retry_max_ms` bounds only exponential backoff.
- In polling, retryable fetch failures back off exponentially (`backoff_initial_ms`/`backoff_max_ms`, `max_fetch_errors`); non-retryable failures propagate. Use `run_polling_outcome` (which accepts a `start_offset`) or `run_polling_controlled` with a `PollingControl` when dispatch `failures`, the final offset or graceful shutdown must be observed; plain `run_polling` returns reports only. Persist a resume offset with `save_offset`/`load_offset`.
## Error handlers

```blood
priv fn on_action_error(_ctx: bloodgram.dispatcher.EventContext, err: bloodgram.errors.BotError) -> bloodgram.dispatcher.HandlerOutput {
    match err {
        .Api(t) => if t.code == 400i64 {
            let out = bloodgram.dispatcher.HandlerOutput.handled()
            out.actions.push(bloodgram.dispatcher.Action.chat_action(bloodgram.types.ChatIdUnion.Integer(10), "typing"))
            out
        } else { bloodgram.dispatcher.HandlerOutput.skip() },
        _ => bloodgram.dispatcher.HandlerOutput.skip(),
    }
}

d.on_error(on_action_error)
```

Errors raised while executing handler actions are passed to registered error handlers. Error handlers may persist FSM changes and run fallback actions; unhandled errors keep propagating.

## Payments and games

```blood
let prices: Vec<bloodgram.types.LabeledPrice> = Vec.new()
prices.push(bloodgram.types.LabeledPrice { label: "Premium", amount: 500i64 })
let invoice = bot.send_invoice_of(cid, "Order", "Order description", "order:42", "USD", prices, Option.Some(provider_token))?
let accepted = bot.answer_pre_checkout_of("checkout-query-id", true)?
let game = bot.send_game_to(cid, "my_game")?
let score = bot.set_game_score_of(user_id, 120i64, Option.Some(chat_id), Option.Some(message_id))?
let highs = bot.get_game_high_scores_of(user_id, Option.Some(chat_id), Option.Some(message_id))?
```

For rejected queries pass `ok = false` plus `error_message`; flexible shipping uses `answer_shipping_of(query_id, true, Option.Some(options))`.

## Inline queries, Web Apps and prepared messages

```blood
let article = bloodgram.types.InlineQueryResultUnion.InlineQueryResultArticle(bloodgram.types.InlineQueryResultArticle {
    type: "article",
    id: "result-1",
    title: "Open",
    input_message_content: bloodgram.types.InputMessageContentUnion.InputTextMessageContent(
        bloodgram.types.InputTextMessageContent { message_text: "Hello from inline mode" },
    ),
})

// Answer a Web App query opened from a button or Mini App.
let sent = bot.answer_web_app_query_of("web-app-query-id", article.clone())?

// Answer an inline query with validated results (max 50 unique ids, unique per id 1-64 bytes).
let ok = bot.answer_inline_query_results(
    "inline-query-id",
    [article.clone()],
    Option.Some(0i64),
    Option.Some(true),
    Option.None,
    Option.None,
)?

// Save a prepared message that a Mini App user can share; allow at least one chat type.
let prepared = bot.save_prepared_inline_message_of(
    42i64,
    article,
    Option.Some(true),
    Option.None,
    Option.Some(true),
    Option.None,
)?

// Save a keyboard button that requests users, a chat or a managed bot.
let button = bloodgram.types.KeyboardButton {
    text: "Pick users",
    request_users: Option.Some(bloodgram.types.KeyboardButtonRequestUsers { request_id: 7i64 }),
}
let saved_button = bot.save_prepared_keyboard_button_of(42i64, button)?

// Chat join request flow with a Mini App.
let _ = bot.send_chat_join_request_web_app_of("join-query-id", "https://mini.example/join")?
let _ = bot.answer_chat_join_request_query_of("join-query-id", "approve")?
```

All helpers validate their inputs (empty ids, duplicate/oversized result ids, more than 50 inline results, non-HTTPS Web App URLs, invalid join results, or prepared buttons without a supported request type) and fail with `BotError.InvalidInput` before sending a request.

## Telegram Stars, gifts, paid media and invoice links

```blood
// Gifts: user or channel target, optional text up to 128 characters.
let _ = bot.send_gift_to_user(42i64, "gift-1", Option.Some("Enjoy!"), Option.Some("HTML"))?
let _ = bot.send_gift_to_chat(bloodgram.types.ChatIdUnion.String("@mychannel"), "gift-1")?

// Premium subscription: month/star pair must be 3/1000, 6/1500 or 12/2500.
let _ = bot.gift_premium_subscription_to(42i64, 6i64, 1500i64, Option.Some("Thanks!"))?

// Refunds and transaction history.
let _ = bot.refund_star_payment_of(42i64, "telegram-payment-charge-id")?
let transactions = bot.get_star_transactions_of(Option.Some(0i64), Option.Some(100i64))?
```

Paid media accepts 1-10 `InputPaidMediaUnion` items and 1-25000 stars:

```blood
let photo = bloodgram.types.InputPaidMediaUnion.InputPaidMediaPhoto(
    bloodgram.types.InputPaidMediaPhoto { type: "photo", media: .String("https://example.com/paid.jpg") },
)
let message = bot.send_paid_media_of(
    bloodgram.types.ChatIdUnion.Integer(10),
    25i64,
    [photo],
    Option.Some("Paid album"),
    Option.Some("order-42"),
    Option.Some("HTML"),
)?
```

Invoice links validate title/description/payload lengths, currency codes, prices and Telegram Stars rules (`XTR` needs exactly one positive price; `subscription_period = 2592000` requires `XTR`):

```blood
let prices: Vec<bloodgram.types.LabeledPrice> = [bloodgram.types.LabeledPrice { label: "Premium", amount: 500i64 }]
let link = bot.create_invoice_link_of(bloodgram.bot.InvoiceLinkSpec {
    title: "Order",
    description: "Order description",
    payload: "order:42",
    currency: "USD",
    prices,
    provider_token: Option.Some(provider_token),
})?
```
## Moderation, invite links and forum topics

Permission presets live in `bloodgram.util` and serialize explicit flags so the resulting JSON does not depend on implicit server defaults:

```blood
let muted = bloodgram.util.chat_permissions_read_only()
let topic_icon = bloodgram.util.TOPIC_ICON_BLUE

let _ = bot.restrict_member_of(chat_id.clone(), user_id, muted, Option.Some(until_unix), Option.Some(true))?
let _ = bot.set_chat_permissions_of(chat_id.clone(), bloodgram.util.chat_permissions_text_only(), Option.Some(true))?
let _ = bot.ban_member_of(chat_id.clone(), user_id, Option.Some(until_unix), Option.Some(true))?
let _ = bot.promote_member_of(chat_id.clone(), user_id, bloodgram.util.chat_admin_rights_full())?

let link = bot.create_chat_invite_link_of(chat_id.clone(), Option.Some("release"), Option.None, Option.Some(500i64), Option.Some(false))?
let _ = bot.revoke_chat_invite_link_of(chat_id.clone(), link.invite_link)?
let _ = bot.approve_chat_join_request_of(chat_id.clone(), applicant_id)?

let topic = bot.create_forum_topic_of(chat_id.clone(), "Releases", Option.Some(topic_icon), Option.None)?
let _ = bot.edit_forum_topic_of(chat_id.clone(), topic.message_thread_id, Option.Some("Release notes"), Option.None)?
let _ = bot.close_forum_topic_of(chat_id.clone(), topic.message_thread_id)?

let _ = bot.copy_messages_to(target_chat, source_chat, [10i64, 11i64], Option.None, Option.None, Option.Some(true), Option.Some(true), false)?
let _ = bot.edit_message_caption_of(chat_id.clone(), 42i64, Option.Some("Updated caption"), Option.Some("HTML"), Option.None, Option.None)?
```

Copying/forwarding validates that message ids are strictly increasing; invite links validate the 30-day subscription period/price and reject `creates_join_request` with `member_limit`; forum topics validate names and the six supported icon colors. Every invalid input fails with `BotError.InvalidInput` before any HTTP request.

## Files, stickers and media helpers

```blood
// Validate and send media/location helpers
let _ = bot.send_photo_url(chat_id.clone(), "https://example.com/cat.jpg", Option.Some("Cat"))?
let _ = bot.send_live_photo_of(chat_id.clone(), bloodgram.types.InputFileUnion.File(live_video), bloodgram.types.InputFileUnion.String("photo-file-id"), Option.Some("Live"))?
let _ = bot.send_venue_to(chat_id.clone(), 53.9f64, 27.5667f64, "Cafe", "Main Street 1")?

// Download by file id (resolves getFile automatically)
let info = bot.get_file_info_of("file-id")?
let bytes = bot.download_by_id("file-id")?
let n = bot.download_by_id_to("file-id", "downloads/photo.jpg")?

// Sticker set workflow
let sticker = bloodgram.types.InputSticker {
    sticker: .String("https://example.com/sticker.webp"),
    format: bloodgram.util.STICKER_FORMAT_STATIC,
    emoji_list: ["😀"],
}
let _ = bot.create_new_sticker_set_of(user_id, "my_pack_by_mybot", "My Pack", [sticker.clone()])?
let _ = bot.add_sticker_to_set_of(user_id, "my_pack_by_mybot", sticker)?
let _ = bot.set_sticker_emoji_list_of("sticker-file-id", ["😀", "👍"])?
let _ = bot.set_sticker_set_title_of("my_pack_by_mybot", "My Pack v2")?
```

Sticker set names (1-64 letters/digits/underscores, starting with a letter, no consecutive or trailing underscores; new sets must end in `_by_<bot_username>`), formats, mask points, emoji/keyword limits and file inputs are validated locally with `BotError.InvalidInput`.

## Business accounts, checklists, managed bots and verification

```blood
// Gift lists use typed query option structs
let opts = bloodgram.bot.GiftQueryOptions { exclude_unique: true, sort_by_price: true, limit: Option.Some(50i64) }
let user_gifts = bot.get_user_gifts_of(user_id, opts)?
let balance = bot.get_my_star_balance_of()?
let _ = bot.transfer_business_account_stars_of("business-id", 100i64)?

// Business profile and messages
let _ = bot.set_business_account_name_of("business-id", "Shop", Option.Some("Bot"))?
let _ = bot.read_business_message_of("business-id", chat_id_int, 42i64)?
let _ = bot.delete_business_messages_of("business-id", [41i64, 42i64])?

// Checklists require a business connection
let checklist = bloodgram.types.InputChecklist {
    title: "Order",
    tasks: [bloodgram.types.InputChecklistTask { id: 1i64, text: "Pay" }, bloodgram.types.InputChecklistTask { id: 2i64, text: "Pack" }],
}
let _ = bot.send_checklist_of("business-id", chat_id.clone(), checklist)?

// Managed bots and verification
let token = bot.get_managed_bot_token_of(owner_id)?
let _ = bot.set_managed_bot_access_settings_of(owner_id, true, Option.Some([allowed_user_id]))?
let _ = bot.verify_chat_of(bloodgram.types.ChatIdUnion.Integer(channel_chat_id), Option.Some("Official channel"), Option.Some("HTML"))?
```

Checklist/verification/limit validation fails with `BotError.InvalidInput` before any request; empty strings are preserved for clearing profile photo/emoji/description fields.

## Rich messages, widgets, drafts and bot profile

```blood
// Rich messages: exactly one of blocks, html or markdown
let rich = bloodgram.types.InputRichMessage { markdown: Option.Some("**Hello** from the bot") }
let _ = bot.send_rich_message_of(chat_id.clone(), rich.clone(), Option.Some(true), Option.Some(false))?
let _ = bot.send_rich_message_draft_of(chat_id_int, 1i64, rich, Option.None, Option.Some(true), Option.None)?
let _ = bot.send_message_draft_of(chat_id_int, 2i64, Option.Some("Thinking..."), Option.None, Option.None, Option.Some(true), Option.None)?

// Interactive widgets. Warning: Telegram blocks sendWidget in production
// for general bots (INPUT_MEDIA_WIDGET_NOT_ALLOWED, even in private chats);
// widgets currently work only on the test server. For real users send with
// a caption-and-inline-buttons fallback and check used_fallback:
let opts = bloodgram.bot.WidgetOptions {
    width: Option.Some(400i64),
    height: Option.Some(200i64),
    public_data: Option.Some("state"),
    caption: Option.Some("Tap Go to continue"),
    allow_queries: true,
}
let fallback = bloodgram.bot.WidgetFallback {
    reply_markup: Option.Some(bloodgram.util.inline_keyboard([[bloodgram.util.inline_button("Go", "go")]])),
}
let outcome = bot.send_widget_with_fallback(chat_id.clone(), "<button id='go'>Go</button>", opts, fallback)?
let _ = outcome.used_fallback
let _ = bot.answer_widget_query_of(query_id, Option.Some("result"))?
let _ = bot.edit_shared_widget_data_of(widget_id, "new-state", Option.Some(30i64))?

// Bot profile, commands and menu button
let _ = bot.set_my_name_of(Option.Some("MyBot"), Option.Some("en"))?
let _ = bot.set_my_description_of(Option.Some("What the bot does"), Option.Some("en"))?
let commands = bot.get_my_commands_of(Option.None, Option.Some("en"))?
let menu = bloodgram.types.MenuButtonUnion.MenuButtonCommands(bloodgram.types.MenuButtonCommands { type: "commands" })
let _ = bot.set_chat_menu_button_of(menu, Option.None)?
```

Rich content forms, widget byte/dimension limits, language codes, caption/parse_mode coupling and menu-button Web App URLs are validated locally with `BotError.InvalidInput`.

## Stories, ephemeral messages, guest queries and suggested posts

```blood
// Story upload with nested multipart extraction (content can be String or File)
let photo = bloodgram.types.InputStoryContentUnion.InputStoryContentPhoto(bloodgram.types.InputStoryContentPhoto {
    type: "photo",
    photo: bloodgram.types.InputFileUnion.File(story_photo_file),
})
let story = bot.post_story_of("business-id", photo, 86_400i64, Option.Some("Today"), Option.Some("HTML"))?
let _ = bot.edit_story_of("business-id", story.id, video_content, Option.Some("Edited"), Option.None)?
let _ = bot.repost_story_of("business-id", chat_id_int, story.id, 172_800i64)?

// Ephemeral messages: sendMessage with ephemeral_message_parameters
let _ = bot.send_ephemeral_text_to(chat_id.clone(), user_id, "Only you see this", Option.Some("HTML"))?
let _ = bot.edit_ephemeral_message_caption_of(chat_id.clone(), user_id, ephemeral_id, Option.Some("Updated"), Option.None)?
let _ = bot.delete_ephemeral_message_of(chat_id.clone(), user_id, ephemeral_id)?

// Guest queries and suggested posts
let _ = bot.answer_guest_query_of(guest_query_id, article_result)?
let _ = bot.approve_suggested_post_of(dm_chat_id, message_id, Option.None)?
let _ = bot.decline_suggested_post_of(dm_chat_id, message_id, Option.Some("Not suitable"))?

// Scoped commands and bot profile photo
let _ = bot.set_commands_scoped_of(commands, Option.None, Option.Some("en"))?
let rights = bot.get_my_default_administrator_rights_of(false)?
let _ = bot.set_my_default_administrator_rights_of(Option.Some(rights), false)?
let _ = bot.set_my_profile_photo_of(profile_photo)?
```

Story/profile photo fields are generated as `InputFileUnion`, and nested attachment extraction works through generated method wrappers. Invalid periods, content types, captions, ids, command names/descriptions and comments fail with `BotError.InvalidInput` before HTTP.

## Concurrent downloads with std.tasks

Provide the task layer in the entry point and use the bounded batch helper for independent file downloads:

```blood
provide { std.tasks.PoolTasks } {
    let result = bot.download_many_by_id(["file-1", "file-2", "file-3"], 4u64)
    match result {
        .Ok(files) => {
            for i in 0..files.len() {
                // files[i] corresponds to file_ids[i]
            }
        }
        .Err(e) => match e {
            bloodgram.errors.BotError.InvalidInput(msg) => { // bad limit or empty id
    }
            _ => { // first download error
    }
        }
    }
}
```

Use `std.tasks.Tasks.Deterministic` in tests for deterministic scheduling; use `std.tasks.PoolTasks` for real threaded I/O. The helper is optional: single-file `download_by_id` / `download_by_id_to` need no `std.tasks.Tasks` capability.

## Per-chat and per-user throttling

Register a throttle middleware entry and let the dispatcher interpret the declarative decision with its `RateLimiter`/`Clock` services:

```blood
priv fn throttle_user(ctx: bloodgram.dispatcher.EventContext, update: bloodgram.types.Update) -> bloodgram.dispatcher.MiddlewareDecision {
    let user_id = match ctx.user.clone() { .Some(u) => u.id, .None => 0 }
    bloodgram.dispatcher.MiddlewareDecision.Throttle {
        ctx: ctx.clone(),
        update: update.clone(),
        key: bloodgram.util.user_rate_limit_key(user_id),
        rule: bloodgram.util.RateLimitRule { limit: 3u64, window_ms: 5_000u64 },
        on_limit: [],
    }
}

d.use_middleware_entry(bloodgram.dispatcher.MiddlewareEntry.outer("throttle", bloodgram.dispatcher.MiddlewareScope.All, throttle_user))
// dispatch needs bloodgram.util.RateLimiter; provide MemoryRateLimiter:
provide { http.Client.Host, bloodgram.fsm.MemoryStorage, bloodgram.util.MemoryRateLimiter } {
    let _ = d.dispatch(bot, update)?
}
```

Denied updates run the `on_limit` actions (empty above drops silently) and never reach handlers. `check_rate_limit` is still available before dispatching in your own effectful loop. Tests can provide `std.sys.Clock.Test` and advance it deterministically:

```blood
provide { bloodgram.util.MemoryRateLimiter } {
    let rule = bloodgram.util.RateLimitRule { limit: 3u64, window_ms: 5_000u64 }
    let key = bloodgram.util.user_rate_limit_key(user_id)
    let decision = bloodgram.util.check_rate_limit(key, rule)
    if !decision.allowed {
        // Optionally answer with a retry hint using decision.retry_after_ms
    } else {
        let _ = dispatcher.dispatch(bot, update)?
    }
}
```

Per-chat keys (`chat_rate_limit_key`) and combined chat+user keys (`user_chat_rate_limit_key`) are available too. For deterministic tests:

```blood
provide { bloodgram.util.MemoryRateLimiter, std.sys.Clock.Test } {
    let rule = bloodgram.util.RateLimitRule { limit: 2u64, window_ms: 1000u64 }
    let _ = bloodgram.util.check_rate_limit("user:1", rule)
    let _ = bloodgram.util.check_rate_limit("user:1", rule)
    let denied = bloodgram.util.check_rate_limit("user:1", rule)
    assert !denied.allowed && denied.retry_after_ms == 1000u64
    std.sys.Clock.Test.advance(std.time.millis(1000i64))
    assert bloodgram.util.check_rate_limit("user:1", rule).allowed
}
```

`MemoryRateLimiter` is backed by `std.sync.Shared<Mutex<Map>>` and is safe under `std.tasks.PoolTasks`; invalid rules are denied without allocating state, windows reset on expiry or clock rollback, and stale keys are pruned once the map grows beyond 1024 entries.

## Hardened multipart encoding

```blood
// Validate a custom boundary token (1-70 chars of A-Z a-z 0-9 - _ .).
let ok = bloodgram.multipart.valid_boundary("my-boundary")

// Pick a deterministic boundary that does not collide with parameters or file bytes.
let boundary = bloodgram.multipart.choose_boundary("my-boundary", params_json, files)
let body = bloodgram.multipart.build(params_json, files, boundary)?

// Bot.call_raw already does this automatically for every upload.
```

`build` rejects invalid boundaries and sanitizes filenames, field names and MIME headers; empty MIME types fall back to `application/octet-stream`.

## Parser and formatter invariants

- `parse_html(escape_html(text))` and `parse_markdown_v2(escape_markdown_v2(text))` return the original text with no entities; Unicode and emoji are preserved.
- `parse_html(unparse_html(text, entities))` and `parse_markdown_v2(unparse_markdown_v2(text, entities))` preserve text and formatting coverage across nested/crossing entities; parsed spans align to UTF-16 code-unit boundaries.
- Malformed markup fails with typed `HtmlParseError` / `MarkdownParseError` instead of throwing or truncating silently.

## Production webhook deployment

Telegram requires a public HTTPS endpoint with a valid TLS certificate on port 443, 80, 88 or 8443. Terminate TLS at a reverse proxy and run the `WebhookApp` layer on a private port.

### 1. Build a stateless router and persistent storage

`WebhookApp` builds a fresh dispatcher per request through a `WebhookRouter` service. Compose handlers with `Router` and register error handlers there; keep shared state in an FSM storage layer.

```blood
namespace app

priv fn on_message(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    let text = msg.text ?? ""
    bloodgram.dispatcher.HandlerOutput.text(bloodgram.types.ChatIdUnion.Integer(msg.chat.id), "echo: ${text}")
}

priv fn on_admin(_ctx: bloodgram.dispatcher.EventContext, msg: bloodgram.types.Message) -> bloodgram.dispatcher.HandlerOutput {
    bloodgram.dispatcher.HandlerOutput.text(bloodgram.types.ChatIdUnion.Integer(msg.chat.id), "admin panel")
}

priv fn on_action_error(_ctx: bloodgram.dispatcher.EventContext, _err: bloodgram.errors.BotError) -> bloodgram.dispatcher.HandlerOutput {
    bloodgram.dispatcher.HandlerOutput.handled()
}

priv layer AppRouter: bloodgram.webhook.WebhookRouter {
    fn build() -> bloodgram.dispatcher.Dispatcher {
        let admin = bloodgram.dispatcher.Router.new("admin")
        admin.on_message(bloodgram.dispatcher.MessageFilter.Command { name: "admin" }, on_admin)

        let root = bloodgram.dispatcher.Router.new("root")
        root.on_error(on_action_error)
        root.on_message(bloodgram.dispatcher.MessageFilter.Any, on_message)
        root.include(admin)
        root.to_dispatcher()
    }
}

pub fn main() needs { std.sys.Env, std.sys.Stdio } fails { std.sys.IoError, bloodgram.errors.BotError, http.RouteConflict } {
    let token = std.sys.Env.var_non_empty("TELEGRAM_BOT_TOKEN") ?? ""
    let secret = std.sys.Env.var_non_empty("TELEGRAM_WEBHOOK_SECRET") ?? ""
    if token.len() == 0 || secret.len() == 0 {
        std.sys.Stdio.eprintln("set TELEGRAM_BOT_TOKEN and TELEGRAM_WEBHOOK_SECRET")
        return
    }
    let bot = bloodgram.bot.Bot.new(token)
    provide {
        bloodgram.fsm.SqliteStorageTtl("/var/lib/bloodgram/fsm.db", 86_400i64),
        bloodgram.util.MemoryRateLimiter,
        http.Client.Host,
        AppRouter,
        bloodgram.webhook.WebhookApp(bot, secret),
    } {
        std.sys.Stdio.eprintln("listening on :8080/webhook")
        http.serve(8080)?
    }
}
```

For multiple bot instances behind a load balancer, replace `SqliteStorageTtl` with a shared `RedisFsmStorage` backed by `RedisTcp`; an in-memory or local SQLite file is only shared within one process. `WebhookApp` itself holds no per-user state.

### 2. Configure Telegram and the server environment

Generate a secret token with allowed characters (`A-Z`, `a-z`, `0-9`, `_`, `-`, 1-256 chars):

```sh
openssl rand -hex 24
```

Register the public HTTPS URL with that secret. Use `drop_pending_updates` when switching an existing bot from polling to webhook, and `allowed_updates` to subscribe only to the update kinds your handlers use:

```blood
let ok = bot.set_webhook(bloodgram.methods.SetWebhook {
    url: "https://bot.example.com/webhook",
    secret_token: Option.Some(secret),
    allowed_updates: Option.Some(d.allowed_updates()),
    drop_pending_updates: Option.Some(true),
})?
```

Keep secrets in an environment file readable only by the service user (`chmod 600`):

```sh
sudo install -d -m 750 -o bloodgram -g bloodgram /etc/bloodgram /var/lib/bloodgram
sudo tee /etc/bloodgram/bot.env >/dev/null <<'EOF'
TELEGRAM_BOT_TOKEN=123456:your-token
TELEGRAM_WEBHOOK_SECRET=your-generated-secret
EOF
sudo chmod 600 /etc/bloodgram/bot.env
```

Check delivery health with `bot.get_webhook_info_of()` and inspect `url`, `pending_update_count` and `last_error_message` (via the generated `WebhookInfo` fields) after deploys or outages.

### 3. Reverse proxy with TLS

Caddy obtains and renews certificates automatically:

```caddyfile
bot.example.com {
    @webhook path /webhook
    handle @webhook {
        request_body {
            max_size 2MB
        }
        reverse_proxy 127.0.0.1:8080
    }
    respond 404
}
```

Nginx with a Let's Encrypt certificate:

```nginx
server {
    listen 443 ssl http2;
    server_name bot.example.com;

    ssl_certificate     /etc/letsencrypt/live/bot.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/bot.example.com/privkey.pem;

    client_max_body_size 2m;

    location = /webhook {
        if ($request_method != POST) { return 405; }
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }

    location / { return 404; }
}

server {
    listen 80;
    server_name bot.example.com;
    return 301 https://$host$request_uri;
}
```

Keep the `X-Telegram-Bot-Api-Secret-Token` request header untouched; `WebhookApp` compares it with the configured secret before parsing the update. Restrict port 8080 with the host firewall so only the reverse proxy can reach it.

### 4. Run under systemd

```ini
[Unit]
Description=bloodgram Telegram bot
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=bloodgram
Group=bloodgram
WorkingDirectory=/opt/bloodgram
EnvironmentFile=/etc/bloodgram/bot.env
ExecStart=/opt/bloodgram/webhook_bot
Restart=on-failure
RestartSec=2
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/bloodgram

[Install]
WantedBy=multi-user.target
```

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now bloodgram
journalctl -u bloodgram -f
```

### 5. Verify status codes and responses

`handle_webhook` and `WebhookApp` return:

- `200 ok` when the update was dispatched (including updates with no matching handler).
- `403 forbidden` when the secret header is missing or wrong.
- `400 bad update` / `400 bad utf-8` when the body is malformed JSON or invalid UTF-8.
- `500 error` when dispatch or a handler action fails and no error handler recovers; Telegram retries non-2xx responses with backoff.

```sh
# Missing/wrong secret -> 403
curl -i -X POST https://bot.example.com/webhook -H 'Content-Type: application/json' -d '{}'

# Correct secret, malformed JSON -> 400
curl -i -X POST https://bot.example.com/webhook \
  -H 'Content-Type: application/json' \
  -H 'X-Telegram-Bot-Api-Secret-Token: your-generated-secret' \
  -d 'not json'
```

### 6. Rolling secret rotation and troubleshooting

- To rotate the secret, deploy the new value to the server and call `setWebhook` with the same URL and the new `secret_token` immediately; requests sent with the old secret get `403`, so rotate during low traffic.
- `403` on real updates usually means the proxy strips the secret header or the env file is stale.
- `pending_update_count` growing with `last_error_message` usually means TLS/certificate, wrong URL, firewall or a `5xx` from the app.
- Use `WebhookRouter` with `Router.on_error` to recover from action failures instead of returning `500`; keep handler code side-effect-free and return actions, since webhook handlers run on `http.App` worker threads.
- For local verification without Telegram, test `handle_webhook` with status `403`, `400`, `500` and `200` cases as described in [TESTING.md](TESTING.md).
## Local Bot API server and test harness

`ApiServer.local(...)` and `ApiServer.from_base("http://...")` work only with an
`http.Client` that permits cleartext HTTP and loopback/private addresses.
`http.Client.Host` intentionally rejects both by default. For a trusted local
Bot API server or a local fake Bot API harness, provide the configured client
explicitly:

```blood
provide {
    std.sys.Host,
    std.tasks.PoolTasks,
    http.DnsLookup,
    tls.Unaudited,
    http.ClientFetch(http.ClientFetchConfig { allow_http: true, allow_private_ips: true }),
    bloodgram.fsm.MemoryStorage,
    bloodgram.util.MemoryRateLimiter,
} {
    let server = bloodgram.transport.ApiServer.from_base("http://127.0.0.1:8081")?
    let bot = bloodgram.bot.Bot.from_config(bloodgram.bot.BotConfig {
        token: token.clone(),
        transport: bloodgram.transport.TransportConfig { server },
    })
    let d = bloodgram.dispatcher.Dispatcher.new()
    // register handlers and run polling or serve a WebhookApp here
    let _ = bloodgram.polling.run_polling(d, bot, bloodgram.polling.PollingConfig { timeout_secs: 0 }, 1)?
}
```

Keep `allow_http` and `allow_private_ips` limited to local/test endpoints; the
default `http.Client.Host` remains fail-closed for production HTTPS.

When a flow needs the result of one Bot API call (for example create a forum
topic and then post into its new `message_thread_id`) or needs to read/write
local files from an incoming document, the pure dispatcher handler cannot do
that. Run those flows with a manual `getUpdates` loop using `Bot.download_by_id_to`
or `Bot.download_file_any` and `Bot.send_document` with an `InputFile`, while
keeping pure `Action` handlers for ordinary dialogs and buttons. In a manual
loop call `bot.get_me()` once (or carry the cache returned by
`Dispatcher.dispatch_with_identity`, or pass a mutable cache to
`dispatch_with_identity_mut` so it survives a failed dispatch) so commands with
`@botusername` do not fetch `getMe` on every update. Pure
`HandlerOutput.long_text` / `long_text_in_thread` and `HandlerOutput.text_in_thread`
cover split text and forum-topic replies inside the dispatcher.

## Localized messages with a typed catalog

Do not load gettext files at runtime. Define the locales you ship as an enum
and write one function per message key with an exhaustive `match`; adding a
locale variant breaks compilation of every message that is not translated
yet. Resolve Telegram's `language_code` once per update and pass the locale
explicitly. The complete runnable version is `examples/i18n_catalog.blood`:

```blood
pub enum AppLocale {
    En
    Ru
}

pub fn greeting(app_locale: AppLocale, name: str) -> str {
    let template = match app_locale {
        .En => "Hello, {name}!"
        .Ru => "Привет, {name}!"
    }
    bloodgram.util.format_message(template, [bloodgram.util.MessageArg { name: "name", value: name.clone() }])
}
```

Pluralized messages use `PluralForms` plus `plural_message`, which applies
CLDR cardinal rules for the locale and interpolates `{count}`:

```blood
let forms = bloodgram.util.PluralForms {
    zero: .None,
    one: .Some("{count} непрочитанное сообщение"),
    two: .None,
    few: .Some("{count} непрочитанных сообщения"),
    many: .Some("{count} непрочитанных сообщений"),
    other: "{count} непрочитанных сообщений",
}
let text = bloodgram.util.plural_message(
    bloodgram.util.Locale { language: "ru", territory: .None }, count, forms)
```

In a bot, resolve the locale once per update from the sender and pass it to
every message function; never keep an ambient "current language". A
language picker is an inline keyboard whose buttons are labelled in each
target locale's own name and carry stable callback data such as `lang:ru`;
the callback handler maps the code back to the catalog enum and confirms in
the new locale. `examples/i18n_bot.blood` is the complete version:

```blood
let app_locale = bloodgram.examples.i18n_catalog.resolve_app_locale(user.language_code)
let greeting = bloodgram.examples.i18n_catalog.greeting(app_locale, user.first_name)
```
