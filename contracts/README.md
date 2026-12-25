# Contracts

A contract here is implemented by more than one repository: the app (pp-dude) and pp-node, the relay, and the
libraries. Each states its bytes, its fields and their bounds, its rules, and its refusal codes, and names the vector
file that freezes it (in [`../vectors/`](../vectors/README.md)).

Contracts arrive from pp-dude's `docs/contracts/` and its projects' format sections as capability-repos CR025 step 2
moves them; the first written here from the start is the relay protocol, transport-neutral with its HTTPS and Amp
bindings ([node-relay](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DESIGN.md) NR1).

| Contract | Status |
|----------|--------|
| [`relay/`](relay/README.md): the relay protocol (calls, HTTPS and Amp bindings, certificate v2, card entries, node-relay records, the provider receipt, paying a relay, the store) | Draft (the provider receipt: version 1, frozen) |
| [`sharing/`](sharing/README.md): the card (`.ppcard`, `pp-card-v1:`) and the shared files (`.ppop`, `.ppcert`) | Draft |
| [`bank/`](bank/README.md): a bank's formats (entries, receipts, the period's tree, the series, vault and bond) and its calls | Accepted (formats 2026-12-21, calls 2026-12-22) |
| [`media/`](media/README.md): the channel byte, the media frame, the data track's frames and repairs, the media relay's control | Accepted (2026-12-11) |

Across them all: [EXTENSION_TYPES.md](EXTENSION_TYPES.md), the one registry of the signed extension area's types
(Draft).

## What a contract requires of a provider

A provider is whoever runs a service for others: a relay, a node, a bank, a media relay. Anyone can run one, and not
every one is run as ours are.

- **A contract requires only what a client can check:** the bytes and their signatures, proofs and hashes, the shape
  of calls and answers, the refusal codes, and what a client sees by asking again.
- **What a provider does out of a client's sight** is written as what a provider does or may do: what it keeps or
  deletes and for how long, whom else it shows it to, what it counts, what it logs, whether it checked something
  before it took it. That text describes the best version, which the organisation's own services run. It is not a
  requirement, and no app depends on it.
- **An app is built for the worst provider:** one that keeps everything for good, shows it to anyone, counts nothing
  and lies wherever it cannot be caught. The app's safety comes from what it does itself: it seals what is not
  public, checks what it is given, and refuses what does not verify.
- **A provider's word about itself is a hint** (a count, a limit, a state, what it offers) until something signed or
  checkable stands behind it. An app that shows it, shows it as that provider's word.

The first contract written this way is the store
([relay/STORE.md § What a client counts on](relay/STORE.md#what-a-client-counts-on), node-services NS020). The others
are being read against it.
