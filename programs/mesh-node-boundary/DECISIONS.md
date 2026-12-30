# Mesh and node — decisions

Ids `MB` (mesh–node boundary). Status of each: direction accepted (Hongwei, 2026-12-12); details as settled in the
owners' reviews (pp-cpp-comms, pp-ledger, the mesh's, pp-dude's and pp-node's, 2026-12-12) before it is built.

## MB001 — The mesh owns its bootstrap

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12); Built: pp-cpp-mesh v13.9.0 (v13.9.1 keeps configured seeds
trusted); pp-node lib-v2.8.0  
**Decision:** From `MeshHostConfig::bootstrap_peers` and the directory node list the mesh already holds (set,
provided or cached), the mesh registers the seed endpoints and derives the DHT and directory query keys itself, and
re-derives them when that list changes. A host adds keys of its own through a registration it owns (MB003's pattern),
with a rank: before the derived keys (an app's configured directory providers, product config the mesh cannot
derive) or after them (reach gating). The mesh publishes one read-only **effective seed list** (`EffectiveSeeds()`),
current as the directory changes, each entry with its peer key, addresses, origin (a configured seed or a directory
node) and whether `trusted_relays_only` admits it; calls' relay ranking and the app's relay wiring read it instead of
the raw config, and filter by origin themselves.  
**What goes:** pp-node's private `RegisterSeedEndpoints`; pp-cpp-comms' `PeerAccess::RegisterBootstrapPeers`;
pp-cpp-core's `EffectiveBootstrapPeers` and its wrapper (a core major); pp-dude's `DirectoryQueryKeys`. pp-node's
public `CollectNodeQueryPeerKeys` stays one library release as a deprecated forwarder, then goes in a lib-v major.  
**Behaviour change, stated:** a serving node today asks only the seeds, once; it will also ask directory nodes and
keep the list current.  
**Rationale:** the mesh stores the seeds but leaves every host to wire them; four copies exist, and they already
disagree (calls ranks the configured seeds, the app the effective set).  
**Alternatives rejected:** a shared helper in pp-node's library (pp-cpp-comms and pp-cpp-core do not depend on pp-node).

## MB002 — Directory rows and advertised addresses: the mesh's part, the host's part

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12); Built: pp-cpp-mesh v13.9.0, pp-cpp-mesh-types v2.5.0 (the address
filter); pp-node lib-v2.8.0  
**Decision:** The mesh gives a host its advertised addresses as one method (advertised, else usable listen addresses,
one rule where pp-node has two that differ and pp-dude a third), assembles the host's own directory row from them, and
converts other nodes' rows (`MeshDirectoryNode`) into its node hits; a host's directory-nodes provider hands over rows
with the host's own first. The host supplies what the mesh cannot know: its identity (account keys and binding, which
the mesh carries but never verifies; nickname), its version and its service flags. The address filter
(`DialWorthyMultiaddrs`, today in pp-cpp-core) moves down to pp-cpp-mesh-types, so pp-cpp-core and pp-node use it
without the mesh (with pp-cpp-core's owner's agreement). Which of today's fallback rules wins is stated before the
change, so nothing changes unannounced.  
**Rationale:** the directory protocol is the mesh's; building rows (pp-node's `BuildLocalMeshNodeHit`, which pp-dude
calls; pp-dude's `NodeHitFromDirectoryRow`) and the address fallback are written outside it.

## MB003 — A host registers what it adds, and the registration removes it

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12); Built: pp-cpp-mesh v13.9.0; pp-node lib-v2.8.0  
**Decision:** What a host adds to the mesh's lists (app protocols, MB001's query keys) it adds through a registration
it owns (`auto reg = host.AdvertiseProtocols({…})`), removed when `reg` goes; the mesh applies the union of all
registrations, so two owners serving one id never withdraw each other. A change reaches links made after it (the
capability offer is sent at the handshake), as today. `SetAppProtocols` stays one release as a deprecated whole-list
owner; pp-node's `NodeAppProtocols` and its two direct `SetAppProtocols` fallbacks (the ledger role, the relay
service) go.  
**Rationale:** a host with several services must otherwise merge their lists itself, and an add/remove by name lets
one owner remove another's entry.

## MB004 — One request/reply server on an Amp port, in pp-cpp-amp

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12); Built: pp-cpp-amp v9.8.0 (v9.8.1 fixes a use-after-free); pp-node
lib-v2.9.0; pp-ledger lib-v3.0.0  
**Decision:** pp-cpp-amp offers a server that takes inbound `ChannelSession`s, so it works on Amp's protocol port and
the mesh's port alike, with the mesh's `InboundReply` moving down to Amp beside it. Per protocol id: a request
deadline and a reply deadline (a held call has none), request and reply caps (at least 256 KiB), and the channel
policy given as today (the wire stays byte-identical). Admission at open runs on the io lane and never blocks (a
pushed snapshot): an admit check, per-peer and total caps on open channels and on held ones, a trusted-peer set
outside the total, and a hold the server releases when the call ends (pp-ledger's lane slot, a held call's whole
life). A refusal at open carries host-supplied bytes per reason, else a reset. The handler is asynchronous, is handed
the authenticated peer id, and either replies once from any thread (a no-op after close, posted to the io lane) or
**holds the call as a stream** (several sends, then close; any keepalive frames are the protocol's own, sent by the
handler). Send then close; binding an already-served protocol is refused; unbinding stops new opens only: calls in
progress, held or awaiting a reply, finish or are closed by their owner. Checks that need I/O (a signed call's key
lookups) run after the whole request, on the host's worker, never at open; per-account rate limits stay above the server
and answer in the protocol (a `rate_limited` reply), so released clients see the same answers. pp-node's `RelayEndpoint`
(including the mailbox's held `watch`) and pp-ledger's `AmpLedgerServer` move onto it; pp-ledger's queue and in-flight
limit stay in pp-ledger. The mesh's `LivePaths` is not request/reply and does not move onto the server (it later
moves repository, to pp-cpp-comms: dependency-graph DG007); if "hold an inbound channel until its first message, with
a deadline and a cap" proves generic, Amp offers it beside the server, with `LivePaths`' surface and the
`/pp/realtime/1.0.0` wire unchanged and pp-cpp-comms' call lab gating the change.  
**Rationale:** two hand-written servers on the same port surface. pp-ledger uses Amp's port, not the mesh's, so the
server belongs in Amp, on its promised surface.  
**Alternatives rejected:** in the mesh (pp-ledger does not depend on it); in pp-node (the mesh and pp-ledger do not).

## MB005 — Relay admission and terms: pushed by the host, evaluated by the mesh

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12); Built: pp-cpp-mesh v13.11.0; pp-node lib-v2.10.0 (terms from the
operator's config); paid admission later  
**Found:** admission is already the host's decision, pushed as data (pp-node's org-seed admission, pp-dude's contact
snapshot) and only evaluated by the mesh. Pricing is not: the media relay's quote is always the default, volunteer at
rate 0, and the operator's `media_relay_pricing` and `media_relay_budget` config is read by nothing (it reaches
`MeshHostConfig` and stops). The billing decision sits in the mesh's own project decisions (H005).  
**Decision:** The mesh keeps the mechanism: the quote's fields on the wire (unchanged), the budgets it enforces, and
the admission and terms the host **pushes** as snapshots: admission sets and classes as today, plus pushed relay terms
(mode, rate, ceilings) that the quote copies, optionally through a per-quote hook that never blocks. A snapshot may
state a rule on the mesh's own state, which the mesh evaluates as that state changes (for example "strangers only
while publicly reachable"), so the host pushes again only when its own inputs change. The mesh never calls the host
synchronously on its io lane. Paid admission (checking a payment promise) is a later step with an asynchronous
question off the lane, a completion and a deadline, refused on timeout. Terms default to volunteer, and an app's node
role sets none until payment exists. The ignored config is fixed in this step: pp-node fills the pushed terms from
the operator's settings. The types (in pp-cpp-mesh-types, parsed in pp-cpp-core) and H005 move with their owners'
agreement.  
**Constraint:** no wire change; released and pinned peers see the same quotes and refusals.  
**Rationale:** the mesh's rule is that product policy is pushed in; pricing today is neither pushed nor applied.

## MB006 — A host builds the servers it serves

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12); Built: pp-cpp-mesh v13.12.0  
**Decision:** The mesh builds a serve-side object (circuit relay, media relay, DHT and directory servers, punch
introducer, dial-back) only when the host's role and services include it, not on every host to be switched off. The
media relay server is also a device's own in-call hop (it hosts the device's group call), so it is built whenever the
host's calls use the local hop; the DHT and directory protocols are split into client and server first; the dial-back
server follows the role (a serving node only); the punch server stays on every host, since every host is a punch target
and an app's contacts act as its introducers; services stay fixed per start, so a change is a rewire.  
**Rationale:** phones build and start relay servers they refuse to use: memory, threads and attack surface for nothing.

## MB007 — What another host needs from pp-node for registration

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12); Nothing to build: pp-bank needs no listing  
**Found:** pp-node's `NodeMeshPublish` is not node-services NS016's provider receipt: it lists the node with the
registration service (`entity_kind=mesh_node`) and depends on node-only pieces (its config, its compatibility floor,
its heartbeat), with backoff and renewal inline in its main loop and untested. NS016's receipts are already in
libraries: issuing in pp-node's relay library, checking in pp-cpp-core, and the registration client in pp-cpp-core.  
**Decision:** Another host (pp-bank) takes receipt checking from pp-cpp-core, as it is. If it also needs to be listed
with the registration service, pp-node offers a small library target, "register and keep registered" (an entity kind,
capabilities and a gate in; the retry and renewal policy inside, with tests), and pp-node's own listing moves onto it.
pp-bank needs no listing (a bank is found through its provider's backend and `describe`; bank BA011, 2026-12-12),
so nothing is built until a host needs one.  
**Rationale:** a plan expected pp-node's library to carry "the provider's registration"; the receipt part is already
shared, and only a listing would be new.

## MB008 — A consumer builds the pp-node libraries it uses

**Date:** 2026-12-12  
**Status:** Direction accepted (Hongwei, 2026-12-12); Built: pp-node lib-v2.7.0; pp-dude's labs move to pp-node's own
root at its next batch. Amended by dependency-graph DG015 (proposed 2026-12-30, not built): the app then links
nothing of pp-node and asks for no library; it builds `pp-node-plus` from pp-node's own root at a release tag, as its
labs do, and pp-node's selector and consumer checks go  
**Decision:** pp-node's root, added by another project (cpp-source-layout CS013), builds only the libraries the
consumer asks for, through a selector of pp-node's own (`PP_NODE_CAPABILITIES`, since `PP_CAPABILITIES` is a shared
name, CS018), with a second consumer check that builds hosting alone. pp-dude's app and libraries ask for hosting only.
pp-dude's labs and probes, which run pp-node binaries using all four libraries, build pp-node from its own root at the
pinned tag (confirmed by pp-node: `pp-node` and `pp-node-plus` built as pp-node's own top-level project, Release,
`PP_NODE_BUILD_TESTS=OFF`, Linux and macOS, the configuration pp-node's CI tests), and pp-dude stops adding pp-node's
folders into its tree.  
**Rationale:** pp-dude's app links one of four libraries; its labs need the whole program, which pp-node's root builds.
