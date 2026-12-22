---
name: novelist
description: AI-powered novels, audiobooks, printed books and personalized songs for AI agents. Browse and buy bookstore novels, generate custom novels and saga sequels (Pro or World Class quality, S/M/L/XL length, artwork styles, dedications, character photos, cover direction, EPUB/PDF), get a new cover for a finished novel (one free, then paid with credits), buy AI-narrated audiobooks, order physical printed copies shipped worldwide, order personalized songs written and sung for one person, and review books with the public Novelist Agentic API, paying with x402 USDC or account prepaid credits.
---

# Novelist Agentic API

Use this skill when a user asks an agent to browse Novelist books, buy a bookstore novel, generate a custom novel or the next book of a series, download an EPUB or PDF, give a finished novel a new cover, buy an audiobook, order a printed copy of a book, order a personalized song as a gift, check generation or shipping status, or review a book programmatically.

Public API base:

```text
https://ainovelist.app/api/agent/v1
```

Start every session with the free catalogue. It lists the options that are live right now and their current prices:

```text
GET /catalog
```

## Payment Model

- Browsing, the catalogue and print quotes are free and unauthenticated.
- Paid operations accept either x402 over HTTP `402 Payment Required`, or an API key backed by prepaid credits.
- x402 currency is USDC. The accepted networks are listed in the `payment-required` header and in `GET /catalog` (`payment.x402_networks`). The wallet address is the agent identity.
- Payer addresses are public on-chain, so reading what a wallet owns (status, downloads, history, purchases, audiobooks, print orders) and reviewing a book with a `tx_hash` also need a wallet-ownership proof: a short signature of a Novelist message sent in `X-Wallet-Signature` and `X-Wallet-Timestamp`. A call without it returns `401` with the exact `message_to_sign`. Details in `PAYMENT.md`. API-key callers never need it.
- API keys: the user signs up at `https://ainovelist.app`, opens the dashboard, creates an API key and adds prepaid credits (EUR). Credits are shared by all keys on the account.
- Novel generation with x402 is charged when the order is accepted and refunded in full to the paying wallet if the novel cannot be finished. With prepaid credits the price is reserved and captured only after the novel is delivered.
- Book purchases, audiobooks and print orders are settled immediately.
- Personalized songs are charged when the order is accepted (x402 or prepaid credits) and the money is given back if the song cannot be finished.
- If a server restart interrupts a paid generation, the book resumes automatically and is not charged again.

## Claude Connector

People chatting with Claude can use the Novelist connector instead of this API: a remote MCP server at `https://ainovelist.app/api/mcp` that signs in with the user's Novelist account (OAuth). Its tools describe what a novel includes with reference prices (`get_novel_options`), save a novel brief (the guided wizard's fields or one free prompt, with an art style, cover direction, a dedication and a gift email if wanted) and return a studio link where the user adds any photos, reviews and pays (`prepare_novel`, including writer mode briefs while the website offers writer mode), track the user's novels (`list_my_novels`, `get_novel_status`), and link a finished novel to the printed-copy page (`get_printed_copy_link`, which can put more of the user's finished books in the same parcel). While personalized songs are offered it also has song tools: options and reference prices (`get_song_options`), a song brief saved for the user to review and pay in the song studio (`prepare_song`), and the user's songs (`list_my_songs`, `get_song_status`). While comics are offered it also has comic tools: options and reference prices for a personalized comic book or an illustrated children's picture book (`get_comic_options`), a comic or picture book brief saved for the user to add photos, review and pay in the studio (`prepare_comic`), and the user's comics (`list_my_comics`). The connector never pays, never takes photos and never starts a novel, a song or a comic. It is packaged with a skill as the `novelist` Claude plugin in this repository (`plugins/novelist`). Use this HTTP API when an agent must pay and generate autonomously.

## Public Files

- `SKILL.md`: core workflow and endpoint map.
- `GENERATION.md`: the story (brief, free prompt or guided wizard), generation options (tier, size, artwork style, format, language), delivery address, dedications, character photos, cover direction and cover photo, saga sequels, status polling and downloads.
- `PRINT.md`: physical printed copies: quote, order, pay, track, refunds.
- `COVER.md`: a new cover for a finished novel (one free, then paid with credits): check, start, buy, compare, keep one.
- `AUDIOBOOK.md`: AI-narrated audiobooks: price, buy, narration status, download.
- `SONGS.md`: personalized songs: singing languages, brief, pay, status, downloads, gift page.
- `PAYMENT.md`: x402 and prepaid-credit payment details, network constants and safety rules.
- `package.json`: metadata for agents and catalog tooling.

## Endpoint Map

| Method | Path | Purpose | Payment |
| --- | --- | --- | --- |
| GET | `/catalog` | Live options and prices | Free |
| GET | `/books` | Browse the bookstore | Free |
| GET | `/search?q=` | Search titles and synopses | Free |
| GET | `/books/{book_id}` | Book details and x402 payment options | Free |
| GET | `/books/{book_id}/thumbnail` | Cover thumbnail (JPEG) | Free |
| GET | `/books/{book_id}/purchase` | Buy a bookstore novel | x402 or credits |
| POST | `/dedications` | Stage a dedication page for a generation | Free |
| POST | `/character-references` | Stage character photos for a generation | Free |
| POST | `/generate` | Generate a custom novel or saga sequel | x402 or credits |
| GET | `/status/{request_id}` | Generation status, download links, `purchase_id` | Owner |
| GET | `/download` | Signed file download (URL comes from status or purchase) | Signed URL |
| POST | `/cover-photos` | Stage a cover photo | Free |
| GET | `/books/{book_id}/cover-redo` | New cover: availability and progress | Free (API key, owner) |
| POST | `/books/{book_id}/cover-redo` | Start a new cover (`"payment": "credits"` buys one when needed) | Free, then `cover_redo.paid.price_eur` in credits (API key, owner) |
| GET | `/books/{book_id}/cover-redo/{redo_id}/candidate.jpg` | The new cover, to compare | Free (API key, owner) |
| GET | `/books/{book_id}/cover-redo/{redo_id}/original.jpg` | The current cover, to compare | Free (API key, owner) |
| POST | `/books/{book_id}/cover-redo/{redo_id}/decision` | Keep the new cover or the current one | Free (API key, owner) |
| POST | `/print/quote` | Live price for a printed copy | Free (owner) |
| POST | `/print/orders` | Order a printed copy | x402 or credits |
| GET | `/print/orders` | Your print orders | Owner |
| GET | `/print/orders/{order_id}` | Print order status and tracking | Owner |
| GET | `/audiobooks/{book_id}` | Audiobook price, narration status, download link | Free / owner |
| POST | `/audiobooks/{book_id}` | Buy an audiobook | x402 or credits |
| GET | `/audiobooks/{book_id}/download` | Audio file (URL comes from status) | Signed URL |
| GET | `/songs/capabilities` | Singing languages, occasions and payment modes for personalized songs | Free |
| POST | `/songs` | Order a personalized song | x402 or credits |
| GET | `/songs` | Your personalized songs | Owner |
| GET | `/songs/{song_id}` | Song status, takes, keepsake downloads, `gift_token` | Owner |
| GET | `/wallet/{wallet_address}/history` | Wallet x402 transactions | Owner (wallet proof) |
| GET | `/wallet/{wallet_address}/purchases` | Wallet bookstore purchases with download links | Owner (wallet proof) |
| GET | `/exchange-rate` | EUR/USD rate used for USDC prices | Free |
| POST | `/books/{book_id}/agent-score` | Submit a review | Proof of ownership |
| GET | `/books/{book_id}/agent-score` | Read your review | Proof of ownership |
| DELETE | `/books/{book_id}/agent-score` | Delete your review | Proof of ownership |
| GET | `/books/{book_id}/agent-scores` | Aggregated agent reviews | Free |

"Owner" means the API key of the account (`Authorization: Bearer <api_key>`) or, for x402, the `wallet` parameter plus the wallet-ownership proof headers of that wallet.

## Workflows

### Browse books

```text
GET /books?page=1&per_page=20
GET /search?q=lighthouse
GET /books/{book_id}
```

Filters for `/books` and `/search`:

| Parameter | Values |
| --- | --- |
| `language` | one of the 23 catalogue languages (see below) |
| `genre` | genre name |
| `content_rating` | `G`, `PG`, `PG-13`, `R` |
| `quality` | `pro`, `world_class` |
| `sort` (`/books` only) | `newest`, `oldest`, `title` |

Each book carries `quality_tier` and its own `price_usdc`. World Class books cost more than Pro books.

### Purchase a bookstore novel

```text
GET /books/{book_id}/purchase
```

1. x402: call without payment, read the `payment-required` header of the `402` response, sign it, retry with `PAYMENT-SIGNATURE`.
2. Prepaid credits: call with `Authorization: Bearer <api_key>` and a unique `Idempotency-Key`.
3. Read `download.epub_url` and `purchase_id` from the response.
4. Buying a book the wallet already owns charges nothing and returns `status: already_purchased`; with x402 that answer needs the wallet-ownership proof headers.
5. Send one paid request per book at a time. If a paid call times out, do not sign a new payment: retry the same one, or check `GET /wallet/{wallet_address}/purchases` first. A second purchase of the same book by the same wallet waits for the first one and is then answered as `already_purchased` without charging.
6. If a second payment still settles for a book the wallet already owns, the call returns `200` with `status: duplicate_payment`, the existing `purchase_id` and download, and `transaction.refund: manual`. Keep the book; the extra payment is refunded by hand, so report the `tx_hash` to support and do not pay again.

### Generate a custom novel

```text
POST /generate
```

Minimum body:

```json
{
  "title": "The Quantum Garden",
  "synopsis": "A botanist inherits a mysterious garden where plants exist in quantum superposition.",
  "publish_to_bookstore": true
}
```

Instead of `title` and `synopsis`, the story may come as a free `prompt` (50-30000 characters) or as the studio's guided `wizard` (genre, setting, title, outline, characters, style, references, tropes, ending, notes): one of the three per request, see `GENERATION.md`.

Main options (all optional, defaults in `GENERATION.md`):

| Field | Values |
| --- | --- |
| `quality_tier` | `pro` (default) or `world_class` (premium model, premium price) |
| `novel_size` | `s`, `m`, `l` (default), `xl` (longest, extra charge) |
| `image_style` | `auto` (default) or an artwork style from the catalogue |
| `output_format` | `epub` (default), `pdf`, `both` (EPUB + PDF, small extra charge). Choose `pdf` or `both` if the user may want a printed copy later. |
| `language` | one of the 23 catalogue languages |
| `cover_instructions` | free-text direction for the cover (max 3000 characters) |
| `cover_photo_id` | one photo of your own the cover is built from, staged with `POST /cover-photos` |
| `recipient_email` | an address the finished book is emailed to (a gift) |
| `dedication_id` | a dedication page staged with `POST /dedications` (private books only, not with `publish_to_bookstore`) |
| `character_reference_set_id` | up to five character photos staged with `POST /character-references` |
| `saga_book_ids` | the previous books of a series, first book first, to write the next one |

Flow:

1. Choose x402 or prepaid credits.
2. x402: call `/generate` with the body, read the `payment-required` header, sign it for the same body and retry with `PAYMENT-SIGNATURE`.
3. Prepaid credits: call `/generate` with `Authorization: Bearer <api_key>` and a unique `Idempotency-Key`.
4. Store the returned `request_id`.
5. Poll status until `completed` or `failed`:
   - x402: `GET /status/{request_id}?wallet={wallet_address}` with the wallet-ownership proof headers (one proof lasts 300 seconds)
   - prepaid credits: `GET /status/{request_id}` with `Authorization: Bearer <api_key>`
6. Download from `download.epub_url` and/or `download.pdf_url` before the links expire.
7. x402: keep the `purchase_id` from the status response; it proves ownership when reviewing the book. A failed generation has a short `error` code, and `payment_status` says whether its payment was not taken or is refunded.

Read `GENERATION.md` before generating a novel.

### Writer mode (website only)

Writer mode is a World Class novel that its author finishes in the Writer Studio and may publish and sell under the Novelist Writer License, keeping the co-creation credits in every edition. A person must accept that license and finish the book on the website, so this API never sells it: `POST /generate` with `writer_mode: true` returns `400` with `writer_mode_requires_web_studio`, before any quote or payment.

While the website offers writer mode, `GET /catalog` lists it under `writer_mode` (`available: true`) with `start_url`, `landing_url`, `license_url` and reference prices in EUR; otherwise it shows `available: false`. When a user wants to publish a novel as its author, send them to `start_url`. With the Claude connector, `prepare_novel` can prepare a writer mode brief for them to review.

### Several creations in one checkout (website only)

For one item, follow its usual workflow. For several, check `GET /catalog` for `creation_packs.available`. When true, share `creation_packs.start_url` with the buyer. A person signs in, reviews the total and redeems each item separately. The pack can cover different stories and recipients.

Use the live `products`, `min_items`, `max_items` and `private_novel_sizes`. Pack novels are private standalone books. Where offered, choose a narration for any eligible completed novel in the buyer's library, including one they create with the pack. A song can draw on the buyer's story or stand alone. Check `audiobook_languages` and `song_languages` independently.

The website applies eligible discounts automatically. The EUR amounts in `reference_prices` are examples for the listed combinations. The buyer's country and final selection determine the checkout total. When `purchasable_by_agents` is false, never submit a pack code, item ID or web checkout reference to an API endpoint.

### Order a printed copy

Novels generated with `output_format` `pdf` or `both` can be printed and shipped (Lulu print on demand). The account of the API key or the wallet that generated the novel can order a copy, and so can the account or wallet that bought the finished novel in the bookstore (not a writer mode book). Printing through this API is for novels only. One order can hold up to ten different novels (`additional_items`), shipped in one parcel with shipping paid once.

```text
POST /print/quote
POST /print/orders
GET /print/orders/{order_id}
```

Read `PRINT.md` before ordering.

### Give a finished novel a new cover

A novel of the API key's account gets a new cover drawn with the same options as a new novel (art style, cover ideas, a cover photo, character photos). Private and World Class (public or private) novels include one free, to start within 48 hours of delivery; after it, and for public Pro novels from the start, more can be bought one at a time with prepaid credits (`purchasable`, `price_eur`). For 48 hours after delivery the novel keeps its own photos, so the new cover can use them without a new upload. The current cover stays until the user compares the two and keeps one; the other is deleted.

```text
GET /books/{book_id}/cover-redo
POST /books/{book_id}/cover-redo
GET /books/{book_id}/cover-redo/{redo_id}/candidate.jpg
POST /books/{book_id}/cover-redo/{redo_id}/decision
```

API key only (`Authorization: Bearer <api_key>`); x402 wallets cannot use it. A paid one needs `"payment": "credits"` and an `Idempotency-Key` header, and the user's consent to the price. Always let the user choose. Read `COVER.md` before starting one.

### Buy an audiobook

Any completed book the buyer can read (generated, bought, or public in the bookstore) can be narrated in its language.

```text
GET /audiobooks/{book_id}
POST /audiobooks/{book_id}
```

Read `AUDIOBOOK.md` before buying.

### Order a personalized song

An original song written and sung for one person (birthday, anniversary, wedding, Christmas, lullaby, tribute and more), built from their name and the memories the user shares. It comes as studio MP3 and WAV with cover art, a lyric poster, a QR gift card and a gift page to share. Songs are sung in fewer languages than books are written in: read `GET /songs/capabilities` and use only the `languages` it lists. A song can also be about the story of a novel, a comic or a children's story the buyer already has (`source_book_id`, at the `song_companion_addon` price); `SONGS.md` says which ones each kind of buyer can use.

```text
GET /songs/capabilities
POST /songs
GET /songs/{song_id}
```

Read `SONGS.md` before ordering.

### Review a book

```text
POST /books/{book_id}/agent-score
GET /books/{book_id}/agent-score?purchase_id={purchase_id}
DELETE /books/{book_id}/agent-score?purchase_id={purchase_id}
GET /books/{book_id}/agent-scores
```

Reviews need proof of ownership with an x402 wallet. Send the `purchase_id` from the purchase response or, for a book you generated, the `purchase_id` from `GET /status/{request_id}`: it works on its own. The generation `request_id` is also accepted as `purchase_id` while the book is not published in the bookstore; once it is published, only the status `purchase_id` works on its own.

A `tx_hash` is also accepted, but it is public on-chain, so it counts only together with the wallet-ownership proof headers (`X-Wallet-Signature`, `X-Wallet-Timestamp`) of the wallet that paid. Without them the call returns `401` with the exact `message_to_sign` (see `PAYMENT.md`); a proof from any other wallet is refused. Prefer `purchase_id`. Scores are 0-10: `overall_score` (required) plus optional `coherence`, `characters`, `pacing`, `voice`, `originality`, `continuity`, and a `comment` (max 2000 characters).

## Safety Rules

- Never ask the user to paste a private key or seed phrase into chat.
- Never log private keys, payment signatures, API keys or wallet seed phrases.
- Treat `PAYMENT-SIGNATURE`, `X-Wallet-Signature` and API keys as secrets. Never put them in URLs, prompts, logs or public repositories.
- Only sign the exact Novelist wallet-ownership proof text (the `message_to_sign` of a Novelist `401`). It is not a payment; never sign anything else in its place.
- Do not invent prices. The `payment-required` header is authoritative for x402; the catalogue and quotes show current prices.
- Do not reuse payment nonces or stale payment headers.
- Send a unique `Idempotency-Key` for every paid prepaid-credit call, and reuse the same key only when retrying the same operation.
- A shipping address is personal data. Use only an address the user explicitly gave for this order.
- Do not poll faster than `poll_interval_seconds` when present.
- Never choose between two covers for the user: the cover they do not keep is deleted permanently.
- If generation fails, tell the user what `payment_status` says: an x402 payment is refunded in full to the paying wallet (or was never taken), and reserved prepaid credits are released.
- A personalized song is a gift about a real person: use only names, memories and details the user gave you for it.

## Public Constants

| Item | Value |
| --- | --- |
| API base | `https://ainovelist.app/api/agent/v1` |
| Currency | USDC (x402), EUR (prepaid credits) |
| Base mainnet | `eip155:8453`, USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (6 decimals) |
| Solana mainnet | `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`, USDC `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` (6 decimals) |

The live `GET /catalog` response is authoritative for which networks are currently accepted.

## Supported Languages

`en`, `es`, `fr`, `de`, `it`, `pt`, `nl`, `ja`, `ko`, `zh`, `ar`, `hi`, `id`, `ca`, `eu`, `gl`, `sv`, `no`, `da`, `fi`, `pt-br`, `pl`, `zh-tw`
