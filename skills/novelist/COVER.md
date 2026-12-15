# Novelist New Cover Guide

Use this reference when a user wants a different cover for a novel they already have: one free new cover per private or World Class book, to start within 48 hours of delivery, then paid ones bought with prepaid credits (public Pro books get paid ones only), each drawn with the same options as a new novel (art style, cover ideas, a cover photo, character photos). For 48 hours after delivery the book keeps its own photos, so the new cover can use them without uploading them again. The current cover stays until the user compares the two and keeps one.

API base:

```text
https://ainovelist.app/api/agent/v1
```

Check `GET /catalog` first: `cover_redo.available` is `false` while the feature is not offered, and the section lists the art styles, the inputs and their limits. `cover_redo.paid` says whether paid new covers are sold (`available`) and what one costs (`price_eur`, in EUR of prepaid credits).

## Who and Which Books

- **API key only.** Send `Authorization: Bearer <api_key>`. A new cover acts on the account's own books, so an x402 wallet alone gets `401 api_key_required`.
- **Free, then paid.** The free new cover costs nothing. A paid one is spent from the account's prepaid credits (`price_eur`, a flat price with no discount); there is no x402 payment for it.
- **Books of the key's account**: novels generated on ainovelist.app or with an API key of the same account. A novel an x402 wallet paid for has no account and never qualifies. Someone else's book, a book that does not exist, or the feature while it is not offered, answers `404 not_found`.
- **The book must be:**
  - a `completed` text novel, not refunded, with a title and synopsis;
  - any of the account's novels for a paid new cover. Only private and **World Class** (public or private) novels include a free one; a public Pro novel listed in the bookstore gets paid ones only (`public_book`).
- **One free new cover per private or World Class book, within 48 hours of delivery.** It can only be started in the 48 hours after the book was delivered (`free_until`); after that only paid ones are left (`free_expired`). A new cover already started then still finishes and can be decided. It counts once a new cover is shown to compare, even if the user then keeps the current one. A failed attempt does not count, with at most 3 failed attempts per book. One new cover at a time per book.
- **Paid new covers, one at a time.** Buy one only when the book has nothing left to use (`purchasable: true`). A purchase is one new cover on that book, used by the next one started. A failed attempt does not use it; after 3 failed attempts on one purchase it is given up on and its credits go back to the account.

## 1. Check (free)

```text
GET /books/{book_id}/cover-redo
```

```json
{
  "book_id": "BOOK_ID",
  "available": true,
  "reason": null,
  "free_included": true,
  "free_used": false,
  "attempts_left": 3,
  "free_until": "2026-12-17T10:00:00Z",
  "paid_credits": 0,
  "purchasable": false,
  "price_eur": null,
  "cover_version": 0,
  "saved_photos": {
    "expires_at": "2026-12-17T10:00:00+00:00",
    "characters": [{"slot": 1, "name": "Ana"}, {"slot": 2, "name": "Leo"}],
    "cover_photo": true
  },
  "redo": null
}
```

- `free_included`: the book comes with a free new cover (private or World Class).
- `free_until`: until when the free new cover can be started (48 hours after delivery); `null` for a book without one.
- `paid_credits`: paid new covers bought for this book and not used yet. The next start uses one once the free one is gone.
- `purchasable: true` (with `price_eur`): the book has nothing left to use and can take a paid new cover now. Start one with `"payment": "credits"` (step 2).

- `available: false` comes with a `reason`:

  | Reason | Meaning |
  | --- | --- |
  | `already_used` | the free new cover was used (see `purchasable`) |
  | `attempts_exhausted` | 3 failed attempts (see `purchasable`) |
  | `free_expired` | the 48 hours after delivery for the free new cover are over (see `purchasable`) |
  | `in_progress` | a new cover is being drawn, compared or applied |
  | `public_book` | public Pro novel in the bookstore: no free one (see `purchasable`) |
  | `not_completed` | the novel is not finished |
  | `refunded` | the novel was refunded |
  | `metadata_missing` | no title or synopsis |
  | `writer_book` | Writer Studio book |
  | `shared_files` | the book's files are shared with another book |
  | `unsupported_book` | another kind of book (comic, import, ...) |
  | `unavailable` | temporary: try again in a few minutes |

- `saved_photos`: the photos the book kept from its generation, until `expires_at` (48 hours after delivery): its characters (`slot` and `name`) and whether it has a cover photo. `null` once they are deleted, or when the book had none.
- `redo` is the latest new cover of the book, or `null`.

## 2. Start

Stage any photos first, with the same API key. Each id is valid for 24 hours and can be used once:

- `POST /cover-photos` with `{"image_base64": "<PNG, JPEG or WebP, max 10 MB>", "image_content_type": "image/jpeg"}` returns `cover_photo_id`: one photo the cover is built from (a place, or the characters).
- `POST /character-references` (see `GENERATION.md`) returns `character_reference_set_id`: up to five characters with a photo each. For a new cover only the photo and the name matter.

While step 1 shows `saved_photos`, the book's own photos need no new upload:

- `saved_character_slots`: the slots of the characters who should appear on the new cover. Ask the user who should appear: none is picked by default, and the cover does not need every character of the book.
- `use_saved_cover_photo: true`: build the new cover from the same cover photo.

They can go with new uploads, with at most five people in all between the picked characters and a new character set.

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
| `saved_character_slots` | slots from `saved_photos.characters` |
| `use_saved_cover_photo` | `true` to use the book's saved cover photo (not with `cover_photo_id`) |
| `payment` | `"credits"`: buy a paid new cover with prepaid credits if the book needs one |

- All fields are optional. Every field you leave out uses its default (`auto`, no ideas, no photos); nothing is copied from the original novel.
- A cover photo and written ideas can go together: the photo sets the scene and who appears, the ideas add details (style, mood, colours). If they contradict each other, the photo wins.
- Answer: `202` with the same shape as step 1, `redo.status: "queued"`.
- The free new cover goes first, then a paid one not used yet (`paid_credits`).

### Paid new cover

When step 1 shows `purchasable: true`, tell the user the price (`price_eur`, in EUR of prepaid credits) and get their consent first. Then send the same request with `"payment": "credits"` and an `Idempotency-Key` header, which buys one and starts it in one call:

```text
POST /books/{book_id}/cover-redo
Authorization: Bearer <api_key>
Idempotency-Key: <unique-operation-id>
```

```json
{
  "image_style": "ink_drawing",
  "cover_instructions": "The lake house at dusk.",
  "payment": "credits"
}
```

- Nothing is spent while the book still has a free or paid new cover to use: it is used instead, with no `payment` block in the answer.
- After a purchase the `202` also carries `payment`: `{"model": "prepaid_credits", "amount_eur": "0.50", "amount_cents": 50, "credit_ledger_id": "...", "product_type": "cover_redo", "already_processed": false}`.
- Retry only with the same `Idempotency-Key`: the same key never spends twice (`already_processed: true`).
- The cover options are checked before anything is spent. If the start still fails after the purchase (a photo id expired, for instance), the purchase stays on the book (`paid_credits`) for the next start, without `payment`.
- Without `"payment": "credits"`, a book that needs a paid new cover answers `409` with its `reason`.

### Refusals

- `400`: `invalid_image_style`, `invalid_cover_instructions`, or a photo code (`cover_photo_not_found`, `cover_photo_expired`, `cover_photo_already_used`, `character_reference_set_not_found`, `character_reference_set_expired`, `character_reference_set_already_used`): stage the photo again.
- `400 invalid_saved_photos`: `saved_character_slots` is not a list of slot numbers.
- `400 cover_photo_conflict`: `use_saved_cover_photo` together with a new `cover_photo_id`. Send one of the two.
- `400 saved_photos_unavailable`: the 48 hours are over and the book's photos are deleted. Read step 1 again and ask the user for new photos.
- `400 character_reference_limit`: more than five people between the picked characters and the new character set.
- `400 invalid_payment`: `payment` is not `"credits"`.
- `400 idempotency_key_required`: a purchase needs an `Idempotency-Key` header (at most 128 characters).
- `402 insufficient_prepaid_credits`: `required_eur` says what is missing; ask the user to add credits at `refill_url`.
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
| `failed` | see `error_code`; a failed attempt does not use the free or the paid cover |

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
- `"original"`: keeps the current cover and deletes the new one (`kept_original`). The free or paid new cover is still used.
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
- Never buy a new cover without the user's consent to the price. Check `purchasable` first: never pay while the book still has one to use.
- Use only photos the user gave for this book, and only of people who agreed. Photos uploaded for the new cover are deleted once it is drawn; the book's own photos are deleted 48 hours after delivery.
- Treat the API key as a secret. Never put it in URLs, prompts or logs.
