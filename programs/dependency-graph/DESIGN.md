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

**What identity already is.** 61 non-test files of `people/` reach no mesh-types header. Among them is the identity
set: the account and its card (`IdentityStore`, `AccountCard`, `AccountCardRequest`, `AccountCardPolicy`,
`AccountStateCodec`, `CardKeys`, `CardMessaging`, `OwnedRelays`, `PeerCards`, `RelayGrantSigner`), the device
(`DevicePeerId`, `DeviceFeatures`, `LinkDeviceCoordinator`, `LinkDeviceExchange`, `LinkOffer`), the account's keys
(`RetiredKeychainBackup`, `RegistrationStatus`, `ProfileIdentityView.h`) and `types/` (`KeyCard`, `IdentityTypes`,
`ILocalAccount`, `IAccountSigningAccess`, `IContactTrustAccess`, `RelayGrant`, `ShortPersonId`), on the card
(`people/card`). Two more join once they stop reading a directory helper: `PeerKemKeyStore.cpp` and
`PeerSigningKeyStore.cpp` include `DirectoryJson.h` only to spell `ContactIdKind::Account` and `PeerId`.

What the identity set reaches: pp-cpp-common, pp-cpp-crypto, and core's own `crypto/`, `error/`, `base/` (`Secret.h`)
and `types/` (`CommonNames.h`, `SchemaVersion.h`, `ProtocolIds.h`, `PlatformLimits.h`, `SecureBlobStore.h`).

**Who else uses the directory's words.** pp-cpp-mesh reads the directory over Amp and over any `IDirectoryClient`
([`NameDirectory.h`](https://github.com/people-post/pp-cpp-mesh/blob/main/include/mesh/discovery/NameDirectory.h)):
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
client pin. It ends depending on pp-cpp-common alone.

- **The two calls,** `IPeopleDirectory`: `SearchPeople(query)` and `LookupByAccount(account_id)`. The node list is
  not here.
- **The hit,** `DirectoryHit`: the person's fields as the mesh-types struct has them today (names, ids, account id,
  keys and their binding as bytes, the initiation floor, the icon, `seq`, `expires_at`), with its devices as rows.
- **A device row,** `DirectoryDevice`: the device's id (its PeerId, as a string), its addresses (opaque strings), the
  relays it names (carried through untouched: the client keeps the order and the bound it read, and nothing above it
  reads them as more than strings) and `updated_at`. It takes `DirectoryEndpoint`'s place in the hit, with the same
  field names (`peer_id`, `multiaddrs`, `relays`, `updated_at`), so no consumer has to rename a field;
  `DirectoryEndpoint` stays mesh-types' word for the node list.
- **The contact's words:** `ContactId`, `ContactIdKind`, `ProfileIconRef`.
- **Their codecs,** split out of `people/types/DirectoryJson.h`: the kind's spelling (`account`, `peer_id`,
  `blockchain`, `custom`), the ids array, the icon and the hit with its device rows. The bytes they write do not
  change.

The client parses the service's answer straight into these types. A reader (contacts, people search, the shadow cache)
includes the contract and is handed an `IPeopleDirectory`; it never includes the client's header.

**Until step 6 the value types are aliases** of mesh-types' (`using ContactId = mesh::ContactId;` and so on, the
device row of `mesh::DirectoryEndpoint`), so a consumer moves by spelling alone: a `Contact`'s `ids`, a hit a
consumer builds and a hit core hands back are one type under either name. In step 6 they become core's own structs
with the same fields, and the contract stops including mesh-types. `IPeopleDirectory` is core's own from step 1.

### 2.2 Identity

The identity set of § 1 becomes one library, `pp_core_identity`, built on the card. Its files stay where they are, so
no consumer changes an include: 120 pp-cpp-comms files, 24 of pp-dude and 10 of pp-node include identity headers
today. A move to a folder of its own waits for a reason of its own (DG003, 1: if identity becomes a repository).

- **What it needs from outside, it asks through a port.** Getting a card is a service's job (DG004, 4): identity
  declares the port in its own words (an account's key card by its account id) and the directory client binds it.
  `AccountKeyResolver` is that binding today and moves to the client.
- **The peer key stores** spell the kind in their own words (the stored strings `account` and `peer_id`); they include
  no directory header, the contract's included, since it names mesh-types until step 6.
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
  mesh-types' words. It also binds identity's card port (`AccountKeyResolver`).
- **mesh-types' `IDirectoryClient` splits:** the node list stays there as the mesh's own interface; the two people
  calls leave it (§ 3, step 5).

### 2.4 `MeshConfig.h` leaves `types/`

It is the mesh's settings for a host (bootstrap peers, advertised addresses, limits, the DHT, capacity, pricing, the
media relay), read from the app's config file. In core only `product/` uses it (`ConfigSectionsJson.h`,
`MeshRole.h`), and `product/MeshRole.cpp` includes mesh-types itself. It moves to `src/core/product/MeshConfig.h`.
The old path keeps a forwarding header for one minor, and `pp_core_types` keeps its mesh-types link only for it; both
go in the core major (§ 3, step 6). Whether the struct belongs in pp-cpp-mesh-types instead is that repository's
owner's call; nothing in core needs it lower than `product/`.

### 2.5 What stays in core outside identity, on a list that only shrinks

Path and relay choice is not identity's and not the directory's: `MeshHopPolicy`, `RelaySetRules`,
`MeshNodeReputation`, `LastGoodRelayStore` and `ContactAddressDisclosure`. Their callers are the live session (a
call's hop choice: pp-cpp-comms' `live`, calls through it), delivery's relay choice (pp-cpp-comms' messaging hub and
`net_binding`) and the app's mesh wiring (pp-dude's `ProductMesh`, `SessionMesh`, `MeshConnectivityWiring`). They
stay in core's `people/` for step 4, named in core's module check as the only `people/` files allowed to include
mesh-types; the list never grows. Where they go is a later step with its own decision.

`PeerAccountBook.cpp` includes `MeshHopPolicy.h` and uses only the contact's words; that include goes in the first
release.

## 3. The order

Each step is its own release. pp-node moves its pins before the app, as in DG007. No step changes the wire or stored
data.

| Step | Release | What it does | Pins and tags |
|------|---------|--------------|---------------|
| 1 | pp-cpp-core, a minor | Adds `pp_core_directory`: `IPeopleDirectory`, the people words as aliases (§ 2.1) and their codecs; `people/types/DirectoryJson.h` forwards to the codecs. Core's readers of the directory take an `IPeopleDirectory`; their constructors that take `mesh::IDirectoryClient` stay, deprecated, and the HTTP client implements both. Adds `pp_core_identity`, its card port bound by `AccountKeyResolver`, and its two checks. Moves `MeshConfig.h` to `product/` with a forwarding header. Drops `PeerAccountBook.cpp`'s stray include. | Tag the merge commit. Consumers move to it in their next release, pp-node first. |
| 2 | pp-cpp-comms, a minor; pp-node; pp-dude | Each spells the people words as core's, includes the contract instead of mesh-types' directory headers, and `product/MeshConfig.h` instead of `types/`. pp-cpp-comms' `[mesh-types]` list keeps only `RelayNames` and gains nothing. | Each pins step 1's core. pp-node, then pp-cpp-comms, then pp-dude pins both. |
| 3 | pp-dude | Takes the node list from core's client (its `ProductMesh` node cache) instead of the mesh's `DirectoryClientNameDirectory`, so the mesh's `INameDirectory` is used whole or not at all. | pp-dude alone. |
| 4 | pp-cpp-mesh, a 15.x minor, then 16.0.0 | The minor deprecates `INameDirectory::Resolve`, `NameRecordFromDirectoryHit` and the Amp directory's person calls. The major removes them, once no consumer's `main` names them, and takes the waiting `query_peer_keys` change from its `docs/NEXT_MAJOR.md`. | Tag each. Consumers move to 16 in their own releases, pp-node first. |
| 5 | pp-cpp-mesh-types 3.0.0 | Removes the people words (`SearchPeople`, `LookupByAccount`, `DirectoryHit`, `ContactId`, `ContactIdKind`, `ProfileIconRef` and the helpers only they use); `IDirectoryClient` keeps the node list. Takes the six live-path timers out of `MeshLimits` (pp-cpp-comms' `live` owns them since DG007). | Tag. pp-cpp-core is the first to pin it, in step 6. |
| 6 | pp-cpp-core, a major | The aliases become core's own types with the same fields; the deprecated constructors and the forwarding headers (`types/MeshConfig.h`, the old `DirectoryJson.h` names) go; `pp_core_types` drops `pp_mesh_types`. Pins mesh-types 3.0.0. | Tag. pp-cpp-mesh, then pp-node, pp-cpp-comms and pp-dude move to mesh-types 3 and this core together, each in its own release, pp-node before the app. |

Between steps 1 and 6 both spellings build; after step 6 only core's. A consumer's branch that has moved is built
against each removal's candidate (step 4's and step 6's) before that removal is tagged.

## 4. Done

Step 4 is done when all of these hold on `main`:

1. pp-cpp-core's identity configures alone on pp-cpp-common, pp-cpp-crypto, core's `crypto`, `error`, `base` and
   `types`, and the card, with no pp-cpp-mesh-types (§ 2.2, check 1).
2. `pp_core_types` links no pp-cpp-mesh-types.
3. CI refuses a mesh-types include in identity, and its count of `mesh::` names there is zero.
4. pp-cpp-comms' `[mesh-types]` list holds `RelayNames` only (the shared value DG004, 2 allows), by include and by
   name.
5. pp-cpp-mesh-types has no people words, and pp-cpp-mesh names none.
6. The contacts a device stored before step 1 load and save byte for byte: a test loads files written by the release
   before step 1 and compares what it saves (the kind stays a string; ids, icons and device rows keep their keys and
   order).
