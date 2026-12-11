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

In BA002 / BA006: the call domains' names, the protocol id and the anchor period.

## Open

- **BA012:** the anchor's and the sum tree's formats, with pp-ledger LS005.
- **The bond:** pp-ledger LS004, now proposed (people-post/pp-ledger#206): proofs the ledger checks alone,
  challenges for what the bank left out, the slash shared by the prover and the customers, release by claim.
- **The payment promise's settlement field** (NS009's consequence): its form and where it sits in the signed bytes.
- **Legal:** custody of value, even small, before mainnet.

## Steps

1. Settle the remaining names and the period (BA002, BA006).
2. `contracts/bank`: the calls, refusals and receipts, with vectors.
3. `pp-bank`: the journal and receipts, then deposits and withdrawals on the testnet, then anchors and proofs, then
   `settle` and holds (DESIGN § 10).
