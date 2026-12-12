# Mesh and node — decisions

Ids `MB` (mesh–node boundary). Status of each: direction accepted (Hongwei, 2026-12-12); its details are settled in the
named owners' review before it is built, and amended here.

## MB001 — The mesh owns its bootstrap

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12)  
**Decision:** From `MeshHostConfig::bootstrap_peers` the mesh registers the seed endpoints and derives the DHT and
directory query keys itself (directory rows first, then seeds, deduplicated), and keeps them current as the directory
changes. A host may still add keys (pp-dude's reach gating) through the mesh's API, not by rebuilding the list. The mesh
also publishes the **effective seed set** it registered, read-only and current as the directory changes, with the
narrower set `trusted_relays_only` allows, so every reader ranks the same set (calls' relay ranking reads it instead of
the raw config). `RegisterSeedEndpoints`, `CollectNodeQueryPeerKeys`, `PeerAccess::RegisterBootstrapPeers`,
`EffectiveBootstrapPeers` and `DirectoryQueryKeys` go.  
**Rationale:** the mesh stores the seeds but leaves every host to wire them, and four copies of the same logic exist.
The copies already disagree: calls ranks relays from the configured seeds while the app uses the effective set
(directory nodes first), found in pp-cpp-comms' review.  
**Alternatives rejected:** a shared helper in pp-node's library (pp-cpp-comms and pp-cpp-core do not depend on pp-node).

## MB002 — A host's own directory row and addresses are the mesh's

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12)  
**Decision:** The mesh builds a host's own directory row (`MeshNodeHit`) from its config and observed addresses, and
gives the host its advertised addresses (advertised, else usable listen addresses) as one method. A host adds only
what the mesh cannot know (its service flags, its provider).  
**Rationale:** the directory protocol is the mesh's; building the row and the address fallback are written in pp-node
and pp-dude, three times for the fallback.

## MB003 — App protocols are added and removed, not replaced

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12)  
**Decision:** The mesh gives a host `AddAppProtocols` / `RemoveAppProtocols` (or protocols registered per owner), so
each service registers its own; `SetAppProtocols` replacing the whole list goes after one release. pp-node's
`NodeAppProtocols` goes.  
**Rationale:** a host with several services must otherwise merge their lists itself.

## MB004 — One request/reply server on an Amp port, in pp-cpp-amp

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12)  
**Decision:** pp-cpp-amp offers a small server on its protocol port: serve a protocol id, read one request per
channel, answer with one reply (with the limits a server needs). pp-node's `RelayEndpoint`, pp-ledger's
`AmpLedgerServer` and the mesh's `LivePaths` serving move onto it.  
**Constraint:** for the mesh's `LivePaths` only its port serving moves; its public surface (`Create`, legs,
`MigrateTo`, `AddStandby`, link counters), which pp-cpp-comms builds the call's media transport on, and the
`/pp/realtime/1.0.0` wire stay as they are (byte-compatible with released apps and nodes). pp-cpp-comms' call lab
(C1–C10) runs before the mesh release, or at the latest gates comms' pin move after it.  
**Rationale:** three hand-written servers on the same port surface. pp-ledger uses Amp's port, not the mesh's, so the
helper belongs in Amp, on its promised surface.  
**Alternatives rejected:** in the mesh (pp-ledger does not depend on it); in pp-node (the mesh and pp-ledger do not).

## MB005 — The mesh carries relay terms and asks for admission; the host decides

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12); designed by Net, Node and Dude together before it is built  
**Decision:** The mesh keeps the mechanism: the quote's fields on the wire (unchanged), budgets it enforces, and a call
to the host for each admission and each quote. The host decides who is admitted (contacts, strangers, paying peers)
and on what terms (volunteer or paid, rate, ceilings): pp-node for a serving node, pp-dude's node role through pp-node's
hosting library. The config the mesh never reads (`media_relay_budget`, `media_relay_pricing`) and the billing decision
(the mesh's H005) move to pp-node.  
**Rationale:** the mesh's rule is that product policy is pushed in; today its relay servers apply a contact rule and
issue pricing terms themselves.  
**Constraint:** no wire change; released and pinned peers see the same quotes and refusals.

## MB006 — A host builds the servers it serves

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12); how and when is Net's call  
**Decision:** The mesh builds a serve-side object (circuit relay, media relay, DHT and directory servers, punch
introducer, dial-back) only when the host's role and services include it, not on every host to be switched off.  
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
**Rationale:** pp-dude builds four libraries and uses one.
