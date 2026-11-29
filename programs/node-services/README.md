# Node services

**Status:** Design, in discussion; nothing here is built yet ([CURRENT_STATE.md](CURRENT_STATE.md)).  
**Owner:** Hongwei + agents  
**Home:** here, as a program that spans repositories (pp-browser
[capability-repos CR025](https://github.com/people-post/pp-browser/blob/main/projects/capability-repos/DECISIONS.md#cr025--documentation-lives-with-what-it-describes-pp-specs-public-holds-shared-contracts-vectors-and-cross-repo-programs)).  
**Parts:** pp-ledger [projects/ledger-services](https://github.com/people-post/pp-ledger/tree/main/projects/ledger-services)
(what the ledger provides, LS) · pp-node [projects/node-services](https://github.com/people-post/pp-node/tree/main/projects/node-services)
(the nodes' catalogue and the per-service contract, SV)

## One-line goal

A first-principles map of every service a network of nodes provides, each with one place: the ledger for truth and
value, banks for fast value, nodes for data and availability, devices for keys and private state.

## Files

| File | What's in it |
|---|---|
| [DESIGN.md](DESIGN.md) | The function × who × when grid, the primitives outside it, the four layers, aim tiers, the shared contract, names |
| [DECOMPOSITION.md](DECOMPOSITION.md) | Fourteen products broken into cells: the check that the grid is complete |
| [DECISIONS.md](DECISIONS.md) | NS001–NS014: accepted, proposed and open |
| [CURRENT_STATE.md](CURRENT_STATE.md) | What's settled, what's open, what comes next |
