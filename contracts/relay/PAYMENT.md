# Paying a relay

**Status:** Accepted ([first-loop](../../programs/first-loop/README.md) FL002, FL011, FL012; Hongwei, 2026-12-16 and
2026-12-17). A new signed call at sign version 4 and a new text form at version 1, frozen by their vector file
([`node_relay_vectors.json`](../../vectors/node_relay_vectors.json), published here 2026-12-17, pp-specs v1.6.0). The
codecs and the app's calls are built in pp-cpp-core, the relay's side in pp-node, the wallet's in pp-ledger-apps.

How an account pays a relay's provider for registration time: the provider's signed **offer** states the price and
the ledger account to pay, the account asks the relay for a **quote**, a wallet pays it with a plain ledger transfer
that carries the quote's **reference**, and the relay extends the account's paid time when it sees the transfer final.
Nothing here needs a bank or a ledger program.

- **The signed part stays off the ledger.** The ledger sees one account paying another, with a short random
  reference. It never sees the paying account's Account ID.
- **Nobody can claim another's payment.** A reference pays only for the account the relay issued it to.
- **The relay holds no money and no ledger key.** The transfer goes to the provider's own ledger account.
- **The relay cannot change the price or where the money goes.** Both are signed by the provider in the offer, and the
  app checks every quote against it.

## The price

The price is the provider's offer for the relay ([NODE_RELAY_RECORDS.md § Offer](NODE_RELAY_RECORDS.md#offer)):

- `price.amount_minor` for one `period`, in `pp_credit`. One `pp_credit` minor unit is one smallest unit of the
  ledger's native token ([node-services](../../programs/node-services/DECISIONS.md) NS009), so the amount is paid as
  it is written. `month` is 30 days.
- **What a person reads.** The numbers here and on the wire are integers in the smallest unit. A screen shows and
  takes an amount in the token's units: six decimals for every token today, by convention, not on the ledger
  ([node-services](../../programs/node-services/DECISIONS.md) NS021). `1500000` reads `1.5`, and a typed amount with
  more digits after the point than the token has is refused, never rounded. The unit is called "PP token" for now; the
  smallest unit is the base unit, also a credit (`pp_credit` is its id) or the native token's symbol (`PPL`). No
  screen calls the larger unit a credit.
- The offer's `pay_to` entry names the ledger network and the provider's account on it.
- A relay with no offer, or an offer whose price is 0, is **free**: nothing here applies, and an invite is enough, as
  before this contract.
- **A priced offer that can be paid** has a price above 0 and at most ⌊(2⁶⁴ − 1) / 12⌋, the currency `pp_credit`, the
  period `month`, and a well-formed `pay_to` entry. The bound keeps every quote inside the ledger's 64-bit amounts. A
  relay takes no other priced offer as its own, and an app pays no other
  ([NODE_RELAY_RECORDS.md § Giving a relay its offer](NODE_RELAY_RECORDS.md#giving-a-relay-its-offer)).

The owner's app signs the offer and gives it to the relay
([§ Giving a relay its offer](NODE_RELAY_RECORDS.md#giving-a-relay-its-offer)). Changing the price or the account is
signing a new offer.

## The flow

1. The app reads the relay's offer (`offers`), checks its signature against the relay's owner, and takes none older
   than one it has seen ([NODE_RELAY_RECORDS.md § Giving a relay its offer](NODE_RELAY_RECORDS.md#giving-a-relay-its-offer)).
2. The app sends `relay-pay-quote` to the relay, signed by the account ([§ The quote call](#the-quote-call)).
3. The relay answers with a quote: where to pay, how much, the reference, and when the quote ends. The app checks it
   against the offer.
4. The app shows the quote as a payment request ([§ The payment request](#the-payment-request)). A wallet sends the
   transfer.
5. The relay sees the transfer in a block and admits the account at once
   ([§ Admitted before it is final](#admitted-before-it-is-final)). When the transfer is final it credits the account
   ([§ What the relay counts](#what-the-relay-counts)). The app learns both by asking for the status.
6. The app registers or renews as today. Receipts are issued inside the paid time, or inside the admission
   ([PROVIDER_RECEIPT.md](PROVIDER_RECEIPT.md)).

## The quote call

A signed call ([PROTOCOL.md § Signed calls](PROTOCOL.md#signed-calls)) with its own domain:

| Domain | Fields after the audience |
|--------|---------------------------|
| `pp-browser:relay-pay-quote` | typed ML-DSA key (bytes), u64 periods, timestamp |

Over Amp it is `op: "pay-quote"` ([AMP.md](AMP.md)); it has no HTTPS path. The signed bytes:

```
pp-browser:relay-pay-quote ‖ 00 ‖ u8 4 ‖ LenUtf8 audience ‖ LenBytes typed ML-DSA key ‖ u64 periods ‖ i64 timestamp ‖ ext area
```

The body carries the signed-call fields, `public_key` (the typed ML-DSA key in standard base64, as in
`register/finish`), `periods` (a JSON integer) and, when the account has one, `invite`.

- The account is the Account ID of the key in the call, as in `relay-register`: the payer need not be registered yet.
- **`invite`** goes in the body beside the signed fields, as in `register/finish`. It is not signed by the call: it
  signs itself, and the relay checks it as at registration
  ([NODE_RELAY_RECORDS.md § Invite](NODE_RELAY_RECORDS.md#invite)). The relay answers an account that is registered
  with it or that sends a usable invite. Others get `invite_required`.
- **`periods` 1 to 12 asks for a quote.** If the account has a quote for the same `periods` that is `pending`, has not
  ended, and was made under the offer now in force, the relay returns that one. Otherwise it makes a new one. That is
  also how more time is bought after a quote was credited or has ended.
- **`periods` 0 asks for the status** and makes nothing: the answer is the account's newest kept quote, or no quote
  fields when it has none.
- More than 12 is refused (`invalid_request`).

The answer:

| Field | What |
|-------|------|
| `schema_version` | 1 |
| `state` | `free`, `none`, `pending`, `credited` or `expired` |
| `paid_until` | Unix milliseconds: the account's paid time today, or 0. Always present |
| `network` | The ledger's `networkId`, from the offer's `pay_to` |
| `pay_to` | The provider's ledger account number, a decimal string, from the offer's `pay_to` |
| `amount` | What the quote costs: `periods` × the offer's `price.amount_minor`, a decimal string. The same number is the transfer's amount in the native token's smallest unit: 1 to 1, no rate ([§ The price](#the-price)) |
| `received` | The sum of the counted transfers so far, same form |
| `seen` | Optional. The sum of the transfers in a block but not yet final, same form ([§ Admitted before it is final](#admitted-before-it-is-final)). Absent when 0 or when the relay does not read ahead of finality |
| `admitted_until` | Optional. Unix milliseconds: present while the account is admitted on what is seen |
| `periods` | The periods the quote buys |
| `reference` | The transfer's `meta`, exactly ([§ The reference](#the-reference)) |
| `expires_at` | Unix milliseconds: when the quote ends |

- **`free`:** the relay is free, or the account is the provider's own. Only `schema_version`, `state` and `paid_until`
  are present.
- **`none`:** the status of an account with no kept quote. The same three fields.
- **A quote keeps what it said.** Its `pay_to`, `amount` and `periods` do not change if the provider later signs a new
  offer. The relay counts transfers to the quote's own `pay_to` for as long as it keeps the reference, so money sent
  to an earlier quote is not lost.
- **The app checks the quote against the offer** before showing it: `network` and `pay_to` equal the offer's, and
  `amount` is `periods` × its price. If they differ it reads the offer again once, then asks again; a quote that still
  differs is not shown. A quote returned as the status may be from an earlier offer: the app shows what it received,
  and offers payment only on a quote that matches.
- **Bounds.** A relay keeps at most 4 references per account and a relay-wide number it chooses; past either it
  answers `busy`. A quote lasts at least 1 hour and at most 7 days. Ended quotes are dropped after the keep time below.
- Times are in milliseconds, as in the node relay's records.
- **A decimal string** here and in the payment request is digits only, with no leading zero except `0` itself, and at
  most 2⁶⁴ − 1. A reader refuses any other form.
- The answer's fields are flat in the body.
- **`membership`** (accepted 2026-12-21, not built): `"revoked"` when the provider has revoked the asking account
  and its registration is still held, beside the fields above; absent otherwise
  ([NODE_RELAY_RECORDS.md § Membership](NODE_RELAY_RECORDS.md#membership)). Unknown keys are ignored by a reader.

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
| `amount` | yes | The quote's `amount` less its `received` and its `seen`, a decimal string (below) |
| `reference` | yes | The quote's `reference` |
| `expires_at` | yes | The quote's `expires_at` |

**Its length.** The JSON is at most 1536 bytes before base64url, the bound of a relay link
([LINK.md § Writing it](LINK.md#writing-it)) and of a card, so the text fits a QR code a phone reads easily. A writer
never writes a longer one. A reader refuses a longer one as malformed, and it can do so before it decodes: 1536 bytes
make at most 2048 characters after the prefix.

The `amount` is in the smallest unit, as every amount on the wire; a wallet shows it in the token's units, the
same reading as the app that made the request ([§ The price](#the-price)).

Unknown keys are ignored. The request's `amount` is the quote's `amount` less its `received` and less its `seen`: the
app makes no request once those two together have reached `amount`, so a person who has paid is not asked again
while the payment settles. A reader refuses a request whose `amount` is `0`.

**As a link.** The text is its own link, with `pp-pay-v1` as its scheme: where a system knows a wallet for that
scheme, the app may open the text instead of asking the person to paste it. A wallet that takes such links treats one
exactly as a pasted request: it only fills the request in, follows every rule below, and sends nothing until the
person confirms in the wallet. A link says nothing of who made it, so it earns no more trust than a paste.

A wallet:

- **Pays only on a network it already holds.** It refuses a request unless it has a pinned network card with that
  `networkId`. The string alone does not prove a network: two unrelated ledgers can choose the same one.
- **Shows all five fields and the fee** before sending. The ledger's fee is paid on top: the person pays `amount`
  plus the fee. The app's "what you will pay" says so too.
- **Sends one kind of record:** a `T_DEFAULT` transfer of the native token (`tokenId` 0) to account `pay_to`, for
  `amount`, with `meta` set to `reference` and nothing else. `pay_to` is an account number, never a domain: a domain
  names an account through an assignment that can change.
- **Ends the record's validity by `expires_at`.** Every transfer carries a validity window, and a network bounds how
  long it may be (a day by default, less than a quote can last). The ledger's window is in seconds: the wallet sets
  its end to `min(floor(expires_at / 1000), the window's start + the network's maximum)`, so the ledger itself refuses
  a payment made too late.
- **Resends the same record.** A retry keeps the first try's idempotent id and window, so the ledger refuses it as a
  duplicate and the person does not pay twice. A duplicate refusal is not a failure: the first try may already be in
  a block, so the wallet shows "sent, waiting" and looks for the transfer.

## What the relay counts

A transfer counts for a reference when all of these hold:

1. It is final on the ledger. The relay follows blocks in order and counts only up to the final height.
2. It is a `T_DEFAULT` transfer of the native token (`type: "transfer"`, `tokenId: "0"` in the ledger's service API)
   to the quote's `pay_to`. A record that opens an account does not count, though it also moves native funds and
   carries a `meta`.
3. Its `meta` equals a reference the relay still keeps, byte for byte.
4. The relay has not counted it before. A transfer is named by its block height and its index in the block, on one
   network: the relay keeps what it counted per `networkId` and genesis.

Then:

- **Transfers add up.** The amounts of a reference's counted transfers are summed. When the sum reaches the quote's
  `amount`, the account is credited once: its paid time moves forward by `periods` × 30 days, from now or from its
  present paid time, whichever is later. A short payment is completed by a second transfer with the same reference.
- **Late is still paid.** A reference is kept, and counted at its quoted amount, for 7 days after `expires_at`. A
  wallet that follows this contract cannot pay late, and a transfer included in time is final well within the 7 days,
  so the time covers a relay that was off or behind, and a wallet that set a longer window.
- **What is not credited is not returned.** An amount past the quote's, a transfer after the reference is credited or
  dropped, and a transfer with an unknown reference stay with the provider. The app says so before the person pays.
- **The relay's view of the ledger.** A relay pins the network's `networkId` and genesis. Both come from the
  operator: a network card (the network's id, its genesis hash and nodes to ask, the same card a wallet pins) or the
  relay's settings. A relay never pins what an unknown node first tells it. It takes no ledger node at its word: it
  checks what a node answers as a wallet does, against the pinned genesis and the ledger's own signatures (the
  blocks, the transfers in them, and which block is final). So a node that lies cannot have it credit what was not
  paid. A node that withholds or lags can delay a credit, and the relay asks the card's next node.
- **No payer sees how a relay reads the ledger.** The point above is what a relay does
  ([what a contract requires of a provider](../README.md#what-a-contract-requires-of-a-provider)). A relay that reads
  with less care risks its provider's money first, by crediting what was not paid. It can also miss a payment: the
  payer's loss, bounded by one quote, and the transfer itself stays provable on the ledger.
- **When the relay stops.** It makes no quote and credits nothing, and answers `payment_unavailable` with the
  reason ([§ Refusals](#refusals)), while any of these holds: it has no ledger node to read; the node serves another
  network or genesis than the offer's and the pin; the ledger's service reports that its history is in doubt (a
  rewind at or below a final height, two histories, a takeover in progress); or the `pay_to` account does not exist
  on the ledger. A ledger account whose own renewal goes unpaid is ended and then refuses transfers, so the provider
  must keep it alive.

## Admitted before it is final

A ledger's finality is a time, an hour at the least and a day by default. A payer does not wait for it
([first-loop](../../programs/first-loop/DECISIONS.md) FL012):

- **Seen.** A transfer is seen for a reference when it meets conditions 2 and 3 above and is in a block that is not
  yet final. The relay reads such blocks from the same ledger node, with each transfer's block's finality time.
- **Admitted.** While a reference's counted and seen transfers together reach its quote's `amount`, the account is
  admitted: `register` and the receipt's renewal succeed as if it had paid time. Admission lasts until one hour after
  the finality time of the newest block that holds a seen transfer for the reference. The hour lets the credit take
  over before admission ends. A registration or a receipt made under admission ends no later than the admission.
- **Nothing is credited on sight.** Paid time moves only when the transfers are final, once, as above. The quote
  keeps its state, and its answer carries `seen` (a decimal string, above 0) and `admitted_until`. Both appear only on
  a quote that is `pending`, or `expired` and still kept (a late payment is still paid); `admitted_until` only while
  the account is admitted. A `credited` quote carries neither.
- **A dropped block needs no undoing.** If the ledger drops the block, the transfer is no longer seen. Admission
  ends when what remains no longer reaches the amount, or at its time. Nothing was credited, so nothing is taken
  back; what was issued under admission runs out by itself.
- **By reference, at its newest place.** A wallet's resend can put the same transfer in a later block. Admission
  follows the reference and takes the later finality time; a transfer is never seen twice.
- **What the provider risks.** Service for at most the ledger's finality bound and an hour, on a payment that never
  becomes final. That needs the ledger to drop a block, which a payer cannot bring about. What is seen is checked as
  what is final is ([§ What the relay counts](#what-the-relay-counts), the relay's view of the ledger).
- **A relay that cannot read ahead** (a ledger node from before this read) admits nobody early and says no `seen`.
  It credits at finality, as before.

## Registering with a priced relay

- **Paid time is one more condition.** On a relay whose offer has a price, `register` and the receipt's renewal need
  paid time as well as what they need today, or an admission
  ([§ Admitted before it is final](#admitted-before-it-is-final)). A receipt's end never passes the paid time, or the
  admission's end for an account admitted on what is seen. A revoke ends the registration as before, paid time or
  not ([§ What this does not give](#what-this-does-not-give)). The `expires_at` of the invite that admitted an
  account does not: it bounds admission only
  ([NODE_RELAY_RECORDS.md § Membership](NODE_RELAY_RECORDS.md#membership), accepted 2026-12-21, not built).
- Without paid time they are refused with `payment_required` (402), new for these calls. The app then reads the offer
  and asks for a quote.
- The provider's own account pays nothing.
- **Pricing a relay that already has friends.** From the first priced offer, each registered friend's next receipt
  renewal needs paid time, so within a week every friend has paid or is off the relay. The owner's app says so, with
  the number of friends, before it signs an offer that puts a price on a relay that was free.
- **Apps from before this contract** know `payment_required` only on `send`. On `register` they show a plain failure,
  so pricing a relay shuts them out of registering with it until they update. A relay is free until its owner signs
  an offer with a price.

## Refusals

| Code | Status | Meaning; what the client does |
|------|--------|-------------------------------|
| `invite_required` | 403 | (quote) Not registered and no usable invite: nothing to pay for |
| `payment_required` | 402 | (register, receipt) The relay has a price and the account has no paid time: ask for a quote |
| **`payment_unavailable`** (new) | 503 | The relay has a price but cannot take payment now ([§ What the relay counts](#what-the-relay-counts), when the relay stops). Try later. On `offer-set`: the relay cannot read the offer's `pay_to` network, or could not confirm the account there, so the price is not taken. `body.reason` (new, not built) says why, on both calls: `no_network`, `ledger_unreachable`, `wrong_network`, `history_in_doubt`, `no_account` |
| `busy` | 503 | Too many references kept |
| `invalid_request` | 400 | `periods` out of range |

## What this does not give

- **No refund.** A relay that disappears keeps what was paid, and so does an owner who revokes a paying friend's
  invite. The loss is bounded by the periods bought.
- **No metering.** A price per period, not per message or per minute.
- **No privacy on the ledger.** The transfer is public and links the payer's ledger account to the provider's. It does
  not name the paying Account ID. The relay's provider does learn which ledger account paid for which Account ID.
- **No payment as a way in.** Paying does not get an invite: the offer is to friends, who hold one. Offers to anyone,
  where paying is what admits, come later (node-relay NR011).

Refunds, metering and privacy are the [bank](../../programs/bank/README.md)'s to give (BA009), when a use needs them.

## Vector cases

In [`node_relay_vectors.json`](../../vectors/node_relay_vectors.json), with the node relay's records: the signed bytes
of `relay-pay-quote`; a reference and its 16 bytes; a payment request and its JSON, with one unknown key ignored and one
for another network refused; a request whose JSON is 1536 bytes, taken, and one a byte longer, refused; an offer with a
price and a `pay_to` entry, a quote that matches it and one that does not; an offer one above the price bound, and a
priced offer in another currency, neither payable; a quote fully received, for which no request is made; a quote with
`seen`, whose request is for what remains; one fully seen, for which no request is made.
