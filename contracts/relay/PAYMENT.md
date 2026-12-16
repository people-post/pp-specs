# Paying a relay

**Status:** Proposed, not frozen ([first-loop](../../programs/first-loop/README.md) FL002, FL011). A new signed call at
sign version 4 and a new text form at version 1. Their bytes freeze when their first implementation publishes its
vector file here.

How an account pays a relay's provider for a registration period: the account asks the relay for a **quote**, a
wallet pays it with a plain ledger transfer that carries the quote's **reference**, and the relay extends the
account's admission when it sees the transfer final. Nothing here needs a bank or a ledger program.

- **The signed part stays off the ledger.** The ledger sees one account paying another, with a short random
  reference. It never sees the paying account's Account ID.
- **Nobody can claim another's payment.** A reference pays only for the account the relay issued it to.
- **The relay holds no money and no ledger key.** The transfer goes to the provider's own ledger account.

## The flow

1. The app sends `relay-pay-quote` to the relay, signed by the account ([§ The quote call](#the-quote-call)).
2. The relay answers with a quote: where to pay, how much, the reference, and when the quote ends.
3. The app shows the quote as a payment request ([§ The payment request](#the-payment-request)). A wallet sends the
   transfer.
4. The relay sees the transfer final on the ledger and credits the account
   ([§ What the relay counts](#what-the-relay-counts)).
5. The app registers or renews as today. The admission now runs until the paid time, and receipts are issued inside it
   ([PROVIDER_RECEIPT.md](PROVIDER_RECEIPT.md)).

## The quote call

A signed call ([PROTOCOL.md § Signed calls](PROTOCOL.md#signed-calls)) with its own domain:

| Domain | Fields after the audience |
|--------|---------------------------|
| `pp-browser:relay-pay-quote` | typed ML-DSA key (bytes), u64 periods, timestamp |

- The account is the Account ID of the key in the call, as in `relay-register`: the payer need not be registered yet.
- `periods` is 1 to 12. The relay refuses 0 and more than it allows (`invalid_request`).
- The relay answers only an account it would admit but for payment: one with a usable invite from the provider, or one
  already registered. Others get `invite_required`.

The answer:

| Field | What |
|-------|------|
| `schema_version` | 1 |
| `state` | `free`, `pending`, `credited` or `expired` |
| `network` | The ledger network's id: the wallet must pay on this network |
| `pay_to` | The provider's ledger account, by its id: never a name that could later point at another account |
| `amount` | What the quote costs, a decimal string in the native token's smallest unit |
| `received` | The sum of the counted transfers so far, same form |
| `periods`, `period_s` | The periods bought and one period's length in seconds |
| `reference` | The transfer's `meta`, exactly ([§ The reference](#the-reference)) |
| `expires_at` | Unix seconds: when the quote ends |
| `paid_until` | Unix seconds: the account's paid time today, or 0 |

- **`free`:** the relay's price is zero. No other field but `paid_until` is present, and registering needs no payment.
- **The call is also the status.** While a quote is `pending` and not ended, asking again for the same `periods`
  returns the same quote with its `received` so far. A request for other `periods` makes a new quote; the earlier
  reference is still counted until its own keep time ends.
- **A quote keeps what it said.** Its `pay_to`, `amount` and `period_s` do not change if the provider later changes its
  account or its price; the relay counts transfers to the quote's own `pay_to` for as long as it keeps the reference.
- **Bounds.** A relay keeps at most 4 references per account and a relay-wide number it chooses; past either it
  answers `busy`. A quote lasts at least 1 hour and at most 7 days. Ended quotes are dropped after the keep time below.

## The reference

```
pp-pay/1:<base64url, unpadded, of 16 random bytes>
```

31 bytes of ASCII, chosen by the relay, unguessable, and used for one quote. It is the whole `meta` of the transfer:
nothing before or after it.

## The payment request

What the app hands to a wallet, as text that fits a QR code or a paste:

```
pp-pay-v1:<base64url, unpadded, of the JSON below>
```

| Field | Required | What |
|-------|----------|------|
| `network` | yes | The quote's `network` |
| `pay_to` | yes | The quote's `pay_to` |
| `amount` | yes | The quote's `amount` less its `received`, a decimal string |
| `reference` | yes | The quote's `reference` |
| `expires_at` | yes | The quote's `expires_at` |

Unknown keys are ignored. A wallet shows all five to the person before sending, refuses a request for another network,
and sends a plain transfer in the native token to `pay_to` for `amount` with `meta` set to `reference`. It should set
the transfer's latest valid time to `expires_at`, so the ledger itself refuses a payment made too late.

## What the relay counts

A transfer counts for a reference when all of these hold:

1. It is final on the ledger.
2. It is a plain transfer in the native token to the quote's `pay_to`.
3. Its `meta` equals a reference the relay still keeps, byte for byte.
4. The relay has not counted it before. A transfer is named by its block height and its index in the block.

Then:

- **Transfers add up.** The amounts of a reference's counted transfers are summed. When the sum reaches the quote's
  `amount`, the account is credited once: its paid time moves forward by `periods × period_s`, from now or from its
  present paid time, whichever is later. A short payment is completed by a second transfer with the same reference.
- **Late is still paid.** A reference is kept, and counted at its quoted amount, for 7 days after `expires_at`. The
  provider has the money either way.
- **What is not credited is not returned.** An amount past the quote's, a transfer after the reference is credited or
  dropped, and a transfer with an unknown reference stay with the provider. The app says so before the person pays.
- **The relay's view of the ledger.** A relay reads final transfers through a ledger node its operator trusts, with
  the network's genesis pinned. A wrong view can credit what was not paid (the provider's loss) or miss a payment (the
  payer's, bounded by one quote; the transfer itself stays provable on the ledger).

## Registering with a priced relay

- `register` and the receipt's renewal on a relay whose price is not zero need paid time: the admission's end is the
  earlier of the invite's and the paid time.
- Without paid time they are refused with `payment_required` (402), new for these calls. The answer carries the
  price: `{ amount, period_s }`, as in a quote. The app then asks for a quote.
- The provider's own account pays nothing.

## Refusals

| Code | Status | Meaning; what the client does |
|------|--------|-------------------------------|
| `invite_required` | 403 | (quote) No usable invite and not registered: nothing to pay for |
| `payment_required` | 402 | (register, receipt) The relay has a price and the account has no paid time: ask for a quote |
| **`payment_unavailable`** (new) | 503 | The relay has a price but cannot take payment now: no ledger account is set, or it cannot read the ledger. Try later |
| `busy` | 503 | Too many references kept |
| `invalid_request` | 400 | `periods` out of range |

## What this does not give

- **No refund.** A relay that disappears keeps what was paid. The loss is bounded by the periods bought.
- **No metering.** A price per period, not per message or per minute.
- **No privacy on the ledger.** The transfer is public and links the payer's ledger account to the provider's. It does
  not name the paying Account ID. The relay's provider does learn which ledger account paid for which Account ID.

Those are the [bank](../../programs/bank/README.md)'s to give (BA009), when a use needs them.

## Vector cases

Written by the first implementation, as `relay_pay_vectors.json`: the signed bytes of `relay-pay-quote`; a reference
and its 16 bytes; a payment request and its JSON, with one unknown key ignored and one for another network refused.
