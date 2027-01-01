# Programs

Work that spans repositories: each program keeps its design, decisions (ids unchanged), phases and current state in a
folder here, and each repository keeps only its own part's notes, linking here.

Arriving with capability-repos CR025 step 2 from pp-dude's `projects/`: release-compatibility, multi-relay,
support-chat, push-notifications, relay-blob-upload and capability-repos.

## Programs

| Program | Intent |
|---------|--------|
| [bank](bank/README.md) | One bank API in two profiles: a full bank for institutions and a small one anyone runs beside a node (`pp-bank`), with signed receipts and anchored proofs (design, 2026-12-10) |
| [cards](cards/README.md) | One card for people and keys (`.ppcard`), and the shared files for what people sign and certify (design, 2026-12-04) |
| [cpp-source-layout](cpp-source-layout/README.md) | Native bottom-up C++ source layout convention across all `people-post` repositories and migration order (accepted 2026-12-02); third-party licence notices (CS023); ownership and lifetime rules (CS024); inheritance (CS025); display text is the app's (CS026); fuzz targets, handed clocks, logs and typed ids (CS027–CS030); addresses in logs (CS031) |
| [dependency-graph](dependency-graph/README.md) | Who depends on whom, derived from each part's job: records never know the network, the live session sits on reach, calls are the one join; modules move toward it before any repository does (direction accepted, 2026-12-22) |
| [first-loop](first-loop/README.md) | The one loop finished before the work widens: a person runs a node, people talk through it, and one pays the other by a plain ledger transfer (accepted 2026-12-15) |
| [mesh-node-boundary](mesh-node-boundary/README.md) | Where the code lives between the mesh and the serving node: mechanism in the mesh, running a service in pp-node, shared plumbing once (direction accepted, 2026-12-12) |
| [node-services](node-services/README.md) | The services a network of nodes provides, from first principles: the grid, the four layers, groups by kind, banks (design) |
| [outside-time](outside-time/README.md) | What a time another party wrote may be used for: our own clock says what time it is, four stated uses, never two writers' times compared; a ledger node's clock is its own; chats and calls ordered by when the device got them (accepted 2027-01-01) |
| [play](play/README.md) | A small kit for turn-based play between people who know each other, carried by a conversation, with one simple game to prove it; ordinary reasons to use the network (accepted 2026-12-22) |
| [repo-docs](repo-docs/README.md) | One doc system for every repository: where docs live, the layout, what happens when doc and code differ, and one agent guide per repository over a common one (accepted 2026-12-15) |
| [traffic-classes](traffic-classes/README.md) | Classes for every byte a device sends, one scheduler per device across peers and paths, congestion control, relays with the same model (design accepted, 2026-12-10) |
