# Contracts

A contract here is implemented by more than one repository: the app and pp-node (pp-browser), the relay, and the
libraries. Each states its bytes, its fields and their bounds, its rules, and its refusal codes, and names the vector
file that freezes it (in [`../vectors/`](../vectors/README.md)).

Contracts arrive from pp-browser's `docs/contracts/` and its projects' format sections as capability-repos CR025 step 2
moves them; the first written here from the start is the relay protocol, transport-neutral with its HTTPS and Amp
bindings ([node-relay](https://github.com/people-post/pp-dude/blob/main/projects/node-relay/DESIGN.md) NR1).

| Contract | Status |
|----------|--------|
| [`relay/`](relay/README.md): the relay protocol (calls, HTTPS and Amp bindings, certificate v2, card entries, node-relay records, the provider receipt) | Draft (the provider receipt: proposed) |
| [`sharing/`](sharing/README.md): the card (`.ppcard`, `pp-card-v1:`) and the shared files (`.ppop`, `.ppcert`) | Draft |
| [`media/`](media/README.md): the channel byte, the media frame, the data track's frames and repairs, the media relay's control | Draft (the data track: proposed) |
