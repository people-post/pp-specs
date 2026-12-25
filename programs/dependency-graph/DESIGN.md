# The dependency graph — design of step 4: identity as its own unit

Direction for [DG008](DECISIONS.md#dg008--step-4-identity-as-its-own-unit-the-people-directorys-words-in-core).
**Builds on:** the graph and its rule ([README](README.md)); DG001 (a need is a port), DG003 (units are not
repositories), DG004 (one word or two; identity stops at checking a card), DG005 (modules first) and DG007 (a move's
plan, with its pin and tag order). Code links are on `main` of each repository. Nothing here is built yet: it waits
until the store over HTTPS and the group icon are released and pinned (pp-cpp-core v7.24.0, pp-cpp-comms' release
that takes it, pp-node's move to it).

## 1. Where the code is

Counted on each repository's `main` on 2026-12-24 (pp-cpp-core at v7.24.0), test files left out.

**pp-cpp-core sees the mesh's vocabulary everywhere.** Thirteen files of `people/` and `types/` include
pp-cpp-mesh-types, and every core library sees it whether or not it includes it: `pp_core_types` links
`pp_mesh_types` publicly for one header, [`types/MeshConfig.h`](https://github.com/people-post/pp-cpp-core/blob/main/src/core/types/MeshConfig.h),
and every core library links `pp_core_types` through `pp_core_base`. Only the card's own build
([`PpCoreCard.cmake`](https://github.com/people-post/pp-cpp-core/blob/main/cmake/PpCoreCard.cmake)) turns that link
off. Outside `people/` and `types/`, `net/` (the directory's HTTP client and its switch), `product/` and `runtime/`
include mesh-types too.

**The thirteen files, by what they use:**

| What | Files | mesh-types words |
|------|-------|------------------|
| The people directory | `AccountKeyResolver.h`, `DirectoryShadowCache.h` | `IDirectoryClient`, `DirectoryHit` |
| | `DirectoryAnswers.h`, `DirectoryHitRank.h`, `types/PeopleDiscoveryBlocks.h` | `DirectoryHit`, `ContactId` |
| | `types/DirectoryJson.h`, `.cpp` | `ContactId(Kind)`, `ProfileIconRef`, `DirectoryHit`, `DirectoryEndpoint`, `NamedRelays` |
| | `ContactTypes.h` (the stored contact) | `ContactId(Kind)`, `ProfileIconRef`, `DirectoryEndpoint` |
| Path and relay choice | `MeshHopPolicy.h`, `.cpp`, `RelaySetRules.h` | `MeshHopCandidate`, `MeshDirectoryNode`, `RelayScope`, `ServiceLoad`, hop dial |
| Address disclosure | `ContactAddressDisclosure.h` | `AddressDisclosurePolicy`, `DirectAudience` |
| The mesh's settings | `types/MeshConfig.h` | `MeshLimits`, the DHT, capacity, pricing and media relay configs |

**The contact's words are more than the directory's.** `ContactId`, `ContactIdKind` and `ProfileIconRef` are what a
stored contact is made of: `ContactTypes.h` is included by 16 core files, 21 of pp-cpp-comms and 12 of pp-dude. The
peer key stores use the kind's spelling, and `DirectoryJson.h` (16 pp-cpp-comms files, 10 of pp-dude) mixes the
contact's codecs with the directory hit's.

**Most of `people/` already reaches no mesh-types header:** 61 of its non-test files. That is why identity's files
can be one library without moving (§ 2.2); it is not what decides which files are identity's. `PeerKemKeyStore.cpp`
and `PeerSigningKeyStore.cpp` include `DirectoryJson.h` only to spell `ContactIdKind::Account` and `PeerId`.

**Where these words are kept.** In pp-cpp-core one stored file is written with the contact's codecs: the contacts
(`ContactJson`: a contact's ids, device rows and icon). The peer key stores file each key under the kind's spelling
(`account`, `peer_id`) and the identity's value, in memory. In pp-cpp-comms 15 production files and in pp-dude 9 call
the same codecs, for records they store (conversations, group membership) and for what they send (a peer request's
identity, group payloads), so the codecs' bytes are a stored format and a wire format both.

**The live paths' timers.** pp-cpp-mesh-types' `MeshLimits` carries six of them (the active and standby heartbeats,
the active path's silence to fail over and to be lost, the reconnect window, the migration's timeout). Core's product
codec reads and writes them under the config file's mesh limits (`active_heartbeat_ms` … `migrate_timeout_ms`,
[`ConfigSectionsJson.cpp`](https://github.com/people-post/pp-cpp-core/blob/main/src/core/product/ConfigSectionsJson.cpp)).
pp-cpp-comms' `live` reads all six from that struct, the reconnect window only as a fallback: a path set's own
`reconnect_window` option wins, and the product always sets it (to the live session's constant), so the value from
the config file never takes effect.

**Who else uses the directory's words.** pp-cpp-mesh reads the directory over Amp and over any `IDirectoryClient`
([`NameDirectory.h`](https://github.com/people-post/pp-cpp-mesh/blob/v15.4.0/include/mesh/discovery/NameDirectory.h)):
for the node list in most places, and for people in `Resolve`, `NameRecordFromDirectoryHit` and the Amp directory's
person calls. pp-dude builds its node cache through that adapter
([`ProductMesh.cpp`](https://github.com/people-post/pp-dude/blob/main/src/product/ProductMesh.cpp)). pp-node includes
`types/MeshConfig.h` in three files, one of them its public `NodeMeshServices.h`. pp-bank and pp-ledger-apps include
none of these headers.

## 2. The units after step 4

```
pp-cpp-common, pp-cpp-crypto
  └─ core: crypto, error, base, types (no mesh-types)
       ├─ card ─ identity          (configures alone; no mesh-types, no directory)
       └─ directory contract       (the people directory's words and its two calls; no mesh-types after step 6)
            ├─ people              (contacts, the directory's readers: include the contract, never the client)
            └─ directory client    (core net: HTTP; implements the contract; the node list from mesh-types)
```

### 2.1 The people directory's contract

A new core module, `src/core/directory/`, library `pp_core_directory`, namespace `pp::core`. It is a service's
contract (the graph's "service contracts" row): the directory's words, in the lowest place both its readers and its
client pin. It ends depending on pp-cpp-common and pp-cpp-crypto: the codec reads a row's keys by their shape, so a
key or a binding this build does not know is "needs a newer app" as a fact of the row wherever it is read, a stored
row after an update too.

- **The two calls,** `IPeopleDirectory`: `SearchPeople(query)` and `LookupByAccount(account_id)`. The node list is
  not here.
- **The hit,** `DirectoryHit`: the person's fields as the mesh-types struct has them today (names, ids, account id,
  keys and their binding as bytes, the initiation floor, the icon, `seq`, `expires_at`), with its devices as rows.
- **A device row,** `DirectoryDevice`: the device's id (its PeerId, as a string), its addresses (opaque strings), the
  relays it names and `updated_at`. Until step 6 the codec passes the relays through mesh-types' `NamedRelays`, as
  today. In step 6 that rule (PeerId form, not the device itself, no repeats, at most four) leaves the codec: the
  codec keeps a bound of its own on what it reads (the first eight names that are each 1 to 128 ASCII letters and
  digits; it skips the others), and the mesh applies its rule
  where a row becomes its input, `MeshConnectivity::RegisterPeerRelays`, which applies it already. No route hands a
  row's relays to it yet: they reach only the mesh's directory cache, which reads them back through `NamedRelays`
  too. Every relay a contact stores today has passed the rule, so an honest row stores the same bytes after step 6;
  only a row the rule cuts would keep its extra names in `contacts.json`, which nothing hands to the mesh. It takes `DirectoryEndpoint`'s place in the hit, with the same
  field names (`peer_id`, `multiaddrs`, `relays`, `updated_at`), so no consumer has to rename a field;
  `DirectoryEndpoint` stays mesh-types' word for the node list, whose relays the client still reads through
  `NamedRelays`: the node list is the mesh's input.
- **The contact's words:** `ContactId`, `ContactIdKind`, `ProfileIconRef`.
- **Their codecs,** split out of `people/types/DirectoryJson.h`: the kind's spelling (`account`, `peer_id`,
  `blockchain`, `custom`), the ids array, the icon and the hit with its device rows. The bytes they write do not
  change.

The client parses the service's answer straight into these types. A reader (contacts, people search, the shadow cache)
includes the contract and is handed an `IPeopleDirectory`; it never includes the client's header.

**The device row's two helpers** come with it: the preferred row (the newest) and flattening the rows into a hit's
ids and addresses (`PreferredDirectoryEndpoint` and `FlattenDirectoryEndpoints` in mesh-types today, which leave it
with the people words). `ContactTypes.h` flattens a contact's rows with the contract's helper, and a file on § 2.5's
list that reads a contact's rows (`MeshHopPolicy.cpp` picks the preferred one) reads them as the contract's rows.

**Until step 6 the value types are aliases** of mesh-types' (`using ContactId = mesh::ContactId;` and so on, the
device row of `mesh::DirectoryEndpoint`), so a consumer moves by spelling alone: a `Contact`'s `ids`, a hit a
consumer builds and a hit core hands back are one type under either name. In step 6 they become core's own structs
with the same fields, and the contract stops including mesh-types. `IPeopleDirectory` is core's own from step 1.

### 2.2 Identity

Identity's job is the account, its keys, its card and the card's entries, the device's id, and checking them. Its
files are those that job names, and one library, `pp_core_identity`, built on the card; the build then shows they
need nothing else (each file of the set includes only files of the set, the card, and the floor below). The files
stay where they are, so no consumer changes an include: 120 pp-cpp-comms files, 24 of pp-dude and 10 of pp-node
include identity headers today. A move to a folder of its own waits for a reason of its own (DG003, 1: if identity
becomes a repository).

| In | Files | Why |
|----|-------|-----|
| The account and its keys | `IdentityStore`, `types/ILocalAccount`, `types/IAccountSigningAccess`, `types/IdentityTypes` | The local account: its keys and what may sign with them |
| The card and its entries | `AccountCard`, `CardKeys`, `types/KeyCard`, `CardMessaging`, `OwnedRelays`, `DeviceFeatures` | The card that states the account, and the entries it carries |
| The device's id | `DevicePeerId` | The id a device is known by under its account |
| Checking them | `PeerCards`, `PeerKemKeyStore`, `PeerSigningKeyStore` | A peer's card, and the keys taken only from a card that checked |

| Out, above identity in `people/` | Files | Why |
|-----|-------|-----|
| Getting a card | `AccountCardRequest`, `AccountCardPolicy` | Asking a device for its card and answering: a port's work, not checking (DG004, 4) |
| A relay's word | `types/RelayGrant`, `RelayGrantSigner` | A relay service's signed grant, made with identity's key: the service's word |
| Device linking | `LinkDeviceCoordinator`, `LinkDeviceExchange`, `LinkOffer` | Kept undecided, out of this step |
| The account's other state | `AccountStateCodec`, `RegistrationStatus` | Group members as the locker keeps them; where the account is registered |
| What people see | `ProfileIdentityView`, `types/ShortPersonId`, `types/IContactTrustAccess` | A screen's projection, a label, a contacts port for payments |
| Going | `RetiredKeychainBackup` | Deprecated; it goes at core's next major |

No file of the first table needs one of the second, so the smallest set holds (DG006).

- **What it needs from outside, it asks through a port.** Getting a card is a service's job (DG004, 4): identity
  declares the port in its own words and the directory client binds it. The ports are the key stores' resolvers
  (`IPeerSigningKeyResolver`, `IPeerKemKeyResolver`: an account's keys by its account id), and `AccountKeyResolver`
  is their binding. It moves to the client in step 1, with a forwarding header at its old path until step 6.
- **`OwnCards`** (people's peers library) keeps our own card, from our devices or got back from our relays, through
  `IAccountCardKeeper` (`Kept`, `CardFloor`, `AddAccountCard`), declared beside it, not in identity: identity does not
  call it (DG001). The resolver fills it. Adding is more than `PeerCards`' check and store: the keeper also refuses
  our own account's card from anyone but us and puts the card's keys into the key stores, so they resolve at once. An
  app's `OwnCards(identity, resolver)` compiles unchanged, and a core test builds it that way.
- **The peer key stores** spell the kind in their own words (`account` and `peer_id`); they include no directory
  header, the contract's included, since it names mesh-types until step 6. A core test above both holds their
  spelling equal to the contract's codec.
- **Its floor** is pp-cpp-common, pp-cpp-crypto, core's `crypto`, `error`, `base` and `types`, and the card.
- **Its check,** in two parts, both in pp-cpp-core's CI:
  1. **It configures alone.** `cmake/PpCoreIdentity.cmake` and `cmake/consumers/identity` do for identity what
     `PpCoreCard.cmake` and `cmake/consumers/card` do for the card: build it on its floor with no pp-cpp-mesh-types,
     no curl and no OpenSSL. This holds from the first release, while `pp_core_types` still links mesh-types for the
     forwarding header (§ 2.4).
  2. **It names nothing of the mesh.** The module check refuses an include of `mesh/types/`, `mesh/` or the directory
     client in identity's files, and counts `mesh::` names there too (a name can arrive through a header that is
     allowed).

### 2.3 People and the directory client

- **People** (contacts and what reads the directory) stays in `people/`: `ContactTypes`, the contacts store and
  book, `DirectoryShadowCache`, `DirectoryAnswers`, `DirectoryHitRank`, `PeopleDiscoveryBlocks`. Each includes the
  contract instead of mesh-types. `ContactTypes.h` takes the contract's device row where it flattens a hit's devices.
- **The directory client** stays in core's `net/`, where `HttpDirectoryClient` is: it implements `IPeopleDirectory`
  and keeps the node list (`ListMeshNodes`, `MeshNodeHit`, `DirectoryEndpoint`, `MeshCapabilitiesAd`) in
  mesh-types' words. A client of both directories is an `IDirectoryBackend` (`net/IDirectoryBackend.h`: the mesh's
  `IDirectoryClient` and `IPeopleDirectory` in one), the word the failover and switchable clients and the org's
  backend factory hold since step 6, when mesh-types' client no longer carries the people calls. It also binds identity's key ports and people's card keeper: `AccountKeyResolver` moves here.
- **mesh-types' `IDirectoryClient` splits:** the node list stays there as the mesh's own interface; the two people
  calls leave it (§ 3, step 5).

### 2.4 `MeshConfig.h` leaves `types/`

It is the mesh's settings for a host (bootstrap peers, advertised addresses, limits, the DHT, capacity, pricing, the
media relay), read from the app's config file. In core only `product/` uses it (`ConfigSectionsJson.h`,
`MeshRole.h`), and `product/MeshRole.cpp` includes mesh-types itself. It moves to `src/core/product/MeshConfig.h`.
`product/`'s data library links mesh-types itself.
The old path keeps a forwarding header for one minor, and `pp_core_types` keeps its mesh-types link only for it; both
go in the core major (§ 3, step 6). It is the host's settings section, so `product/` is its home; the mesh takes
nothing of that type.
After step 6 a consumer's include check may allow `core/product/MeshConfig.h` by name for the modules that run the
app's mesh, and nothing else of `product/`; the capability order is not widened for it.

### 2.5 What stays in core outside identity, on a list that only shrinks

Path and relay choice is not identity's and not the directory's: `MeshHopPolicy`, `RelaySetRules`,
`MeshNodeReputation`, `LastGoodRelayStore` and `ContactAddressDisclosure`. Their callers are the live session (a
call's hop choice: pp-cpp-comms' `live`, calls through it), delivery's relay choice (pp-cpp-comms' messaging hub and
`net_binding`) and the app's mesh wiring (pp-dude's `ProductMesh`, `SessionMesh`, `MeshConnectivityWiring`). They
stay in core's `people/` for step 4, named in core's module check as the only `people/` files allowed to include
mesh-types; the list never grows. Where they go is a later step with its own decision.

`PeerAccountBook.cpp` includes `MeshHopPolicy.h` for `PeerIdFromContact` alone. That helper and its two siblings
(`PeerIdsFromContact`, `IsContactPeerId`) read only a contact's ids and device rows, so they move to `ContactIdentity`
in the first release, and `MeshHopPolicy.h` includes `ContactIdentity.h` for whoever found them there.

### 2.6 The live paths' timers leave `MeshLimits`

The six timers are the live session's, not the mesh host's: pp-cpp-comms' `live` owns the paths since DG007.

- **At the end** `MeshLimits` has none of them, and the live session's own options hold all six. Five come from the
  host's settings: the active and standby heartbeats, the active path's silence to fail over and to be lost, and the
  migration's timeout. The reconnect window stays only as the path set's own option, with the live session's
  constant as its default; its `MeshLimits` fallback and its config key go.
- **The app's config file does not change.** The five keys stay where they are, with their names and ranges. Core's
  product codec reads them into plain durations of its own in the host's settings (`product/MeshConfig.h`), and the
  host hands them to the live session. `reconnect_window_ms` in a file is read and ignored, never written, so an old
  file still loads.
- **Order:** in step 1 core's settings gain the five fields beside the old ones (`PathTimers`,
  `MeshConfig::path_timers`), and the codec fills both from the same keys; on write a limit that is set is written as
  it was, and one left unset takes the path timer's, so a file read is written back the same. In step 2
  pp-cpp-comms' `live` takes the five through its own options, with defaults equal to its constants, and stops
  reading `MeshLimits`' reconnect window (the path set's option, always set, is the only one). In step 5
  mesh-types 3.0.0 removes the six. In step 6 core stops filling `MeshLimits`.
- **Check:** a test that a value set in the config file reaches the live session (the redial hold is the case that
  broke before), that the live session's defaults equal its constants, and that it reads none of the six from
  `MeshLimits`.

Core names them by what they are (a path's heartbeat, silence and migration timers), not by the repository that reads
them.

## 3. The order

Each step is its own release. pp-node moves its pins before the app, as in DG007. No step changes the wire or stored
data.

| Step | Release | What it does | Pins and tags |
|------|---------|--------------|---------------|
| 1 | pp-cpp-core, a minor | Adds `pp_core_directory`: `IPeopleDirectory`, the people words as aliases and the device row's helpers (§ 2.1), and their codecs; `people/types/DirectoryJson.h` forwards to the codecs. Core's readers of the directory take an `IPeopleDirectory`; their constructors that take `mesh::IDirectoryClient` stay, deprecated by doc comment only (consumers build with warnings as errors), for a client that is only the mesh's, and the HTTP, failover and switchable clients implement both (a client of both takes the new constructor, unambiguously). Adds `pp_core_identity` and its two checks; `AccountKeyResolver` moves to the client and binds identity's key ports, with a forwarding header at its old path; `OwnCards` takes `IAccountCardKeeper` (§ 2.2). Moves `MeshConfig.h` to `product/` with a forwarding header, and gives the host's settings the five live timers beside `MeshLimits`' (§ 2.6). `PeerAccountBook.cpp` stops including the hop policy (§ 2.5). Core's two gates (the capability edges, the module check) list the two forwarding headers, and people's peers library links `pp_core_net` for the resolver's where the build has net, so the people capability still configures alone. | Tag the merge commit. Consumers move to it in their next release, pp-node first. |
| 2 | pp-cpp-comms, a minor; pp-node; pp-dude | Each spells the people words as core's, includes the contract instead of mesh-types' directory headers, and `product/MeshConfig.h` instead of `types/`. pp-cpp-comms' `live` holds all six timers in its own options, five of them filled from the host's settings, and reads none from `MeshLimits` (§ 2.6); its `[mesh-types]` list keeps `RelayNames` and `OurRelaysDirectory`'s client header (a client of both, serving the node list), and gains nothing; whether that line ends is decided with step 6. | Each pins step 1's core. pp-node, then pp-cpp-comms, then pp-dude pins both. |
| 3 | pp-dude | Takes the node list from core's client (`ListMeshNodes`) for its node cache instead of the mesh's `DirectoryClientNameDirectory`. Not a gate: if it lands before step 6, the mesh's `INameDirectory` goes whole in 16.0.0; if not, its node-list half (`ListService` and the record converters, which name no person type) stays until a later mesh major. It rides pp-dude's step-6 move, and the name directory goes whole in 16.0.0 (`INameDirectory`, `DirectoryClientNameDirectory`, `NameRecord`, `NameCapabilities`): the node cache is built from `IDirectoryClient::ListMeshNodes` through `MeshDirectoryNodesFromHits` (`mesh/discovery/MeshDirectoryCache.h`). | pp-dude alone. |
| 4 | pp-cpp-mesh, a 15.x minor | Deprecates, by doc comment only (consumers build with warnings as errors), `INameDirectory::Resolve`, `DirectoryClientNameDirectory::Resolve`, `NameRecordFromDirectoryHit` and the Amp directory client's two person calls; marks the six timers as leaving `MeshLimits` at 16.0.0. | Tag. No consumer has to move. |
| 5 | pp-cpp-mesh-types 3.0.0 | Removes the people words (`SearchPeople`, `LookupByAccount`, `DirectoryHit`, `ContactId`, `ContactIdKind`, `ProfileIconRef` and the helpers only they use); `IDirectoryClient` keeps the node list. Takes the six live-path timers out of `MeshLimits`. | Tag. Pinned first by step 6's two majors. |
| 6 | pp-cpp-core, a major, and pp-cpp-mesh 16.0.0 | Each pins mesh-types 3.0.0. Core: the aliases become core's own types with the same fields; the deprecated constructors and the forwarding headers (`types/MeshConfig.h`, `AccountKeyResolver.h`, the old `DirectoryJson.h` names) go, with the gates' lines for them and people's peers library's link to `pp_core_net`; the codec's relay bound replaces `NamedRelays` (§ 2.1); `pp_core_types` drops `pp_mesh_types`, so a consumer that includes a mesh-types header links `pp_mesh_types` itself; the codec stops filling `MeshLimits`' timers. A client of both directories is core's `IDirectoryBackend` (§ 2.3). The mesh: step 4's deprecated calls go, and it takes the waiting `query_peer_keys` change from its `docs/NEXT_MAJOR.md`. Moving the mesh's pin is a major on its own: `MeshLimits` and `IDirectoryClient` are in its public API. | Tag both. pp-node, pp-cpp-comms and pp-dude move to the three together, each in its own release, pp-node first. |

Between steps 1 and 6 both spellings build; after step 6 only core's. A consumer's branch that has moved is built
against step 6's candidates before they are tagged. Folding the mesh's major into step 6 leaves one mesh major and
one round of consumer moves, not two. pp-bank, pp-ledger-apps and pp-ledger also pin pp-cpp-core or
pp-cpp-mesh-types but name nothing step 6 removes, so each moves at its own next pin; pp-node's build carries
pp-ledger across the core major.

## 4. Done

Step 4 is done when all of these hold on `main`:

1. pp-cpp-core's identity configures alone on pp-cpp-common, pp-cpp-crypto, core's `crypto`, `error`, `base` and
   `types`, and the card, with no pp-cpp-mesh-types (§ 2.2, check 1).
2. `pp_core_types` links no pp-cpp-mesh-types.
3. CI refuses a mesh-types include in identity, and its count of `mesh::` names there is zero.
4. pp-cpp-comms' `[mesh-types]` list keeps `RelayNames` (the shared value DG004, 2 allows) and `OurRelaysDirectory`'s
   client header (a client of both, serving the node list), by include and by name, and gains nothing. Decided with
   step 6: the line stays while that file names `mesh::MeshNodeHit`, and the file includes the mesh-types header
   itself, not through `IDirectoryBackend.h`.
5. pp-cpp-mesh-types has no people words, and pp-cpp-mesh names none.
6. What is kept or sent in these words reads and writes as before, byte for byte (§ 1): a test loads the contacts a
   device stored before step 1 and compares what it saves (the kind stays a string; ids, icons and device rows keep
   their keys and order); the contract's codecs write the same bytes as before for every case, the group payloads among them as the group
   icon's release leaves them; and a core test holds
   the peer key stores' spelling of the kind (`account`, `peer_id`) equal to the codec's.
7. The live session holds all six timers in its own options and reads none from `MeshLimits`, a value set in the
   config file reaches it, and `MeshLimits` has none of the six (§ 2.6).
