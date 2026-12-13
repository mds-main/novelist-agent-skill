# Novelist Printed Books Guide

Use this reference when a user wants a physical, printed copy of a Novelist novel shipped to an address. Books are printed on demand by Lulu and shipped worldwide (a few sanctioned or unreachable countries are excluded). Printing through this API is for novels only.

API base:

```text
https://ainovelist.app/api/agent/v1
```

Check `GET /catalog` first: `print.available` is `false` when printing is not offered, and the section lists the trims, the shipping levels, `max_quantity` (copies of each book) and `max_books_per_order` (different novels in one order).

One order can hold several different novels: they are printed together and shipped in one parcel to one address, so shipping is quoted and paid once. See "Several Novels in One Parcel" below.

## Which Books Can Be Printed

The person who generated a novel can print it, and so can a person who bought it in the bookstore.

- API key: the account can print
  - a novel it generated (through the API or on the website);
  - a novel it bought in the bookstore, once the book is `completed` and is not a writer mode book.
- x402: the wallet can print
  - a novel it paid to generate (a new novel or a saga sequel);
  - a novel it bought in the bookstore, once the book is `completed` and is not a writer mode book.
  - In both cases the wallet's payment must have gone through (`settlement_status` `settled` or `immediate`). A payment that is still pending, has expired or has failed does not allow printing.
- The book must have been generated with `output_format` `pdf` or `both`, and be `completed`. An EPUB-only book returns `409 book_not_print_ready`. This also applies to a bookstore novel: it depends on the format its author chose.
- A `book_id` that does not exist returns `404 book_request_not_found`. A caller that neither generated the book nor bought it on these terms gets `403 forbidden`.

## Options

| Field | Required | Values |
| --- | --- | --- |
| `book_id` | yes | the generation `request_id`, or the `book_id` of a bookstore novel you bought |
| `shipping_level` | yes | `MAIL`, `PRIORITY_MAIL`, `GROUND_HD`, `GROUND_BUS`, `GROUND`, `EXPEDITED`, `EXPRESS` (not every level reaches every country) |
| `address` | yes | see below |
| `quantity` | no | 1-10, default 1 |
| `trim_size` | no | `4.25x6.875` (Pocket Book), `5.83x8.27` (A5), `6x9` (US Trade, default). Only trims rendered for the book are orderable; the quote lists them in `available_trims`. |
| `binding_type` | no | `perfect_bound` (paperback, default), `coil_bound`, `case_wrap`, `linen_wrap` |
| `interior_color` | no | `standard_bw`, `premium_bw`, `standard_color`, `premium_color` |
| `paper_type` | no | `60_uncoated_cream`, `60_uncoated_white`, `80_coated_white` |
| `cover_finish` | no | `glossy`, `matte` |
| `contact_email` | x402: yes, API key: no (defaults to the account email) | where order updates are sent |
| `wallet_address` | x402 quote and challenge | the wallet that paid to generate the book or bought it |
| `expected_total` | no | the quote `total` you accepted; a different fresh total returns `409 price_drifted` |
| `additional_items` | no | up to 9 more novels for the same parcel, see below |

Address fields:

| Field | Required | Notes |
| --- | --- | --- |
| `name` | yes | recipient, up to 200 characters |
| `street1` | yes | |
| `street2` | no | |
| `city` | yes | |
| `state_code` | for some countries | required for US, CA, AU, ES, IT, JP, IN, BR, MX and others |
| `postcode` | yes | |
| `country_code` | yes | ISO 3166-1 alpha-2 |
| `phone_number` | yes | 7-20 characters, digits and `+ - ( ) .` only |
| `organization` | no | |
| `is_business` | no | boolean |

Use only an address the user explicitly provided for this order. Order responses never echo the address back.

## Several Novels in One Parcel

Add more novels to the same order with `additional_items`, a list of up to 9 entries (10 different novels in all, `print.max_books_per_order` in the catalogue). Each entry is one novel:

| Field | Required | Values |
| --- | --- | --- |
| `book_id` | yes | another novel the caller may print (same rules as the order's own `book_id`) |
| `quantity` | no | 1-10 copies of this novel, default 1 |
| `trim_size`, `binding_type`, `interior_color`, `paper_type`, `cover_finish` | no | this novel's own format, same values as above; its defaults when omitted |

- The top-level fields (`book_id`, `quantity`, format) describe the first novel; the address, shipping level and contact are shared by the whole parcel.
- Every novel is checked like the first one: the caller must be allowed to print it, and it must be ready to print.
- Each novel appears once. More copies of one novel go in its `quantity`; repeating a `book_id` returns `400 duplicate_book_in_order`.
- The quote and the payment cover every copy of every novel, with shipping counted once. There is one `total`, one `price_usdc` and one `price_eur_credits`, and one payment for the whole order.
- An error about one of the extra novels carries `item_index`, its position in `additional_items` (1 = the first extra novel), for example `{"error": "forbidden", "item_index": 2}`. An error without `item_index` is about the first novel or the whole order.

```json
{
  "book_id": "REQUEST_ID",
  "quantity": 2,
  "shipping_level": "MAIL",
  "address": {"name": "Ada Reader", "street1": "1 Library Lane", "city": "London", "postcode": "SW1A 1AA", "country_code": "GB", "phone_number": "+44 20 7946 0000"},
  "additional_items": [
    {"book_id": "SECOND_REQUEST_ID", "quantity": 1},
    {"book_id": "THIRD_REQUEST_ID", "trim_size": "5.83x8.27", "binding_type": "case_wrap"}
  ]
}
```

The quote then also lists `additional_items` as they were priced: `book_id`, `title`, `quantity`, the format fields, `page_count` and `available_trims` for each extra novel.

## 1. Quote (free)

```text
POST /print/quote
```

With an API key send `Authorization: Bearer <api_key>`. With x402 put `wallet_address` in the body.

```json
{
  "book_id": "REQUEST_ID",
  "shipping_level": "MAIL",
  "trim_size": "6x9",
  "wallet_address": "0xYourWallet",
  "address": {
    "name": "Ada Reader",
    "street1": "1 Library Lane",
    "city": "London",
    "postcode": "SW1A 1AA",
    "country_code": "GB",
    "phone_number": "+44 20 7946 0000"
  }
}
```

A bookstore novel the account bought is quoted the same way with its `book_id` (the id it was bought with in `GET /books/{book_id}/purchase`), the API key and no `wallet_address`:

```http
POST /print/quote
Authorization: Bearer <api_key>
```

```json
{
  "book_id": "BOOKSTORE_BOOK_ID",
  "shipping_level": "MAIL",
  "address": {
    "name": "Ada Reader",
    "street1": "1 Library Lane",
    "city": "London",
    "postcode": "SW1A 1AA",
    "country_code": "GB",
    "phone_number": "+44 20 7946 0000"
  }
}
```

The response has `quote` (Lulu currency: `line_item_with_markup`, `shipping_cost`, `tax_amount`, `total`, ...), `price_usdc` (what an x402 payment costs), `price_eur_credits` (what a prepaid-credit order costs), `page_count`, `available_trims`, `additional_items` for a parcel of several novels, and sometimes `address_suggestion` (a standardised address you may offer the user before paying).

The price is Lulu's printing cost with a markup, plus shipping and tax at cost. It changes with trim, binding, page count, destination and shipping speed.

## 2. Order

```text
POST /print/orders
```

### x402 (USDC, settled immediately)

1. Send the order body (including `wallet_address` and `contact_email`) without payment. For several novels, the wallet must be allowed to print every one of them.
2. Expect `402` with a fresh quote and the `payment-required` header. Only mainnet networks are accepted: test-network USDC never buys a real book.
3. Sign exactly the offered amount and retry the same body with `PAYMENT-SIGNATURE`. The payer must be the wallet that paid to generate the book or bought it.
4. Expect `201` with the order. The payment is settled on-chain immediately because the job is sent to the printer.

If the price moved between the challenge and the paid retry, the API refuses before settling: `409 price_drifted` with the new `price_usdc`. Request a new challenge and sign again. A signature for much more than the quote is refused with `400 payment_exceeds_quote`.

### API key with prepaid credits

Send the order body with:

```http
Authorization: Bearer <api_key>
Idempotency-Key: <unique-order-id>
```

The EUR equivalent of the quote is spent from the credit balance and the order is placed. With too little balance, expect `402 insufficient_prepaid_credits`. Retrying with the same `Idempotency-Key` returns the same order and never charges twice.

### Order response

```json
{
  "order_id": "ORDER_ID",
  "status": "submitted",
  "book_title": "The Quantum Garden",
  "trim_size": "6x9",
  "quantity": 1,
  "shipping_level": "MAIL",
  "currency": "USD",
  "total_cost": "20.00",
  "tracking_id": null,
  "additional_items": [],
  "status_url": "/agent/v1/print/orders/ORDER_ID",
  "payment": {"model": "x402", "network": "eip155:8453", "tx_hash": "0x...", "amount_usdc": "20.00"}
}
```

In an order of several novels, the top-level book fields describe the first novel and `additional_items` lists the others (`position`, `book_request_id`, `book_title`, `quantity` and the format fields). It is empty for a single novel.

## 3. Track

```text
GET /print/orders/{order_id}?wallet={wallet_address}
GET /print/orders?wallet={wallet_address}
```

With a wallet, also send the wallet-ownership proof headers `X-Wallet-Signature` and `X-Wallet-Timestamp` (see `PAYMENT.md`); without them the call returns `401` with `message_to_sign`. With an API key, send `Authorization: Bearer <api_key>` instead of `wallet`.

| Status | Meaning |
| --- | --- |
| `created` | Recorded, payment not yet applied |
| `paid` | Paid, waiting to be sent to the printer |
| `submitting` / `submitted` | Sent to the printer |
| `in_production` | Being printed |
| `shipped` | On its way: `tracking_id`, `tracking_urls`, `carrier_name`, `estimated_arrival_min/max` |
| `delivered` | Delivered |
| `cancelled` / `failed` | Stopped |
| `refunded` | Money returned |

Poll no more than every few hours once shipped; status also updates automatically from the printer.

## Refunds

- If the printer rejects the job, the order is refunded automatically:
  - prepaid credits go back to the credit balance;
  - an x402 payment is sent back in USDC to the wallet that paid, on the same network, when `GET /catalog` shows `print.x402_auto_refunds: true`. The order then shows `status: refunded`, `refund_amount`, `refund_currency: usdc` and the refund transaction in the order history.
- If an automatic x402 refund cannot be completed, the order is flagged for the Novelist team, which refunds it by hand. The user can also contact `support@ainovelist.app` with the `order_id` and the payment `tx_hash`.
- A job already in production cannot be cancelled.
- An order of several novels is one print job and one payment: if the printer rejects it, the whole order is refunded.

## Common Errors

| Status | Code | Meaning |
| --- | --- | --- |
| `400` | `invalid_shipping_level`, `shipping_level_unavailable_for_country` | Pick another shipping level |
| `400` | `address_not_recognized`, `address_fields_rejected` | Fix the address |
| `400` | `print_render_unavailable_for_trim` | Use one of `available_trims` |
| `400` | `contact_email_required`, `wallet_address_required` | Missing field |
| `400` | `invalid_book_id` | A `book_id` is not a valid id (with `item_index` for an extra novel) |
| `400` | `duplicate_book_in_order` | A novel appears twice; raise its `quantity` instead |
| `401` | `wallet_proof_required`, `wallet_proof_expired`, `wallet_proof_invalid` | Reading orders as a wallet: sign `message_to_sign` and retry with the proof headers |
| `402` | `live_print_payment_required` | Pay on a mainnet network |
| `402` | `insufficient_prepaid_credits` | Refill credits in the dashboard |
| `403` | `forbidden` | You neither generated this book nor bought it as a finished, non-writer-mode bookstore novel (with x402, the payment must have gone through) |
| `404` | `book_request_not_found` | No book with this `book_id` |
| `409` | `book_not_print_ready` | Book is not `completed` or was not generated as `pdf`/`both` |
| `409` | `price_drifted` | Re-quote and pay the new price |
| `409` | `cover_unavailable_for_binding` | No cover can be made for this binding right now; pick another binding (with `item_index` for an extra novel) |
| `503` | `print_orders_unavailable` | Printing is not offered right now |
