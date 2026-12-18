# Contracts

A contract here is implemented by more than one repository: the app (pp-dude) and pp-node, the relay, and the
libraries. Each states its bytes, its fields and their bounds, its rules, and its refusal codes, and names the vector
file that freezes it (in [`../vectors/`](../vectors/README.md)).

Contracts arrive from pp-dude's `docs/contracts/` and its projects' format sections as capability-repos CR025 step 2
moves them; the first written here from the start is the relay protocol, transport-neutral with its HTTPS and Amp
bindings ([node-relay](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DESIGN.md) NR1).

| Contract | Status |
|----------|--------|
| [`relay/`](relay/README.md): the relay protocol (calls, HTTPS and Amp bindings, certificate v2, card entries, node-relay records, the provider receipt, paying a relay, files on a node relay) | Draft (the provider receipt: version 1, frozen) |
| [`sharing/`](sharing/README.md): the card (`.ppcard`, `pp-card-v1:`) and the shared files (`.ppop`, `.ppcert`) | Draft |
| [`media/`](media/README.md): the channel byte, the media frame, the data track's frames and repairs, the media relay's control | Accepted (2026-12-11) |
