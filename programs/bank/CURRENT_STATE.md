# Bank — current state

**As of:** 2026-12-31

The design is accepted (2026-12-13, the vault and credit lists 2026-12-14). The build started on 2026-12-22, when
Hongwei lifted the hold of 2026-12-15: [pp-bank](https://github.com/people-post/pp-bank) exists, and its first step is
the contract library and its vectors (Steps 1). pp-ledger's programs the bank rests on are built (lib-v5.0.0), not yet
switched on (pp-ledger's pg8). The full bank for institutions (private) and the exchange were
designed before this program and are not live; they take up the full profile when they are next worked on.

## Settled (Accepted)

BA001 one API, two profiles · BA002 signed calls, two bindings · BA003 every request signed · BA004 idempotent calls,
signed receipts · BA005 a hash-chained journal · BA006 anchors, per-account proofs, the journal for auditors · BA010
anyone may run a bank · BA011 `pp-bank`, its own repository · BA007 one token under a cap · BA008 deposits recent then
final (superseded for the small bank by BA016 and BA018) · BA009 holds and `settle` (Hongwei, 2026-12-11) ·
[FORMATS.md](../../contracts/bank/FORMATS.md): BA002's names, BA006's period and BA012's formats, on pp-ledger's
programs with PG018–PG021 · BA013 the bank in four pieces: the client in pp-cpp-core, the engine as `pp-bank`'s
libraries, its own host, a friends' bank later as a pp-node-plus add-on · BA014 `pp-bank` runs like a node, for one
purpose · BA015 a late bank is frozen for new money, never for withdrawals, on pp-ledger's grace (PG024–PG026), with
FORMATS § 3, § 7, § 8 and § 10 updated for it (Hongwei, 2026-12-13) · BA016 reserves sit in a vault the bank can't
spend, and no balance is lowered without its owner: deposits in, withdrawals the account's key signed out after a delay,
the whole vault to the customers on a fault ([DESIGN § 6.7](DESIGN.md#67-the-vault)), on pp-ledger's PG033–PG038
(owners, the hold leaf, the vault, a challenge across periods by a salt chain, and a slash settled from a commitment
that stood its check window), with no cap on a period's withdrawals (Hongwei, 2026-12-14) · BA017 every credit is listed
by its id: a debit's purpose names where its money goes, each leaf lists its period's credits, a deposit is listed by
its number in the vault, and the payee checks its list from the payer's payment note ([DESIGN §
6.7](DESIGN.md#67-the-vault)), on pp-ledger's PG039–PG041 (pp-ledger
#219) (Hongwei, 2026-12-14) · BA018 deposits are credited once final, and withdrawals have no daily limit (supersedes
BA008 for the small bank, drops BA007's limit); FORMATS § 2 and § 4–§ 11 reworked for BA016–BA018 on pp-ledger's
programs as built (PG018–PG048); the design's body brought onto the vault (DESIGN § 2–§ 10), with pp-ledger's PG044
(lost credits found late are not paid) and PG047 (series, vault, bond; a payout waits for any timely challenge at or
below its period) mirrored (Hongwei, 2026-12-21) · [contracts/bank CALLS.md](../../contracts/bank/CALLS.md): each
call's signed bytes, request and answer, the order a bank checks them and the refusals, with the HTTPS and Amp
bindings; the chain states derived from the identity seed; FORMATS moved to `contracts/bank/` with
[`vectors/bank_vectors.json`](../../vectors/bank_vectors.json), written by pp-bank's contract tests (Hongwei,
2026-12-22, pp-specs #108) · CALLS' request envelope (`sign_version`, `audience`, `timestamp`, `ext_b64`,
`signature`) takes the relay's JSON forms, one signed-request helper for every service; `invalid_request` for a
malformed request, checked before the signature; an unknown call answers `unsupported` (2026-12-22, no frozen byte
changed) · CALLS' amounts and payees: `unknown_payee`, a payment to oneself or of nothing refused, a refund's original
a `transfer` or `capture`, `stale_debit` carrying the leaf's `amount`, a hold expiring before its period refused, money
coming back never refused for the cap (2026-12-22, no frozen byte changed) · BA019 the cap counts only deposits: no
call is refused for it, a payment in may take a balance past it, CALLS drops `over_cap` (Hongwei, 2026-12-22) · FORMATS
§ 6 gains the ledger's statement leaf (PG019) for each `pp-bank:balance` statement of the period, amount none, never
carried forward and none past a final commitment, so an `included` challenge has a leaf to answer it; § 5: the receipt
keys sign nothing else in the series' domain; the vector cases (a statement leaf's key, a padded tree with statement
leaves) follow with pp-bank's build of the leaves (Hongwei, 2026-12-22, pp-specs #123, no frozen byte changed).

## Open

- **Several tokens and `movement` in the small profile** (BA020, Accepted, Hongwei, 2026-12-31; DESIGN § 11): one
  series, vault and bond per token, each series with a statement domain of its own, on pp-ledger's PG052 (accepted); one
  journal and one schedule; a trade is a `movement`. Amends BA007. Open within it: BA007's legal reason, and the order
  log, designed next.
- **A trade fills order leaves** (BA021, Accepted, Hongwei, 2027-01-01; DESIGN § 11.3): on pp-ledger's PG053
  (accepted), one order leaf per party, filled by the bank against a credit at the order's rate each period; expiry
  capped in `describe`; a take-back applied as it arrives; every series keeps the same number of commitments.
- **A watcher for absent customers** (BA016), the next design, in the bank contract and the app (Hongwei, 2026-12-14);
  the ledger adds only the standing consent (PG039). The app hands a watcher the account's latest signed statement, its
  salt chain state (PG041) and the ids that rebuild its leaf key, never the seed or a key, and sends it each newer
  statement; the watcher follows later periods by the salt chain, checks each leaf and every new debit's authorization,
  and challenges within the check window. It checks credits from the payment notes, which payers send to the payee's
  inbox: the customer's own node (or a friend's) keeps that inbox while the app is away, so the watcher sees a payment's
  note when it arrives, and the app forwards the deposit openings it makes; it challenges for them under the owner's
  standing consent, a delegation naming the series, its public key and an expiry, which the app renews while the
  customer uses it, so the watcher never holds the account's key (BA017). First as an add-on to the customer's own node
  or a friend's. Without one, a customer who doesn't check in time gets only its base leaf's share (PG044). A longer
  check window stays a bank's own dial, trading withdrawal time for checking time. Part of this design too: after a
  bank fails, a restored identity has its key and its states (contracts/bank FORMATS § 1) but no tree path to claim
  with; who keeps a customer's last proof. A deposit's `refNonce` is random, so a restored identity can't open an
  uncredited deposit to challenge for it; how a client makes the nonce isn't on the wire, so deriving it later changes
  no call and no vector.
- **A withdrawal the bank won't apply** (BA016): an owner's own payout needs the debit applied, so a bank that keeps
  committing and refuses one customer's `withdraw` holds that money until it closes or is slashed. A forced
  withdrawal would be a new challenge kind in pp-ledger; not now, and designed with Ledger.
- **Promises backed by holds** (BA016): a promise settled at a bank is made with a hold at that bank; to agree with
  pricing's promise (P002) and its settlement field.

- **The payment promise's settlement field** (NS009's consequence): its form and where it sits in the signed bytes.
- **The client and the ledger** (BA013): how the client in pp-cpp-core reads the finalized ledger to check an anchor,
  and where the ledger's statement and leaf formats it checks live (preferably moved down from pp-ledger into
  pp-cpp-core or pp-cpp-crypto); decided when it is built.
- **`pp-bank`'s version floor** (BA014): pp-node's comes from the relay's client-compat answer to registration and
  heartbeat, which `pp-bank` doesn't call.
- **A revoke reaching a bank** (BA014): how a provider's receipt revoke reaches a bank in another process sooner than
  the receipt's 7 days.
- **Legal:** custody of value, even small, before mainnet.

## Steps

1. `contracts/bank`: the calls, refusals and receipts, with vectors. Done 2026-12-22: pp-specs #108 (v1.10.0),
   pp-bank's contract library (people-post/pp-bank#1).
2. `pp-bank`'s engine and host, and the client in pp-cpp-core (BA013, BA014): the journal and receipts, then deposits
   and withdrawals on the testnet, then anchors and proofs, then `settle` and holds (DESIGN § 10). The calls' vector
   cases come in batches, each call's once it has made a customer's full round trip in pp-bank's tests: the first,
   the phase-2 calls and the refusal order, with pp-bank's engine and bindings (people-post/pp-bank#3).
