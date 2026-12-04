# Novelist New Cover Guide

Use this reference when a user wants a different cover for a novel they already have: one free new cover per book, drawn with the same options as a new novel (art style, cover ideas, a cover photo, character photos). The current cover stays until the user compares the two and keeps one.

API base:

```text
https://ainovelist.app/api/agent/v1
```

Check `GET /catalog` first: `cover_redo.available` is `false` while the feature is not offered, and the section lists the art styles, the inputs and their limits.

## Who and Which Books

- **API key only.** Send `Authorization: Bearer <api_key>`. A new cover acts on the account's own books, so an x402 wallet alone gets `401 api_key_required`.
- **Free.** No x402 payment and no credits.
- **Books of the key's account**: novels generated on ainovelist.app or with an API key of the same account. A novel an x402 wallet paid for has no account and never qualifies. Someone else's book, a book that does not exist, or the feature while it is not offered, answers `404 not_found`.
- **The book must be:**
  - a `completed` text novel, not refunded, with a title and synopsis;
  - private, or **World Class** (public or private). A public Pro novel listed in the bookstore keeps its cover (`public_book`).
- **One free new cover per book.** It counts once a new cover is shown to compare, even if the user then keeps the current one. A failed attempt does not count, with at most 3 failed attempts per book. One new cover at a time per book.

## 1. Check (free)

```text
GET /books/{book_id}/cover-redo
```

```json
{
  "book_id": "BOOK_ID",
  "available": true,
  "reason": null,
  "free_used": false,
  "attempts_left": 3,
  "cover_version": 0,
  "redo": null
}
```

- `available: false` comes with a `reason`:

  | Reason | Meaning |
  | --- | --- |
  | `already_used` | the free new cover was used |
  | `attempts_exhausted` | 3 failed attempts |
  | `in_progress` | a new cover is being drawn, compared or applied |
  | `public_book` | public Pro novel in the bookstore |
  | `not_completed` | the novel is not finished |
  | `refunded` | the novel was refunded |
  | `metadata_missing` | no title or synopsis |
  | `writer_book` | Writer Studio book |
  | `shared_files` | the book's files are shared with another book |
  | `unsupported_book` | another kind of book (comic, import, ...) |
  | `unavailable` | temporary: try again in a few minutes |

- `redo` is the latest new cover of the book, or `null`.

## 2. Start (free)

Stage any photos first, with the same API key. Each id is valid for 24 hours and can be used once:

- `POST /cover-photos` with `{"image_base64": "<PNG, JPEG or WebP, max 10 MB>", "image_content_type": "image/jpeg"}` returns `cover_photo_id`: one photo the cover is built from (a place, or the characters).
- `POST /character-references` (see `GENERATION.md`) returns `character_reference_set_id`: up to five characters with a photo each.

Then:

```text
POST /books/{book_id}/cover-redo
```

```json
{
  "image_style": "watercolor",
  "cover_instructions": "A black-and-white ink drawing of the lake house at dusk.",
  "character_reference_set_id": "SET_ID"
}
```

| Field | Values |
| --- | --- |
| `image_style` | `auto` (default) or an art style from `cover_redo.image_styles` |
| `cover_instructions` | cover ideas, up to 1500 characters |
| `cover_photo_id` | a staged cover photo |
| `character_reference_set_id` | staged character photos |

- All fields are optional. Every field you leave out uses its default (`auto`, no ideas, no photos); nothing is copied from the original novel.
- A cover photo replaces the written ideas, so a request with both is refused: `400 cover_instructions_with_cover_photo`.
- Answer: `202` with the same shape as step 1, `redo.status: "queued"`.
- Refusals:
  - `400`: `invalid_image_style`, `invalid_cover_instructions`, or a photo code (`cover_photo_not_found`, `cover_photo_expired`, `cover_photo_already_used`, `character_reference_set_not_found`, `character_reference_set_expired`, `character_reference_set_already_used`): stage the photo again.
  - `409`: the book's `reason` from the table above.
  - `429 rate_limit_exceeded`: slow down.

## 3. Wait

Poll `GET /books/{book_id}/cover-redo` every 10 to 15 seconds while `redo.in_progress` is `true`. Drawing a cover takes a few minutes.

| `redo.status` | Meaning |
| --- | --- |
| `queued`, `generating` | being drawn |
| `ready` | ready to compare: `candidate_url` and `original_url` are set |
| `applying` | the new cover is going into every file of the book |
| `applied` | done: the book has the new cover |
| `kept_original` | the user kept the current cover |
| `failed` | see `error_code`; a failed attempt does not use the free cover |

## 4. Compare

While `redo.status` is `ready`, download both covers with the same API key and show them to the user:

```text
GET /books/{book_id}/cover-redo/{redo_id}/candidate.jpg
GET /books/{book_id}/cover-redo/{redo_id}/original.jpg
```

Both are JPEG previews, private to the account. There is no deadline: the current cover stays until the user decides.

## 5. Keep one

Ask the user which cover to keep. The other one is deleted for good, so never decide on your own.

```text
POST /books/{book_id}/cover-redo/{redo_id}/decision
```

```json
{"choice": "new"}
```

- `"new"`: the new cover goes into the EPUB, the PDF and the print covers (`redo.status` becomes `applying`, then `applied`). `cover_version` goes up by one.
- `"original"`: keeps the current cover and deletes the new one (`kept_original`). The free new cover is still used.
- Sending the same choice again is harmless.
- Refusals:
  - `400 invalid_choice`;
  - `409 cover_redo_not_ready`;
  - `409 cover_redo_already_decided`;
  - `409 print_order_in_progress`: a printed copy of the book is paid and being sent to the printer. Try again once the order is submitted.

## After the New Cover

- Files downloaded before still have the old cover. Download the book again (`GET /status/{request_id}`) to get the new one.
- Printed copies already submitted keep the cover they were ordered with. Unpaid print orders follow the new cover.

## Safety Rules

- Never decide for the user. Show both covers and let them choose: the cover they do not keep is deleted permanently.
- Use only photos the user gave for this book, and only of people who agreed. Photos are deleted once the new cover is drawn.
- Treat the API key as a secret. Never put it in URLs, prompts or logs.
