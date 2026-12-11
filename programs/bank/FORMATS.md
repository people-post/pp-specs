# Bank — formats (proposed)

**Status:** Proposed (2026-12-11), for BA002's names, BA006's period and BA012. The ledger's side (§ 8, § 9) is
pp-ledger's to agree, with its LS004 and LS005. Once accepted, this becomes `contracts/bank` with vectors.

## 1. Conventions

- **Encoding** (the same widths as the relay protocol's strings,
  [contracts/relay PROTOCOL](../../contracts/relay/PROTOCOL.md)):
  - `u8`, `u32`, `u64`: unsigned, big-endian; `i64`: two's complement, big-endian.
  - `LenBytes(b)`: `u64` big-endian byte length of `b`, then `b`.
  - `LenUtf8(s)`: `LenBytes` of the UTF-8 bytes of `s` exactly as given (no terminator, no normalization; the length
    counts bytes, not characters).
  - `Bytes32`: 32 raw bytes, no length.
- **Hash:** `H(x) = SHA-256(x)`, with a tag first: `H("pp-bank/<name>/v1" ‖ …)`. SHA-256 because the ledger checks these
  trees and receipts itself in challenges (LS004), and SHA-256 is the ledger's hash throughout (pp-ledger WIRE_SCHEMA:
  block hashes, its account tree, its tags `pp-ledger/<name>/vN`). A tag names a hash, not a signature.
- **Signatures:** ML-DSA-65, typed as in the algorithm registry (`u8 1 ‖ bytes`), over signed bytes of the shared shape
  `domain ‖ 00 ‖ u8 version ‖ fields ‖ ext area`.
- **Two ids, in two namespaces.**
  - **An account at the bank** (a leg's `account_id`, § 4; a leaf's id, § 7) is text: in the small profile its People
    Post Account ID: `account:` followed by the base64url (RFC 4648 § 5, no padding: 43 characters) of the
    BLAKE2b-256 of its raw ML-DSA-65 signing key (the 1,952 key bytes, not the typed blob;
    [contracts/sharing CARD](../../contracts/sharing/CARD.md)). In the full profile, a wallet's id the bank names,
    `wallet:` and at most 120 ASCII characters. Never a ledger account number. The ledger only hashes it, except in a
    claim (§ 9), where it computes it from the claimer's key.
  - **A bank on the ledger** (`bank_id`) is the numeric ledger account (`u64`) that locked its bond.

## 2. Names (BA002)

- **Call domains:** `pp-bank:<call>` (`pp-bank:transfer`, `pp-bank:hold`, …), version `u8 1`. Product-neutral, as the
  cards' `pp-card:`; the relay's `pp-browser:` names stay what they are (frozen signed bytes).
- **The receipt's domain:** `pp-bank:receipt`, version `u8 1` (§ 5); **a share's claim:** `pp-bank:claim-share`,
  version `u8 1` (§ 9).
- **Amp:** `/pp/rpc/bank/1.0.0`, as `/pp/rpc/relay/1.0.0` and the other `rpc` protocols: UTF-8 JSON, one object per Amp
  message, one channel per call; `watch` keeps its channel open.
- **HTTPS:** `POST <base>/<call>`, the same JSON objects.

## 3. Periods (BA006)

The ledger's time is its slots (slot time, never a node's clock), and each network sets its slot length at genesis, so
a period is counted in slots, from seconds:

- **A bond fixes its terms when it is locked** (§ 8): the network's durations (§ 10, in seconds) are converted to
  slots as the ledger converts its other limits, `⌈seconds / slotDuration⌉`, and copied into the bond record with the
  ratio, the prover's share and the receipt caps. A later change of those parameters applies to new bonds only, so a
  running bond's deadlines never move, its slash is paid as agreed, and a receipt it signed never becomes too large to
  use as evidence.
- **Period `p`** covers slots `[p·L, (p+1)·L)`, `L` the bond's period in slots (default one day: 12,343 slots on a
  network with 7 s slots).
- **Its anchor** may be written from slot `(p+1)·L` (the period is over) until its **deadline**, slot `(p+1)·L + G`
  (`G` the bond's grace, default 6 hours). After the deadline the ledger refuses it, and "no anchor for `p`" becomes a
  proof (§ 9), read lazily against the finalized height (LS002).
- **Every period counts:** a bank's first period is the one after the period its bond was locked in; from there each is
  anchored, in order, an empty period too.

## 4. The journal entry (BA005)

An entry's body, in this order:

```
u64 seq ‖ Bytes32 prev_hash ‖ u8 kind ‖ u32 leg_count ‖ legs ‖ LenUtf8 key ‖ LenUtf8 reference ‖ i64 time_ms
leg = LenUtf8 account_id ‖ i64 delta ‖ u64 balance_after
```

- `seq` counts from 1; `prev_hash` is the previous entry's hash (32 zero bytes before the first).
- At most the bond's `max_receipt_legs` legs and `max_receipt_bytes` bytes of body (§ 8.1, fixed at the lock), since a
  whole body can ride in a challenge.
- `kind`: 1 `deposit_recent`, 2 `deposit_final`, 3 `transfer`, 4 `hold`, 5 `capture`, 6 `release`, 7 `refund`,
  8 `settle`, 9 `withdraw_pending`, 10 `withdraw_sent`, 11 `withdraw_final`, 12 `withdraw_failed`, 13 `return_excess`.
- A leg per account the entry touches: `delta` is the change in what the bank owes it, and `balance_after` is what it
  owes it after the entry (available + held + unfinal: everything credited). A hold moves nothing between accounts: one
  leg, delta 0.
- `key` is the caller's idempotency key (BA004); `reference` is the hold's reference, the promise's id, the ledger
  transaction's id, or empty.
- **The entry's hash:** `entry_hash = H("pp-bank/entry/v1" ‖ body)`. The journal's head is the last entry's hash.

## 5. The receipt (BA004)

A receipt is the entry's body, the bank id and the bank's signature, given to every account with a leg in the entry:

```
signed = "pp-bank:receipt" ‖ 00 ‖ u8 1 ‖ u64 bank_id ‖ LenBytes body ‖ ext area
```

It is signed with one of the bank's **receipt keys**, which its bond record lists (§ 8). A key is added when it starts
signing and stays listed while the bond exists, so a receipt signed before a rotation still checks.

## 6. The entries tree

Each anchor commits to the entries of its period: those after the previous anchor's `last_seq`, up to its own.

- Leaf `i` is the entry with `seq = prev_last_seq + 1 + i`: `H("pp-bank/entry-leaf/v1" ‖ entry_hash)`.
- Padded with `H("pp-bank/empty/v1")` to a power of two; a node is `H("pp-bank/entry-node/v1" ‖ left ‖ right)`.
- An empty period's root is `H("pp-bank/empty/v1")`.
- **A path** is the leaf's siblings, leaf level first; the index comes from the `seq`, so it is not sent.

## 7. The balances tree (a Merkle sum tree)

The tree holds one leaf per account open at the period's end, a zero balance included (a leaf shows nothing about
whether anyone holds money).

- **Each account has a salt:** 32 random bytes the bank chooses at `open` and gives only to that account (in `open`'s
  answer and in each `proof`).
- **A leaf's id:** `leaf_id = H("pp-bank/leaf-id/v1" ‖ salt ‖ LenUtf8 account_id ‖ u64 period)`. The period is in it, so
  leaves of one account can't be linked across periods by anyone without its salt.
- **A leaf:** value `v` = the account's `balance_after` at its last entry up to the period's `last_seq`, and hash
  `H("pp-bank/sum-leaf/v1" ‖ leaf_id ‖ u64 v)`. Leaves in ascending `leaf_id` order, padded to a power of two with the
  empty leaf (hash `H("pp-bank/sum-empty/v1")`, value 0).
- **A node:** value `lv + rv` (an overflow is refused), hash `H("pp-bank/sum-node/v1" ‖ lh ‖ u64 lv ‖ rh ‖ u64 rv)`.
  Both children's values are in the hash, so no parent can claim a sum its children don't add up to.
- **The root** is the top node's hash and value; the value is the bank's **total** liabilities.
- **An account's proof:** its salt, balance, index and the siblings' hashes and values, leaf level first. The app
  rebuilds the root and checks the hash and the total against the anchor.

## 8. Bonds on the ledger (pp-ledger's part)

The ledger's part is generic: a **bond** of any **kind** (1 = a bank; a community sequencer or a keeper later is a new
kind, not new transaction types, LS004). Each transaction below is one of seven types, carries a `u8 kind` and a
kind-versioned body, and has `TxCommon` and `TxIdempotencyWindow` as the ledger's other user transactions. Their ids are
pp-ledger's to assign (24–30 are free).

| Type | Does |
|---|---|
| `T_BOND_LOCK` | locks a bond and creates its record |
| `T_BOND_RELEASE` | asks for the bond back; claimable after the cooling-off (§ 9) |
| `T_SERVICE_ANCHOR` | a period's anchor (for a bank: § 8.2) |
| `T_CHALLENGE` | opens a challenge, or proves a misdeed outright (§ 9) |
| `T_ANSWER` | answers a challenge |
| `T_SLASH` | claims the slash for a challenge left unanswered past its deadline, or for a missing anchor |
| `T_CLAIM_SHARE` | a customer claims its share of a slashed bond |

### 8.1 The bond record

**Every kind:**

| Field | |
|---|---|
| `owner` | the ledger account that locked the bond (for a bank, the **bank id**) |
| `kind` | 1 = a bank |
| `token_id`, `amount` | the token and amount locked |
| `period_slots`, `grace_slots`, `challenge_slots`, `cooling_slots` | the schedule, fixed at the lock (§ 3) |
| `bounty_share_bps` | the prover's share of a slash, in basis points, fixed at the lock |
| `state` | live, releasing (from its `T_BOND_RELEASE`), slashed or released |

**A bank's body** (kind 1, version 1):

| Field | |
|---|---|
| `ratio` | the most the bank may owe, as a multiple of `amount`, fixed at the lock |
| `max_receipt_legs`, `max_receipt_bytes` | the largest receipt (legs, body bytes) a challenge or an answer may carry, fixed at the lock |
| `reserve_accounts` | the ledger accounts holding the reserve, its deposit accounts included (at most `bankMaxReserveAccounts`) |
| `receipt_keys` | ML-DSA-65 public keys the bank signs receipts with (§ 5); only added, at most `bankMaxReceiptKeys` |
| `first_period` | the period after the one the bond was locked in |
| `last_period`, `last_seq` | the latest anchor's period and `last_seq` |

- **A reserve account is the bank's, and backs one bond.** Adding an account to `reserve_accounts` (at the lock or
  later) is signed by that account's own keys as well as the bank's; the ledger refuses an account that already backs
  another live bond. A slash or a release frees it.
- **Receipt keys** are added by a bank-signed update; a key is never removed while the bond lives, so a receipt signed
  before a rotation still checks.
- **A closed bond** (slashed, or released and claimed) takes no anchor, challenge, key or reserve change; its reserve
  accounts are free; a challenge still open when a slash lands gets its deposit back.

### 8.2 A bank's anchor

`T_SERVICE_ANCHOR`, kind 1, body version 1, signed by the bank account's keys:

```
u64 bank_id ‖ u64 period ‖ u64 last_seq ‖ Bytes32 journal_head ‖ u64 entry_count ‖ Bytes32 entries_root
  ‖ Bytes32 balances_root ‖ u64 total
```

The ledger refuses it unless:
1. the bond is live;
2. `period == last_period + 1` (or `first_period` for the first), and the block's slot is in the window of § 3;
3. `last_seq == previous last_seq + entry_count`;
4. `total` ≤ the sum of `token_id` over `reserve_accounts` at this block, and `total` ≤ `ratio × amount`.

**The reserve check is a snapshot.** It holds at the anchor's block only: the bank can move reserve money in the next
block, and a stricter rule would stop its own withdrawals. Between anchors, what bounds the bank is its bond and the
ratio, not the reserve. Proof of reserves (LS005) means "at each anchor", never "at all times".

## 9. Proofs, challenges and claims (pp-ledger's part, LS004)

| Transaction | Carries | The ledger |
|---|---|---|
| `T_SLASH`, **no anchor** | `bank_id`, `period` | at the finalized height, the period's deadline is past and no anchor for it exists: slash |
| `T_CHALLENGE`, **two receipts** | two receipts | both check against `receipt_keys`, the same `bank_id` and `seq`, different bodies: slash |
| `T_CHALLENGE`, **a receipt** | a receipt, the deposit | the receipt checks, its `seq` is anchored: opens a challenge until `challenge_slots` later |
| `T_CHALLENGE`, **a balance** | a receipt with a leg for the account, its salt, a period at or after the receipt's, the deposit | opens a challenge |
| `T_ANSWER` | for a receipt: the entry's path in its period's entries tree. For a balance: the account's leaf (salt, the leg's `balance_after`) and its path in that period's balances tree, **or** a later entry for the account in that period (its body and path) | checks it: the challenge ends, the challenge's deposit goes to the bank |
| `T_SLASH`, **unanswered** | the challenge | past its deadline unanswered (read lazily): slash |
| `T_CLAIM_SHARE` | the account's proof in the last good anchor (salt, balance, index, path), its public key, a destination ledger account, and its signature (below) | checks it, pays the share, records the leaf (below) |
| `T_BOND_RELEASE` (claim) | the bond | `cooling_slots` after its last anchor, with no challenge open: pays the bond back |

- **A challenge keeps the deposit it was opened with.** Paying it to the bank on an answer, or back to the challenger
  when a slash closes the bond, moves that amount, whatever `bankChallengeDeposit` is by then.
- **The ledger rebuilds what it can:** it computes `entry_hash` from the receipt's body, and the leaf from the salt, the
  account and the balance. An answer is only the path.
- **An answer to a balance challenge with a later entry discloses that entry** on the ledger. Only a party to an entry
  holds its receipt, and a challenge costs a deposit, so a stranger cannot fish for others' entries.
- **A slash** pays `⌊amount × bounty_share_bps / 10,000⌋` (the bond's) to the prover; the rest is shared by the
  accounts of the **last good anchor** (the newest one no proof is about).
- **A claim** proves the claimer owns the leaf: the account's ML-DSA-65 public key (raw, 1,952 bytes) must give its
  `account_id` (§ 1, the one BLAKE2b-256 the ledger computes, as the identity contract fixes it), and its signature over
  `"pp-bank:claim-share" ‖ 00 ‖ u8 1 ‖ u64 bank_id ‖ u64 period ‖ u64 destination ‖ ext area` must check. The share is
  `⌊(amount − bounty) × v / total⌋`; the ledger records each claimed `leaf_id` per bond and refuses a second claim; the
  rounding remainder stays in the bond, claimable by no one. Nothing is swept: a share stays claimable, read lazily.
- **Only an Account ID can claim.** A full-profile `wallet:` leaf has no key the ledger could check, so it is never
  claimable: the full profile's anchors and bond are optional (BA006), and an institution's wallets are covered by its
  own agreement with the bank and its auditors. If a full bank bonds anyway and is slashed, the shares of its `wallet:`
  leaves stay in the bond, claimable by no one: the bank still loses them.

## 10. Parameters (per network, LS010)

A change is one `T_CONFIG` transaction, no release; like every `T_CONFIG`, it applies from the next epoch boundary,
and each check reads the config in force at its own block. **Fixed per bond** (copied at the lock from the config in
force at the lock's block, § 3, § 8.1; a change applies to new bonds only): the durations (in seconds, converted to
slots), the ratio, the prover's share and the receipt caps. **Applied from the epoch after the change** (to every
bond): the challenge deposit, and the caps on reserve accounts and receipt keys; a lower cap refuses new additions but
never removes what a bond already lists.

| Parameter | Default | |
|---|---|---|
| `bankPeriodSeconds` | 86,400 | a period, 12,343 slots at 7 s (per bond) |
| `bankAnchorGraceSeconds` | 21,600 | the time to write a period's anchor, 6 hours (per bond) |
| `bankChallengeSeconds` | 86,400 | the time to answer a challenge (per bond) |
| `bankReleaseCoolingSeconds` | 604,800 | from the last anchor to when a released bond may be claimed (per bond) |
| `bankBondRatio` | 10 | the most a bank may owe, as a multiple of its bond (per bond) |
| `bankBountyShareBps` | 1,000 | the prover's share of a slash, in basis points, 10 % (per bond) |
| `bankChallengeDeposit` | at least 100 × `minFeeCoefficients[0]` (the fee at billed size 0; 100 minor units at the default `[1, 1, 1]`) | what a challenge costs, in the native token, lost when the bank answers |
| `bankMaxReserveAccounts` | 1,024 | the most reserve accounts a bond lists |
| `bankMaxReceiptKeys` | 64 | the most receipt keys a bond lists |
| `bankMaxReceiptLegs` | 16 | the most legs a receipt (an entry) may carry (per bond) |
| `bankMaxReceiptBytes` | 8,192 | the largest receipt body a challenge or an answer may carry (per bond) |

## 11. Vectors (to come with `contracts/bank`)

An entry and its hash; a receipt's signed bytes; an entries tree (an empty period, one entry, a padded tree) with a
path; a balances tree with an account's proof, an overflow refused, and a leaf id; an anchor's body; a claim's signed
bytes and an Account ID computed from a key; a bond's schedule converted from seconds at 7 s and 2 s slots.
