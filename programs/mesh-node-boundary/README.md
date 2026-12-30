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

**Relay admission and pricing** (corrected in review): admission is already the host's, pushed as data and only
evaluated by the mesh; pricing is applied by no one: the quote is always volunteer at rate 0, and the operator's
`media_relay_pricing` and `media_relay_budget` config reaches `MeshHostConfig` and stops. The billing decision sits in
the mesh's project decisions (H005).

**On every host:**

- Every host builds every server (circuit relay, media relay, DHT, directory, punch introducer, dial-back), phones
  included, and switches them on by configuration.

**A plan that expects a library that is not there:** pp-bank (bank BA011) linked "pp-node's library (the mesh, the Amp
binding, the provider's registration)". The mesh is pp-cpp-mesh; the Amp binding is pp-node's `RelayEndpoint`; the
provider receipts (NS016) are already in libraries (issued by pp-node's relay library, checked by pp-cpp-core), and
pp-node's `NodeMeshPublish` is its listing with the registration service, in its app.

**And:** pp-dude's app links only `pp_node_hosting`, while pp-dude builds all four of pp-node's libraries in its own tree
for its labs' pp-node binaries.

## The decisions

| | Decision | Owner(s) |
|---|---|---|
| [MB001](DECISIONS.md#mb001--the-mesh-owns-its-bootstrap) | The mesh owns its bootstrap: seed registration and the DHT and directory query keys, from its config | Net; the copies go in pp-node, pp-cpp-comms, pp-cpp-core, pp-dude |
| [MB002](DECISIONS.md#mb002--directory-rows-and-advertised-addresses-the-meshs-part-the-hosts-part) | Directory rows and advertised addresses: the mesh assembles and converts, the host supplies identity, version and flags | Net; pp-node, pp-dude, Base (the address filter) |
| [MB003](DECISIONS.md#mb003--a-host-registers-what-it-adds-and-the-registration-removes-it) | A host registers what it adds (protocols, query keys), and the registration removes it | Net; pp-node |
| [MB004](DECISIONS.md#mb004--one-requestreply-server-on-an-amp-port-in-pp-cpp-amp) | One request/reply server on an Amp port, in pp-cpp-amp | Net; pp-node, pp-ledger |
| [MB005](DECISIONS.md#mb005--relay-admission-and-terms-pushed-by-the-host-evaluated-by-the-mesh) | Relay admission and terms are pushed by the host and evaluated by the mesh; the ignored pricing config is fixed | Net, Node, Dude; Base (config types) |
| [MB006](DECISIONS.md#mb006--a-host-builds-the-servers-it-serves) | A host builds the servers it serves | Net |
| [MB007](DECISIONS.md#mb007--what-another-host-needs-from-pp-node-for-registration) | Receipts are checked with pp-cpp-core; a listing, if needed, becomes a small pp-node library target | Node; Bank |
| [MB008](DECISIONS.md#mb008--a-consumer-builds-the-pp-node-libraries-it-uses) | A consumer builds the pp-node libraries it uses | Node, Dude |

**Stays as it is:** role presets and the operator snapshot in the mesh (NETWORK_LAYERS decision 5); relay, mailbox and
the ledger role in pp-node; admission and pricing *policy* outside the mesh, shared by pp-node and pp-dude's node role
through pp-node's hosting library (until dependency-graph DG015 is built: the app's node role goes, and that policy
is pp-node's alone).

## Order

1. MB001–MB003 in one mesh minor; then pp-node, pp-cpp-comms, pp-cpp-core and pp-dude drop their copies at their pin
   moves.
2. MB004 in pp-cpp-amp; pp-node and pp-ledger move onto it.
3. MB007: nothing to build now (pp-bank needs no listing); the target comes when a host needs one.
4. MB005: designed by Net, Node and Dude together first: pushed snapshots, an asynchronous question only for I/O; no
   wire change.
5. MB006 and MB008 when their owners next touch that code.

Wire compatibility with released and pinned apps holds throughout; every decision is code moving, not protocol.
