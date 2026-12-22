# Novelist Generation Guide

Use this reference when creating custom novels through the Novelist Agentic API.

API base:

```text
https://ainovelist.app/api/agent/v1
```

Endpoint:

```text
POST /generate
```

Call `GET /catalog` first: it lists the options that are live right now (for example whether World Class and XL are on sale) and the current price of every combination.

## What Decides the Price

| Choice | Field | Effect on price |
| --- | --- | --- |
| Bookstore publishing | `publish_to_bookstore` | `true` is cheaper: the novel may appear in the public bookstore. `false` keeps it private to you. |
| Quality tier | `quality_tier` | `world_class` costs a multiple of `pro` (premium models and configuration). |
| Length | `novel_size` | `xl` adds a surcharge. `s`, `m` and `l` cost the same. |
| Delivery format | `output_format` | `both` (EPUB + PDF) adds a small fixed surcharge. `epub` and `pdf` cost the same. |
| Saga continuation | `saga_book_ids` | A sequel is priced on the saga price list (every tier, publishing option and size has a saga price). |

Dedications, character photos and cover instructions are free.

Prices are dynamic. For x402 the `payment-required` header of the `402` response is authoritative. For prepaid credits the server checks the full price against the account balance.

## Request Body

### The story

Describe the story in exactly one of three ways, the same three the Novelist studio offers. Mixing them is refused with `400 conflicting_story_inputs`, and a body without a story with `400 story_input_required`.

**1. Brief**: a title and a synopsis, with the optional `genres`, `themes`, `tone`, `target_audience` and `setting` below.

| Field | Type | Limits |
| --- | --- | --- |
| `title` | string | 1-200 characters (`400 title_required` when missing) |
| `synopsis` | string | 10-5000 characters (`400 synopsis_required` when missing) |

**2. Prompt**: the idea in your own words, passed to the writer as written.

| Field | Type | Limits |
| --- | --- | --- |
| `prompt` | string | 50-30000 characters (`400 prompt_too_short`, `400 prompt_too_long`) |

**3. Wizard**: the studio's guided form. The writer gets the same prompt and the same structured creative direction the studio sends; a `title` given here is kept exactly as written.

| `wizard` field | Required | Limits |
| --- | --- | --- |
| `genre` | yes | up to 200 characters |
| `setting` | yes | up to 1000 characters |
| `title` | no | up to 200 characters, used verbatim |
| `story_outline` | no | up to 4000 characters |
| `main_characters` | no | up to 2000 characters |
| `writing_style` | no | up to 500 characters |
| `references` | no | up to 500 characters: books to draw inspiration from |
| `tropes` | no | up to 500 characters |
| `ending_style` | no | `happy`, `tragic`, `bittersweet`, `open`, `twist`, `cliffhanger`, `circular` |
| `additional_notes` | no | up to 3000 characters |

The studio's own names (`storyOutline`, `mainCharacters`, `writingStyle`, `endingStyle`, `additionalNotes`) are accepted too. Refusals: `invalid_wizard`, `invalid_wizard_field:<name>`, `wizard_field_too_long:<name>`, `wizard_genre_required`, `wizard_setting_required`, `invalid_ending_style`. With the wizard or a prompt, leave the brief fields (`title`, `synopsis`, `genres`, `themes`, `tone`, `target_audience`, `setting`) out.

`GET /catalog` describes the three shapes under `generation.inputs.story`.

### Options

| Field | Type | Default | Values |
| --- | --- | --- | --- |
| `language` | string | `en` | `en`, `es`, `fr`, `de`, `it`, `pt`, `nl`, `ja`, `ko`, `zh`, `ar`, `hi`, `id`, `ca`, `eu`, `gl`, `sv`, `no`, `da`, `fi`, `pt-br`, `pl`, `zh-tw` |
| `quality_tier` | string | `pro` | `pro`, `world_class` |
| `novel_size` | string | `l` | `s`, `m`, `l`, `xl` |
| `image_style` | string | `auto` | `auto`, `oil_painting`, `cinematic_realism`, `storybook_illustration`, `watercolor`, `animated_film`, `anime`, `impressionist`, `cubist`, `ink_drawing` |
| `output_format` | string | `epub` | `epub`, `pdf`, `both` |
| `publish_to_bookstore` | boolean | `false` | |
| `content_rating` | string | `PG-13` | `G`, `PG`, `PG-13`, `R` |
| `genres` | string[] | `["Fiction"]` | up to 5 |
| `themes` | string[] | none | up to 5 |
| `tone` | string[] | none | up to 5 |
| `target_audience` | string | none | up to 100 characters |
| `setting` | string | none | up to 500 characters |
| `recipient_email` | string | none | an address the finished book is emailed to (a gift), up to 320 characters |
| `cover_instructions` | string | none | up to 3000 characters |
| `cover_photo_id` | string | none | from `POST /cover-photos`; can go with `cover_instructions` |
| `dedication_id` | string | none | from `POST /dedications`; private books only |
| `character_reference_set_id` | string | none | from `POST /character-references` |
| `saga_book_ids` | string[] | none | up to 4 previous books, first book first |

Field notes:

- `novel_size` controls length. `l` is the standard full-length novel; `s` and `m` are shorter, `xl` is the longest. XL is not offered for a tier that writes the whole novel in a single pass: `GET /catalog` shows `xl_available` per tier, and requesting it anyway returns `400 novel_size_unavailable_for_tier`.
- `image_style` sets one consistent artwork style for the cover and the part-opener illustrations. `auto` lets the illustrator choose from the story. `ink_drawing` is the black-and-white style: black ink on white paper, with no colour.
- `output_format`: `pdf` and `both` also produce the print-ready files needed to order a physical copy later (see `PRINT.md`). An `epub`-only book cannot be printed.
- `chapter_count` and `words_per_chapter` are deprecated. They are still accepted so older clients keep working, but they are ignored: use `novel_size`.
- `recipient_email` sends the finished book to that address, as the studio's "send it to someone else" option does. Without it nothing is emailed: you download the files. A malformed address is refused with `400 invalid_recipient_email_format` (`recipient_email_too_long` past 320 characters).
- Unknown values are rejected with `400` and a short code (`invalid_language`, `invalid_novel_size`, `invalid_image_style`, `invalid_output_format`, `invalid_saga_book_ids`, `saga_too_long`, `invalid_cover_instructions`, `dedication_private_books_only`, the story codes above), including on the free `402` quote, so check the quote before signing.
- `writer_mode` is not a generation option of this API: a request with `writer_mode: true` is refused with `400 writer_mode_requires_web_studio`. Writer mode is bought on the website, where a person accepts the Novelist Writer License (see `SKILL.md`, Writer mode).
- `publish_to_bookstore: true` makes the book public: anyone visiting the Novelist Bookstore can find it and get a copy to read. Only publish when the book is meant to be read by others.
- The optional inputs below are checked against the paying agent before anything is charged or settled.

Example body:

```json
{
  "title": "The Quantum Garden",
  "language": "en",
  "synopsis": "A botanist inherits a mysterious garden where plants exist in quantum superposition.",
  "genres": ["Science Fiction", "Fantasy"],
  "themes": ["Nature", "Heritage"],
  "setting": "A walled Victorian garden in present-day Cornwall",
  "content_rating": "PG",
  "quality_tier": "world_class",
  "novel_size": "l",
  "image_style": "watercolor",
  "output_format": "both",
  "publish_to_bookstore": false
}
```

The same book from the wizard:

```json
{
  "language": "en",
  "wizard": {
    "genre": "Science fiction with a touch of fantasy",
    "setting": "A walled Victorian garden in present-day Cornwall",
    "title": "The Quantum Garden",
    "story_outline": "A botanist inherits a garden where plants exist in quantum superposition, and learns her grandmother never left it.",
    "main_characters": "Iris, 38, a botanist who trusts data over feelings",
    "ending_style": "bittersweet"
  },
  "content_rating": "PG",
  "quality_tier": "world_class",
  "publish_to_bookstore": false
}
```

Or from a free prompt:

```json
{
  "language": "en",
  "prompt": "A botanist inherits a walled Victorian garden in Cornwall where the plants exist in quantum superposition. Every choice she makes in the garden splits it, and one of the branches still holds her missing grandmother.",
  "publish_to_bookstore": false
}
```

## Optional Inputs

### Cover instructions

`cover_instructions` (up to 3000 characters) steers the cover illustration: composition, mood, objects, colours. A palette it asks for (black and white, sepia, a few colours) wins over the style's own colours, while the style's technique stays; `ink_drawing` always stays black and white. It does not change the text of the book.

### Cover photo

One photo of your own the cover is built from: a place or a landscape, or a picture that shows the characters. Stage it with `POST /cover-photos` (`{"image_base64": "<PNG, JPEG or WebP, max 10 MB>", "image_content_type": "image/jpeg"}`, plus `wallet_address` for x402), then pass the returned `cover_photo_id` (valid 24 hours, one book). Written `cover_instructions` can go with it: the photo sets the scene and who appears, the ideas add details (style, mood, colours), and the photo wins if they contradict each other. Sent with character photos, both are used. The photo is kept 48 hours after the novel is delivered, then deleted; in that time a new cover of the book (`COVER.md`) can use it again.

### Dedication page

Stage the dedication first, then pass its id:

```text
POST /dedications
```

```json
{
  "text": "For Ana, who kept the light on.",
  "image_base64": "<optional PNG, JPEG or WebP, max 10 MB, base64>",
  "image_content_type": "image/png",
  "image_mode": "raw",
  "language": "en",
  "wallet_address": "0xYourWallet"
}
```

- A dedication is a personal page, so it is for private books only: a request that sends `dedication_id` with `publish_to_bookstore: true` is refused with `400 dedication_private_books_only` (on the free quote too), before anything is charged. `GET /catalog` shows this as `generation.inputs.dedication.private_books_only: true`.
- `text` is required (max 1000 characters, `generation.inputs.dedication.max_chars` in `GET /catalog`). The optional photo is placed on its own dedication page.
- `image_mode`: `raw` keeps the photo as is; `styled` redraws it in the book's artwork style, only when `GET /catalog` lists `styled` in `generation.inputs.dedication.image_modes`.
- With an API key, send `Authorization: Bearer <api_key>` instead of `wallet_address`.
- Response: `{"dedication_id": "...", "expires_in_hours": 24}`. Use it within 24 hours; it can be used by one book only.

### Character photos

Up to five main characters, each with a photo and a short description, so the story and every illustration keep them consistent:

```text
POST /character-references
```

```json
{
  "language": "en",
  "wallet_address": "0xYourWallet",
  "characters": [
    {
      "slot": 1,
      "character_name": "Ana",
      "age_description": "mid thirties",
      "build_description": "tall, wiry",
      "distinctive_features": "a scar on her chin",
      "core_personality": "stubborn, loyal",
      "motivations_values": "the truth about her father",
      "voice_and_behavior": "dry humour, few words",
      "image_base64": "<PNG, JPEG or WebP, max 10 MB, base64>",
      "image_content_type": "image/png"
    }
  ]
}
```

- `slot` is 1-5 and unique; `character_name` and `image_base64` are required, the other fields are optional.
- Response: `{"character_reference_set_id": "...", "count": 1, "expires_in_hours": 24}`.
- The photos are kept 48 hours after the novel is delivered, then deleted; in that time a new cover of the book (`COVER.md`) can put the characters on it again.

Only the agent that staged a dedication or character set can use it: the same API key account, or, for x402, the wallet named in `wallet_address` must be the wallet that pays for the generation.

### Saga continuations

Write the next book of a series by listing the previous books, first book first:

```json
{
  "title": "The Second Tide",
  "synopsis": "Twenty years later, the keeper's daughter returns to the lighthouse.",
  "saga_book_ids": ["FIRST_BOOK_ID", "SECOND_BOOK_ID"]
}
```

- Every listed book must be `completed` and one you can read: a book you generated (the paying wallet or the API key's account), a book you bought, or any book published in the bookstore.
- To continue a series you must list its whole chain in order; a single book that already has sequels is refused.
- The sequel inherits the series' content rating and its genres, themes, setting, audience and tone. Your `title` and `synopsis` describe the new book.
- A series holds at most 5 books, so a continuation lists at most 4 previous books (`max_previous_books` in `GET /catalog`). A longer list is refused with `400 saga_too_long`; any other refusal comes back as `400 saga_validation_failed: <reason>`.

## Payment and Submission Flow

### x402

1. Submit `POST /generate` with the full body and no payment header.
2. Expect `402 Payment Required`. The JSON body echoes `product_type`, `quality_tier`, `novel_size`, `output_format`, `saga` and `price_usdc`; `pricing_options` lists the default-size prices of the other tier and publishing combinations.
3. Decode the `payment-required` header (base64 JSON) and pick an `accepts` option.
4. Sign an EIP-3009 authorization for exactly that option. The payment is settled when the order is accepted, so the authorization must still be valid for at least 10 minutes (`validBefore`).
5. Retry `POST /generate` with the same JSON body and `PAYMENT-SIGNATURE`.
6. Expect `202 Accepted` with `request_id`, `status_url` and `poll_interval_seconds`. `settlement_status` is `settled`, or `pending` while the payment has no confirmation yet: writing starts once it is confirmed, so do not pay again. If the money is no longer in the wallet, expect `402` with `payment_settlement_failed`; nothing was charged.
7. If the response was lost and you resend the same `PAYMENT-SIGNATURE`, the API does not charge again: it returns `200` with `status: already_submitted` and the original `request_id`, and needs the wallet-ownership proof headers for that (see `PAYMENT.md`).

### API key with prepaid credits

1. The user signs up at `https://ainovelist.app`, creates an API key in the dashboard and adds prepaid credits.
2. Submit `POST /generate` with the body and:

```http
Authorization: Bearer <api_key>
Idempotency-Key: <unique-generation-id>
```

3. The API reserves credits for the full price (including the XL, saga and EPUB + PDF surcharges). If a saga book or staged input is refused, the reservation is returned; retry with a new `Idempotency-Key` once it is fixed.
4. Expect `202 Accepted`. Credits are captured only when the novel is delivered.
5. With too little balance, expect `402` with `code: insufficient_prepaid_credits`; the user refills in the dashboard.

Queued response shape:

```json
{
  "request_id": "REQUEST_ID",
  "status": "queued",
  "settlement_status": "settled, pending or reserved",
  "payment_model": "upfront_with_refund or prepaid_credits",
  "generation": {
    "story_mode": "brief, prompt or wizard",
    "title": "The Quantum Garden (null when the writer will choose it)",
    "language": "en",
    "quality_tier": "world_class",
    "novel_size": "l",
    "image_style": "watercolor",
    "output_format": "both",
    "parts": 6,
    "estimated_time_minutes": 60,
    "max_time_minutes": 120
  },
  "status_url": "/agent/v1/status/REQUEST_ID",
  "poll_interval_seconds": 60
}
```

## Polling

For x402 generations, name the paying wallet and prove you control it (the payer address is public on-chain, so the wallet alone is not enough):

```text
GET /status/{request_id}?wallet={wallet_address}
X-Wallet-Signature: <signature of the proof message>
X-Wallet-Timestamp: <unix seconds>
```

The first call without the headers returns `401` with `message_to_sign`; sign it with the wallet and retry. One proof stays valid for 300 seconds, so reuse it while polling and sign a new one when it expires. `PAYMENT.md` has the message format and signing examples.

For prepaid API-key generations:

```text
GET /status/{request_id}
Authorization: Bearer <api_key>
```

Status values:

| Status | Meaning |
| --- | --- |
| `queued` | Waiting to start |
| `processing` / `generating` | The novel is being written |
| `email_sent` | Final files are being stored; keep polling |
| `completed` | Files are ready |
| `failed` | Generation failed; an x402 payment is refunded in full, reserved credits are released |

Other status fields:

| Field | Meaning |
| --- | --- |
| `settlement_status` | Payment state: `pending`, `settled`, `expired`, `failed`, `refund_pending`, `refunded` or `refund_failed` (x402; the Novelist team makes a `refund_failed` refund by hand); `reserved`, `captured` or `released` (prepaid credits) |
| `payment_status` | x402, when `failed`: `not_charged`, `charged` (the refund is about to be made), `refund_in_progress` or `refunded` (with `refund_tx_hash`) |
| `purchase_id` | x402 only: the generation's transaction id. Keep it: it is the proof of ownership for reviews, and the only one that works without a wallet-ownership proof once the book is published in the bookstore (see Review a book in `SKILL.md`). |
| `error` | When `failed`: a short failure code such as `novel_output_truncated`, or `generation_failed` when no specific code applies. Never free text. |
| `poll_interval_seconds` | Wait at least this long before polling again |

## Download

When `completed`, the status response has a `download` object:

| Key | Present when |
| --- | --- |
| `epub_url` | `output_format` is `epub` or `both` |
| `pdf_url` | `output_format` is `pdf` or `both` |
| `expires_hours` | always |

Download URLs are signed, time-limited and bound to the paying wallet or API key. Use them exactly as returned; the download itself needs no proof headers. If a link expires, call status again (with a fresh wallet proof for x402) for a new one.

## Prompting Guidance

Give a specific synopsis: protagonist, goal, conflict, setting, stakes, genre and tone. Avoid one-line generic prompts when the user expects a coherent full-length novel. When the user has already described the book in their own words, send them as `prompt`; when they answered questions (genre, setting, characters, ending), the `wizard` keeps each answer as its own instruction.

```text
{Protagonist} wants {goal}, but {conflict}. The story is set in {setting}, combines {genres}, and should emphasize {themes/tone}.
```

## Supported Languages

| Code | Language |
| --- | --- |
| `en` | English |
| `es` | Spanish |
| `fr` | French |
| `de` | German |
| `it` | Italian |
| `pt` | Portuguese (Portugal) |
| `nl` | Dutch |
| `ja` | Japanese |
| `ko` | Korean |
| `zh` | Chinese (Simplified; `zh-Hans` is accepted as an alias) |
| `ar` | Arabic |
| `hi` | Hindi |
| `id` | Indonesian |
| `ca` | Catalan |
| `eu` | Basque |
| `gl` | Galician |
| `sv` | Swedish |
| `no` | Norwegian (Bokmål; `nb` and `nn` are accepted as aliases) |
| `da` | Danish |
| `fi` | Finnish |
| `pt-br` | Portuguese (Brazil) |
| `pl` | Polish |
| `zh-tw` | Chinese (Traditional; `zh-Hant`, `zh-HK` and `zh-MO` are accepted as aliases) |
