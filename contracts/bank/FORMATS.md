# Bank — formats

**Status:** Accepted (Hongwei, 2026-12-13) for BA002's names, BA006's period and BA012; reworked for BA016–BA018 on
pp-ledger's programs as built (PG018–PG048), accepted (Hongwei, 2026-12-21). On the ledger a bank uses only pp-ledger's
generic programs (series, vault, bond, challenge, distribution) and its shared formats (signed statements, owned leaves,
the sum tree, the owner's authorization); nothing on the ledger is the bank's own. Their bytes are pp-ledger's
[WIRE_SCHEMA](https://github.com/people-post/pp-ledger/blob/main/docs/contracts/WIRE_SCHEMA.md) and are named here, not
copied. The calls that carry them are [CALLS.md](CALLS.md); the vectors are
[`vectors/bank_vectors.json`](../../vectors/bank_vectors.json) (§ 11).

## 1. Conventions

- **Encoding** (the same widths as the relay protocol's strings,
  [contracts/relay PROTOCOL](../relay/PROTOCOL.md)):
  - `u8`, `u32`, `u64`: unsigned, big-endian; `i64`: two's complement, big-endian.
  - `LenBytes(b)`: `u64` big-endian byte length of `b`, then `b`.
  - `LenUtf8(s)`: `LenBytes` of the UTF-8 bytes of `s` exactly as given (no terminator, no normalization; the length
    counts bytes, not characters).
  - `Bytes32`: 32 raw bytes, no length.
- **Hash:** `H(x) = SHA-256(x)`, with a tag first: `H("pp-bank/<name>/v1" ‖ …)`, the tag's ASCII bytes with no
  separator, as the ledger's own hashes. The trees
  and the statements are the ledger's formats (programs PG009): their exact bytes are pp-ledger's WIRE_SCHEMA's.
- **Signatures:** ML-DSA-65, typed as in the algorithm registry (`u8 1 ‖ bytes`).
- **Two ids, in two namespaces.**
  - **An account at the bank** is text: in the small profile the Account ID of its **key for this bank**:
    `account:` followed by the base64url (RFC 4648 § 5, no padding: 43 characters) of the BLAKE2b-256 of that raw
    ML-DSA-65 signing key (the 1,952 key bytes, not the typed blob;
    [contracts/sharing CARD](../sharing/CARD.md)). Its **raw Account ID** is those 32 bytes, which is what
    its leaves bind (§ 6). The key comes from the person's 32-byte identity seed and the bank's series:
    ML-DSA-65's key generation from `H("pp-bank/account-seed/v1" ‖ Bytes32 identitySeed ‖ u64 series)`, so a restored
    identity finds it again and the identity key never reaches the ledger. In the full profile, a wallet's id the bank
    names, `wallet:` and 1 to 120 printable ASCII characters (`0x21`–`0x7E`). Never a ledger account number.
  - **Its leaves' chain states** (§ 6) are derived the same way, so a restored identity rebuilds every leaf key it
    owns: the account's leaf starts from `H("pp-bank/account-state/v1" ‖ Bytes32 identitySeed ‖ u64 series ‖ u64
    counter)`, `counter` 0 at `open` and one more at each `move`; a hold's from the payer's
    `H("pp-bank/hold-state/v1" ‖ Bytes32 identitySeed ‖ u64 series ‖ LenUtf8 key)`, `key` the hold's idempotency
    key, which its entry carries (§ 4). A hold's state is never the account's own: the payee learns it.
  - **A bank on the ledger** is the ordinary ledger account that owns its series and its bond (§ 7).

## 2. Names (BA002)

- **Call domains:** `pp-bank:<call>` (`pp-bank:transfer`, `pp-bank:hold`, …), version `u8 1`. Product-neutral, as the
  cards' `pp-card:`; the relay's `pp-browser:` names stay what they are (frozen signed bytes).
- **The receipt's statement domain:** `pp-bank:balance` (§ 5): the `domain` inside the ledger's signed statement, not
  a signing domain of the bank's own.
- **Amp:** `/pp/rpc/bank/1.0.0`, as `/pp/rpc/relay/1.0.0` and the other `rpc` protocols: UTF-8 JSON, one object per Amp
  message, one channel per call; `watch` keeps its channel open.
- **HTTPS:** `POST <base>/<call>`, the same JSON objects.
- **The series' statement domain** is `pp-bank:balance` too: the `domain` the owner's authorizations name
  (`pp-ledger:leaf-debit`, WIRE_SCHEMA § Owned leaves), so an authorization counts at this bank's series only.
- **A call that lowers a leaf** (`transfer`, `hold`, `capture`, `release`, `refund`, `settle`, `withdraw`, the move to
  a fresh state) carries the owner's authorization, carried as WIRE_SCHEMA has it, with its purpose: a **credit
  purpose** naming the payee's raw Account ID, or a hold's payer, payee and expiry, with `credited` and a nonce the app
  picks; or for `withdraw` the **payout purpose** naming the vault, the amount and the destination. `decrease` less
  `credited` (or less the payout's amount) is the bank's fee, which `describe` states.
- **`deposit_ref`** takes a `refNonce` the caller picks (32 random bytes, one per call); the deposit's reference is
  `H("pp-ledger/deposit-ref/v1" ‖ Bytes32 rawAccountId ‖ Bytes32 refNonce)`. The answer names the nonce its reference
  opens with, an older one at the account's cap of open references (CALLS `deposit_ref`).
- **A payment note** (BA017), which the payer's app sends the payee, not signed: `{ "series", "auth_id", "credited",
  "nonce" }`, the series account number and the authorization's id (base64url), the amount the payee gains, and the
  nonce (base64url); and, when the payer says, `"payer"`, its Account ID, where a refund goes (CALLS `refund`). The
  payee's app finds `0x01 ‖ auth_id` with that amount in its leaf's credit list (§ 6).

## 3. Periods (BA006)

A bank's periods are its **series'** (programs § 9.2): the period, the deadline after it and the grace after
that are series terms, fixed when the series is created. The series holds them in slots; the bank chooses them in
seconds and converts each with `⌈s / slotDuration⌉`. A later change of the network's defaults
applies to new series only, so a running bank's deadlines never move.

- **Period `p`** covers the series' `p`-th period (default one day: 12,343 slots on a network with 7 s slots).
- **Its commitment** may be written once the period has ended, until its **deadline** (default 6 hours after). A series
  commits in order.
- **Late, within a grace** (PG024): after the deadline, up to deadline + `grace` (default 72 hours), the commitment is
  still accepted when the call pays the series' late fee (`lateFee`, default 1 % of the bond's `held` a day late,
  counted as PG024 says). The fee goes to the network's fee account, not out of the bond. Past deadline + `grace` the
  series can never commit again, and the missed commitment is a fault anyone proves (programs PG012), read lazily at
  the finalized slot: slashable at deadline + `grace` + the finality lag.
- **`pp-bank` commits as soon as it can,** a late period too, sending an `amount` with a margin over the fee (the fee
  depends on the slot that includes the call; the rest comes back). It pays from the bank's own ledger account: a late
  fee never touches the vault or the bond.
- **Every period counts,** an empty one too.
- **A final commitment** (`final`, PG025) ends the series: no period is due after it. A bank closes, or rotates its
  keys (§ 7), with one.
- **A series' standing** is read, never stored (programs § 9.2): `current` before the next period's deadline, `late`
  in the grace, `missed` after it, `closed` after a final commitment. A client reads it at the later of the tip
  block's slot and the slot its own clock is in, so an old tip cannot show a series that has since passed its
  deadline as `current`. The clock decides only what the client shows: a slash reads `missed` at the finalized slot.
  What a client does about each is [DESIGN § 6.6](../../programs/bank/DESIGN.md#66-a-late-bank) (BA015).


## 4. The journal entry (BA005)

An entry's body, in this order:

```
u64 seq ‖ Bytes32 prev_hash ‖ u8 kind ‖ u32 leg_count ‖ leg_hash × leg_count ‖ LenUtf8 key ‖ LenUtf8 reference
  ‖ i64 time_ms
leg = LenBytes leaf_key ‖ i64 delta ‖ u64 amount_after ‖ u64 debited_after ‖ Bytes32 last_auth
leg_hash = H("pp-bank/leg/v1" ‖ leg)
```

- `seq` counts from 1, one journal for the bank; `prev_hash` is the previous entry's hash (32 zero bytes before the
  first).
- `kind`: 1 `deposit`, 2 `transfer`, 3 `hold`, 4 `capture`, 5 `release`, 6 `refund`, 7 `settle`, 8 `withdraw`,
  9 `payout_paid`, 10 `payout_refused`, 11 `payout_redirected`, 12 `return_excess`, 13 `move`.
- **A leg per leaf the entry changes,** at most 16: an account's own leaf or a hold's (§ 6), by its key in the entry's
  period. `delta` is the change in its amount; `amount_after`, `debited_after` and `last_auth` are the leaf's after the
  entry, as its leaf statement names them (§ 5). A debit's leg carries the authorization it applied as `last_auth`; a
  credit's leaves `last_auth` as it was. The bank's fee is a leg on the bank's own leaf. The payout entries (9–11)
  change no leaf and have no legs.
- **The body carries each leg's hash, not the leg:** a leaf key is salted (§ 6), so the other side of a payment learns
  neither the leaf nor its amount, and can't guess them. Each account is given its own legs.
- `key` is the caller's idempotency key (BA004), at most 128 bytes; `reference`, at most 256, is the hold's reference,
  the promise's id, the deposit's number in the vault, the payout's number, or empty.
- **The entry's hash:** `entry_hash = H("pp-bank/entry/v1" ‖ body)`. The journal's head is the last entry's hash.

## 5. The receipt (BA004)

A receipt is what one account is given for one entry: the entry's body, its own legs, and for each a **leaf
statement** (pp-ledger's, WIRE_SCHEMA § Shared formats) signed by one of the bank's **receipt keys**, the keys its bond
answers for (§ 7):

```
"pp-ledger:statement" ‖ 00 ‖ u8 1 ‖ LenUtf8 "pp-bank:balance" ‖ u64 sequence ‖ Bytes32 contentHash ‖ ext area
sequence    = seq · 16 + i            (i: the leg's index in the entry)
contentHash = H("pp-ledger/leaf-statement/v1" ‖ LenBytes leaf_key ‖ u64 amount_after ‖ u64 debited_after
                ‖ Bytes32 last_auth ‖ Bytes32 entry_hash)
```

- **One statement per leg,** so a transfer is two signatures, three with a fee (the payer's leaf, the payee's, the
  bank's own). Each says only "this leaf, in the period this statement falls in, holds this amount, has been lowered by
  this much in all, and applied this authorization last, after this entry".
- **A debit's statement names its authorization** (`last_auth`, pp-ledger PG040): it is the proof the vault takes to
  pay a withdrawal, and a `credited` challenge's proof the debit was applied.
- **A hold's payee's receipt carries the hold's chain state,** which the payer picked (§ 1): the payee owns the hold's
  leaf too (§ 6). An account's own state is never sent: the account derives it.
- **The customer checks** the signature; that each of its legs hashes to the body's `leg_hash` at index `i`; that
  `entry_hash` is the body's hash; and that `contentHash` rebuilds from its leaf key and its leg. For a debit it signed,
  `last_auth` is that authorization's id and `debited_after` its `prevDebited + decrease`.
- **The receipt keys sign nothing else in the series' domain.** Every statement a bond key signs in that domain can
  be opened as an `included` challenge (§ 8), and the period's tree has a leaf only for these leg statements (§ 6):
  any other would have none to answer it with.

## 6. The period's tree

Each period's commitment is one **sum tree** in pp-ledger's format (PG027), holding every leaf open at the period's
end, a zero one too, and a leaf for each receipt statement of the period (PG019), at most 30 levels deep (PG042):

| Leaf | `key` | `contentHash` | `amount` |
|---|---|---|---|
| An account's (small profile) | `0x02 ‖ H("pp-ledger/claim-leaf/v1" ‖ salt ‖ raw Account ID)`, a claimable leaf | the owned leaf's (below) | its available money |
| A hold's (small profile) | `0x03 ‖ H("pp-ledger/hold-leaf/v1" ‖ salt ‖ payer ‖ payee ‖ u64 expirySlot)`, raw Account IDs | the owned leaf's (below) | the amount held |
| A wallet's (full profile) | `0x80 ‖ H("pp-bank/wallet-leaf/v1" ‖ salt ‖ LenUtf8 wallet_id)`, a service's own leaf | the `entry_hash` of its last entry | its balance |
| A receipt statement's | `0x01 ‖ H("pp-ledger/statement-leaf/v1" ‖ LenUtf8 "pp-bank:balance" ‖ u64 sequence)`, the ledger's statement key | the statement's `contentHash` (§ 5) | none (0) |

- **Statement leaves are the period's own:** one for each `pp-bank:balance` statement whose `sequence` (`seq · 16 +
  i`, § 5) is past the commitment before's `lastSequence` (from the first statement, for the first period) and at most
  this one's, the period the ledger finds for it; never carried forward. A statement past a final commitment's
  `lastSequence` has no leaf and counts in the final period (§ 7), so the bank signs none after its final commitment.
  They hold nothing, so the total is the balance leaves' alone, and no claim takes one (only a claimable leaf or a
  hold's is claimed). They are what an `included` challenge is answered by (§ 8): the statement's leaf and its path to
  the period's root. A period's tree so holds its open leaves and its legs (two or three an entry for most, 16 at
  most); at 30 levels that is about a billion between them.

- **An owned leaf's `contentHash`** is pp-ledger's (WIRE_SCHEMA § Owned leaves):
  `H("pp-ledger/owned-leaf/v1" ‖ u64 debited ‖ Bytes32 lastAuth ‖ u64 creditedBefore ‖ Bytes32 creditsRoot ‖
  Bytes32 content)`, `content` the `entry_hash` of the leaf's last entry up to the period's end (32 zero bytes if none).
- **Its credit list** is every credit it took in the period, by id: `0x01 ‖` the authorization's id for a payment, a
  hold's funding, a capture, a release, a refund, a `settle`, a move, or the fee a debit pays the bank's own leaf;
  `0x02 ‖ H("pp-ledger/deposit-id/v1" ‖ u64 vault ‖ u64 number)` for a deposit. `0x80`–`0xFF` are unused by a small
  bank. `creditedBefore` is the leaf's `amount + debited` before them.
- **Salts come from a chain of states** (PG036, PG041): the account names its leaf's state in `open`, for the period it
  opens in, and a fresh one in `move`; the payer names a hold's in `hold`; each derived (§ 1). The state in period
  *p* + 1 is `H("pp-ledger/salt-state/v1" ‖ state_p)`, and the leaf's salt in *p* is `H("pp-ledger/salt/v1" ‖
  state_p)`. Only the leaf's owners hold the state, so its leaves don't link across periods and no one else can find
  them. After a dispute that showed a state, the account's next signed entry is a `move` to a leaf under a fresh one. A
  wallet's leaf keeps the bank's own per-period salt, `H("pp-bank/salt/v1" ‖ seed ‖ u64 p)`, as no one challenges it on
  the ledger.
- **The total** is the sum of the leaves: what the bank owes its customers.
- **The commitment** (the series' `commit`) is the tree's root, total and depth (`u8`), the last statement `sequence`
  it covers, `final`, and `deposits`: how many of the vault's deposits it has credited, at least every one final
  before its period starts (PG047). The ledger finds a statement's period from `lastSequence`: the oldest kept
  commitment whose last sequence is at or past the statement's.
- **An account's proof** (the `proof` call), for each of its leaves (its own, and the holds it is party to): the
  period's salt, the leaf's `amount`, `debited`, `lastAuth`, `creditedBefore`, `content`, its credit list's entries and
  its sum-tree path. The app rebuilds `creditsRoot` and the leaf, checks the path against the period's committed root,
  the sum rule and the floor, finds the credits it expects (its payment notes, its deposits), and says so only when
  something fails.

## 7. On the ledger: a series, a vault, a bond

A bank creates, from its own ledger account, three program accounts, in this order (PG045–PG047): its **series**, its
**vault**, then its **bond**, the stake last. Each names the others; each creation is refused unless the ones before it
are the bank's own and name it back, and the vault and the bond bind the series' terms by hash.

- **A series** numbering the bank's `pp-bank:balance` statements in one sequence across its receipt keys, naming its
  vault, its only cover (PG048), and its bond. A commitment is refused when its total exceeds the vault's `held` less
  every payout it still owes, so a bank that is short can't commit, and missing the deadline is then a fault.
- **A vault** holding the deposits, paid out only as payouts its owners signed or returns to their senders (§ 9.6 of
  pp-ledger's PROGRAMS), its terms as § 10 gives them.
- **A bond,** answering for that series and the bank's receipt keys, slashed on all three faults (equivocation, a
  missed commitment, an unanswered challenge), its rest paid into **distributions** over the last good commitment,
  with its **check window**.

A bank's bond terms are:

| Term | A bank's value |
|---|---|
| keys | its receipt keys, raw ML-DSA-65, 1 to 8 |
| faults | all three (equivocation, missed, unanswered) |
| `proverShare` | § 10 |
| `payTo` | none (0): the rest of a slash goes into distributions, to the customers |
| `checkWindow`, `releaseDelaySlots`, `rentPeriods` | § 10 |
| `vault` | its vault |
| `seriesTerms` | the hash of its series' terms, checked on every read |
| `timelyPeriods` | how many periods it counts timely challenges for: at least ⌊(deadline + grace + check window + answer window) / period⌋ + 1, at most 2²⁰ (§ 10) |

- **Nothing slashed goes back to the bank** (PG029): the bond's and the vault's `onEnd` is the recycle account, and
  what a slash can't pay its customers (no good commitment, rounding, unclaimed shares) is recycled.
- **The client counts a bank as bonded and reserved** (BA010, BA016) only when these hold: the series, vault and bond
  name each other and have the bank's account as owner; the bond is open, holds the keys that sign its receipts, slashes
  all three faults and has no `payTo`; and each of the three has its rent paid at least 14 days ahead, counted from
  the later of the tip block's slot and the slot the client's own clock is in, as a series' standing is read (§ 3).
  Otherwise it is a bank without a bond, trusted only by the person's choice.
- **How a client reads them.** Through a read it checks itself, never a ledger node's word: block 0 against the
  genesis hash it pinned, the authority trail to a signed tip, the blocks under that tip, each account's proof in
  the state root of the checked tip's block or of one a few blocks under it, and the account's attachment, where a
  program keeps its state, held to the hash its proof commits
  ([WIRE_SCHEMA § Account proofs](https://github.com/people-post/pp-ledger/blob/main/docs/contracts/WIRE_SCHEMA.md#account-proofs)).
  - **An account that is gone is proven gone** the same way: an ended account's leaf is no longer in the state root.
    So "the bond has ended" is checked, not a node's word. An id is free again once its account ends, so an account
    found at a series', vault's or bond's id is the bank's only while its terms are the ones the client checked: the
    client keeps their hash.
  - **A deposit or a payout is the vault's own record,** read the same way from the vault's attachment: its
    `deposits` and `payouts` rings
    ([WIRE_SCHEMA § The vault](https://github.com/people-post/pp-ledger/blob/main/docs/contracts/WIRE_SCHEMA.md#the-vault)).
    A ring keeps only its last `depositsKept` or `payoutsKept` records. No list of transfers shows either.
  - **Checked is not final.** The tip a read is checked under is mostly not final, and what it shows can still be
    dropped by a rewind above the final block. A client that acts for money on a commitment or a vault record (a
    challenge, a claim that something is committed) acts only once the block that recorded it is final. How a client
    knows that is not settled here: it is part of the client's open item (BA013).
  - **What stays a node's choice** is which signed tip it shows. So a client compares the tip block's slot start
    with its own clock and bounds how old a state it takes. The bound is the client's.
- **`pp-bank` keeps every window's rent paid, and a lead beyond it:** each commitment must pay the series', vault's and
  bond's rent through the next period's grace, the finality lag and the check window (PG046); `pp-bank` keeps each paid
  30 days ahead, so an operator who disappears leaves its customers weeks to slash the missed bank, not two days (DESIGN
  § 6.6). Days ahead are read as PG046 reads "paid through": a lower bound from the rent each account holds above
  `held`, renewals coming at least `renewalSeconds` apart, so every client computes the same number.

Series, vault and bond terms are fixed at creation, so the receipt keys are fixed for a bond's life. A bank that rotates
a key creates a new series, vault and bond, makes a **final commitment** on the old series (PG025), and its customers
withdraw from the old vault and deposit into the new. Once the final commitment has stood the release delay and the
check window with no challenge open, anyone closes the old vault: a drain over the final commitment that keeps every
owed payout and every deposit that commitment didn't count, for `pay` and `refund` to pay out, and puts only what is
free after that into distributions over it. Then the bond can be released (PG047). A receipt signed after the old
series' final `lastSequence` counts in its final period, so it can still be challenged there. Closing a bank is the same
without the new series.

## 8. Faults, challenges and claims

All are the generic programs' (pp-ledger's PROGRAMS § 9.3–9.6); the bank adds only what it signs and commits:

| What | Who | The ledger checks |
|---|---|---|
| **Equivocation** | anyone with two receipts, or a leaf | two `pp-bank:balance` statements by one receipt key, one `sequence`, different `contentHash`; or two naming one leaf, the later with the lower `debited`; or a leaf breaking the sum rule, or a later leaf of a chain below the earlier's `debited` or floor |
| **Missed commitment** | anyone | the series' next deadline + `grace` has passed with no commitment (lazily, at the finalized slot) |
| **A balance left out or lowered** | the leaf's owner, through the bond's `challenge` (kind `holds`), with a deposit | the statement and its preimage; optionally a later **target** period, with the statement's chain state and the owner's ids |
| **A credit left out** | the payee with its consent, or its delegate (kind `credited`) | the payer's authorization with its credit purpose opened, the debit's statement (or the payer's committed leaf), and the payee's consent |
| **A receipt left out** | the receipt's holder (kind `included`) | the statement; answered by its statement leaf (§ 6) and path |
| **A deposit left out** | the deposit's owner with its consent, or its delegate (kind `deposit`) | the vault's record and its reference's opening; refused when the commitment that first counts it is the ring's oldest past period 0 |
| **Answer** | the bank | for `holds`, the leaf in the statement's or the target's tree with its path, passing the owner's test (`debited` and `amount + debited` at least the statement's, or an owner's authorization for the drop; the sum rule and the floor); for a credit or a deposit, the payee's leaf with its path and the credit's path in its list. The challenge ends, its deposit goes to whoever answered |
| **Unanswered** | anyone, `slash` | the network's answer window (72 hours) passed with no answer; the prover's share to the challenge's opener |
| **A share** | each owner, `claim` | its leaf in the last good commitment, `⌊pot × amount / total⌋`; an account's leaf by its key, a hold's by its payee, or its payer after expiry. Paid once per leaf, by its index |

- **A timely challenge** is opened within the check window of the commitment it holds the bank to. Only timely ones
  move the last good commitment back and hold payouts; a late one slashes and pays its opener the prover's share, and
  nothing more (PG044).
- **The settlement** waits until every kept commitment has stood the check window and every timely challenge is
  answered or slashed for; between the slash and it the vault moves nothing. It then drains the vault: payouts the last
  good commitment covers are paid, later deposits refunded, the rest into distributions with the bond's.
- **Only an Account ID can claim.** A wallet's leaf, which has no key, is never claimable (the full profile's anchors
  and bond are optional, BA006, and an institution's wallets are covered by its own agreement and auditors).
- **A large slash** over a tree deeper than a shard (2²⁰ leaves) is split into one distribution per non-empty subtree.
- **A statement past the newest commitment** can't be challenged yet (after a final commitment, it counts in the final
  period), and one older than the series keeps (*K* commitments) can't be challenged at all: a customer, or its
  watcher, checks its proof each period (§ 6). Once opened, a challenge copies its commitment and the one before it
  (PG026).
- **A challenge's deposit** is at least the network's minimum and pays the challenge's rent for its answer window.

## 9. What pp-ledger adds

All accepted by Hongwei and built in pp-ledger's programs (pg1–pg7); switching them on per network is pp-ledger's pg8.
Exact bytes and tags are in pp-ledger's WIRE_SCHEMA. What a bank rests on:

- **PG018–PG020:** a commitment's `lastSequence`, the ledger's leaf kinds, a statement that names a leaf.
- **PG048:** a vault is a series' only cover; PG021's pledges are superseded (pp-ledger #239).
- **PG024–PG026:** a late commitment within a grace for a fee, a final commitment before a release, one answer window
  for every challenge.
- **PG029:** nothing slashed goes back to the owner.
- **PG033–PG036, PG041:** no leaf lowered without its owner (`debited`, `lastAuth`, the authorization), the hold leaf,
  a balance held to in every later period by a chain of states that only its owner reveals.
- **PG035, PG037, PG047:** the vault: deposits by reference, payouts after the check window, no cap per period, made
  between the series and the bond, the deposits a commitment credits.
- **PG038, PG044:** a slash settles on the last good commitment; lost credits found late are not paid.
- **PG039, PG040:** each owned leaf lists its credits; a debit statement names its authorization; the payee's consent
  and its delegation.
- **PG042, PG045, PG046:** a slash can't be made to fail, a bond answers only for its owner's series and binds its
  terms, and the series lives through every window.

## 10. Parameters

The bank's defaults for its series, vault and bond terms (each fixed when they are created; times in seconds here,
held in slots by the series, § 3):

| Term | Default |
|---|---|
| Period | 86,400 s (one day) |
| Deadline after a period | 21,600 s (6 hours) |
| `grace` after a deadline | 259,200 s (72 hours) |
| `lateFee` | 100 parts in 10 000 (1 % of the bond's `held`) a day late, the network's least |
| Commitments kept, *K* | 30 (the network's maximum; every challenge falls within them) |
| Check window | 172,800 s (2 days) |
| Prover's share of a slash | 10 % (the network's maximum) |
| Release delay | 604,800 s (7 days) after the final commitment, the network's least |
| A distribution's rent | enough for a 90-day claim window |
| Deposit records, payouts kept | 16,384 and 4,096 (about 1.3 MB of the vault's storage, paid as rent) |
| `timelyPeriods` | 16 (at least 9 with these terms: ⌊198 h / 24 h⌋ + 1) |
| Rent lead | 30 days ahead for the series, vault and bond; a client counts a bank as reserved only at 14 or more |
| Least deposit | the network's least |

The challenge's minimum deposit and its answer window (72 hours) are the network's. With these, a bank that stops is
slashable about 96 hours after its deadline (deadline + 72 h grace + a day's finality lag), and a withdrawal is paid
once its period is committed and the check window has passed: with no challenge open, 2 to 3 days after it is made, 3¼
at most if the bank commits at its deadline.

## 11. Vectors

[`vectors/bank_vectors.json`](../../vectors/bank_vectors.json), written by pp-bank's contract tests
(`PP_WRITE_BANK_VECTORS`), every case in one of pp-ledger's shared formats made by pp-ledger's code: an account's key
seed, Account ID and chain states (an account's, a hold's); legs and entries with their hashes (a transfer with a fee, a
payout entry); each leg's leaf statement, signed by a receipt key; an authorization; leaf keys (an account's, a hold's,
a wallet's) and the salt chain; an owned leaf with its credit list (a payment and a deposit); an empty tree and a padded
one with each leaf's proof; a payment note, without and with its payer; a deposit reference; the credit and payout
purposes; and inputs a reader refuses.
