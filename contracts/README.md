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
