# Mesh and node: where the code lives

**Status:** direction accepted (Hongwei, 2026-12-12); each decision's details are settled in its owners' review before
it is built ([DECISIONS.md](DECISIONS.md) MB001–MB008).  
**Scope:** pp-cpp-amp, pp-cpp-mesh, pp-cpp-core, pp-cpp-comms, pp-node, pp-dude, pp-ledger, and the planned `pp-bank`.  
**Background:** pp-dude capability-repos
[NETWORK_LAYERS](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/NETWORK_LAYERS.md) (the
CR031 cut) gave the mesh "finding and reaching peers, and the services a node offers others" and pp-node "the program a
person runs to serve others". Both name relay, hop, DHT and directory: the line that matters is between a service's
**mechanism** (the mesh) and **running it** as a node (pp-node). A survey of every repository's main on 2026-12-12
found the code on both sides of that line.

## What the survey found

**Generic mesh logic written outside the mesh, two or three times:**

- **Seeds and bootstrap.** The mesh stores `bootstrap_peers` but uses them only for reachability, so each host
  registers the seed endpoints and builds the DHT and directory query keys (directory rows, then seeds, deduplicated)
  itself: pp-node (`NodeMeshServices`), pp-cpp-comms (`PeerAccess::RegisterBootstrapPeers`, line for line the same),
  pp-cpp-core (`EffectiveBootstrapPeers`) and pp-dude (`DirectoryQueryKeys`).
- **Directory rows and advertised addresses.** pp-node builds a host's own row (`BuildLocalMeshNodeHit`, which pp-dude
  calls), pp-dude converts other nodes' rows into node hits (`NodeHitFromDirectoryRow`), and the "advertised, else
  usable listen address" fallback is written three times (pp-node twice, pp-dude once).
- **App protocols.** `MeshHost::SetAppProtocols` replaces the whole list, so pp-node merges every service's protocols
  itself (`NodeAppProtocols`).
- **A request/reply server on an Amp port.** pp-node's `RelayEndpoint` and pp-ledger's `AmpLedgerServer` each serve a
  port by hand.

**Node policy inside the mesh:**

- Relay economics and admission: the media relay's quote carries pricing terms (`volunteer` / `paid`, rate, ceilings),
  the circuit and media relay servers apply a contact-based admission rule ("prefer contacts: stranger refused"), the
  mesh's config holds `media_relay_budget` and `media_relay_pricing` it never reads, and the mesh's project decisions
  include billing (H005). The mesh's own rule (its README) is that product policy is pushed in.
- Every host builds every server (circuit relay, media relay, DHT, directory, punch introducer, dial-back), phones
  included, and switches them on by configuration.

**A plan that expects a library that is not there:** pp-bank (bank BA011) links "pp-node's library (the mesh, the Amp
binding, the provider's registration)". The mesh is pp-cpp-mesh, the Amp binding is pp-node's `RelayEndpoint` inside its
relay library, and the provider's registration (`NodeMeshPublish`) is in pp-node's app, not its library.

**And:** pp-dude builds all four of pp-node's libraries and uses only `pp_node_hosting`.

## The decisions

| | Decision | Owner(s) |
|---|---|---|
| [MB001](DECISIONS.md#mb001--the-mesh-owns-its-bootstrap) | The mesh owns its bootstrap: seed registration and the DHT and directory query keys, from its config | Net; the copies go in pp-node, pp-cpp-comms, pp-cpp-core, pp-dude |
| [MB002](DECISIONS.md#mb002--a-hosts-own-directory-row-and-addresses-are-the-meshs) | A host's own directory row and its advertised addresses are the mesh's | Net; pp-node, pp-dude |
| [MB003](DECISIONS.md#mb003--a-host-registers-what-it-adds-and-the-registration-removes-it) | A host registers what it adds (protocols, query keys), and the registration removes it | Net; pp-node |
| [MB004](DECISIONS.md#mb004--one-requestreply-server-on-an-amp-port-in-pp-cpp-amp) | One request/reply server on an Amp port, in pp-cpp-amp | Net; pp-node, pp-ledger |
| [MB005](DECISIONS.md#mb005--the-mesh-carries-relay-terms-and-asks-for-admission-the-host-decides) | The mesh carries relay terms and asks for admission; the host decides | Net, Node, Dude |
| [MB006](DECISIONS.md#mb006--a-host-builds-the-servers-it-serves) | A host builds the servers it serves | Net |
| [MB007](DECISIONS.md#mb007--the-providers-registration-is-in-pp-nodes-library) | The provider's registration is in pp-node's library | Node; Bank |
| [MB008](DECISIONS.md#mb008--a-consumer-builds-the-pp-node-libraries-it-uses) | A consumer builds the pp-node libraries it uses | Node, Dude |

**Stays as it is:** role presets and the operator snapshot in the mesh (NETWORK_LAYERS decision 5); relay, mailbox and
the ledger role in pp-node; admission and pricing *policy* outside the mesh, shared by pp-node and pp-dude's node role
through pp-node's hosting library.

## Order

1. MB001–MB003 in one mesh minor; then pp-node, pp-cpp-comms, pp-cpp-core and pp-dude drop their copies at their pin
   moves.
2. MB004 in pp-cpp-amp; pp-node and pp-ledger move onto it.
3. MB007 before pp-bank starts.
4. MB005: designed by Net, Node and Dude together first: pushed snapshots, an asynchronous question only for I/O; no
   wire change.
5. MB006 and MB008 when their owners next touch that code.

Wire compatibility with released and pinned apps holds throughout; every decision is code moving, not protocol.
