# Bank — current state

**As of:** 2026-12-10

The design is drafted and in review; nothing is built. The full bank for institutions (private) and the exchange were
designed before this program and are not live; they take up the full profile when they are next worked on.

## Settled (Accepted)

BA001 one API, two profiles · BA002 signed calls, two bindings · BA003 every request signed · BA004 idempotent calls,
signed receipts · BA005 a hash-chained journal · BA006 anchors, per-account proofs, the journal for auditors · BA010
anyone may run a bank · BA011 `pp-bank`, its own repository · BA007 one token under a cap · BA008 deposits recent
then final · BA009 holds and `settle` (Hongwei, 2026-12-11).

## Proposed

[FORMATS.md](FORMATS.md) (2026-12-11; reworked 2026-12-13 onto pp-ledger's programs): the names (BA002), the period
(BA006) and the formats (BA012). Four points are open for pp-ledger (FORMATS § 9): the challenge's period, a
statement's leaf key, whether a balance left out must be slashable, and cover accounts.

## Open

- **The bond:** pp-ledger LS004, accepted as pp-ledger's generic programs build it (2026-12-13): series, bond,
  challenge and distribution.
- **The payment promise's settlement field** (NS009's consequence): its form and where it sits in the signed bytes.
- **Legal:** custody of value, even small, before mainnet.

## Steps

1. Accept FORMATS.md, with pp-ledger agreeing to its side (LS004, LS005).
2. `contracts/bank`: the calls, refusals and receipts, with vectors.
3. `pp-bank`: the journal and receipts, then deposits and withdrawals on the testnet, then anchors and proofs, then
   `settle` and holds (DESIGN § 10).
