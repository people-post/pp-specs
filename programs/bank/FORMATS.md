# Bank — formats (proposed)

**Status:** Proposed (2026-12-11; reworked 2026-12-13 onto pp-ledger's
[programs](https://github.com/people-post/pp-ledger/blob/main/projects/programs/DESIGN.md), PG001–PG017), for BA002's
names, BA006's period and BA012. On the ledger a bank uses only the generic programs (series, bond, challenge,
distribution) and the ledger's two formats (signed statements, leaves); nothing on the ledger is the bank's own. Open
points for pp-ledger are in § 9. Once accepted, this becomes `contracts/bank` with vectors.

## 1. Conventions

- **Encoding** (the same widths as the relay protocol's strings,
  [contracts/relay PROTOCOL](../../contracts/relay/PROTOCOL.md)):
  - `u8`, `u32`, `u64`: unsigned, big-endian; `i64`: two's complement, big-endian.
  - `LenBytes(b)`: `u64` big-endian byte length of `b`, then `b`.
  - `LenUtf8(s)`: `LenBytes` of the UTF-8 bytes of `s` exactly as given (no terminator, no normalization; the length
    counts bytes, not characters).
  - `Bytes32`: 32 raw bytes, no length.
- **Hash:** `H(x) = SHA-256(x)`, with a tag first: `H("pp-bank/<name>/v1" ‖ …)`, as the ledger's own hashes. The trees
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
- **The receipt's statement domain:** `pp-bank:entry` (§ 5): the `domain` inside the ledger's signed statement, not a
  signing domain of the bank's own.
- **Amp:** `/pp/rpc/bank/1.0.0`, as `/pp/rpc/relay/1.0.0` and the other `rpc` protocols: UTF-8 JSON, one object per Amp
  message, one channel per call; `watch` keeps its channel open.
- **HTTPS:** `POST <base>/<call>`, the same JSON objects.

## 3. Periods (BA006)

A bank's periods are its **series'** (programs § 9.2): the period and the deadline after it are series terms, in seconds
(converted with `⌈s / slotDuration⌉`), fixed when the series is created. A later change of the network's defaults
applies to new series only, so a running bank's deadlines never move.

- **Period `p`** covers the series' `p`-th period (default one day: 12,343 slots on a network with 7 s slots).
- **Its commitment** may be written once the period has ended, until its **deadline** (default 6 hours after). A series
  commits in order; past a deadline it can never commit again, and the missed commitment is a fault anyone proves
  (programs PG012), read lazily at the finalized height.
- **Every period counts,** an empty one too.

## 4. The journal entry (BA005)

An entry's body, in this order:

```
u64 seq ‖ Bytes32 prev_hash ‖ u8 kind ‖ u32 leg_count ‖ legs ‖ LenUtf8 key ‖ LenUtf8 reference ‖ i64 time_ms
leg = LenUtf8 account_id ‖ i64 delta ‖ u64 balance_after
```

- **`seq` carries its period:** `seq = (p << 32) | n`, `n` counting from 1 in each period `p`. It is also the receipt
  statement's `sequence` (§ 5), so the period an entry belongs to is in what the bank signed (§ 9, O1).
- `prev_hash` is the previous entry's hash (32 zero bytes before the first), across periods.
- `kind`: 1 `deposit_recent`, 2 `deposit_final`, 3 `transfer`, 4 `hold`, 5 `capture`, 6 `release`, 7 `refund`,
  8 `settle`, 9 `withdraw_pending`, 10 `withdraw_sent`, 11 `withdraw_final`, 12 `withdraw_failed`, 13 `return_excess`.
- A leg per account the entry touches: `delta` is the change in what the bank owes it, and `balance_after` is what it
  owes it after the entry (available + held + unfinal: everything credited). A hold moves nothing between accounts: one
  leg, delta 0. At most 16 legs and 8,192 bytes of body (the bank's own limits; the ledger sees only the hash).
- `key` is the caller's idempotency key (BA004); `reference` is the hold's reference, the promise's id, the ledger
  transaction's id, or empty.
- **The entry's hash:** `entry_hash = H("pp-bank/entry/v1" ‖ body)`. The journal's head is the last entry's hash.

## 5. The receipt (BA004)

A receipt is the entry's body and a **signed statement** in the ledger's format (programs PG009), given to every account
with a leg in the entry:

```
"pp-ledger:statement" ‖ 00 ‖ u8 1 ‖ LenUtf8 "pp-bank:entry" ‖ u64 seq ‖ Bytes32 entry_hash ‖ ext area
```

signed by one of the bank's **receipt keys**, the keys its bond answers for (§ 7). The customer checks the signature,
that `entry_hash` is the body's hash, and the body's legs. Because the statement is the ledger's format, the ledger
checks two receipt faults with no knowledge of what a bank is:

- **Two receipts for one entry** (the same key and `seq`, different `entry_hash`) are equivocation: the bond is
  slashed on them alone.
- **A receipt left out of the books** is a challenge (§ 8): the bank must show the entry's leaf in its period's tree.

## 6. The period's tree

Each period's commitment is one **sum tree** in the ledger's leaf format (programs PG009: a leaf is `key`,
`contentHash` and an optional `amount`; leaves sorted by key; the ledger's hashing and tags). It holds two kinds of
leaves:

| Leaf | `key` | `contentHash` | `amount` |
|---|---|---|---|
| **An entry**, one per entry of the period | the ledger's leaf key for the receipt's statement (§ 9, O2) | `entry_hash` | none (0) |
| **A balance**, one per account open at the period's end, a zero balance too | small profile: `H(tag ‖ salt ‖ raw Account ID)`, the ledger's claimable leaf (PG017); full profile: `H("pp-bank/wallet-leaf/v1" ‖ salt ‖ LenUtf8 wallet_id)` | the `entry_hash` of the account's last entry up to the period's end (32 zero bytes if none) | the account's `balance_after` there |

- **The salt changes every period:** at `open` the bank gives the account a 32-byte random **seed**, and the period's
  salt is `H("pp-bank/salt/v1" ‖ seed ‖ u64 p)`. Only the account holds its seed, so its leaves don't link across
  periods, and no one else can find them.
- **The total** is the sum of the balance leaves: what the bank owes its customers. Entry leaves add nothing.
- **The commitment** (programs `commit`) is the tree's root, total and depth (`u8`).
- **An account's proof** (the `proof` call): its salt for the period, its leaf and its sum-tree path. The app checks the
  path against the period's committed root, and says so only when it fails.
- **Sizes:** a period's tree has as many leaves as open accounts plus the period's entries, so a busy period deepens it
  by a level or two; the cost shows only if the bond is slashed (more distribution shards, programs § 9.5).

## 7. On the ledger: a series, a bond

A bank creates, from its own ledger account, two program accounts (programs § 9.2, § 9.3):

- **A series,** owner the bank's account, with **cover**: the reserve accounts whose native balance must cover each
  commitment's total, and a ratio to the bond's `held`. A commitment the reserve or the ratio doesn't cover is refused
  when written (PG012), so a bank that is short can't commit, and missing the deadline is then a fault. The cover check
  holds at each commitment's block, not continuously: between commitments, the bond and the ratio bound the bank.
- **A bond,** answering for that series and the bank's receipt keys, slashed on all three faults (equivocation, a
  missed commitment, an unanswered challenge), its rest paid into **distributions** over the last good commitment.

Series and bond terms are fixed at creation. So the receipt keys and the reserve accounts are fixed for a bond's life:
a bank that rotates a key or changes its reserve accounts creates a new series and bond, and releases the old ones once
their release delay has passed with nothing open.

## 8. Faults, challenges and claims

All are the generic programs' (programs § 9.3–9.5); the bank adds only what it signs and commits:

| What | Who | The ledger checks |
|---|---|---|
| **Equivocation** | anyone with two receipts | two `pp-bank:entry` statements by one receipt key, one `seq`, different `entry_hash` |
| **Missed commitment** | anyone | the series' next deadline has passed (lazily, at the finalized height) |
| **A receipt left out** | its holder, through the bond's `challenge`, with the network's minimum deposit | the receipt's statement, and the period it names (§ 9, O1) |
| **Answer** | the bank | the entry leaf's sum-tree path to that period's root: the challenge ends, the deposit goes to the bank |
| **Unanswered** | anyone, `slash` | the challenge's deadline passed: the prover's share to the caller, the rest into distributions, the deposit back to the challenger |
| **A share** | each customer, `claim` | its balance leaf in the last good commitment: from a ledger account whose key signed (about 4.3 KB), or carrying the key, a destination and a signature (about 9.5 KB). Paid once per leaf, by its index |

- **Only an Account ID can claim.** A balance leaf binds the raw Account ID (PG017); a `wallet:` leaf, which has no
  key, is never claimable (the full profile's anchors and bond are optional, BA006, and an institution's wallets are
  covered by its own agreement and auditors). Entry leaves have no amount, so they pay nothing.
- **A large slash** over a tree deeper than a shard (2²⁰ leaves) is split into one distribution per non-empty subtree
  (programs § 9.5).
- **A balance left out** is not a ledger fault: see § 9, O3.

## 9. Open for pp-ledger

- **O1, the challenge's period.** A challenge names the period its statement belongs to (programs § 9.4). If the
  challenger names the wrong one, an honest bank can't answer and is slashed. Here the period is in the statement:
  `seq = (p << 32) | n` (§ 4). Proposed: the series' terms can say that a statement's period is its `sequence >> 32`,
  and `challenge` then takes the period from the statement, not from the challenger. (Or the commitment carries the
  last `sequence` it covers; pp-ledger's choice.)
- **O2, a statement's leaf key.** The key of the leaf a challenge's answer must reach (the entry leaves, § 6) is the
  ledger's to fix, from the statement (say `H(tag ‖ LenUtf8 domain ‖ u64 sequence)`), with the WIRE_SCHEMA.
- **O3, a balance left out.** The old design let a customer challenge a balance the bank left out of a period, using a
  receipt's `balance_after`. The ledger now sees only a statement's hash, never its body, so it can't turn a receipt
  into a balance leaf. As drafted, a balance left out or misstated shows in the customer's own proof check (§ 6), and
  the balance leaf's `contentHash` names the entry that set it, which an auditor can follow; it is not slashable. A
  slashable form would need a generic program change (a challenge whose statement names a leaf's key and amount).
  Hongwei's call whether that's needed before mainnet.
- **O4, cover accounts.** pp-ledger's review of the earlier draft asked that a reserve account co-sign its addition and
  back one bond only, so a bank can't borrow someone else's balance as cover. The series' cover terms need the same.

## 10. Parameters

The bank's defaults for its series and bond terms (each fixed when they are created):

| Term | Default |
|---|---|
| Period | 86,400 s (one day) |
| Deadline after a period | 21,600 s (6 hours) |
| Commitments kept, *K* | 30 (the network's maximum; every challenge falls within them) |
| Cover ratio | 10 (the most a bank may owe, as a multiple of its bond) |
| Prover's share of a slash | 10 % |
| Release delay | 604,800 s (7 days) after the last commitment |
| A distribution's rent | enough for a 90-day claim window |

The challenge's minimum deposit and its answer window are the network's (programs § 12).

## 11. Vectors (to come with `contracts/bank`)

An entry and its hash; a receipt's statement bytes; a period's tree (entry and balance leaves, an empty period) with an
account's proof; a period's salt from a seed; a balance leaf's key from a raw Account ID.
