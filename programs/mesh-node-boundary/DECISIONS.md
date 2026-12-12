# Mesh and node — decisions

Ids `MB` (mesh–node boundary). Status of each: direction accepted (Hongwei, 2026-12-12); its details are settled in the
named owners' review before it is built, and amended here.

## MB001 — The mesh owns its bootstrap

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12)  
**Decision:** From `MeshHostConfig::bootstrap_peers` the mesh registers the seed endpoints and derives the DHT and
directory query keys itself (directory rows first, then seeds, deduplicated), and keeps them current as the directory
changes: the keys come from `bootstrap_peers` and the directory node list the mesh already holds (set, provided or
cached), re-derived when that list changes. A host adds keys of its own through a registration it owns (MB003's
pattern), not by rebuilding the list, and a registration may rank its keys **ahead of** the derived ones: an app's
configured directory providers are product config the mesh cannot derive, and are asked before any seed (pp-dude's
review). The mesh also publishes the **effective seed set** it registered: one read-only list, current as the directory
changes, whose entries carry their origin (a configured seed or a directory node) and whether `trusted_relays_only`
admits them, so every reader ranks the same set and filters by origin itself (calls' relay ranking and the app's relay
wiring read it instead of the raw config). `RegisterSeedEndpoints`, `CollectNodeQueryPeerKeys`,
`PeerAccess::RegisterBootstrapPeers`, `EffectiveBootstrapPeers` and `DirectoryQueryKeys` go.  
**Rationale:** the mesh stores the seeds but leaves every host to wire them, and four copies of the same logic exist.
The copies already disagree: calls ranks relays from the configured seeds while the app uses the effective set
(directory nodes first), found in pp-cpp-comms' review.  
**Alternatives rejected:** a shared helper in pp-node's library (pp-cpp-comms and pp-cpp-core do not depend on pp-node).

## MB002 — A host's own directory row and addresses are the mesh's

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12)  
**Decision:** The mesh builds a host's own directory row (`MeshNodeHit`) from its config and observed addresses, and
gives the host its advertised addresses (advertised, else usable listen addresses) as one method. A host adds only what
the mesh cannot know: the account's keys and binding (the mesh carries them but never verifies them, as its directory
contract says), its service flags, its provider. The mesh also converts other nodes' directory rows
(`MeshDirectoryNode`) into its node hits itself: a host's directory-nodes provider hands over the rows it knows, and the
mesh prepends the host's own row.  
**Rationale:** the directory protocol is the mesh's; building the own row (pp-node, which pp-dude calls), converting
other nodes' rows (pp-dude) and the address fallback (pp-node twice, pp-dude once) are written outside it.

## MB003 — A host registers what it adds, and the registration removes it

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12)  
**Decision:** What a host adds to the mesh's lists (app protocols, MB001's extra query keys) it adds through a
registration it owns: `auto reg = host.AdvertiseProtocols({…})`, removed when `reg` goes. Two owners may name the same
id, and one registration never removes another's. A change reaches links made after it (the capability offer is sent
at the handshake), as today. `SetAppProtocols` stays for one release as a deprecated whole-list owner; pp-node's
`NodeAppProtocols` goes.  
**Rationale:** a host with several services must otherwise merge their lists itself, and an add/remove by name lets
one owner remove another's entry (Net's review).

## MB004 — One request/reply server on an Amp port, in pp-cpp-amp

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12)  
**Decision:** pp-cpp-amp offers a small request/reply server that takes inbound `ChannelSession`s, so it works on
Amp's protocol port and on the mesh's port alike (both hand out the same session): one request and one reply per
channel. Per protocol id: request and reply caps and a reply deadline (long-held replies fit inside it); admission at
open, an admit check that runs on the io lane and never blocks (a host with policy elsewhere pushes a snapshot it
reads), per-peer and total caps on receiving channels and a trusted-peer set outside the total; an admission may
return a hold the server releases when the reply is sent or the channel ends (pp-ledger's lane slot is one; the server
knows nothing of lanes). A refusal at open carries host-supplied bytes per reason, else a reset; the handler is
asynchronous and may reply from any thread once (a no-op after close, posted to the io lane); send then close; binding
an already-served protocol is refused, and unbinding lets open channels finish. From pp-ledger's review on #48 and
Net's; pp-node lists `RelayEndpoint`'s needs the same way, so one release serves both.
pp-node's `RelayEndpoint` and pp-ledger's `AmpLedgerServer` move onto it; pp-ledger's request queue and in-flight
limit stay in pp-ledger. The mesh's `LivePaths` is **not** request/reply (its control channel lives for the call), so
it does not move; if "hold an inbound channel until its first message, with a deadline and a cap" proves generic, Amp
offers it beside the server and both use it, with `LivePaths`' surface and the `/pp/realtime/1.0.0` wire unchanged and
pp-cpp-comms' call lab gating the change.  
**Rationale:** two hand-written request/reply servers on the same port surface. pp-ledger uses Amp's port, not the
mesh's, so the helper belongs in Amp, on its promised surface.  
**Alternatives rejected:** in the mesh (pp-ledger does not depend on it); in pp-node (the mesh and pp-ledger do not).

## MB005 — The mesh carries relay terms and asks for admission; the host decides

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12); designed by Net, Node and Dude together before it is built  
**Decision:** The mesh keeps the mechanism: the quote's fields on the wire (unchanged), the budgets it enforces, and the
admission and terms the host **pushes** to it as snapshots (allow or deny by peer sets and classes, and a terms table
the quote copies), as admission is pushed today. The mesh never calls the host synchronously on its io lane (its
threading rule). Only where a decision needs I/O (checking a payment) does the mesh ask the host asynchronously, off the
lane, with a completion and a deadline, refusing on timeout. A snapshot may state a rule on the mesh's own state, which
the mesh evaluates (for example "strangers only while publicly reachable"), so the host pushes again only when its own
inputs change (contacts, settings, a call in progress), not on every reachability change. The terms table defaults to
volunteer; an app's node role sets no pricing until payment exists. What the sets and terms mean (contacts, strangers,
paying peers; volunteer or paid, rate, ceilings) is the host's: pp-node for a serving node, pp-dude's node role through
pp-node's hosting library. The config the mesh never reads (`media_relay_budget`, `media_relay_pricing`) and the billing
decision (the mesh's H005) move to pp-node.  
**Rationale:** the mesh's rule is that product policy is pushed in; today its relay servers apply a contact rule and
issue pricing terms themselves.  
**Constraint:** no wire change; released and pinned peers see the same quotes and refusals.

## MB006 — A host builds the servers it serves

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12); how and when is Net's call  
**Decision:** The mesh builds a serve-side object (circuit relay, media relay, DHT and directory servers, punch
introducer, dial-back) only when the host's role and services include it, not on every host to be switched off.  
Four things make it larger than it reads (Net's review): the media relay server is also a device's own in-call hop
(it hosts the device's group call), so it is built whenever the host's calls use the local hop; the DHT and directory
protocols are client and server in one object and are split first; the dial-back server and the punch introducer
need service flags of their own, or follow the role; and services are fixed per start, so a change is a rewire. Net
does it after MB001–MB003, with the DHT and directory split.  
**Rationale:** phones build and start relay servers they refuse to use: memory, threads and attack surface for nothing.

## MB007 — The provider's registration is in pp-node's library

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12)  
**Decision:** The provider's registration (node-services NS016: one registration every service of a provider accepts;
today pp-node's app `NodeMeshPublish`, its backoff and renewal) moves into pp-node's library as its own target, which a
node, pp-dude's node role and `pp-bank` link. Bank's BA011 is corrected to name what pp-bank links: pp-cpp-mesh,
pp-cpp-amp (MB004), and pp-node's registration library.  
**Rationale:** pp-bank's plan expects it there; one registration per provider is a library concern, not one program's.

## MB008 — A consumer builds the pp-node libraries it uses

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12)  
**Decision:** pp-node's root, added by another project (cpp-source-layout CS013), builds only the libraries the consumer
asks for; pp-dude asks for hosting (and registration, MB007) and stops building relay, mailbox and the ledger role.
pp-dude's labs and probes, which need the whole pp-node, build it from pp-node's own root at the pinned tag (pp-dude's
preferred option, pp-node to confirm), and pp-dude stops adding pp-node's folders into its tree.  
**Rationale:** pp-dude builds four libraries and uses one.
