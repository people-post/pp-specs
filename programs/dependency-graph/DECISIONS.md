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
**Status:** Accepted (Hongwei, 2026-12-24). Design only until the store over HTTPS and the group icon are released and pinned (pp-cpp-core
v7.24.0, pp-cpp-comms' release that takes it, pp-node's move to it)  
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

## DG009 — The ledger's rules and formats off Amp

**Date:** 2026-12-24  
**Status:** Accepted (Hongwei, 2026-12-24). Code starts after this merges, in the order below. It runs beside step 4
(DG008) and does not displace the pricing work for the app, which comes first. The ledger's node roles reaching Amp
through a port are a later step, judged after this one and not part of it  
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
   | 1 | pp-ledger `lib-v7.N.0`, a minor | 1.1, 1.2, 1.4 and 1.5; `network::attachAmp` added. `Client`'s two Amp calls are kept and deprecated by doc comment | — |
   | 2 | pp-node | `LedgerSource.h` includes the wire header; `CheckedLedger.cpp` calls `network::attachAmp` (1 + 1 files; `LedgerRole.cpp` stays on `RoleRunner`) | `lib-v7.N.0` |
   | 3 | pp-ledger-apps | `RecoveryParts.h` includes the wire header; `ChainLink`'s Amp connect moves into a binding target of its own (2 files) | `lib-v7.N.0` |
   | 4 | pp-bank | `ClientChainView.h` includes the wire header and `pp_bank_chain` links `pp::ledger_wire` instead of `pp_client`; `LedgerClient.cpp` calls `network::attachAmp` | `lib-v7.N.0` |
   | 5 | pp-ledger `lib-v8.0.0`, a major | 1.3: `Client`'s two Amp calls and its Amp includes go; `pp_client` no longer links `pp_ledger_amp` | — |
   | 6 | pp-node, then pp-ledger-apps and pp-bank | each moves its pin, with its own release | `lib-v8.0.0` |

   It takes a major because 5 removes calls that consumers use until 2–4 are released; 1 moves nothing a consumer
   must change.

   **`lib-v8.0.0` changes no wire and no stored byte.** Earlier pp-ledger majors broke formats, and an operator must
   not read this one as such. Its release notes and `docs/ops/RELEASE.md` say so. A `lib-v7` node and a `lib-v8`
   node run in one network only once the `mixed` run on the commit tagged `lib-v8.0.0` has passed, as for every
   pair.

   **The programs rule.** `docs/ops/RELEASE.md` asks that "every node runs the same library major as the release
   that switches them on". It means the same formats, but by its letter a v8 node in a network whose programs a v7
   release switched on breaks it. Step 5 rewords it, in the same change as `lib-v8.0.0`, to name what it means:
   every node runs a library of the same format generation, with `lib-v7` and `lib-v8` one generation. The rewording
   is a rule for running networks, so it is put to Hongwei before the tag. Until he accepts it, the rule stands by
   its letter: no v8 node joins a network with programs on.

   It is a major of its own. As of pp-ledger's `main` 79b8239 none is planned for another reason: no pull request is
   open, pg8 switches programs on, and finality's cheaper proof is a later decision. If a format major is settled
   before step 5 is ready, step 5 rides it and saves a round of pins.
3. **Done,** checked at 5 and on each consumer's release in 6:
   - `pp_chain`, `pp_client`, `pp_operation` and `pp_ledger_wire` configure and link with no Amp target. A CI job
     builds them alone and fails on an include under `amp/` or `ledger/network/` in their files.
   - pp-ledger-apps and pp-bank configure and link every target but their binding with no Amp: Amp appears only in
     pp-bank's host binding and in pp-ledger-apps' link target.
   - Every byte equal. The moved types' encodings (`binaryPack` and the `lts` strings) are pinned by a golden test
     written against `lib-v7.10.0` before the move and kept after it. The client's fuzz seeds and every pp-specs
     vector pp-ledger reads pass unchanged. Nothing stored and nothing on the wire changes.
   - `"ampBudgets"` is still read from a node's config (`NodeConfig` is not touched), with a test that reads it.
   - A `mixed` run (`mixed.yml`, nodes of an older library tag beside the tagged commit's, in both topologies) passes
     on the commits tagged at 1 and at 5.
   - At 5: `RELEASE.md`'s programs rule is reworded to the format generation, and Hongwei has accepted the wording
     before the tag. Until then, no v8 node runs in a network with programs on.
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
