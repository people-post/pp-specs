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
    Post Account ID, `account:` and the base64url (unpadded) of the BLAKE2b-256 of its signing key
    ([contracts/sharing CARD](../../contracts/sharing/CARD.md)); in the full profile, a wallet's id the bank names,
    `wallet:` and at most 120 ASCII characters. Never a ledger account number. The ledger treats it as opaque bytes: it
    only hashes it.
  - **A bank on the ledger** (`bank_id`) is the numeric ledger account (`u64`) that locked its bond.

## 2. Names (BA002)

- **Call domains:** `pp-bank:<call>` (`pp-bank:transfer`, `pp-bank:hold`, …), version `u8 1`. Product-neutral, as the
  cards' `pp-card:`; the relay's `pp-browser:` names stay what they are (frozen signed bytes).
- **The receipt's domain:** `pp-bank:receipt`, version `u8 1` (§ 5).
- **Amp:** `/pp/rpc/bank/1.0.0`, as `/pp/rpc/relay/1.0.0` and the other `rpc` protocols: UTF-8 JSON, one object per Amp
  message, one channel per call; `watch` keeps its channel open.
- **HTTPS:** `POST <base>/<call>`, the same JSON objects.

## 3. Periods (BA006)

The ledger's time is its slots (pp-ledger: 7 s slots, 86,400 slots an epoch, slot time never a node's clock), so a
period is counted in slots:

- **Period `p`** covers slots `[p·L, (p+1)·L)`, `L = bankPeriodSlots` (a network parameter, § 10; default 12,343 slots,
  about 24 hours at 7 s).
- **Its anchor** may be written from slot `(p+1)·L` (the period is over) until its **deadline**, slot `(p+1)·L + G`
  (`G = bankAnchorGraceSlots`, default 3,086, about 6 hours). After the deadline the ledger refuses it, and "no anchor
  for `p`" becomes a proof (§ 9), read lazily against the finalized height (LS002).
- **Every period counts:** a bank's first period is the one after the period its bond was locked in; from there each is
  anchored, in order, an empty period too.

## 4. The journal entry (BA005)

An entry's body, in this order:

```
u64 seq ‖ Bytes32 prev_hash ‖ u8 kind ‖ u32 leg_count ‖ legs ‖ LenUtf8 key ‖ LenUtf8 reference ‖ i64 time_ms
leg = LenUtf8 account_id ‖ i64 delta ‖ u64 balance_after
```

- `seq` counts from 1; `prev_hash` is the previous entry's hash (32 zero bytes before the first).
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

## 8. The bank on the ledger (pp-ledger's part)

A bank is known to the ledger by its **bond record**, which `bond_lock` creates (LS004):

| Field | |
|---|---|
| `bank_id` | the ledger account that locked the bond and writes the anchors |
| `token_id` | the token the bank's credits are backed by |
| `bond` | the amount locked, in `token_id` |
| `reserve_accounts` | the ledger accounts holding the reserve, its deposit accounts included (at most `bankMaxReserveAccounts`) |
| `receipt_keys` | ML-DSA-65 public keys the bank signs receipts with (§ 5) |
| `first_period` | the period after the one the bond was locked in |
| `last_period`, `last_seq` | the latest anchor's period and `last_seq` |

Its `reserve_accounts` and `receipt_keys` change by a bank-signed transaction; a receipt key is only ever added.

**The anchor transaction** (`T_BANK_ANCHOR`, its id pp-ledger's to assign), signed by the bank account's keys:

```
u64 bank_id ‖ u64 period ‖ u64 last_seq ‖ Bytes32 journal_head ‖ u64 entry_count ‖ Bytes32 entries_root
  ‖ Bytes32 balances_root ‖ u64 total ‖ TxCommon
```

The ledger refuses it unless:
1. the bond is locked and not slashed or released;
2. `period == last_period + 1` (or `first_period` for the first), and the block's slot is in the window of § 3;
3. `last_seq == previous last_seq + entry_count`;
4. `total` ≤ the sum of `token_id` over `reserve_accounts` at this block, and `total` ≤ `bankBondRatio × bond`.

## 9. Proofs and challenges (pp-ledger's part, LS004)

| Transaction | Carries | The ledger |
|---|---|---|
| **No anchor** | `bank_id`, `period` | at the finalized height, the period's deadline is past and no anchor for it exists: slash |
| **Two receipts** | two receipts | both check against `receipt_keys`, the same `bank_id` and `seq`, different bodies: slash |
| **Receipt challenge** | a receipt, a deposit | the receipt checks, its `seq` is anchored: opens a challenge until `bankChallengeSlots` later |
| **Balance challenge** | a receipt with a leg for the account, its salt, a period at or after the receipt's, a deposit | opens a challenge |
| **Answer** | for a receipt challenge: the entry's path in its period's entries tree. For a balance challenge: the account's leaf (salt, `balance_after` of the receipt's leg) and its path in that period's balances tree, **or** a later entry for the account in that period (its body and path) | checks it: the challenge ends, the deposit goes to the bank |
| **Claim the slash** | the challenge | past its deadline unanswered (read lazily): slash |

- **The ledger rebuilds what it can:** it computes `entry_hash` from the receipt's body, and the leaf from the salt, the
  account and the balance. An answer is only the path.
- **An answer to a balance challenge with a later entry discloses that entry** on the ledger. Only a party to an entry
  holds its receipt, and a challenge costs a deposit, so a stranger cannot fish for others' entries.
- **A slash** pays `bankBountyShare` of the bond to the prover. The rest is shared by the accounts of the last good
  anchor (the newest one no proof is about), each claiming with its own account proof (§ 7); nothing is swept.

## 10. Parameters (per network, LS010)

| Parameter | Default | |
|---|---|---|
| `bankPeriodSlots` | 12,343 | a period, about 24 hours |
| `bankAnchorGraceSlots` | 3,086 | the time to write a period's anchor, about 6 hours |
| `bankChallengeSlots` | 12,343 | the time to answer a challenge, about 24 hours |
| `bankBondRatio` | 10 | the most a bank may owe, as a multiple of its bond |
| `bankChallengeDeposit` | set per network | what a challenge costs, lost when the bank answers |
| `bankBountyShare` | 10 % | the prover's share of a slash |
| `bankReleaseCoolingSlots` | 86,400 | from the last anchor to when a released bond may be claimed, an epoch (7 days) |
| `bankMaxReserveAccounts` | 1,024 | the most reserve accounts a bond record lists |

## 11. Vectors (to come with `contracts/bank`)

An entry and its hash; a receipt's signed bytes; an entries tree (an empty period, one entry, a padded tree) with a
path; a balances tree with an account's proof, an overflow refused, and a leaf id; an anchor's bytes.
