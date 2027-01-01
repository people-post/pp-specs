# The dependency graph — decisions

Ids `DG` (dependency graph). The graph and the rule under it were accepted as a direction (Hongwei, 2026-12-22).
DG003–DG005 record what the owners' checks of that day added; they were accepted with the pull request that brought
this file (pp-specs #114, merged 2026-12-22).

## DG001 — A dependency follows the words; a need is a port

**Date:** 2026-12-22  
**Status:** Accepted (Hongwei, 2026-12-22)  
**Decision:** A unit depends on another only when its own job is stated in the other's words. Where it only needs
something done for it, it declares a port in its own words, as small as the need, and the product (or a binding
module beside it) implements the port with whoever does the work. A binding knows both sides and holds no rules of
its own.  
**Rationale:** the graph is derived from what each part is for, so it does not follow how the code grew. A unit that
depends only on what its job names can be understood, tested and replaced alone, which is what
[VISION.md](../../VISION.md) asks of every part.  
**Alternatives rejected:** fewer repositories by merging the ones that release together (it shortens the chain of
pins and leaves every dependency in the code as it is); a plan drawn from today's includes (it keeps what grew by
convenience).

## DG002 — The units, and what each depends on

**Date:** 2026-12-22  
**Status:** Accepted (Hongwei, 2026-12-22)  
**Decision:** The units and their dependencies are the table in the [README](README.md#the-graph): ground; link on
ground; reach on link; the live session on reach; records on ground only; media on ground; calls on records, the live
session and media; service contracts and money on ground; products on what they bind. Records never include the
network. The live session knows no conversation. Calls are the one join of the records plane and the live plane.  
**Rationale:** each line is DG001 applied to one job. A message's content, its conversation and who must receive it
are stated without any network word. A live session is stated in paths, so reach is its own vocabulary. A call is
stated in both.

## DG003 — Units are not repositories

**Date:** 2026-12-22  
**Status:** Accepted (Hongwei, 2026-12-22, by merging pp-specs #114)  
**Decision:** The graph orders units. Where a repository's line runs is decided separately, by capability-repos
CR027: a capability lives in the lowest repository all its users already pin, and a repository splits where its users
stop overlapping. So:

1. The ground stays several repositories. pp-cpp-common and pp-cpp-crypto are not merged: the mesh's vocabulary, the
   payment codec and the HTTP-only build take pp-cpp-common alone, and pp-cpp-crypto carries its vendored libraries
   and its own pace. If identity becomes a repository it sits beside pp-cpp-crypto or inside it, never in
   pp-cpp-common.
2. pp-cpp-amp and pp-cpp-mesh stay two repositories: the ledger and the bank use links without reach.
3. In pp-cpp-mesh, `reach` is the mesh's own job (the direct, punch and relay ladder, and the peer records);
   connectivity is built on it and pp-node uses it. Only `live`, `media_plane` and three call-only pieces of `reach`
   (the punch over a call's signalling, a peer's media relay capabilities, the first-relay hint) are the live
   session's.
4. A split, a merge or a move of a repository is a decision of its own, with a plan and what each consumer's build
   will see.  
**Rationale:** the first reading of the graph merged the ground and took all of `reach` for the live session; both
were wrong against the code, and the owners' checks corrected them the same day.

## DG004 — One word, or two: shared values and a unit's own words

**Date:** 2026-12-22  
**Status:** Accepted (Hongwei, 2026-12-22, by merging pp-specs #114)  
**Decision:** Before a word is shared, ask whether it is one word or two.

1. **What one unit asks for and how another provides it are two words,** joined in the binding. A record names the
   lane it wants in records' own words, and only the lanes records use; the link schedules by its traffic classes
   ([traffic-classes](../traffic-classes/README.md)). The binding maps one to the other, and a build check fails
   when a lane has no class. No traffic word moves into the ground for this.
2. **A word both sides must mean identically** (an id, an address, a signed format) is a plain value type with no
   behaviour, in the lowest repository all its users pin. It does not go into a repository whose other users have no
   use for it; if no such repository exists, it waits for a second user outside the link.
3. **An address** reaches records as an opaque string and an identity's id. Records ask where a peer is through a
   directory port of their own.
4. **Identity stops at checking a card.** Getting a card, and the directory, are a service's client behind a port.
   The directory's words belong with that service's contract, not in the mesh's vocabulary.  
**Rationale:** the traffic class was first taken for a shared value. Every home failed for a stated reason: the
runtime library's users include builds that send no traffic; the mesh's vocabulary sits above the link, so the link
pinning it would turn the order around; and a copy in the vocabulary would give the mesh two spellings of one word.
DG001 already answers it: a lane is what records need done, so it is records' port, in records' words. The card
builds alone, with no network vocabulary, which shows item 4 is buildable.  
**Alternatives rejected:** the class's value type in pp-cpp-common (refused by its owner, for its other users); in
the mesh's vocabulary with the link pinning it (the link would depend on the layer above); in the mesh's vocabulary
beside the link's own (the same eight names twice below records, for one user).

## DG005 — Modules first, in four steps

**Date:** 2026-12-22  
**Status:** Accepted (Hongwei, 2026-12-22, by merging pp-specs #114)  
**Decision:** The code moves toward the graph inside each repository first; repository lines follow only once the
modules match. No step changes the wire or stored data.

1. Records off the network, in pp-cpp-comms: ports for what delivery and messaging need (a record's lane among them,
   DG004, 1); one module, `net_binding`, holds every binding to Amp and the mesh; the module check allows Amp and mesh
   includes only in `net_binding` and `live`, with a list for calls that only shrinks. The tests that run over a real
   link move with the bindings and stay in the default run. The public facade stops exposing Amp and mesh headers by
   the usual path (deprecate, tell the consumer, pin order).
2. Calls reach the network only through live, in pp-cpp-comms: hop planning and peer capabilities move into the live
   session's words. Designed together with step 3.
3. The live session as one unit: the mesh's half (DG003, 3) joins pp-cpp-comms' `live`. Its plan comes first, with
   the pin and tag order and what the lab keeps.
4. Identity as its own unit in pp-cpp-core, with the directory's client out of it (DG004, 4). Last.  
**Rationale:** a repository moved before its modules are clean carries the wrong dependencies with it. Inside one
repository each step is small, checked by the module order, and reversible.

## DG006 — Toward the design, or no further; the smallest surface

**Date:** 2026-12-22  
**Status:** Accepted (Hongwei, 2026-12-22)  
**Decision:** Between the steps, each repository's owner holds the line:

1. Every change leaves the repository closer to the graph or no further from it. A new dependency the graph does not
   have is refused or reshaped, with the reason given.
2. A repository exposes the smallest surface that meets a named need. A consumer states the need; the owner chooses
   the shape, or refuses. Internals are not opened for one caller's shortcut or for a consumer's tests.
3. Work that touches a place that differs from the graph takes the small step toward it while there.
4. A request that cannot be met without drift goes to the maintainers with both options.

These are rules 17 and 18 of the [common agent guide](../../agents/COMMON.md).  
**Rationale:** a design is lost by many small conveniences, not by one decision. The code is open, so its soundness is
its defence: the less a part exposes, the less can couple to it, and the easier it is to check.

## DG007 — The live session's mesh half moves to pp-cpp-comms

**Date:** 2026-12-24  
**Status:** Accepted (Hongwei, 2026-12-24). Done 2026-12-24: pp-cpp-mesh v14.12.0 (step 1), pp-cpp-comms v0.62.0
(step 2), pp-dude's switch on its `main` (step 3), pp-cpp-mesh v15.0.0 (step 4). Each consumer moves its pin to
v15 with its own release  
**Decision:** DG005's step 3 is taken: the live session becomes one unit, in pp-cpp-comms' `live` module.

1. **What moves** from pp-cpp-mesh, into namespace `pp::live`: `live` (the paths of a session, their choice and
   migration, their messages and port), the relay attach client (`MediaRelayAttach`) and the three call-only pieces of
   `reach` (DG003, 3), with their tests, the fuzz target for the path messages and the lab's live scenarios.
2. **What stays** in pp-cpp-mesh, which corrects DG003, 3 on `media_plane`: the relay server and the relay client
   (`l4/media_relay`, with the control codec of both sides), the media frame and channel (the relay reads the frame's
   header, so it is one shared word, DG004), reach and connectivity, and the mesh's wiring of the relay client
   (`MeshMediaRelay`, part of connectivity). The attach client, which moves, is what decides when to quote and attach;
   it takes what it needs through a ports struct that the mesh defines. The mesh never depends on pp-cpp-comms, in
   its lab either.
3. **Order,** each its own release:
   1. pp-cpp-mesh, a minor: what the unit needs from the host becomes stated API, with nothing opened beyond it
      (DG006, 2): the host's guest view of Amp, which a hosted library already uses (pp-cpp-amp adds to that view the
      few calls the unit still lacks: a lane tick, link events and one published read), the ports struct, and each
      helper header the unit includes.
   2. pp-cpp-comms, a minor: the unit lands with its tests; every pp-cpp-comms file switches to it in the same change;
      the module check refuses an include of the moved headers. The app is built against the candidate.
   3. pp-dude switches its own uses.
   4. pp-cpp-mesh, a major: the old copy goes, once no consumer's `main` names it.

   No step changes the wire or stored data. Between 2 and 4 no binary serves the live protocol from both copies on
   one connectivity.
4. **Before the relay seat key** ([MEDIA_FRAMES](../../contracts/media/MEDIA_FRAMES.md), control v2): the client's
   side of it (the name, the seat key, when to attach and when to send a key) is then written once, in pp-cpp-comms
   beside the epoch secret it starts from. pp-cpp-mesh implements the relay's side.  
**Rationale:** one job was split over two repositories, and pp-cpp-comms and pp-dude were the only users of the
mesh's half (pp-node, the ledger and the bank use none of it). Moving it before the seat key means that code is
written once, in its home.

## DG008 — Step 4: identity as its own unit; the people directory's words in core

**Date:** 2026-12-24  
**Status:** Accepted (Hongwei, 2026-12-24). Done 2026-12-25: its last step is pp-cpp-mesh-types v3.0.0, pp-cpp-core
v8.0.0 and pp-cpp-mesh v16.0.0, taken by pp-node lib-v5.0.0, pp-cpp-comms v0.69.0 and pp-dude's `main` (`8ac967f0`)  
**Decision:** DG005's step 4 is taken as in [DESIGN.md](DESIGN.md):

1. **The people directory's words get a contract unit in pp-cpp-core,** below both its client and the people code:
   the two calls (`IPeopleDirectory`: search, look up by account), the hit, its device rows (an id, opaque addresses,
   the relays it names under the codec's own bound, `updated_at`), `ContactId`, `ContactIdKind`, `ProfileIconRef` and
   their codecs. It ends with no mesh-types, on pp-cpp-common and pp-cpp-crypto; until then its value types are aliases of mesh-types', so consumers move
   by spelling alone. The client implements it and parses straight into it; a reader includes the contract, never
   the client.
2. **Identity is one library,** `pp_core_identity`, on the card, its files where they are. Its files are those its
   job names (the account, its keys, its card and the card's entries, the device's id, checking them), and the build
   shows they need nothing else; getting a card, a relay's grant and device linking stay outside it. It asks for a
   peer's keys through ports in its own words (the key stores' resolvers), which the directory client binds; people's
   `OwnCards` keeps our own card through a port beside it (`IAccountCardKeeper`), which the client fills too. Its floor is pp-cpp-common, pp-cpp-crypto, core's
   `crypto`, `error`, `base` and `types`, and the card; CI builds it alone on that floor and refuses a mesh include or
   name in it.
3. **`MeshConfig.h` moves** from core's `types/` to `product/`, its only core user, with a forwarding header for one
   minor. Then `pp_core_types`, which every core library links, no longer carries pp-cpp-mesh-types.
4. **mesh-types' `IDirectoryClient` splits:** the node list (`ListMeshNodes`, `MeshNodeHit`, `DirectoryEndpoint`,
   `MeshCapabilitiesAd`) stays there; the people calls and words leave it in one mesh-types major, which also takes
   the six live-path timers out of `MeshLimits`. The live session's own options hold all six, five filled from the
   host's settings with the app's config file unchanged; the reconnect window's `MeshLimits` fallback and config key
   go. pp-cpp-mesh deprecates its people calls in a minor and removes
   them in the major that pins the new mesh-types.
5. **Order,** each its own release, pp-node before the app: the core minor (step 1); the consumers move (2); pp-dude's
   node list, not a gate (3); pp-cpp-mesh's deprecations (4); the mesh-types major (5); the core major and
   pp-cpp-mesh's major, each pinning it, and the consumers move to the three together (6). Each release's pins and
   tags are in the design's table. No step changes the wire or stored data; what is kept or sent in these words reads
   and writes byte for byte.
6. **Path and relay choice** (`MeshHopPolicy`, `RelaySetRules`, `MeshNodeReputation`, `LastGoodRelayStore`,
   `ContactAddressDisclosure`) is not identity's or the directory's. It stays in core outside identity for this step,
   on a named list that only shrinks; where it goes is a later step with its own decision.  
**Rationale:** DG004, 4 put the directory's words with the service's contract, but the mesh uses the same interface
for its node list, and pp-cpp-mesh cannot pin pp-cpp-core. The two halves are two words (DG004, 1): the node list is
reach's and stays in the mesh's vocabulary; the people half is the directory service's, whose client is in
pp-cpp-core. The contact's words go with it, below people, because contacts are made of them. Today every core library
sees mesh-types through one header in `types/`, so moving that header is what lets identity configure without the
mesh. Keeping identity's paths spares its consumers an include change in 154 files.  
**Alternatives rejected:** the people words left in mesh-types as a shared value (DG004, 2: the mesh needs them only
for calls it is giving up, and the bank and the ledger have no use for them); the contact's words in the directory
client (contacts would sit above the client); identity moved to a folder of its own now (every consumer's includes
change, for no reader's need); path and relay choice given a home in this step (its callers are in three places, and
that home is a decision of its own).  
**Refined in step 1** (2026-12-24; the design has each): the contract's floor takes pp-cpp-crypto
(a row's keys are read by their shape); the mesh's relay rule leaves the codec at step 6 for a bound of the codec's
own, with the mesh applying its rule where a row becomes its input; `OwnCards`' card keeper is a port beside it, not
in identity; `PeerAccountBook`'s include was for a contact helper, which moves to `ContactIdentity`; core's two gates
list the forwarding headers until step 6; people's peers library links the client only where the build has it.  
**Refined in step 2** (2026-12-24; the design has it): pp-cpp-comms' `OurRelaysDirectory` is a client of both
directories, serving the mesh's node list, so its line on comms' `[mesh-types]` list stays; whether it ends is decided
with step 6, when the mesh's client keeps the node list alone.
**Refined in step 6** (2026-12-24; the design has each): the codec's relay bound is the first eight names of 1 to
128 ASCII letters and digits, and the node list keeps the mesh's rule in the client; a client of both directories is
core's `IDirectoryBackend`; a consumer links mesh-types itself where it includes it; a consumer's include check may
allow `product/MeshConfig.h` by name for the modules that run the app's mesh; comms' `[mesh-types]` line for
`OurRelaysDirectory` stays while that file names the node list's hit; the mesh's name directory goes whole in 16.0.0.
**Followed by** step 5 (DG010, 2026-12-24): design § 2.5's list leaves core, and the names v8.0.0 kept deprecated
go in the same major.

## DG009 — The ledger's rules and formats off Amp

**Date:** 2026-12-24  
**Status:** Accepted (Hongwei, 2026-12-24). Code starts after this merges, in the order below. It runs beside step 4
(DG008) and does not displace the pricing work for the app, which comes first. The ledger's node roles reaching Amp
through a port are a later step, judged after this one and not part of it  
**Amended:** 2027-01-01 (accepted, Hongwei, 2027-01-01): the release numbers only. pp-ledger's `lib-v8.0.0` went to a
format major settled first, the program formats (pp-ledger `projects/programs` PG052, step 1), tagged before steps 1
to 4 here began. So step 1 here is a `lib-v8` minor, step 5 is `lib-v9.0.0`, and the two generations named below are
`lib-v8` and `lib-v9`. The golden test of the done checks is written against the latest `lib-v8` tag before the move,
not `lib-v7.10.0`: the moved types' encodings have changed since that tag. Nothing else changes  
**Decision:** The money row (formats and rules, on the ground, a transport through a port) is met by pp-ledger's
libraries below its node roles. Counted on pp-ledger's `main` (79b8239), test files left out:

- 19 files name Amp: 7 public headers under `include/ledger/network/`, 4 files of `src/network`, 5 of `src/server`,
  2 of `src/client` and 1 of `src/testing`.
- None of them is a rule or a format. But the rules engine links Amp all the same: `pp_chain` links `pp_client`, and
  `pp_client` links `pp_ledger_amp`, both `PUBLIC`.
- The rules need only words from the client. 11 files of `chain` use `Client::SignedTip`, `AuthorityProof`,
  `Equivocation`, `SignedFinal`, `BeaconState` and the like. These are nested in `Client.h`, which also includes the
  Amp runtime for two calls, `attachAmpTransport` and `setAmpPeer`.
- `pp_ledger`, `pp_consensus`, `pp_chain_types`, `pp_program` and `pp_operation` are clear of Amp already.

1. **What moves,** inside pp-ledger:
   1. **The ledger's messages get a target of their own,** `pp_ledger_wire` (exported as `pp::ledger_wire`), in
      namespace `pp::ledger::wire`, with two headers:
      - `ledger/wire/Messages.h`, what the rules name: the 26 structs now nested in `Client` (state, signed evidence,
        requests and replies), with their codecs, signing messages and checks, which leave `Client.cpp` unchanged; the
        bounds and error codes the rules use (`kMaxTransfersToBlocks`, `kMaxProducerStatsBlocks`, `E_DUPLICATE_ID`);
        the error the codecs return (`wire::Error`, with `Roe`), which `Client::Error` becomes an alias of; and
        `kMaxMessageBytes`, `kEnvelopeBytes` and `kMaxSmallRequestBytes`.
      - `ledger/wire/Requests.h`, what only the client and the node roles name: the request type ids (`T_REQ_*`) and
        the helpers that read a request's body (`isChainDuty`, `peekRequestType`, `withRemainingDeadline`). No file
        of `chain` names them.

      Its floor is `pp_ledger_common`, `pp_ledger`, `pp_chain_types` and pp-cpp-crypto. `Client` keeps every name as
      an alias (`using SignedTip = wire::SignedTip;`, as it already does for `Wallet`), so `Client::X` compiles
      unchanged everywhere. The name is `wire`, not `rpc`: what the rules name is the ledger's state, its signed
      evidence and its replies, which are messages, not calls.
   2. **The rules link the words, not the client:** `chain`'s headers include `ledger/wire/Messages.h` instead of
      `Client.h`, and `pp_chain` links `pp_ledger_wire` instead of `pp_client`.
   3. **The client keeps only `ILedgerTransport`.** `attachAmpTransport` and `setAmpPeer` move to the binding,
      `pp_ledger_amp`, as one call: `network::attachAmp(Client&, AmpHost&, peerKey, multiaddr)`. `AmpLedgerTransport`
      moves with them. `Client.h` then includes nothing under `ledger/network/`, and `pp_client` stops linking
      `pp_ledger_amp`.
   4. **`NetworkTuning` splits.** The ledger's own times (`rpcTimeout`, `requestQueueCapacity`,
      `startupSyncTimeout`, `serverQueueExpiry`, `blockWaitHold`, `dataTimeoutFor`, and their defaults) become
      `LedgerTiming`, in a header with no Amp, which the client takes. `NetworkTuning` stays in the binding with Amp's
      `adp` and `mux` and derives from `LedgerTiming`, so its users compile unchanged. That is its final shape, kept
      after the major: the host tunes the node with one `NetworkTuning`, the ledger's times and Amp's together.
   5. **The largest message is the ledger's own number:** `kMaxMessageBytes` = 4 MiB + 64 KiB, the largest block a
      config may set plus `kEnvelopeBytes`, as its comment already says. Two compile-time checks hold it, each in the
      unit above the wire:
      - `chain`'s `ConfigPolicy` checks `kMaxBlockBytesCeiling + wire::kEnvelopeBytes == wire::kMaxMessageBytes`.
      - The binding checks `AmpChannelLimits::kMaxBulkFrameBytes == wire::kMaxMessageBytes`. Equal, not merely
        enough, so that what a node accepts does not change in this step.

   The node roles (`src/server`, `RoleRunner`), `LedgerRpcProtocol`'s channel policy, `NodeConfig` and the apps in
   `src/app` stay as they are: they are the host and the binding.
2. **Order,** each its own release, pp-node before any app (the pins follow the usual order):

   | # | Release | What | Pins |
   |---|---------|------|------|
   | 1 | pp-ledger `lib-v8.N.0`, a minor | 1.1, 1.2, 1.4 and 1.5; `network::attachAmp` added. `Client`'s two Amp calls are kept and deprecated by doc comment | — |
   | 2 | pp-node | `LedgerSource.h` includes the wire header; `CheckedLedger.cpp` calls `network::attachAmp` (1 + 1 files; `LedgerRole.cpp` stays on `RoleRunner`) | `lib-v8.N.0` |
   | 3 | pp-ledger-apps | `RecoveryParts.h` includes the wire header; `ChainLink`'s Amp connect moves into a binding target of its own (2 files) | `lib-v8.N.0` |
   | 4 | pp-bank | `ClientChainView.h` includes the wire header and `pp_bank_chain` links `pp::ledger_wire` instead of `pp_client`; `LedgerClient.cpp` calls `network::attachAmp` | `lib-v8.N.0` |
   | 5 | pp-ledger `lib-v9.0.0`, a major | 1.3: `Client`'s two Amp calls and its Amp includes go; `pp_client` no longer links `pp_ledger_amp` | — |
   | 6 | pp-node, then pp-ledger-apps and pp-bank | each moves its pin, with its own release | `lib-v9.0.0` |

   It takes a major because 5 removes calls that consumers use until 2–4 are released; 1 moves nothing a consumer
   must change.

   **`lib-v9.0.0` changes no wire and no stored byte.** Earlier pp-ledger majors broke formats, and an operator must
   not read this one as such. Its release notes and `docs/ops/RELEASE.md` say so. A `lib-v8` node and a `lib-v9`
   node run in one network only once the `mixed` run on the commit tagged `lib-v9.0.0` has passed, as for every
   pair.

   **The programs rule.** `docs/ops/RELEASE.md` asks that "every node runs the same library major as the release
   that switches them on". It means the same formats, but by its letter a v9 node in a network whose programs a v8
   release switched on breaks it. Step 5 rewords it, in the same change as `lib-v9.0.0`, to name what it means:
   every node runs a library of the same format generation, with `lib-v8` and `lib-v9` one generation. The rewording
   is a rule for running networks, so it is put to Hongwei before the tag. Until he accepts it, the rule stands by
   its letter: no v9 node joins a network with programs on.

   It is a major of its own. As of pp-ledger's `main` 79b8239 none is planned for another reason: no pull request is
   open, pg8 switches programs on, and finality's cheaper proof is a later decision. If a format major is settled
   before step 5 is ready, step 5 rides it and saves a round of pins. (One was, before steps 1 to 4 began, so step 5
   could not ride it: `lib-v8.0.0`, the program formats. Step 5 is the next major, as the amendment above says.)
3. **Done,** checked at 5 and on each consumer's release in 6:
   - `pp_chain`, `pp_client`, `pp_operation` and `pp_ledger_wire` configure and link with no Amp target. A CI job
     builds them alone and fails on an include under `amp/` or `ledger/network/` in their files.
   - pp-ledger-apps and pp-bank configure and link every target but their binding with no Amp: Amp appears only in
     pp-bank's host binding and in pp-ledger-apps' link target.
   - Every byte equal. The moved types' encodings (`binaryPack` and the `lts` strings) are pinned by a golden test
     written against the latest `lib-v8` tag before the move and kept after it. The client's fuzz seeds and every pp-specs
     vector pp-ledger reads pass unchanged. Nothing stored and nothing on the wire changes.
   - `"ampBudgets"` is still read from a node's config (`NodeConfig` is not touched), with a test that reads it.
   - A `mixed` run (`mixed.yml`, nodes of an older library tag beside the tagged commit's, in both topologies) passes
     on the commits tagged at 1 and at 5.
   - At 5: `RELEASE.md`'s programs rule is reworded to the format generation, and Hongwei has accepted the wording
     before the tag. Until then, no v9 node runs in a network with programs on.
4. **No other consumer.** These three are every repository that includes `Client.h` or a header under
   `ledger/network/`. pp-node's ledger test also includes `AmpLedgerServer`, which belongs to the node roles and
   stays.  
**Rationale:** the rules carry Amp only because their words sit in the client's header, so moving those words is
most of the step, and an alias keeps every name. The binding then holds what is Amp's, as pp-bank's already does. The
node roles stay out: they are the host, and changing them is the later, larger step.  
**Alternatives rejected:**
- Only making `Client.h` free of Amp, with `pp_chain` still linking `pp_client`: the rules would still sit on the
  client, a unit above them.
- One release with no deprecation: consumers' `main` would break between the pp-ledger tag and their own moves.
- Moving the node roles in the same step: they are the host, the larger change, and judged after this one.

## DG010 — Step 5: path and relay choice leave pp-cpp-core

**Date:** 2026-12-24  
**Status:** Accepted (Hongwei, 2026-12-25). Done 2026-12-25, in the order below: pp-cpp-core v8.1.0 (row 1),
pp-cpp-mesh v16.3.0 (2), pp-node lib-v5.1.0 (3), pp-cpp-comms v0.70.0 (4), pp-dude's `main` at `e695427f` (5),
pp-cpp-core v9.0.0 (6), then pp-node lib-v5.2.0, pp-cpp-comms v0.73.0 and pp-dude's `main` at `68996cbb` (7)  
**Decision:** The order's step 5 ([README](README.md#the-order)). Its homes follow the words and the callers (DG001),
as DG008 § 2.5 left them to. Counted on pp-cpp-core v8.0.0 (`4b841b13`):

- Five files of `people/` hold path and relay choice, 1147 lines with their headers: `MeshHopPolicy`,
  `RelaySetRules`, `MeshNodeReputation`, `LastGoodRelayStore` and `ContactAddressDisclosure`. They are the only
  non-test files of `people/` that include pp-cpp-mesh-types, and `pp_core_people` links it only for them. People's
  peers library links it too, for nothing: none of its files includes a mesh-types header.
- Nothing else in core calls them: a grep of their names over `src/`, leaving the five out, finds only
  `people/CMakeLists.txt` and the five's own tests. No `product/`, `net/` or `crypto/` file names one. One more test
  includes `MeshHopPolicy.h`, `peer_account_book_test.cpp`, for `PeerIdFromContact` alone; its include becomes
  `ContactIdentity.h`.
- One test of `people/` outside the five includes mesh-types: `contact_json_compat_test.cpp` checks, in one line, that
  mesh-types' `NamedRelays` keeps the four names it should from the relays core's codec read (DG008's step 6). That
  rule is mesh-types' own and its tests hold it (`relay_names_test.cpp`: junk, ourselves, repeats, the cap of four),
  so in the major that line goes and the case keeps its core half: the relays as read, and as written again.
- Two repositories call them, and no other: pp-cpp-comms' `live` (`LiveHopRanking`, `LiveHopRelayDeps`) and pp-dude's
  mesh wiring (`MeshConnectivityWiring`, `ProductMesh`, `SessionMesh`, and the call probe). pp-node, pp-bank,
  pp-ledger-apps, pp-cpp-play and pp-cpp-mesh include none of them. Seven more pp-cpp-comms files include
  `MeshHopPolicy.h` and use nothing of it but `PeerIdFromContact(s)`, which `ContactIdentity.h` has had since DG008's
  step 1. Those includes simply go.
- Five functions read a `Contact`: `CollectContactHopCandidates`, `ContactPeerIds`, `TrustedRelayPeerIds`,
  `MakeRelaySetContext` (for its anchors) and `BuildAddressDisclosurePolicy`. Each turns contacts into PeerIds,
  accounts or address rows. The rest names mesh-types' words only, and `MeshNodeReputation` and `LastGoodRelayStore`
  name no mesh word and no contact.

1. **A move, not a redesign.** Nothing in step 5 changes which relay or hop is picked, which score a hop gets, or what
   is kept on disk. Every test case moves with its code and is unchanged (4). What would change a choice is named in 6
   and is not part of it.
2. **The homes:**
   1. **Core's `people/` keeps the contact half, with no mesh word,** in one header, `people/ContactPeerSets.h`:
      - `ContactPeerIds` (as today).
      - `FriendlyPeerIds`: the Friendly contacts' PeerIds, `TrustedRelayPeerIds`' contact half.
      - `ContactHopRows`: for each contact not Blocked, its first PeerId and the addresses that name it, or all its
        addresses when none does, as plain (PeerId, addresses) pairs. These are `CollectContactHopCandidates`' inputs
        today, read the same way.
      - `ContactDisclosureSets`: the PeerIds and account ids that go to `contacts`, `friendly` and `blocked`, as sets
        of strings.
   2. **pp-cpp-mesh's reach takes the choice in the mesh's words,** in a folder of its own, `mesh/reach/relays/`, in
      namespace `pp::mesh`, under the same names:
      - The relay-set rules: `RelaySetContext`, `MakeRelaySetContext`, `ApplyRelaySetRules`, `AnchorLed` and
        `kMaxUnknownBetweenAnchors`.
      - The claims audit: `ObservedNode`, `ClaimsContradicted` and `AuditNodeClaims`.
      - `MeshNodeReputation` and `LastGoodRelayStore`. Each keeps its file and its schema at the path its caller
        gives, written with pp-cpp-common's `AtomicFileWrite` as the mesh's directory cache writes its own.
      - The circuit hop list: `BuildCircuitHopList`, which takes the contact rows as plain pairs, and its parts.
        Two of them stay public, as the caller uses them alone: `CollectSeedHopCandidates` (the org seeds) and
        `CollectContactHopCandidates`, which takes the contact rows and builds their candidates (the introducers).
      - `KeepCircuitRelays`, `KeepTrustedRelays`, `TrustedRelayPeerIds`, `DirectoryNodesForDial` and
        `ProviderServeScopeMask`.

      Where two callers would wrap the same contact set into mesh words, the mesh takes the plain set, so neither
      caller writes the wrap. `TrustedRelayPeerIds` takes the Friendly PeerIds and adds the org seeds', read with
      pp-cpp-amp's `PeerIdFromMultiaddr`. `CollectContactHopCandidates` builds the contacts' candidates from the rows,
      for `BuildCircuitHopList` and for a caller that wants them alone. The disclosure sets have one caller, pp-dude,
      which builds `mesh::AddressDisclosurePolicy` from them; a second caller would move that into the mesh too.
   3. **pp-cpp-comms' `live` takes the media hop ranking as its own:** `RankMediaHopsEscalating`,
      `ResidualCapacityForLoad` and `ExcludeSelfHop`, with `RankMediaHops` and `CandidateRelayScopes` as their inner
      parts. Which relay suits a call is the live session's policy (DG007), and `LiveHopRanking` is the only caller.
   4. **Two functions go with no replacement,** having no caller and no named need: `CollectLedgerGatewayHopCandidates`
      and `ExcludePeerIds`. `CollectDirectoryHopCandidates`, `CollectDhtHopCandidates`, `OrderCircuitHops` and
      `CompareNodeVersions` are kept as the moved functions' inner parts, public only where a moved test needs them.
   5. **Every public name of the five headers has a place.** All 31, with a grep of each over pp-cpp-comms' and
      pp-dude's `main` (code, not docs):

      | Place | Names | Called by |
      |-------|-------|-----------|
      | pp-cpp-mesh, public | `CollectSeedHopCandidates`, `CollectContactHopCandidates` (from the rows), `BuildCircuitHopList`, `DirectoryNodesForDial`, `KeepCircuitRelays`, `KeepTrustedRelays`, `TrustedRelayPeerIds`, `ProviderServeScopeMask`, `RelaySetContext`, `MakeRelaySetContext`, `ApplyRelaySetRules`, `AnchorLed`, `kMaxUnknownBetweenAnchors`, `ObservedNode`, `ClaimsContradicted`, `AuditNodeClaims`, `MeshNodeReputation`, `LastGoodRelayStore` | pp-cpp-comms: `BuildCircuitHopList`, `KeepTrustedRelays`, `TrustedRelayPeerIds`, the relay-set context and rules, `MeshNodeReputation`. pp-dude: all but `kMaxUnknownBetweenAnchors` and `ClaimsContradicted`, which the moved tests name |
      | pp-cpp-mesh, inner | `CollectDirectoryHopCandidates`, `CollectDhtHopCandidates`, `OrderCircuitHops`, `CompareNodeVersions` | none |
      | pp-cpp-comms' `live`, public | `RankMediaHopsEscalating`, `ResidualCapacityForLoad`, `ExcludeSelfHop` | pp-cpp-comms |
      | pp-cpp-comms' `live`, inner | `RankMediaHops`, `CandidateRelayScopes` | none |
      | pp-cpp-core, `ContactPeerSets.h` | `ContactPeerIds`; `BuildAddressDisclosurePolicy` becomes `ContactDisclosureSets`, which the caller turns into the mesh's policy | pp-dude |
      | Dropped | `CollectLedgerGatewayHopCandidates`, `ExcludePeerIds` | none |

   Mesh's and comms' text names no repository above them: their docs say "the caller", never the app.
3. **Order,** each its own release; consumers' moved branches build against the major's candidate before it is
   tagged, as in DG008's step 6:

   | # | Release | What | Pins |
   |---|---------|------|------|
   | 1 | pp-cpp-core, a minor | Adds `ContactPeerSets.h` (2.1). The five headers are deprecated by doc comment only | — |
   | 2 | pp-cpp-mesh, a minor | Adds `mesh/reach/relays/` (2.2) with its tests (4). Additive: the next free 16.x number | — |
   | 3 | pp-node | Moves its pins at its next release; it names nothing of the five | 1, 2 |
   | 4 | pp-cpp-comms, a minor | `live` holds the media ranking (2.3) and takes the rest from the mesh and core's sets; the seven idle includes go; its uses of 5's names move | 1, 2 |
   | 5 | pp-dude | Its mesh wiring takes the mesh's and core's names; its uses of 5's names move | 1, 2, 4 |
   | 6 | pp-cpp-core, a major | The five files and every deprecated name of 5 go; `pp_core_people` and the peers library drop `pp_mesh_types`; the module check refuses a mesh-types include under `people/`, tests included. Before the tag, pp-node's, pp-cpp-comms' and pp-dude's moved branches build and pass against its candidate, with the mesh of 2 | — |
   | 7 | pp-node, pp-cpp-comms, pp-dude | Each moves its pin to 6, in its own release, pp-node first | 6 |

   pp-bank, pp-ledger-apps and pp-ledger also pin pp-cpp-core but name nothing that 6 removes, so each moves its pin
   at its own next release.

   Reviews as usual: pp-node's owner reviews the mesh's minor. The relay-set rules and the claims audit decide whom
   a device trusts on what a stranger writes in the directory, so this design's reader reads that part as well.
4. **The tests move with their cases unchanged:**
   - To the mesh: `RelaySetRulesTest`'s six cases, which hold (by `RelaySetRules.h`' numbers) rule 7
     (`ASecondRelayOfAnOperatorIsTriedAfterTheOthers`, `AnAnchorLeadsAndUnknownNodesCannotCrowdThemOut`), rules 6 and
     8 (`WhatThisProfileDistrustsGoesLastNeverOut`), the version floor (`NodesBelowTheVersionFloorAreTriedLater`) and
     rules 5 and 6 (`OnlyAClaimInTheLiarsFavourIsContradicted`, `TheAuditDemotesTheContradictedNodeAndItsOperator`);
     `MeshNodeReputationTest`'s; `LastGoodRelayStoreTest`'s four; and eleven of `MeshHopPolicyTest`'s twenty (the
     circuit order, the directory's and the DHT's candidates, the trusted and circuit relays, the directory's
     addresses, the provider's scope). The circuit-order cases are also `CollectSeedHopCandidates`' and
     `CollectContactHopCandidates`', which they call.
   - To `live`: the seven cases of the media ranking (escalation, scopes, the DHT's public scope, capacity and
     affinity, seeds first, self, the hop's said load).
   - In core: `ContactPeerIdHelpers`, and `ContactAddressDisclosureTest` against the sets. A case split across two
     homes (`TrustedRelaysAreOrgSeedsAndFriendlyContacts`, the disclosure case) keeps its inputs and expected output
     in both: core's half checks the sets, and the mesh's or the caller's half gets the same strings.
   - Dropped: `CollectLedgerGatewayFiltersCapability`, with its function.
   - The two files: the mesh's test loads a fixture written by core's code as of v8.0.0, bytes checked in, and saves
     it byte for byte, beside the round trip of the new code.
5. **Every deprecated name in core goes in 6,** with its callers on each `main` today (2026-12-24):

   | Name | Callers outside core |
   |------|----------------------|
   | `base/Diag.h`, `Metrics.h`, `ShareableLine.h`, `StartupTiming.h` (pp-cpp-common's names under `pp::core`) | pp-dude: 33 files include them and 7 lines name them as `pp::core::` (listed below). pp-cpp-comms, pp-node, pp-bank: none |
   | `EnvRead.h`'s top-level `WarnNotAWholeNumber` | none |
   | `ProfileSecretsEngine::Vault()`, both | pp-cpp-comms: `OwnAccount.cpp` (4 lines: two checks and the two `ImportAccount` calls' arguments), `ConversationsFacade::RecoveryPhrase` (it checks the PIN: `VerifyPin` does that). pp-dude: `pin_gate_controller_test.cpp` (6 lines) |
   | `LinkDeviceCoordinator::ImportAccount` on the vault | pp-cpp-comms: `OwnAccount.cpp` (2 calls) and `link_device_coordinator_test.cpp` (1), to the engine's overload |
   | `NodeClaimClient::ClaimTook` | none |
   | `RetiredKeychainBackup.h` (`RemoveRetiredKeychainBackup`, `kRetiredKeychainBackupRemoveAt` = app 1.2.0) | none |
   | `RecoveryKeys::relay_operator_seed` (label `relay-operator`) | none |

   None stays, so no second major follows for leftovers. The `relay-operator` label's outputs stay in
   `vectors/recovery_seed_vectors.json`: core's test derives that label itself, so the file it writes is unchanged,
   and the label is never reused. pp-dude's 33 files, on its `main` at `ab1c914b`: `src/ai/AppActionWords.h`,
   `src/ai/hub/AgentSession.cpp`, `.h`, `src/ai/hub/tests/agent_session_news_read_test.cpp`,
   `src/app/Application.cpp`, `Bootstrap.cpp`, `main.cpp`, `src/gui/MascotPackController.cpp`,
   `src/platform/CallSystemUi_Ios.mm`, `PendingNotificationTap.h`, `src/present/CallMetricsTracker.h`,
   `CallPresenter.cpp`, `CallSystemUiBridge.cpp`, `CallWakePlaceholder.h`, `ChatPresenter.cpp`, `QrShownMetrics.cpp`,
   `src/present/chat/AgentTurnController.cpp`, `AttachmentSends.cpp`, `ChatController.cpp`, `ChatOpenMetrics.h`,
   `ChatTranscriptScroller.h`, `MessagingUpkeep.cpp`, `PictureSends.cpp`, `src/present/contacts/ContactsController.cpp`,
   `src/present/settings/tests/own_devices_test.cpp`, `src/present/shell/DeferredStartup.cpp`,
   `src/present/tests/call_system_ui_bridge_test.cpp`, `src/product/MeshNetworkReaction.cpp`, `SessionMesh.cpp`,
   `src/product/tests/mesh_network_reaction_test.cpp`, `product_stack_mesh_test.cpp`, `src/scan/QrScanner.cpp` and
   `tests/settings_security_devices_layout_test.cpp`; the 7 lines are `src/app/main.cpp` 110, 112, 113, 122, 178 and
   187, and `own_devices_test.cpp` 136.
6. **Later, not in step 5,** each a change of its own because it could change a choice or a thread:
   - The mesh's reach filling its own inputs from what moved in: `CircuitRendezvousDeps`' `rendezvous_candidates` and
     `last_good_relays` from the hop list and the store, `ICircuitHopReach::LastGoodRelayPeerKey()` from the store,
     and the relay pick through `MeshConnectivity::ChoosePeers` and `PeerReachSelect`. Today the caller writes that
     glue, and it stays the caller's in step 5.
   - Whether the DHT client's own soft reputation joins `MeshNodeReputation`, or stays apart.
   - The three items after it: pp-cpp-comms' hub settings holding the whole `MeshConfig`, a home for `MessageCipher`,
     `EncryptedPayload` and `LinkHandshake`, and the split of device linking.
7. **Done,** on `main` after 7:
   1. No library of `people/` links pp-cpp-mesh-types, and core's module check refuses a mesh-types include under
      `people/`. Core includes mesh-types only in `net/` (the node list), `product/` (the host's mesh settings) and
      `runtime/` (the mesh's executors).
   2. Every case of 4 passes in its new home, unchanged.
   3. The two files load from the v8.0.0 fixture and save byte for byte; `recovery_seed_vectors.json` is written
      byte for byte.
   4. No name of 5 is left in core, and no consumer names one.

**Rationale:** the five files sit in `people/` only because they once needed contacts, and the contact part is a few
lines that turn contacts into PeerIds. With that half left in core as plain sets, each rule lands where its words are:
the relay sets, the node memory and the circuit list on the mesh, which already takes the list a device pushes
(mesh-types' `MeshReachRole`), and the call's relay on the live session. Core's people then names no mesh word.
Folding the deprecated names into the same major saves the consumers a second round of pins.  
**Alternatives rejected:**
- All of it to pp-cpp-comms: the device's mesh wiring is neither records nor the live session, and it would sit
  above the mesh it configures.
- All of it to pp-cpp-mesh-types: logic and files in the shared types unit, which every repository pins.
- Each caller wrapping contacts into mesh words: the same wrap written twice, once in each caller.
- Wiring the moved parts into reach in the same step: it changes who calls the store and on which thread, so it is
  judged on its own (6).

## DG011 — pp-cpp-comms' two halves are cut inside the repository

**Date:** 2026-12-25  
**Status:** Accepted (Hongwei, 2026-12-25). 1 to 3 are done, the last on 2026-12-26: 1 is pp-cpp-comms v0.73.1; 3 is
v0.84.0, v0.85.0 and v0.86.0 (the price of a first contact; the chat, the group and its copy state; the control
message); 2 is v0.87.0, where a second joining module, `voice_binding`, answers messaging's voice ports with `media`'s
devices. Neither half includes the other, tests too, and the module check refuses it. With 2, four things need both
halves below the app: `voice_binding` beside the three that 4 names. 4 is decided for media by DG013, and for live
and calls by DG014  
**Decision:** The records half and the realtime half of pp-cpp-comms ([README](README.md#units-and-repositories))
are cut by ports inside the repository. No repository is born for either now. Counted by pp-cpp-comms' owner on its
v0.72.1, test files left out:

- `live` and `media` include nothing of records.
- `calls` includes records in 44 lines, in 23 files, of 18 headers. Each can be a port or a plain value that calls
  own. The largest is the message type that carries call control and the call's line in a chat; the others are the
  chat a call belongs to, the group, the group's copy state, who may invite, and the price of a first contact.
- Records include realtime in one place: messaging's voice messages include `media`, in 6 files, for the audio
  devices they share with calls.
- `net_binding` and `peer_rpc` are records' network side and include Amp and the mesh, as the order's step 1 made
  them to. The six records modules include neither, three includes of the mesh's types in `delivery` apart, which
  are on a list that only shrinks.

1. **The check and the runs by part, first.** The module check names the two halves: records include nothing of
   `live`, `media` or `calls`, with voice as the one exception until 2; `calls` → records is a list that only
   shrinks. A pull request that changes records alone leaves out `live`'s and `media`'s tests; one that changes
   `live` or `calls` alone leaves out records'. One that changes `media` runs messaging's tests until 2. A change to
   pins, the build or scripts runs everything, and so do `main` and every tag. The one job that says a pull request
   passed stays, and checks that what was planned ran.
2. **Voice off media:** the device port, so that messaging asks for a microphone and a speaker in its own words.
3. **Calls reach records only through ports that calls own,** bound in one module, as `net_binding` binds records to
   the network. A call's control message becomes a value of calls' own, and the binding turns it into records'
   message. After it, a pull request that changes records alone leaves out `calls`' tests too.
4. **A repository of its own is decided later,** by a decision of its own, once DG012 is in use. Three things need
   both halves below the app: `net_binding`, the binding of 3, and the lab tool, which runs a call with a group in
   it. A repository that holds them pins both halves; and while every library a product pins is released for every
   lower change the product takes, each further repository is one more release in each such round.

No step changes the wire or a stored format.

**Rationale:** the longest chain of repositories is given by what each part is for: ground, link, reach, the live
session, the product. What can change is how much rides on it. Records need none of link or reach, so they are
taken off that chain where it costs nothing: in the code, by DG001's ports, and in what a change has to run. Of the
last 100 changes merged to pp-cpp-comms' `main`, 39 touched records alone, 28 realtime alone, 16 both and 17 neither.
A full run's test time on that code, with the next release's pins, was 2,147 s over 4,154 tests: `media` 1,017 s,
`calls` 851 s, `messaging` 110 s, `live` 96 s, the other seven modules 73 s. A change to records alone leaves out
about half of that after 1 and about nine tenths after 3, and is no longer held by a timing test of the other half.
Of the 39, 13 also touched pins, the build or scripts and so run everything: about one change in four gets the
shorter run. What 1 costs: a timing fault of the half left out shows on `main`, not in the pull request, and is named
there before anything is run again.  
**Alternatives rejected:**
- Two repositories as siblings, joined in the app: the two bindings and the lab tool would have no home below the
  app, and nothing below it would test a message over a real link.
- Two repositories, realtime on records: no chain gets shorter, and a major of the ground costs one release more.
- Leaving it: every change to a conversation runs the audio rigs, and every mesh major reads through records.

## DG012 — pp-node's library is released for its own changes; the app may pin ahead on a recorded proof

**Date:** 2026-12-25  
**Status:** Accepted (Hongwei, 2026-12-25). In force since 2026-12-25: 6's two parts are on `main` (pp-node
33a0ef27 and 17f0c880, the proof workflow; pp-dude 2f250c71, the record, the check and the standalone node on the
app's set). Its 2, 3, 5 and 6 end, and its 1 loses the library tag, when DG015's change of the app is built; until
then it stands as written  
**Decision:** Read against the code by the owners of pp-node, pp-cpp-comms and pp-dude, whose corrections are in it.

1. **pp-node's library (`lib-vX.Y.Z`) is not released only to move pins.** Its pins move with its next release that
   changes its own code, and at each release cut of the app: there the library is tagged on exactly the set the app
   ships. On a release branch the check of 3 takes no record: on every repository both pin, the set is the pinned
   library tag's own list, so nothing pinned ahead is shipped. When the node itself needs something from below,
   pp-node's `main` moves its pins without a library tag of its own, so `main` may be ahead of the last library tag.
2. **Between those, pp-dude may pin a lower library ahead of pp-node's list, on a proof.** The proof is pp-node's own
   full build and suite, as its own runs do them on each platform, warnings as errors and its tools where it builds
   them, of the commit of the library tag pp-dude pins, on exactly pp-dude's set: every repository pp-node's build
   uses, at the tag and the commit pp-dude's build uses for it, and one pp-dude's build does not use at pp-node's own
   pin. It runs in pp-node, by a workflow that takes the tag and the set.
3. **The proof is recorded in git.** pp-dude's pin pull request commits a small record: the library tag and its
   commit, every lower tag of the set and its commit, the run, the date and the result. A check in pp-dude refuses a
   set that differs from pp-node's own list on a repository both pin and has no record that matches it, and a lower
   tag older than one a library it builds asks for.
4. **pp-cpp-comms' pins stay equal to pp-dude's,** as today: its pin moves ride its own releases. It moves to a
   round's set when the lower tags are there, without waiting for a tag of pp-node.
5. **A lower tag that breaks pp-node's build or tests is a release of pp-node,** whatever its number says. A proof
   that fails goes to pp-node's owner.
6. **Before it is in force:** pp-node has the proof workflow; pp-dude has the record and the check, the release
   branch's part of 1 in it, and what it builds from pp-node's own root (the standalone node beside the app, and its
   lab image) takes pp-dude's set. Each repository's own documents say the new way in the same pull requests.
7. **A released tag never moves.** A pin is a name. The record of 3 names commits, so the check refuses a tag that
   names another commit than the one proved. Each repository whose tags are pinned also keeps a released tag from
   being changed or deleted; that setting is its maintainers'.
8. **Unchanged:** the node as a product (its binaries, packages and images, from its release branches) builds on
   pp-node's own pins, and moves them when a lower fix matters to a node; a pin names a tag on the dependency's
   `main`; reviews; no step changes the wire, so a node and an app on different lower tags meet as two released
   versions do.

**Rationale:** counted on the tags, 27 of pp-node's last 30 library releases moved pins, and 15 changed nothing but
pins, the version and documents; of pp-cpp-comms' last 30, 9 and 2. Each of the 15 was a pull request, a review, a
merge and a tag in pp-node for a change made somewhere else, with pp-cpp-comms and the app waiting behind it. The
libraries below never did this to each other: pp-cpp-crypto's own list asks for pp-cpp-common v1.10.0 in a build that
uses v1.17.0. A library tag that only moves pins records a set and a green run; the record of 3 holds the same two
things, where they last. So a lower change the app needs reaches it in one pull request, and pins move slowly, pulled
by need, in pp-node as everywhere else. A change that breaks a library's code still takes every step.  
**Alternatives rejected:**
- The same for pp-cpp-comms: 2 such releases in 30, and the app runs none of its tests, so each round would need a
  second proof for almost nothing.
- A proof that is only a run: its logs are kept for a limited time, and nobody could check the set afterwards.
- Proofs of each library on a set of its own: two green runs on two sets say nothing about the third the app builds.
- Equal pins as today, with pp-node and pp-cpp-comms moving at the same time: about half an hour a round, counted
  over ten rounds, and the pins-only releases stay.

## DG013 — Media gets a repository of its own, pp-cpp-media

**Date:** 2026-12-28  
**Status:** Accepted (Hongwei, 2026-12-28; decides DG011's 4 for media alone; amends CS020's examples: Opus is leaf
plumbing); 6 is amended and 7 decided by DG014  
**Decision:** The media unit (capture, codec, playback) leaves pp-cpp-comms for a new public repository,
`pp-cpp-media`, with its history. It is the only move: `live`, `calls` and the joining modules stay in pp-cpp-comms,
and a repository for live and calls is a decision of its own, after pp-cpp-media has had a release or two. No wire,
stored format, screen or behaviour changes; the include paths (`media/…`), the namespace and the target names stay.
Read against the code by the owners of pp-cpp-comms and pp-cpp-third-party, whose findings are in it.

1. **What it builds on.** pp-cpp-common (errors, log, metrics), pp-cpp-mesh-types (one header, the channel byte),
   pp-cpp-sdl (the devices, CS022) and pp-cpp-third-party (Opus, and googletest for its tests). Not pp-cpp-core:
   media includes one header of core's today, for names that are common's, and links two of its libraries, and one
   test file holds two tests of a class of core's, which go to core; that goes first. It is the graph's row: media
   depends on the ground and asks for devices.
2. **Opus is leaf plumbing, in pp-cpp-third-party** (amends CS020's examples, which named it pp-cpp-comms'). Media's
   engine and messaging's voice messages both use it, and pp's copy is upstream 1.5.2 unchanged. CS020 moves a library
   to a module's repository when pp has to patch it for that module; here two repositories need it and neither patches
   it, which is CS020's 3. It is carried as upstream's tree, every file byte for byte, with its training material,
   documents and CI files left out and each cut listed in `UPSTREAM.json`, under its standard name `Opus::opus`
   (CS015). Records then never fetch the media repository. If pp comes to patch Opus for media, CS020's rule moves
   it then.
3. **The history comes with it.** Media's files are exported with their commits, under every path they have had,
   because the reasons for the audio code are in its log. Old messages stay as written, with one change: a bare issue
   number (`#123`) becomes `pp-cpp-comms#123`, so that it does not point at the new repository's own numbers. Eight
   old messages name repositories above media, most to say where code came from, others for a stored string or a
   check; they stay, since a changed word would make them untrue. What is written from the move on names nothing
   above media.
4. **The order,** each library released for its own change (DG012):
   1. pp-cpp-third-party v1.3.0 adds Opus.
   2. pp-cpp-comms v0.93.0: media off pp-cpp-core, and Opus taken from pp-cpp-third-party, the repository's own copy
      removed. After it the files that move are a released tag's.
   3. pp-cpp-media: the history is pushed to `main` once, and checked before the branch is protected: the tip's tree
      equals `modules/media` at pp-cpp-comms v0.93.0, read by the reviewer and by a second reader. The branch's
      protection, its required check and the rule that keeps a released tag (DG012's 7) are its maintainers' to set,
      before the first pull request. That pull request brings the layout (`src/media/`), the build, the CI and the
      documents, with the pins pp-cpp-comms v0.93.0 has for the repositories both pin, and v1.0.0 is tagged: its
      surface is stated (`interface.txt`) and in use.
   4. pp-cpp-comms v0.94.0 pins pp-cpp-media and removes `modules/media` in the same pull request, so no build holds
      two copies; pp-cpp-media stops a configure that already has its target.
   5. The app pins both. Its pin of pp-cpp-third-party moves ahead of pp-node's list with them, on a recorded
      proof (DG012's 2 and 3).
5. **Its checks, from the first pull request:** one required check over lint (format, platform conditionals, log text,
   the notices of CS023), build and test on Linux, macOS and Windows, the iOS and Android builds, the sanitizers and
   a consumer build (CS013). Its own text names nothing above it. Media has no fuzz target today; whether its frame
   reading is a reader of bytes from outside under CS027 is settled after the move.
6. **What stays joined.** `live`'s and `calls`' public headers carry media's types, so a major of pp-cpp-media is a
   breaking release of pp-cpp-comms for as long as they do. `voice_binding`, `calls_binding`, the lab tool, which
   uses media's test kit, and the tests of calls and live that include media stay in pp-cpp-comms.
7. **Not decided here:** a repository for live and calls, and where the joining modules and the lab tool live once
   calls leave.

**What it costs:** one more repository builds on five platforms, and one more pin is kept equal. A change that crosses
media and calls or records takes two releases: of the last 90 changes merged to pp-cpp-comms' `main`, 11 touched media,
7 of them with something else by the owner's count and 8 by the reviewer's, most of those cleanups or tests. Little test
time is saved: a pull request that does not touch media leaves its tests out already (DG011's 1); pp-cpp-comms' full
runs (`main`, a tag, a change to pins, the build or scripts) lose media's tests, 1,017 s of 2,147 s in DG011's count,
and pp-cpp-media's own runs gain them. A fix for a release line that still holds media inside pp-cpp-comms is made
twice, by hand. pp-cpp-third-party grows by about 4 MB of files (Opus after the cuts of 2) for the repositories that pin
it without using Opus, and an Opus update takes one more step: that repository's tag, then the pins.  
**Tried:** by pp-cpp-comms' owner on Linux, in a throwaway folder, on v0.92.0. Media with its tests builds with no
target of pp-cpp-core, pp-cpp-crypto, pp-cpp-amp or pp-cpp-mesh (gcc 14, Release, warnings as errors), and 622 tests
pass, the long matrices left out as CI leaves them. The change was one header and the link lines; the two tests of
core's class were taken out (624 became 622), and a small throwaway build file stood in for pp-cpp-comms' and
pp-cpp-core's build helpers. The export gives 383 commits from 2026-07-28 on at v0.92.0 (a few more by v0.93.0), and
its tip has the tree of `modules/media` at v0.92.0. Not tried: the Apple, Android and Windows files without core (a
search finds no name of core's in them; the CI of 4.2 shows it), and Opus built from pp-cpp-third-party.  
**Rationale:** in the graph media is a unit that stands alone: capture, codec and playback, on the ground, asking for
devices through a port. Since DG011's steps records build without it; `live`, `calls`, one joining module and the app
are its users, and the app includes it directly. A repository of its own lets a product take media without pp-cpp-comms,
takes most of the platform code out of a repository most of whose changes never touch it, and is the cut of DG011's 4
with the least joined to it, so it goes first; whether live and calls get a repository, and how, is decided with what it
taught. The costs above were weighed two days before this and read as "not alone, not now"; they stand, and are paid for
repositories that are the graph's units.  
**Alternatives rejected:**
- Media in one repository with live and calls: messaging's voice messages need media's devices too
  (`voice_binding`), so records' side would pin the calls' repository to record a voice message.
- Waiting until live and calls are decided: the media cut does not depend on that decision and makes it smaller.
- A fresh start with a pointer to the old history, as pp-cpp-mesh-types began: that was a few headers moved in one
  commit; here the reasons are in the log.
- Opus in pp-cpp-media, as CS020's example read: records would fetch the media repository for a codec they use
  without media, an edge the graph does not have.
- One pp-cpp-comms release that takes core out of media and moves it: the files moved would equal no released tag,
  and the move could not be checked by its tree.

## DG014 — Live and calls get a repository of their own, beside pp-cpp-comms; the app joins them

**Date:** 2026-12-28  
**Status:** Accepted (Hongwei, 2026-12-28, with the name and the joins in the app; decides DG011's 4 for live and
calls, and DG013's 7; amends DG013's 6: the joins and the lab tool do not stay in pp-cpp-comms, and a major of
pp-cpp-media becomes a breaking release of the new repository; takes up the shape DG011 rejected, two repositories as
siblings joined in the app, for what has changed since: below)  
**Decision:** The `live` and `calls` modules and the lab tool leave pp-cpp-comms for one new public repository,
`pp-cpp-realtime`, with their history. It stands beside pp-cpp-comms: neither pins the other. The two joining modules,
`calls_binding` and `voice_binding`, move into the app, which binds the ports (DG001). pp-cpp-comms keeps records and
`net_binding`, and no longer pins pp-cpp-media. No wire, stored format, signed bytes, screen or behaviour changes; the
include paths, the namespaces and the target names stay. Written from the design and the counts of pp-cpp-comms'
owner, and read against the code by that owner and the app's.

1. **What it builds on.** pp-cpp-common, pp-cpp-crypto, pp-cpp-mesh-types, pp-cpp-amp, pp-cpp-mesh, pp-cpp-core and
   pp-cpp-media; pp-cpp-third-party (googletest) and this repository's vectors for its tests. Nothing of records: no
   file of `live` or `calls`, tests included, includes a records module, and the module check has refused it since
   DG011's 3. What calls need of a conversation (the chat a call lands in, a group's members and a member's standing,
   which copy of the group's list a device holds, sending and receiving a call's control message, the call's line in
   the chat, the price of a first contact, storage) is handed in through ports that calls own.
2. **One repository, not two.** `live` includes nothing of `calls`; `calls` include `live` in 36 files. `live` has users
   without calls (the app's broadcast, the lab tool, and real-time play later), and such a user builds the `live`
   module alone, as today. Of the 80 changes among the last 200 merged to pp-cpp-comms' `main` that touched either,
   39 touched both, so two repositories would make half of those a change of two releases. The edge is one way, so
   `live` can be cut later if it gets a pace or a user of its own.
3. **The joins go to the app.** `calls_binding` answers calls' ports with records, and `voice_binding` answers
   messaging's voice ports with media's devices: about 1,000 lines, with the app as their only user. They hold no
   rules of calls or of records (the voice join keeps one of its own: a voice message does not play while a call has
   the speaker), and the product binds (DG001). Before they move:
   - **No format is spelled in a join.** The system message that carries a call's control (its two keys, its content
     type and the fields of its stored row) is made and read by a function of `delivery`, with its byte tests in
     pp-cpp-comms; the join hands it calls' type name and detail.
   - **What the joins use is stated surface.** The interface files of pp-cpp-comms and of the new repository name
     every header the joins and their tests include; by the app's interface check 15 are named by none today. The
     test kits they link get a `[testing]` section in their module's `interface.txt`, as media has: `calls`, `live`,
     `conversation` and `messaging`. They also link the mesh's test kit, a lower library's surface the app then
     depends on.
   - **The app's interface check reads `live`'s and `calls`' interface files from the new repository,** as it reads
     media's from pp-cpp-media; otherwise the two modules leave that check without an error once pp-cpp-comms no
     longer has them.
4. **What is tested where.**
   - A message over a real link: `net_binding`'s tests, which stay in pp-cpp-comms.
   - A call in a group whose list changes: the test bed that runs calls on several devices. 25 of its 28 cases use
     no records code, each device's member list being a set the test hands in; they go with calls and run on every
     pull request of the new repository. Three need a group's real statements and catch-up, and go to the app with
     the joins.
   - Calls against real records, before a release: a run in the app of the joins' tests and those three cases,
     against a named ref and commit of each of the two repositories, started by hand, its result written into the
     release's pull request. It is due when a release of either changes the ports between calls and the chat
     (`ICallConversation`, `ICallChats`, `CallGroupCopy`), what is answered through them (who is a member, a
     member's standing, which copy of the list a device holds) or how a group's copy catches up; each repository's
     `docs/RELEASE.md` says so. The app's nightly runs the same job at its pins. The job's workflow is
     reviewed by the app's maintainer, and who may start it is the maintainer's to say.
5. **A new kind of call message takes three steps:** the new repository, pp-cpp-comms, the app. Records list each kind
   of message with how fresh it must be and how it travels, and a device refuses a call message of a kind its list
   lacks. That stays: records decide how anything travels on their relay. The check that every call kind is listed is
   one of the joins' tests.
6. **The history comes with it,** as media's did (DG013's 3): the files of `live`, `calls` and the lab tool with
   their commits, under every path they have had; a bare issue number becomes `pp-cpp-comms#123`; old messages that
   name repositories above stay as written, and what is written from the move on names nothing above. The joins'
   own short history stays in pp-cpp-comms, and the app's pull request names the commit they come from. The
   documents and project notes about calls and live, which sit outside the three folders, come in the new
   repository's first pull request.
7. **The order,** each library released for its own change (DG012):
   1. The app pins pp-cpp-media v1.0.0 and pp-cpp-comms v0.94.0 (DG013's 4.5). The new repository is created only
      after that is merged and green: DG013 asked for a release or two of pp-cpp-media first, and this takes one
      release, in use by the app.
   2. pp-cpp-comms v0.95.0: the lab tool answers calls' ports itself, with a plain list of chats, and uses nothing of
      records (its message file keeps its form, shown by running the version scenarios on that step); the bed's 25
      cases of 4 move into `calls`, and the bed gets its place to hand in a group; 3's points for pp-cpp-comms; the
      texts in `live` and `calls` that name what is above them. After it the folders that move are a released
      tag's.
   3. `pp-cpp-realtime`: the history is pushed to `main` once and checked before the branch is protected: the three
      folders' trees equal pp-cpp-comms v0.95.0's, read by the reviewer and by a second reader. Protection, the
      required check and the rule that keeps a released tag are its maintainers' to set, before the first pull
      request. That pull request brings the layout, the build, the CI and the documents, and v1.0.0 is tagged.
   4. pp-cpp-comms v0.96.0 removes `live`, `calls`, the two joins, the lab tool and the pin of pp-cpp-media: a
      breaking release. No repository's CI runs the joins' tests between this merge and 5, so they and the three
      cases of 4 are run by hand on its head, with the app's branch built against it, before it merges.
   5. The app: one pull request with the new pin, pp-cpp-comms v0.96.0, the two joins with their tests, the run of
      4 and 3's change to the interface check. From then on pp-cpp-comms' owner reviews every change to the joins
      in the app. After it, and before the app's next release cut, a received sound file is checked once on an
      Android phone: `voice_binding` holds the lines that hand the platform to messaging.
   None of these shares a pull request with an unrelated pin move, and none lands between a release cut of the app
   and its release. From 2 to 5 `live` and `calls` take no other change: one that is due, such as what the mesh's
   next minor asks of `live`, lands before 2 or after 5, since 3 checks the trees against v0.95.0.
8. **Its pins and its checks.** DG012's 4 holds for it as for pp-cpp-comms: its pins stay equal to the app's, and move
   to a round's set when the lower tags are there. pp-node pins neither, so DG012's proof never names it. One required
   check, as pp-cpp-media has: lint, build and test on Linux, macOS and Windows, the iOS and Android builds, the
   sanitizers, `live`'s fuzz target and a consumer build. Calls have no fuzz target, though their control codec reads
   bytes from outside; whether CS027 asks for one is settled after the move. The timing tests of `live` and `calls`
   move with their rule: a timing failure stops the work until its cause is named. Its own text names nothing above
   it.
9. **Not decided here:** a repository for `live` alone.

**What it costs:**
- One more repository builds on five platforms, and one more pin is kept equal. A round of lower tags (a major of the
  mesh or of pp-cpp-core, a fix in the ground) now waits for two releases side by side, pp-cpp-comms' and this
  repository's, before the app can take it.
- A change that crosses records and calls takes two releases and a pull request in the app. Of the last 200 changes
  merged to pp-cpp-comms' `main`, 80 touched `live` or `calls`; 29 of those touched records too and 4 more a join
  only. Many were clean-ups across the repository and the work that parted the halves: since calls left records'
  types (v0.86.0), 5 touched `live` or `calls` and 2 of them records, too few to promise a rate.
- It saves few releases today: of pp-cpp-comms' last 30, 19 changed records alone and 1 `live` or `calls` alone.
- From the move on, a release of calls meets real records in the app, not below it: by the run of 4 when it is due,
  and otherwise when the app pins it.
- A media fix reaches the app through this repository, as it does through pp-cpp-comms today: three steps.
- The app takes over the joins, about 1,000 lines, and about 1,450 lines of their tests, the three cases of 4 and
  the part of the bed they need among them (an estimate: that part is not built). A second product that wants calls
  in its chats writes or lifts them.
- The lab tool's runs of an older build against a newer one wait in the new repository for its second release, and
  the nightly's group call no longer passes through a join.
- A fix for a release line that still holds `live` and `calls` inside pp-cpp-comms is made twice, by hand, as any
  fix there already is.

**Tried:** by pp-cpp-comms' owner on Linux, in a throwaway folder, on v0.94.0. `live` and `calls` alone, with
pp-cpp-comms' build files, build (gcc 14, Release, warnings as errors) and 1,317 of 1,317 tests pass. The test bed cut
to its 25 cases builds and passes with no symbol of records in the binary. The export gives 1,078 commits from
2026-07-28 on, with the three folders' trees equal to v0.94.0's; its list of old paths is still too wide and is
tightened before the push. Not tried: the other platforms, a build of its own, the lab tool without records, and the
bed's place to hand in a group for the three cases that go to the app.  
**Rationale:** in the graph the live session sits on reach and knows nothing of conversations, and calls are the one
join of the two planes. Since DG011's 3 calls reach records only through ports of their own, so what joins them is a
binding, and a binding is the product's. DG011 rejected this shape for two reasons. The bindings and the lab tool had no
home below the app: the lab tool can now do without records, and the bindings are small, hold no rules of calls or of
records, and have one user. Nothing below the app would test a message over a real link: `net_binding` and its tests
stay in pp-cpp-comms, and most of the calls' bed needs no records. What is left of that reason is the cost named above,
and 4's run is its answer. The media move showed the rest: the order (the lower release, a move checked by its tree, the
removal with the pin) held in one day, and a repository that pins a sibling only to join it adds a step to every fix of
that sibling, which is why the joins do not stay in pp-cpp-comms.  
**Alternatives rejected:**
- The joins stay in pp-cpp-comms: it pins both pp-cpp-media and the new repository, and every call fix takes three
  steps (the new repository, pp-cpp-comms, the app) where it takes two today.
- A repository for the joins: one more repository and three or four steps, for a thousand lines with one user.
- Two repositories, one for `live` and one for `calls`: about half the changes to either touch both.
- The new repository on pp-cpp-comms, as DG011 weighed it: no chain gets shorter, and a change to records, the most
  frequent kind, takes a step more to reach the app.
- Waiting for more releases of pp-cpp-media: they would tell of media's pace, not of this cut, which 7's first step
  already holds until the app runs on media's first release.

## DG015 — The app links nothing of pp-node; the node beside it is a pp-node release

**Date:** 2026-12-30  
**Status:** Accepted (Hongwei, 2026-12-30; amends DG012 and mesh-node-boundary MB008). Its direction is pp-dude's
[node-on-this-computer](https://github.com/people-post/pp-dude/blob/main/projects/node-on-this-computer/DECISIONS.md)
NC012, NC013 and NC016; new here are the end of DG012's 5 (in 3), the tag for a release line's fix (in 5) and its
exception (in 8). Not built: DG012 stands as written until 7's step 4 merges  
**Decision:** Read against the code by the owners of pp-node and pp-dude, whose corrections are in it.

1. **The app links nothing of pp-node.** The app's node role goes: a desktop no longer relays or lists itself from
   inside the app. Of pp-node's hosting library the app's client used two things, the setup of the DHT's client and
   of the directory's client; both move to pp-cpp-mesh, on the mesh's own types. Of what the hosting call set for a
   client, the mesh reads the limits alone, and the app sets them itself. pp-dude drops the include, the pin and
   everything it built from pp-node's library.
2. **The node beside the app is a pp-node release.** Where a person runs a node on their computer, the app starts
   `pp-node-plus` as a process of its own. The app's build makes that binary from pp-node's source at a pp-node
   release tag, as pp-node's own top-level project on pp-node's own pins, on each desktop platform the app ships
   (Linux, macOS, and Windows once pp-node builds its binaries there), and signs it with the app. The app's builds
   between its releases carry a release candidate of pp-node, and move to a newer one only when pp-node has cut it:
   a candidate is a release step of pp-node (6), not one for each change. A final release of the app carries a
   final release of pp-node, and waits for it.
3. **DG012's proof ends** (its 2, 3, 5 and 6). No code of pp-node is built on the app's set any more, so pp-dude's
   record and check and pp-node's proof workflow go. The app and its node meet as two released versions do (DG012's
   8), like the app and any other node: there is no check of versions between them at run time.
4. **In its place the app tests the release it carries.** A job in pp-dude's runs takes the carried release through
   exactly the calls the app makes to its node: the start, the claim, the owner's calls, the status, and the end
   with the app. The page that shows the node shows the version the node reports. The app's labs build the node and
   its tools from the same tag; a job that is not required builds them from pp-node's `main`, for an early warning.
   A lab that needs a lower library newer than pp-node pins runs in that library's repository or in pp-node's.
5. **pp-node cuts no more library tags (`lib-vX.Y.Z`) on `main`** once no repository's `main` pins one; after 1,
   none does. DG012's 1 then reads without them: pp-node's pins move with its own changes and when the node needs
   something from below. A release line of the app that still links pp-node's library keeps its pin and the rules
   it was cut under. A fix it needs in that library is tagged on a pp-node branch cut from the tag that line pins,
   on exactly the set that line ships, and lands on `main` untagged if `main` needs it too. pp-node's selector of
   libraries and its checks that build them alone (MB008) go with the proof workflow: they have no user left. A
   tag an older line pins keeps its own copy of them.
6. **A release candidate of pp-node is not offered to people:** it has no public release page, and its tarballs
   and Debian packages are not public; a final release publishes them. A candidate's tag still builds and pushes
   its images, as before. Someone who installed a candidate from its packages installs a final release from then
   on. How is pp-node's `docs/RELEASE.md`.
7. **The order.** No step changes the wire.
   1. pp-cpp-mesh, in minors: the client setup of 1, and the rule for an address on the device itself that the
      app's link to its own node needs. Only step 4 needs that rule; step 2 does not wait for it.
   2. pp-dude: the client's setup onto it, the node role still on pp-node's library, behaviour unchanged and held
      by tests. It is a move of pins like any other: pp-cpp-comms and pp-cpp-realtime are released on that mesh
      first (DG012's 4).
   3. pp-node: what the app's node needs (pp-dude's node-on-this-computer NC015), 6's rule, and a release candidate
      with them.
   4. pp-dude, one change: the node as a process on that candidate, the node role, the include, the pin and the
      proof removed, and 4's job. With it this decision is in force. The same release of the app lets a group call
      use a node its person owns or is registered at (pp-dude's NC017, with a release of pp-cpp-realtime): until
      then the node role is what carries its owner's group call on a desktop.
   5. pp-node: the proof workflow, the library tags on `main`, the selector of libraries and its checks, and what
      its documents say of them go.
8. **Unchanged:** DG012's 4 (pp-cpp-comms' and pp-cpp-realtime's pins equal the app's) and 7 (a released tag never
   moves); the node as a product builds on pp-node's own pins; a pin names a tag on the dependency's `main`, with
   the one exception of 5 (a library fix for a release line, tagged on a branch cut from the tag that line pins);
   reviews.

**Rationale:** DG012's proof existed because code of two repositories met in one binary on one set of lower tags:
the app could move a lower library only if pp-node's code still built and passed on it. On pp-dude's `main` that
meeting is four functions of pp-node's hosting library, called at five places in one file; two of them serve the
node role and two set up a client in the mesh's own words, which is the mesh's job to offer. With the node as a
process of its own the meeting ends: the app pins one repository fewer, a lower change reaches the app without a
proof run in another repository, and pp-node's `main` needs no tag whose only reader is the app. What the app must
still know is that the binary it carries answers the calls it makes, and 4's job tests exactly that, on the binary
itself. The node runs outside the process that holds a person's keys and messages, so a request from a stranger is
never read beside them, and a fault in either does not end the other. What it costs: a person who wants to help the
network turns it on, where a desktop did so unasked; a desktop no longer carries its owner's group call from inside
the app, and the person's node does so only once calls learn of it (7's step 4); the app's installer carries a second
binary on every desktop platform; and a lower fix a node needs reaches the app's node only with a pp-node release
candidate.  
**Alternatives rejected:**
- The node inside the app's process, as the node role was: requests from strangers read beside the person's keys, a
  fault in one ends both, node work shares the lanes a call runs on, and pp-node's services get a second way of
  being run that every change must hold in.
- Keeping the pin for the labs alone: a pin no code links, and a proof of a set nothing ships.
- A check of versions between the app and its node at run time: a rule no other node on the network gets, for a
  pair fixed when the app is packaged.
- pp-node's release workflow building the binary for every platform of the app: the app's pipeline signs it in any
  case, inside its bundle where the system asks for that, and builds pp-node from its own root already for its labs.
