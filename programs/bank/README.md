# Bank

**Status:** Design accepted (2026-12-13); nothing here is built yet ([CURRENT_STATE.md](CURRENT_STATE.md)).  
**Owner:** Hongwei + agents  
**Home:** here, as a program that spans repositories (pp-dude
[capability-repos CR025](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md#cr025--documentation-lives-with-what-it-describes-pp-specs-public-holds-shared-contracts-vectors-and-cross-repo-programs)).  
**Parts:** a new `pp-bank` (C++, on pp-cpp-mesh, pp-cpp-amp, pp-cpp-core and pp-ledger's: the small bank), the full bank
for institutions (private), pp-ledger (anchors, proof of reserves, bonds, the finality gateway), pp-cpp-core (the
payment promise's settlement field, the bank client), the apps and pp-node services (paying and billing).

## One-line goal

One bank API, in two profiles: a **full** bank for institutions and a **small** bank anyone can run beside a
node (`pp-bank`), both holding `pp_credit` 1:1 against the ledger token, both answering every movement with a signed
receipt, and the small one publicly checkable against the ledger.

## Why now

[node-services](../node-services/README.md) made banks the fast value tier
([NS008](../node-services/DECISIONS.md#ns008--banks-are-the-fast-value-tier-custodial-first)): everyday payments,
metering of node services and admission deposits stay off the ledger and settle on it. The units are settled
([NS009](../node-services/DECISIONS.md#ns009--credits-price-and-hold-balances-the-ledger-token-settles)), and so is
the direction of proof of reserves (pp-ledger
[LS005](https://github.com/people-post/pp-ledger/blob/main/projects/ledger-services/DECISIONS.md#ls005--proof-of-reserves-for-custodial-banks)).
What is missing is the bank's own interface. Neither the full bank for institutions (private) nor the
exchange is live yet, so the API is designed here from the start and both kinds of bank implement it
([BA001](DECISIONS.md#ba001--one-bank-api-two-profiles)).

## Files

| File | What's in it |
|---|---|
| [DESIGN.md](DESIGN.md) | The design: profiles, calls, the money model, deposits and withdrawals, paying for services, verifiability, limits, running a small bank |
| [DECISIONS.md](DECISIONS.md) | BA001–BA018 |
| [contracts/bank FORMATS.md](../../contracts/bank/FORMATS.md) | The formats: names, periods, entries, receipts, the period's tree, the series, vault and bond, faults and claims, parameters |
| [contracts/bank CALLS.md](../../contracts/bank/CALLS.md) | The calls: signed bytes, requests and answers, refusals, bindings |
| [CURRENT_STATE.md](CURRENT_STATE.md) | What's settled, what's open, the steps |

The bytes are the contract [`contracts/bank/`](../../contracts/bank/README.md), with its vectors, as the relay's
([contracts/relay](../../contracts/relay/README.md)).
