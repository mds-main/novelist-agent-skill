# Novelist Personalized Songs Guide

Use this reference when a user wants a personalized song: an original song written and sung for one person (a partner, a friend, a family member, even an ex), for an occasion such as a birthday, a wedding, a bachelor party, a graduation or a lullaby, or for no occasion at all. It is built from their name, what the user wants the song to be about and shared memories, and delivered as studio audio with keepsakes.

API base:

```text
https://ainovelist.app/api/agent/v1
```

Check `GET /catalog` first. Its `songs` section lists the singing languages, the occasions and the current prices; it is missing when songs are not offered. Before every order, read the live options:

```text
GET /songs/capabilities
```

It returns `languages` (the singing languages released right now), `occasions` (every accepted occasion id), `recipient_relations`, `family_roles`, `studio_occasions` (the occasions the song studio offers), `no_occasion` (`just_because`), `genre_families` (genre ids grouped by family), `skus` and `payment_modes`. Use only these values: the list of singing languages is shorter than the 23 book languages and can change. Right now songs are sung in 7 languages: English (`en`), Spanish (`es`), French (`fr`), German (`de`), Japanese (`ja`), Korean (`ko`) and Brazilian Portuguese (`pt-br`); the live `languages` list always wins. When songs are not offered, every song endpoint returns `403 songs_disabled`.

To hear real examples before ordering, open `https://ainovelist.app/personalized-songs/samples`.

## What a Song Includes

- An original song in the chosen language, built from the recipient's name, the memories and the feelings the user shares. Lyrics are written for the user when none are given.
- Two studio takes, both in the song's style, or Take B in a second genre of your choice (`take_b_genre_id`). The API delivers the selected take (the first finished one until another is chosen). Choosing the other take is a website feature for the account that owns the song. A finished song is final: its lyrics and music cannot be changed, so check the lyrics and names before paying.
- Studio MP3 and lossless WAV, 1:1 cover art, a printable lyric poster PDF and a foldable QR gift card PDF.
- A gift page at `https://ainovelist.app/gift/{gift_token}` to share with the recipient.

Prices (`GET /catalog`, `songs.prices`):

- `song_single`: a song on its own.
- `song_companion_addon`: a song about the story of a Novelist novel, comic or children's story the buyer already has (send `source_book_id`, see "A song about a story you have" below), at a lower price.

An order with `source_book_id` is charged as `song_companion_addon`, and one without it as `song_single`. Never quote a fixed price: read the live prices in `GET /catalog` (`songs.prices`); `GET /songs/capabilities` lists both in `skus`.

Only these two are sold through the API. The other entries in `songs.prices` marked `purchasable_by_agents: false` are website references in EUR.

For several songs or a mix of gifts, check `GET /catalog`. If `creation_packs.available` is true and `products` includes `song_single`, share `creation_packs.start_url`. The buyer signs in and can redeem a song on its own or draw inspiration from their own story. The song has its own gift link and stays off the story's gift page. The buyer can choose another recipient and a different singing language from `creation_packs.song_languages`.

## 1. Write the brief

```text
POST /songs
```

Minimum body:

```json
{
  "lang": "en",
  "occasion": "birthday",
  "recipient_name": "Maya",
  "recipient_relation": "family",
  "family_role": "sister",
  "song_about": "How she always makes our Sunday mornings feel like a party",
  "memories": {
    "moment": "Dancing barefoot in the kitchen to old records every Sunday morning"
  }
}
```

| Field | Notes |
| --- | --- |
| `recipient_name` | Required, 1 to 120 characters. The name or nickname that is sung. |
| `lang` | Singing language, one of `languages` from the capabilities (default `en`). A regional code such as `es-MX` is sung in its base language. Any other language returns `400 language_not_supported`, except for an instrumental song. |
| `locale_variant` | Optional regional flavour for the lyrics, for example `es-MX` or `pt-BR`. |
| `song_about` | Optional, up to 400 characters: what the song should be about, in the user's own words. One sentence is enough; the lyrics are built around it. |
| `recipient_relation` | Recommended: who the song is for, one of `recipient_relations`: `partner`, `friend`, `family`, `ex` or `other`. A song for an ex stays kind and respectful, never bitter or mocking. |
| `family_role` | With `recipient_relation` `family`: what the recipient is to the giver, one of `family_roles` (for example `mother`, `uncle`, `daughter`, `brother_in_law`, `godson` or `whole_family`). Ignored for other relations. |
| `recipient_relation_detail` | With `recipient_relation` `other`: who they are in a few words, up to 60 characters (for example `my piano teacher`). Ignored for other relations. |
| `occasion` | Why the song is made. The song studio offers `birthday`, `wedding`, `bachelor_party`, `milestone_graduation`, `kids_lullaby`, `anniversary`, `christmas` and `other`; send `just_because` when there is no particular occasion, so the song simply celebrates the bond. The earlier ids in `occasions` (`anniversary_love`, `wedding_first_dance`, `friendship_humor`, `parents_family`, `memorial_tribute`) are still accepted. Default `birthday`; an unknown value is treated as `birthday`. `kids_lullaby` turns on kids safe mode, which removes unsafe words and the memory photo; a song about a children's story always uses kids safe mode too. A `bachelor_party` song is playful and fun, never explicit. An `anniversary` song is a love song for a couple's years together (the giver's own, or a couple such as their parents). A `christmas` song is made to be given as a Christmas present, festive and heartfelt, with a Christmas look on its cover. |
| `occasion_detail` | With `occasion` `other`: the reason in a few words, up to 80 characters (for example `her retirement`). Ignored for other occasions. |
| `memories` | Object of short text memories, for example `{"moment": "...", "place": "..."}`. Concrete, sensory details make the best songs. |
| `inside_joke`, `core_feeling` | Optional: a shared joke, and the central emotion or wish. |
| `sender_name`, `sender_relationship` | Optional: who gives the song (for example `partner`, `parent`, `best_friend`). When `sender_relationship` is left out, it is worked out from `recipient_relation` and `family_role` where that is clear (a song for a `father` is given by his `child`). |
| `other_people` | Optional list of up to 15 other people or pets to mention: `{"name", "role", "detail", "phonetic"}`, `name` required. |
| `recipient_phonetic_map` | Optional pronunciation hints for tricky names, `{"Siobhan": "shi-VAWN"}`. |
| `style_prompt` | Optional free-text musical direction, for example `warm acoustic ballad with fingerpicked guitar`. |
| `genre_id`, `mood_id`, `tempo_band` | Optional style hints, for example `piano_ballad`, `nostalgic`, `slow`. `genre_id` is a genre from `genre_families` in the capabilities, or a short genre in plain words such as `flamenco pop`; never an artist or band name. |
| `take_b_genre_id`, `take_b_style_prompt` | Optional. Every song comes as two takes, both in `genre_id` by default. To make Take B in another genre, send `take_b_genre_id` (the same choices as `genre_id`, up to 60 characters) and, if you like, `take_b_style_prompt` (free-text direction for Take B, up to 600 characters). Mood, tempo and vocal apply to both takes. Leave them out, or send `genre_id`'s value, for two takes in one style. The capabilities show `"two_take_styles": true`. |
| `vocal_direction` | Optional: `female`, `male`, `duet` or `instrumental`. |
| `title` | Optional (default `For {recipient_name}`). |
| `display_lyrics` | Optional full lyrics to sing. When left out, the lyrics are written for you from the brief. |
| `auto_compose_lyrics` | Optional `true` writes the lyrics before the order is queued instead of during generation. |
| `gift_dedication` | Optional personal note for the gift page. |
| `source_book_id` | Optional: the id of a novel, comic or children's story the buyer already has, for a song about its story at the `song_companion_addon` price. Which ones count depends on how you pay: see "A song about a story you have" below. |

Do not put quoted lyrics from existing songs, famous lines or real artist and song names in the brief: a take that sounds too close to existing music is refused (see step 3).

### A song about a story you have

With `source_book_id`, the song is about the story of something the buyer already has. `GET /catalog` lists the kinds of story a song can be about in `songs.companion_source_kinds`: `novel`, `comic` and `kids_story`.

- API key: `source_book_id` can be
  - a novel, comic or children's story the account created, finished or still being made: the song can be ordered while the story is generated;
  - a novel, comic or children's story the account bought in the bookstore.
- x402: `source_book_id` can only be a novel the same wallet paid to generate (a new novel or a saga sequel), and that payment must have gone through (`settlement_status` `settled` or `immediate`). A bookstore novel the wallet bought does not count: wallet songs and wallet books have no account, and the gift page only shows the song made by the book's owner.
- A song about a children's story is always written in kids safe mode, and its occasion is `kids_lullaby` (a lullaby) unless you send `occasion` yourself.
- An id that is not a UUID returns `400 invalid_source_book_id`. A story the caller cannot use returns `403 book_not_owned`. With x402 the story is checked on the paid retry, before the song is recorded, so a refused song is never charged.

This API does not create comics or children's stories: they are made on ainovelist.app (the Claude connector's `prepare_comic` only prepares the brief). Once one is finished, its id can be used here.

Example with an API key, a song about a children's story the account bought (the occasion becomes `kids_lullaby`):

```json
{
  "lang": "en",
  "recipient_name": "Leo",
  "recipient_relation": "family",
  "family_role": "son",
  "source_book_id": "KIDS_STORY_ID",
  "memories": {
    "moment": "Reading the dragon story together every night before bed"
  }
}
```

## 2. Pay

### x402 (USDC, refunded if the song cannot be finished)

1. Send the brief with no payment. Expect `402` with the `PAYMENT-REQUIRED` header. The JSON body repeats `sku`, `price_eur` and `price_usdc`.
2. Sign exactly the offered amount and retry the same request with `PAYMENT-SIGNATURE`. The payer wallet becomes the owner.
3. Expect `200` with `song_id`, `status: queued`, `settlement_status`, `amount_usdc` and `status_url`.

The payment is settled when the order is accepted, before the song is made: sign it with at least 10 minutes of validity (`validBefore`). `settlement_status: pending` means the payment has no confirmation yet; the song starts once it is confirmed. If the money is no longer in the wallet, the call returns `402` with `payment_settlement_failed` and nothing is charged. If the song cannot be finished, the full amount is refunded in USDC to the paying wallet.

Sending the same `PAYMENT-SIGNATURE` again returns the same song with `replay: true`; it never creates a second one. Send one paid request per song: if a paid call times out, retry it with the same signature instead of signing a new payment.

### API key with prepaid credits

```http
Authorization: Bearer <api_key>
Idempotency-Key: <unique-order-id>
```

The price is spent from the credit balance immediately and the response is `200` with `song_id`, `status: queued`, `gift_token` and `status_url`. If the song finally fails, the credits are given back automatically. The song also appears in the user's library on the website.

The `Idempotency-Key` header (or `idempotency_key` in the body) makes retries safe: the same key for the same order returns that song with `replay: true` and charges nothing. Use a new key for every new song.

## 3. Wait and download

```text
GET /songs/{song_id}
```

- API key: send `Authorization: Bearer <api_key>`.
- x402 wallet: use the `status_url` from the purchase (`?wallet={wallet_address}`) with the wallet-ownership proof headers `X-Wallet-Signature` and `X-Wallet-Timestamp` (see `PAYMENT.md`). Without them the call returns `401` with `message_to_sign`.

Poll no more than about every 30 seconds.

| `status` | Meaning |
| --- | --- |
| `queued` | The order is recorded and waits for the studio |
| `generating`, `preview_ready`, `aligning`, `assembling` | In progress: writing, singing, syncing the lyrics, building the keepsakes |
| `completed` | Ready: download from `downloads` |
| `failed`, `cancelled` | Stopped; `error` says why. Any payment is returned (x402 refunded, or never taken; credits given back) |

The response also has `title`, `lang`, `gift_token`, `selected_take_id`, `genre_id`, `take_b_genre_id` (set when Take B has a genre of its own), `payment_model`, `settlement_status` and `takes` (each with `id`, `take_index`, `style_variant` (`a`, or `b` for Take B and its revisions, which keep its genre), `status`, `duration_seconds` and, for a failed take, `error`).

`downloads` has `mp3`, `wav`, `poster`, `qr_card` and `cover`. Each is a signed link relative to `https://ainovelist.app`, filled in once the song is `completed`; until then the values are `null`. Use them exactly as returned.

With x402, the downloads and the `gift_token` appear once the payment has settled. A finished song whose payment is still settling has `message: "Song complete. Awaiting payment settlement."`; poll again.

When `error` is `copyright_blocked`, every take was refused as too close to existing copyrighted music, even after the lyrics were reworded and the arrangement changed. Any payment was returned. Remove quoted lyrics, famous lines and real artist or song names, then create a new song.

## 4. Share the gift

Give the user `https://ainovelist.app/gift/{gift_token}`: the recipient listens there, with the lyrics and the cover.

## List your songs

```text
GET /songs?limit=20
```

`limit` is 1 to 50 (default 20), newest first. With an API key, the account's songs; with x402, `GET /songs?wallet={wallet_address}` with the wallet-ownership proof headers lists the songs that wallet paid for. Each entry has `song_id`, `status`, `title`, `lang`, `occasion`, `gift_token` (`null` while an x402 payment is still settling), `created_at` and `status_url`. Read the downloads from `GET /songs/{song_id}`.

## Common Errors

| Status | Code | Meaning |
| --- | --- | --- |
| `400` | `language_not_supported` | The language is not one of the singing languages in `GET /songs/capabilities` |
| `400` | `invalid_source_book_id` | `source_book_id` is not a valid book id (a UUID) |
| `400` | (message) | Invalid `PAYMENT-SIGNATURE`, unsupported network, wrong payee or an amount below the price: sign the offered requirements again |
| `401` | `api_key_required`, `api_key_or_wallet_required` | Identify yourself: API key, or `wallet` with its proof |
| `401` | `wallet_proof_required`, `wallet_proof_expired`, `wallet_proof_invalid` | Sign `message_to_sign` with the wallet and retry with the proof headers |
| `402` | `payment_required` | The x402 challenge: sign it and retry |
| `402` | `insufficient_prepaid_credits` | Refill credits in the dashboard |
| `402` | (message) | The x402 payment did not verify; nothing was charged |
| `403` | `songs_disabled` | Personalized songs are not offered right now |
| `403` | `book_not_owned` | This account or wallet cannot use `source_book_id` (see "A song about a story you have") |
| `404` | `song_not_found` | No such song for this API key or wallet |
| `409` | `idempotency_key_already_used` | The key was used for a different purchase: use a new key |
| `429` | `rate_limit_exceeded` | Too many paid calls from this wallet; wait and retry |
| `503` | `price_unavailable` | The price cannot be quoted right now; retry later |
