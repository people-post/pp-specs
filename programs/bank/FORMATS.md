# Bank — formats

**Status:** Accepted (Hongwei, 2026-12-13; drafted 2026-12-11, reworked 2026-12-13 onto pp-ledger's
[programs](https://github.com/people-post/pp-ledger/blob/main/projects/programs/DESIGN.md), PG001–PG017), for BA002's
names, BA006's period and BA012. On the ledger a bank uses only the generic programs (series, bond, challenge,
distribution) and the ledger's two formats (signed statements, leaves); nothing on the ledger is the bank's own. The
amendments to pp-ledger it needs are in § 9 (accepted as PG018–PG021, and PG024–PG026 for a late commitment, a series'
end and a challenge's window). It becomes `contracts/bank` with vectors.

## 1. Conventions

- **Encoding** (the same widths as the relay protocol's strings,
  [contracts/relay PROTOCOL](../../contracts/relay/PROTOCOL.md)):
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
  - **An account at the bank** (a leg's `account_id`, § 4) is text: in the small profile its People Post Account ID:
    `account:` followed by the base64url (RFC 4648 § 5, no padding: 43 characters) of the BLAKE2b-256 of its raw
    ML-DSA-65 signing key (the 1,952 key bytes, not the typed blob;
    [contracts/sharing CARD](../../contracts/sharing/CARD.md)). Its **raw Account ID** is those 32 bytes, which is what
    a claimable leaf binds (§ 6). In the full profile, a wallet's id the bank names, `wallet:` and at most 120 ASCII
    characters. Never a ledger account number.
  - **A bank on the ledger** is the ordinary ledger account that owns its series and its bond (§ 7).

## 2. Names (BA002)

- **Call domains:** `pp-bank:<call>` (`pp-bank:transfer`, `pp-bank:hold`, …), version `u8 1`. Product-neutral, as the
  cards' `pp-card:`; the relay's `pp-browser:` names stay what they are (frozen signed bytes).
- **The receipt's statement domain:** `pp-bank:balance` (§ 5): the `domain` inside the ledger's signed statement, not
  a signing domain of the bank's own.
- **Amp:** `/pp/rpc/bank/1.0.0`, as `/pp/rpc/relay/1.0.0` and the other `rpc` protocols: UTF-8 JSON, one object per Amp
  message, one channel per call; `watch` keeps its channel open.
- **HTTPS:** `POST <base>/<call>`, the same JSON objects.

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
  depends on the slot that includes the call; the rest comes back). It pays from the bank's own ledger account, never
  a pledged reserve, so a late fee never lowers cover.
- **Every period counts,** an empty one too.
- **A final commitment** (`final`, PG025) ends the series: no period is due after it. A bank closes, or rotates its
  keys (§ 7), with one.
- **A series' standing** is read, never stored (programs § 9.2): `current` before the next period's deadline, `late`
  in the grace, `missed` after it, `closed` after a final commitment. A client shows what it reads at the tip; a slash
  reads `missed` at the finalized slot. What a client does about each is
  [DESIGN § 6.6](DESIGN.md#66-a-late-bank) (BA015).

## 4. The journal entry (BA005)

An entry's body, in this order:

```
u64 seq ‖ Bytes32 prev_hash ‖ u8 kind ‖ u32 leg_count ‖ leg_hash × leg_count ‖ LenUtf8 key ‖ LenUtf8 reference
  ‖ i64 time_ms
leg = LenUtf8 account_id ‖ i64 delta ‖ u64 balance_after
leg_hash = H("pp-bank/leg/v1" ‖ salt ‖ leg)
```

- `seq` counts from 1, one journal for the bank; `prev_hash` is the previous entry's hash (32 zero bytes before the
  first).
- `kind`: 1 `deposit_recent`, 2 `deposit_final`, 3 `transfer`, 4 `hold`, 5 `capture`, 6 `release`, 7 `refund`,
  8 `settle`, 9 `withdraw_pending`, 10 `withdraw_sent`, 11 `withdraw_final`, 12 `withdraw_failed`, 13 `return_excess`.
- A leg per account the entry touches, at most 16: `delta` is the change in what the bank owes it, and `balance_after`
  is what it owes it after the entry (available + held + unfinal: everything credited). A hold moves nothing between
  accounts: one leg, delta 0.
- **The body carries each leg's hash, not the leg:** salted with the account's period salt (§ 6), so the other side of
  a payment learns neither the account's balance nor anything it can guess one from. Each account is given its own leg.
- `key` is the caller's idempotency key (BA004); `reference` is the hold's reference, the promise's id, the ledger
  transaction's id, or empty.
- **The entry's hash:** `entry_hash = H("pp-bank/entry/v1" ‖ body)`. The journal's head is the last entry's hash.

## 5. The receipt (BA004)

A receipt is what one account is given for one entry: the entry's body, its own leg, and a **leaf statement** naming its
balance leaf (§ 6), a ledger statement (programs PG009) signed by one of the bank's **receipt keys**, the keys its bond
answers for (§ 7):

```
"pp-ledger:statement" ‖ 00 ‖ u8 1 ‖ LenUtf8 "pp-bank:balance" ‖ u64 sequence ‖ Bytes32 contentHash ‖ ext area
sequence    = seq · 16 + i            (i: the leg's index in the entry)
contentHash = H("pp-ledger/leaf-statement/v1" ‖ LenBytes leaf_key ‖ u64 balance_after ‖ Bytes32 entry_hash)
```

- **One statement per leg,** so a transfer is two signatures. Each says only "this account's leaf, in the period this
  statement falls in, holds this balance, after this entry".
- **The customer checks** the signature; that its leg hashes, with its salt, to the body's `leg_hash` at index `i`;
  that `entry_hash` is the body's hash; and that `contentHash` rebuilds from its leaf key, its `balance_after` and
  `entry_hash`.
- **The ledger checks two faults** in this, knowing nothing of banks:
  - **Equivocation:** two statements by one receipt key with one `sequence` and different `contentHash`.
  - **A balance left out** (a challenge, § 8): the bank must show the statement's leaf, with at least that amount, in
    the tree of the period the statement falls in, or a later statement in that period naming the same leaf.

## 6. The period's tree

Each period's commitment is one **sum tree** in the ledger's leaf format (programs PG009: a leaf is `key`,
`contentHash` and `amount`; leaves sorted by key; the ledger's hashing and tags), holding one **balance
leaf** per account open at the period's end, a zero balance too:

| | Small profile (an Account ID) | Full profile (a `wallet:` id) |
|---|---|---|
| `key` | `0x02 ‖ H("pp-ledger/claim-leaf/v1" ‖ salt ‖ raw Account ID)`, the ledger's claimable key (PG017, PG019) | `0x80 ‖ H("pp-bank/wallet-leaf/v1" ‖ salt ‖ LenUtf8 wallet_id)`, a service's own leaf (PG019) |
| `contentHash` | the `entry_hash` of the account's last entry up to the period's end (32 zero bytes if none) | the same |
| `amount` | the account's `balance_after` there | the same |

- **The salt changes every period:** at `open` the bank gives the account a 32-byte random **seed**, and period `p`'s
  salt is `H("pp-bank/salt/v1" ‖ seed ‖ u64 p)`. Only the account holds its seed, so its leaves don't link across
  periods, and no one else can find them. The same salt hides its legs (§ 4).
- **The total** is the sum of the leaves: what the bank owes its customers.
- **The commitment** (programs `commit`) is the tree's root, total and depth (`u8`), and the last statement `sequence`
  it covers. The ledger finds a statement's period from that: the first commitment whose last sequence is at or past
  the statement's.
- **An account's proof** (the `proof` call): its salt for the period, its leaf and its sum-tree path. The app checks the
  path against the period's committed root, and says so only when it fails.

## 7. On the ledger: a series, a bond

A bank creates, from its own ledger account, two program accounts (programs § 9.2, § 9.3):

- **A series,** owner the bank's account, numbering the bank's `pp-bank:balance` statements in one sequence across its
  receipt keys, with **cover**: the native balance of the accounts **pledged** to it (at most the network's
  `maxPledges`, 16 by default), and a whole-number ratio to the bond's `held` (`coverRatio`). An account pledges its
  balance to one program account at a time, by its own call (its consent), so no bank can count money that isn't
  pledged to it, and none can be counted twice. A deposit account (BA008) is not pledged: the bank moves deposits into
  its pledged reserve accounts before each commitment, so they count. A commitment the pledged balance or the ratio
  doesn't cover is refused when written (PG012), so a bank that is short can't commit, and missing the deadline is then
  a fault. The check holds at each commitment's block, not continuously: between commitments, the bond and the ratio
  bound the bank.
- **A bond,** answering for that series and the bank's receipt keys, slashed on all three faults (equivocation, a
  missed commitment, an unanswered challenge), its rest paid into **distributions** over the last good commitment.

The series and the bond name each other (programs § 9.3): the series' terms name the bond (so cover and the late fee
read its `held`), with its `period`, `deadline`, `grace` and `lateFee` (§ 10); the bond's name the series. A bank's
bond terms are:

| Term | A bank's value |
|---|---|
| keys | its receipt keys, raw ML-DSA-65, 1 to 8 |
| faults | all three (equivocation, missed, unanswered) |
| `proverShare` | § 10 |
| `payTo` | none (0): the rest of a slash goes into distributions, to the customers |
| `releaseDelaySlots`, `rentPeriods` | § 10 |

- **Nothing slashed goes back to the bank** (pp-ledger PG029, accepted 2026-12-14): the ledger refuses a bond whose `onEnd` isn't
  the recycle account, and sends to the recycle account whatever a slash can't pay its customers: the rest when there
  is no good commitment to distribute over (a fault before the bank's first commitment, an unanswered challenge of its
  first period, a total of 0), rounding, and unclaimed shares. `release` still pays the owner. A slash pays over the
  last good commitment, so money that came after it isn't covered, and before the first commitment nothing is; the
  bank still loses its whole bond.
- **The client counts a bank as bonded** (BA010) only when these hold: the bond is open, names the series the bank's
  `describe` gives, holds the keys that sign its receipts, slashes all three faults and has no `payTo`. Otherwise it
  is a bank without a bond, trusted only by the person's choice.
- **`pp-bank` funds the bond's rent above `held` at creation, and keeps it paid:** a program account whose rent
  lapses ends, and a bond's stake is then recycled.

Series and bond terms are fixed at creation, so the receipt keys are fixed for a bond's life. A bank that rotates a key
creates a new series and bond, makes a **final commitment** on the old series (PG025), and releases the old bond once
the release delay has passed since, with no challenge open. Its reserve accounts move their pledges to the new series.
A receipt signed after the old series' final `lastSequence` counts in its final period, so it can still be challenged
there. Closing a bank is the same without the new series: withdrawals first, then the final commitment, the delay,
`release`.

## 8. Faults, challenges and claims

All are the generic programs' (programs § 9.3–9.5); the bank adds only what it signs and commits:

| What | Who | The ledger checks |
|---|---|---|
| **Equivocation** | anyone with two receipts | two `pp-bank:balance` statements by one receipt key, one `sequence`, different `contentHash` |
| **Missed commitment** | anyone | the series' next deadline + `grace` has passed with no commitment (lazily, at the finalized slot) |
| **A balance left out** | the receipt's holder, through the bond's `challenge` (kind `holds`), the deposit as the call's amount | the statement, and the preimage of its `contentHash` (leaf key, amount, `entry_hash`); its period is the ledger's to find (§ 6) |
| **Answer** | the bank | that leaf, with at least that amount, and its sum-tree path to the period's root; or a later statement in the same period naming the same leaf key. The challenge ends, its deposit goes to whoever answered |
| **Unanswered** | anyone, `slash` | the network's answer window (72 hours, PG026) passed with no answer; a late answer is refused: the prover's share to the caller, the rest into distributions (§ 7 when there are none), the deposit back to the challenger |
| **A share** | each customer, `claim` | its balance leaf in the last good commitment, `⌊pot × amount / total⌋`: from a ledger account whose key signed and names that key (about 4.3 KB), or carrying the key, a destination and a `pp-ledger:claim` signature (about 9.5 KB). Paid once per leaf, by its index |

- **The answer "a later statement"** is the bank showing that another entry replaced the balance: the challenger can
  then challenge that statement, if it holds it, and so on to the period's last one.
- **Only an Account ID can claim.** A small-profile leaf binds the raw Account ID (PG017); a `wallet:` leaf, which has
  no key, is never claimable (the full profile's anchors and bond are optional, BA006, and an institution's wallets are
  covered by its own agreement and auditors).
- **A large slash** over a tree deeper than a shard (2²⁰ leaves) is split into one distribution per non-empty subtree
  (programs § 9.5).
- **A statement past the newest commitment** can't be challenged yet (after a final commitment, it counts in the final
  period), and one older than the series keeps (*K* commitments) can't be challenged at all: a customer checks its
  proof each period (§ 6). Once opened, a challenge copies its period's commitment and the one before it (PG026), so it
  is judged by them even if the series' ring moves on.
- **A challenge's deposit** is at least the network's minimum and pays the challenge's rent for its answer window.

## 9. What pp-ledger adds

Hongwei accepted these amendments to pp-ledger's programs on 2026-12-13; they are pp-ledger's PG018–PG021
(people-post/pp-ledger#212). Exact bytes and tags are fixed in pp-ledger's WIRE_SCHEMA with the code.

- **PG018, a commitment's last sequence:** the series' terms name the statements' `domain`, numbered in one sequence
  across the bond's keys; a commitment is root, total, depth and `lastSequence`, which never goes back; a statement's
  period is the oldest commitment in the series' ring whose `lastSequence` is at or past its sequence.
- **PG019, leaf keys by kind:** `0x01 ‖ H("pp-ledger/statement-leaf/v1" ‖ LenUtf8 domain ‖ u64 sequence)` a
  statement's leaf (a bank uses none), `0x02 ‖ H("pp-ledger/claim-leaf/v1" ‖ salt ‖ accountId)` a claimable leaf. A
  service's own leaves take `0x80`–`0xFF` (the ledger checks only their order and sum; never claimable): a bank's
  full-profile leaves are `0x80`. `0x03`–`0x7F` stay the ledger's.
- **PG020, the leaf statement:**
  `contentHash = H("pp-ledger/leaf-statement/v1" ‖ LenBytes key ‖ u64 amount ‖ Bytes32 other)`; a `holds` challenge
  carries the preimage, and is answered by leaf `key` with at least `amount` in the period's tree, or by a later
  statement in that period naming the same key. The ledger can't tell whether a later debit was asked
  for, and answering with it publishes it, signed; a bank's debits are asked for in calls the account signs (BA003).
- **PG021, pledges:** `pledgedTo` on an ordinary account, set by its own `pledge` only when empty and cleared by
  `unpledge`; a pledge to an ended account counts as none; a series' cover is the native balance of the accounts
  pledged to it, at most `maxPledges`.

Hongwei accepted three more on 2026-12-13, after an outage was seen to cost a whole bond; they are pp-ledger's
PG024–PG026 (people-post/pp-ledger#214), with PG012 amended:

- **PG024, a late commitment:** a series' terms state a `grace` after each deadline (the network allows 24 hours to 7
  days) and a `lateFee` in parts in 10 000 of the bond's `held` a day late (at least the network's 100). A commitment in
  the grace is accepted when the call's `amount` covers the fee; the rest is returned and `held` is untouched. Past
  deadline + `grace` the commitment is missed (PG012).
- **PG025, a final commitment:** `commit` carries `final`; nothing is due after it. A bond is released only after its
  series' final commitment and the release delay (at least the network's minimum, 7 days), with no challenge open.
- **PG026, a challenge's window:** one network answer window (72 hours) for every challenge, no late answer; a
  challenge copies its period's commitment and the one before it, and its deposit pays its rent for the window.

## 10. Parameters

The bank's defaults for its series and bond terms (each fixed when they are created; times in seconds here, held in
slots by the series, § 3):

| Term | Default |
|---|---|
| Period | 86,400 s (one day) |
| Deadline after a period | 21,600 s (6 hours) |
| `grace` after a deadline | 259,200 s (72 hours) |
| `lateFee` | 100 parts in 10 000 (1 % of the bond's `held`) a day late, the network's least |
| Commitments kept, *K* | 30 (the network's maximum; every challenge falls within them) |
| Cover ratio | 10 (the most a bank may owe, as a multiple of its bond) |
| Prover's share of a slash | 10 % |
| Release delay | 604,800 s (7 days) after the final commitment, the network's least |
| A distribution's rent | enough for a 90-day claim window |

The challenge's minimum deposit and its answer window (72 hours) are the network's (programs § 12). With these, a bank
that stops is slashable about 96 hours after its deadline (deadline + 72 h grace + a day's finality lag).

## 11. Vectors (to come with `contracts/bank`)

An entry and its hash, with its salted leg hashes; a leaf statement's bytes and `contentHash`; a period's tree (an empty
period, a padded one) with an account's proof; a period's salt from a seed; a balance leaf's key from a raw Account ID.
