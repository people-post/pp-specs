# The bank's calls

**Status:** Accepted (Hongwei, 2026-12-22, pp-specs #108). The calls of the small profile
([programs/bank DESIGN § 2](../../programs/bank/DESIGN.md#2-calls)): each call's signed bytes, its request and answer,
the order a bank checks them in, and the refusals. The bytes they carry (entries, receipts, leaves, authorizations)
are [FORMATS.md](FORMATS.md)'s; the full profile's calls come with the full bank. `settle` is phase 4's, with the
payment promise's settlement field (NS009), and is not defined here yet.

## Encoding

As [FORMATS § 1](FORMATS.md#1-conventions): integers big-endian, `LenUtf8` and `LenBytes` with a `u64` length,
`Bytes32` raw. In JSON, the call's own fields: every `u64` and `i64` is a **decimal string** (digits, an optional `-`
for `i64`, no leading zero but `0` itself), so a value above 2⁵³ is exact everywhere; a `u32` is a JSON number; bytes
are **base64url** with no padding; an Account ID is its text (`account:` …). The **envelope** every signed call carries
beside them (`sign_version`, `audience`, `timestamp`, `ext_b64`, `signature`) is pp's, not the bank's: its fields take
the relay's JSON forms ([relay PROTOCOL § Signed calls](../relay/PROTOCOL.md#signed-calls)), so one signed-request
helper serves every service. A reader refuses a field missing, of the wrong form or out of its stated range
(`invalid_request`), and ignores fields it doesn't know.

Every amount in a call or an answer (`balance`, `fees`, `least_deposit` and the rest) is an integer in the smallest
unit. A client that shows one to a person, or takes one typed, writes it in the token's units
([node-services](../../programs/node-services/DECISIONS.md) NS021).

## Signed calls

Every signed call's signature covers:

```
"pp-bank:<call>" ‖ 00 ‖ u8 1 ‖ LenUtf8 audience ‖ LenUtf8 account ‖ …the call's fields… ‖ i64 timestamp ‖ ext area
```

- **`audience`:** the bank's transport PeerId, the one its certificate certifies (as the relay's,
  [relay PROTOCOL](../relay/PROTOCOL.md#signed-calls)). Over Amp it must also be the PeerId the session authenticated.
- **`account`:** the caller's Account ID, the hash of its key for this bank
  ([FORMATS § 1](FORMATS.md#1-conventions)); the signature is that key's. `open` carries the key (an `account` that
  isn't its hash is refused, `bad_signature`); every later call is checked against the key the account opened with.
- **`timestamp`:** UTC Unix milliseconds. A bank refuses one more than 5 minutes from its clock (`stale_timestamp`).
- **The ext area** is pp's ([SIGNED_EXTENSIONS](https://github.com/people-post/pp-dude/blob/main/docs/contracts/SIGNED_EXTENSIONS.md)):
  an unknown critical entry is refused (`bank_upgrade_required`), unknown others are ignored.
- **The request body** carries the call's fields by the names below, `account`, and the envelope in the relay's forms:
  `sign_version` (the JSON number `1`), `audience`, `timestamp` (a JSON number), `ext_b64` (standard base64 of the
  entries, absent when empty) and `signature` (standard base64 of the typed signature, `u8 1 ‖ bytes`).

### The fields, in signing order

| Call | Fields between `account` and `timestamp` |
|---|---|
| `open` | `LenBytes public_key` (typed: `u8 1 ‖` the raw ML-DSA-65 key) ‖ `Bytes32 state` (FORMATS § 1) ‖ `LenBytes provider_receipt` (empty when the bank's provider asks for none) |
| `balance` | none |
| `statement` | `u64 after` (a journal `seq`; 0 from the start) ‖ `u32 limit` (1 to 100) |
| `deposit_ref` | `Bytes32 ref_nonce` |
| `transfer` | `LenUtf8 key` ‖ `LenUtf8 payee` ‖ `u64 credited` ‖ `Bytes32 nonce` ‖ `LenBytes authorization` |
| `hold` | `LenUtf8 key` ‖ `LenUtf8 payee` ‖ `u64 expiry_slot` ‖ `u64 credited` ‖ `Bytes32 nonce` ‖ `Bytes32 hold_state` ‖ `LenUtf8 reference` ‖ `LenBytes authorization` ‖ `Bytes32 release_nonce` ‖ `LenBytes release` (empty for none) |
| `capture`, `release` | `LenUtf8 key` ‖ `u64 hold` ‖ `u64 credited` ‖ `Bytes32 nonce` ‖ `LenBytes authorization` |
| `refund` | `LenUtf8 key` ‖ `u64 original` ‖ `u64 credited` ‖ `Bytes32 nonce` ‖ `LenBytes authorization` |
| `withdraw` | `LenUtf8 key` ‖ `u64 amount` ‖ `u64 destination` ‖ `LenBytes authorization` |
| `move` | `LenUtf8 key` ‖ `Bytes32 new_state` ‖ `u64 credited` ‖ `Bytes32 nonce` ‖ `LenBytes authorization` |
| `proof` | `u64 period` |
| `watch` (Amp) | none |

`key` is the caller's idempotency key (BA004): 1 to 128 bytes of UTF-8, unique per account. `authorization` and
`release` are pp-ledger's encoded `pp-ledger:leaf-debit` authorizations (WIRE_SCHEMA § Owned leaves), signed by the
account's key for this bank.

## What a client counts on

A bank is a provider: a client goes by what it can check, and takes the rest as that bank's word
([what a contract requires of a provider](../README.md#what-a-contract-requires-of-a-provider)).

- **Checked:** a receipt (signed by a key the bond answers for, [FORMATS § 5](FORMATS.md#5-the-receipt-ba004)); the
  account's leaf in a committed tree (`proof`, [FORMATS § 6](FORMATS.md#6-the-periods-tree)); and what it reads on the
  ledger itself: the series, the vault, the bond, the commitments, a deposit, a payout
  ([FORMATS § 7](FORMATS.md#7-on-the-ledger-a-series-a-vault-a-bond)).
- **The bank's word:** `describe` beyond the three accounts it names, `balance`, that `statement` left nothing out,
  the fields a `stale_debit` refusal carries, `anchors`, and `watch`. A client may show them, as the bank's. It signs
  nothing over them but a fee the person agreed to, and pays on nothing of them but a reference it rebuilt itself.
- **The bank's to do, and not forced by a call:** when a deposit is credited, when a release or a payout is applied.
  Where the ledger gives the owner a way of its own, the call says so.

## The calls

### `describe` (unsigned)

What a client needs before its first call; cacheable. `{ "profile": "small", "token": "pp_credit", "network",
"audience", "series", "vault", "bond", "receipt_keys": [typed keys], "period_s", "deadline_s", "grace_s", "cap",
"fees": { "<call>": minor units, … }, "least_deposit", "open_refs", "hold_max_slots", "provider" }`. `series`, `vault`
and `bond` are ledger account numbers (the client checks them as
[FORMATS § 7](FORMATS.md#7-on-the-ledger-a-series-a-vault-a-bond) says); `cap` is what an account's deposits may bring
its balance to (a deposit past it is credited up to it, the rest returned);
`fees` names the fee each call that lowers a leaf takes, 0 when it takes none; `open_refs` is how many deposit
references an account may hold open and unused (`deposit_ref`); `hold_max_slots` is the longest a hold lives, in whole
slots counted from the slot the bank's clock is in (`hold`). A `describe` without `hold_max_slots` is from a bank
built before the field, which bounds no hold's end.

Nothing on the ledger bounds a fee. A bank takes at most the fee an authorization names, so the fee a person agreed
to is the one their app signs: an app shows a fee as the bank's word, and asks the person before it signs a higher
one than they have seen.

### `open`

Opens the caller's account: the bank keeps its key and starts its leaf in the current period under `state`, the
account's state with `counter` 0 ([FORMATS § 1](FORMATS.md#1-conventions): derived from the identity seed, so a
restored identity has it again). The account's later periods follow from it (FORMATS § 6). Answer: `{ "account",
"period" }`, the period its leaf starts in. Opening again with the same key and state answers the same, which is how a
restored app finds where its chain starts (its `move` entries, from `statement`, give the counter since); another state
is refused (`key_reused`). The answer is the bank's word, as `statement` is, and a restored app then goes by its leaf
in a committed tree (`proof`): a credit left out shows in the leaf's credit list, and a receipt the committed leaf
contradicts is what a challenge is opened with ([FORMATS § 8](FORMATS.md#8-faults-challenges-and-claims)).

### `balance`, `statement`

`balance` answers `{ "available", "held", "pending", "period" }` ([DESIGN §
3.2](../../programs/bank/DESIGN.md#32-balances)). `statement` answers `{ "entries": [receipt, …], "more" }`: the
caller's own entries after `after`, at most `limit`, each as its receipt (below), oldest first.

`balance` is the bank's word, for showing. The checked figure is the one in the account's latest receipt, and then
its leaf in a committed tree. Each entry of `statement` is checked as a receipt; that none is missing is not.

### `deposit_ref`

Answers `{ "vault", "reference", "ref_nonce" }`: the reference is `H("pp-ledger/deposit-ref/v1" ‖ raw Account ID ‖
ref_nonce)` (FORMATS § 2), and `ref_nonce` the nonce it opens with. Anyone pays it into the vault; the bank credits it
once final (BA018). The bank keeps each reference it hands out with its account, since only the account can open it:

- A `ref_nonce` this account was handed before answers the same reference again, and the bank writes nothing.
- A new one is kept, and answered, while the account holds fewer open references than `describe`'s `open_refs`; a
  reference is open until a deposit is credited under it.
- At `open_refs`, the answer is the account's oldest open reference with its own nonce, and the new nonce is dropped.
- The client keeps the nonce the answer carries, never the one it sent.
- The client pays only the vault it checked on the ledger (FORMATS § 7), and only a reference it rebuilt from its own
  raw Account ID and the answer's `ref_nonce` (FORMATS § 2). An answer that names another `vault`, or whose
  `reference` is another, is refused, and nothing is paid on it.

A deposit under a reference already used is credited like the first. A restored identity's references are the
watcher's open point ([programs/bank CURRENT_STATE](../../programs/bank/CURRENT_STATE.md)): this answer does not
close it.

### Calls that lower a leaf

`transfer`, `hold`, `capture`, `release`, `refund`, `withdraw` and `move` each carry the owner's `authorization` for the
leaf they lower, for the bank's **current period**: its `series` the bank's, its `domain` `pp-bank:balance`, its `key`
the leaf's key in that period, its `prevDebited` the leaf's `debited` now, and its `purpose` the one the call names:

| Call | The leaf lowered | `purpose` | `decrease` |
|---|---|---|---|
| `transfer` | the caller's | credit to claim: `payee`, `credited`, `nonce` | `credited` + the call's fee |
| `hold` | the caller's (the payer) | credit to a hold: the caller, `payee`, `expiry_slot`, `credited`, `nonce` | `credited` + the fee |
| `capture` | the hold's, by its payee | credit to claim: the payee, `credited`, `nonce` | `credited` + the fee |
| `release` | the hold's, by its payee, or its payer in a period that starts after `expiry_slot` | credit to claim: the payer, `credited`, `nonce` | `credited` + the fee |
| `refund` | the caller's (the original's payee) | credit to claim: the original's payer, `credited`, `nonce` | `credited` + the fee |
| `withdraw` | the caller's | payout: the vault, `amount`, `destination` | `amount` + the fee |
| `move` | the caller's | credit to claim: the caller, `credited`, `nonce` | `credited` + the fee |

A bank refuses an authorization whose period, key or `prevDebited` isn't the leaf's now (`stale_debit`: sign again
over the latest receipt), whose purpose isn't the call's opened, whose fee isn't `describe`'s, or whose signature
doesn't verify (`bad_authorization`). The `stale_debit` refusal carries a hint of what changed: `{ "error", "period",
"amount", "debited", "last_auth" }`, the bank's current period and the leaf's amount, `debited` and `lastAuth` now
(the caller's own leaf, or the hold's it lowers).

**A client signs only over what it holds signed.** The refusal's fields are unsigned: they tell a client to fetch
`statement`. It then signs over its latest receipt, in the period it works out from the series' terms and the ledger's
time. A receipt that shows the first authorization applied is the payment made. Signed over its latest receipt, a
payment signed again never lowers the leaf twice: `debited` only rises, and each authorization names the `debited` it
starts from (FORMATS § 5).

A bank refuses a `state`, `hold_state` or `new_state` that gives a leaf key it already has (`state_reused`).

The amounts: `credited` (or `withdraw`'s `amount`) is at least 1, except a `move`'s, which may be 0; it and the fee
together stay within a `u64`; otherwise `invalid_request`. A `transfer` or `hold` whose payee has no account at this
bank is refused `unknown_payee`, and one whose payee is the caller `invalid_request` (a `move` is the way to one's own
fresh leaf). No call is refused for the cap, which counts only deposits (programs/bank DESIGN § 4.1, BA019): a payment
in and money coming back (a `release`, a `refund`, the release signed ahead) may take a balance past it.

- **`hold`** opens the hold's leaf in the current period under `hold_state`, the payer's hold state for this call's
  `key` (FORMATS § 1); `reference` (at most 256 bytes) is the payer's. An `expiry_slot` before the current period's
  start is refused (`invalid_request`): the release signed ahead is for a period still to come. So is one more than
  `describe`'s `hold_max_slots` past the slot the bank's clock is in: the payer sets a hold's end and the bank's clock
  judges it when the hold is placed ([outside-time](../../programs/outside-time/README.md#2-the-rule) rule 2b), so a
  payer's app that asks for the longest hold leaves room for its own clock. The hold is named by its entry's `seq`
  from then on (`hold` in `capture` and `release`). The payee learns `hold_state` from its receipt.
- **The release signed ahead.** `release` is the payer's release of what is left, signed now for later: an
  authorization lowering the hold's leaf in the first period that starts after `expiry_slot` (its key from
  `hold_state`'s chain), `prevDebited` 0, `decrease` the hold's `credited`, crediting the payer that less the `release`
  fee, with `release_nonce`. The fee is the one `describe` states when the hold is placed, and the bank honours it for
  this release whatever `describe` says later. A capture stays possible after `expiry_slot` until a release is applied
  (the ledger's rule for a hold's leaf), so the bank applies this release before any other entry on that leaf in that
  period, if nothing was captured. Not applied in that period, it is dead, and the payer signs its own `release`; so
  does a payer once something was captured. Either way the bank applies it: while a bank keeps committing, no call
  and nothing on the ledger makes it. A hold it will not release stays until the series closes or is slashed, when a
  hold's leaf is its payer's to claim after expiry (FORMATS § 8). It is the same open point as a withdrawal the bank
  won't apply ([programs/bank CURRENT_STATE](../../programs/bank/CURRENT_STATE.md)).
- **`capture`** pays the payee from the hold; **`release`** gives back what is left. Both name the hold's `seq`; a hold
  that is empty or that the bank no longer has is refused (`hold_gone`).
- **`refund`** names the `seq` of the original movement to the caller (a `transfer` or a `capture`); the refunds of one
  original together never pass what it credited the caller. Another `original`, or a refund past that, is refused
  (`invalid_request`). Its purpose credits the original's payer, whose Account ID the refunder has from the
  payer's payment note (`payer`, FORMATS § 2): the payer says where its refund goes. The bank refuses a refund whose
  purpose names any other account (`bad_authorization`).
- **`withdraw`** lowers the caller's leaf by the payout's `amount` and the fee; the bank proposes the payout to the
  vault with the debit's statement (DESIGN § 4.2). When the bank does not, the owner proposes it itself, on the ledger
  at the vault, with the debit's statement (its receipt) or with its committed leaf. A payout the ledger refused
  stays owed until its owner points it elsewhere, on the ledger at the vault (`redirect`), not through the bank.
- **`move`** moves the whole leaf to a fresh one under `new_state`, the account's state with the next `counter`, after a
  dispute showed its state (FORMATS § 6).
  `credited` is the leaf's amount less the fee; a credit that arrived since it was signed makes it stale
  (`stale_debit`: the credit's receipt, from `statement`, gives the amount to sign over).

**The answer** to each is the caller's **receipt**: `{ "entry": body, "legs": [{ "index", "leg", "statement" }, …],
… }`, the entry's body ([FORMATS § 4](FORMATS.md#4-the-journal-entry-ba005)), each of the caller's legs, and its
signed leaf statement ([FORMATS § 5](FORMATS.md#5-the-receipt-ba004)), all base64url. `hold` adds `"hold"` (its `seq`);
a hold's payee's receipt adds `"hold_state"`, `"payer"` and `"expiry_slot"`; `withdraw` adds `"payout"`, the vault's
number for it, once proposed. The same `key` with the same fields answers the first receipt again; other fields are
refused (`key_reused`).

### `proof`

For each of the caller's leaves in `period`'s committed tree (its own, and each hold it is party to):
`{ "leaves": [{ "key", "salt", "amount", "debited", "last_auth", "credited_before", "content", "credits": [{ "id",
"amount" }], "path" }], "commitment": { "period", "root", "total", "depth", "last_sequence", "deposits" } }`; `path`
is pp-ledger's encoded tree path. The app rebuilds each leaf and checks it as FORMATS § 6 says.

### `anchors` (unsigned)

`{ "anchors": [{ "period", "root", "total", "depth", "last_sequence", "deposits", "final" }] }`, the series' kept
commitments, newest first, as the bank read them on the ledger; a client checks them there, by a read it checks
itself ([FORMATS § 7](FORMATS.md#7-on-the-ledger-a-series-a-vault-a-bond)).

### `watch` (Amp)

Keeps its channel open: the bank sends `{ "seq" }` each time it writes an entry for the account, and the app calls
`statement`. Nothing else is said on it.

## The order a bank checks a signed call

1. **Sign version:** missing or older → `client_upgrade_required`; newer or malformed → `bank_upgrade_required`.
2. **Audience:** absent or not this bank's → `wrong_audience`.
3. **The request's form:** a field missing, of the wrong form or out of its stated range (`limit`, `key`, `reference`,
   a wallet id) → `invalid_request`; before the signature, so a malformed request costs no signature check.
4. **The time window** (`stale_timestamp`), **the account** (`unknown_account`, except `open`) and **the signature**
   (`bad_signature`).
5. **The ext area:** an unknown critical entry → `bank_upgrade_required`.
6. **The idempotency key:** seen with the same fields → the first answer again; with others → `key_reused`.
7. **The call's own rules:** the authorization, the balances, the hold.

## Refusals

Every refusal is a status and a code, as the relay's ([relay PROTOCOL § Refusals](../relay/PROTOCOL.md#refusals)):
`{ "error": code }` with the status, the same over both bindings.

| Code | Status | Meaning; what the client does |
|------|--------|-------------------------------|
| `wrong_audience` | 401 | Signed for another bank: fetch `describe` again |
| `stale_timestamp` | 401 | Outside the bank's 5 minutes: check the clock, sign again |
| `bad_signature` | 401 | Not the account's key |
| `client_upgrade_required` | 426 | This client is too old for the bank |
| `bank_upgrade_required` | 400 | The bank is older than this client, or an unknown critical entry |
| `invalid_request` | 400 | A field missing, of the wrong form or out of its range: a client bug, not retried |
| `not_registered` | 403 | (`open`) The bank's provider asks for a registration receipt |
| `unknown_account` | 404 | No account with this id here: `open` first |
| `unknown_payee` | 404 | (`transfer`, `hold`) The payee has no account at this bank: check the bank its payment details name |
| `insufficient` | 409 | Available too small |
| `stale_debit` | 409 | The authorization's period, key or `prevDebited` isn't the leaf's now (or a `move`'s amount): fetch `statement` and sign again over the latest receipt; the answer's `period`, `amount`, `debited` and `last_auth` are a hint |
| `bad_authorization` | 400 | The authorization doesn't verify, or its purpose or fee isn't the call's: fetch `describe` once and sign again, asking the person first when the fee is higher than they have seen |
| `state_reused` | 409 | (`open`, `hold`, `move`) The state gives a leaf key the bank already has |
| `hold_gone` | 410 | The hold is empty, released or unknown |
| `key_reused` | 409 | The idempotency key was used with other fields |
| `frozen` | 403 | The account is frozen (full profile) |
| `unsupported` | 400 | Not in this bank's profile, or a call the bank doesn't know |
| `busy` | 503 | Try later; an answer may carry `retry_after_s` |

## Bindings

- **HTTPS:** `POST <base>/<call>`, the request's JSON as the body, the answer's as the response; unsigned calls take an
  empty object.
- **Amp:** `/pp/rpc/bank/1.0.0`, one channel per call, one JSON object per message: `{ "call", "request" }` and the
  answer; `watch` keeps its channel open.
- A call name the bank doesn't know answers `unsupported`, over both bindings.

## Vector cases

[`vectors/bank_vectors.json`](../../vectors/bank_vectors.json) freezes the bytes of FORMATS: an account's key seed,
Account ID and chain states, journal legs and entries, receipts, leaf keys, the salt chain, an owned leaf with its
credit list, a period's tree with its proofs, payment notes, a deposit reference, the purposes the calls carry, and
refused inputs. The cases over pp-ledger's shared formats rest on their freeze from lib-v5.0.0 (pp-ledger WIRE_SCHEMA §
Shared formats, people-post/pp-ledger#242); none is over a program's terms, call arguments or storage.
Its `calls` section holds each call's request with its signed bytes, sent in order through a bank's HTTP binding and
answered: so far `open`, `balance`, `statement`, `transfer` (one with a non-critical ext entry), `refund`, `hold`,
`capture`, `release` and `move`, each published once it had made a customer's full round trip in pp-bank's tests
(client, binding, engine, receipt checked). `call_refused` holds requests refused in the order above, each with the
time it is sent at. `deposit_ref` and `withdraw` join after phase 3, `proof` and `watch` once they run end to end,
and the refusals table's own cases after the cap's question (CURRENT_STATE, Open).
