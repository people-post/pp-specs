# The dependency graph, on paper

**Status:** direction accepted (Hongwei, 2026-12-22); checked against the code the same day by the owners of
pp-cpp-mesh, the base libraries and pp-cpp-comms, whose corrections are in [DECISIONS.md](DECISIONS.md) (DG001–DG006).  
**Scope:** every C++ repository of the organisation.  
**Builds on:** [VISION.md](../../VISION.md) (a part someone outside can understand, audit or replace); pp-dude's
[capability-repos](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md) CR027 (a
repository is born on demand and splits where its users stop overlapping) and CR029 (the records plane and the live
plane); [cpp-source-layout](../cpp-source-layout/README.md) (a checked order of modules);
[mesh-node-boundary](../mesh-node-boundary/README.md).

This is the target every repository moves toward. It was derived from what each part is for, not from what the code
includes today; the code is then measured against it.

## The rule

**A unit depends on another only when its own job is stated in the other's words.** Where it only needs something
done for it (bytes moved, a device opened, a record fetched), it names a port of its own, in its own words, and the
product binds that port to whoever does the work (DG001).

A *unit* is a part with one job: a module, or a few modules that share one. A *port* is the small interface a unit
declares for a need. A *binding* is the code that implements a port with another unit; it knows both sides and holds
no rules of its own.

## The graph

| Unit | Its job | Depends on | Asks for through a port |
|------|---------|------------|-------------------------|
| **Ground** | The runtime, cryptography, identity (keys, ids, checking a card), and the plain values everyone shares (an id, an address) | nothing | |
| **Link** | A secure link between two identities | ground | |
| **Reach** | Finding an identity and getting a link to it: direct, by a punch, through a relay | link | |
| **Live session** | Real-time frames among peers over the best path, under one key | reach | signalling |
| **Records** | What people say and who receives it: content, conversation, delivery, messaging, account | ground | routes for the bytes, each on the lane the record names; the directory |
| **Media** | Capture, codec, playback | ground | devices |
| **Calls** | Who is in a call, and its key | records, live session, media | |
| **Service contracts** | Each service's words and its client: relay, mailbox, store, directory, payment | ground | a transport |
| **Money** | Accounts, programs, the bank: their formats and rules | ground | a transport |
| **Products** | Bind the ports, host the engines, own the screen | what they bind | |

Three things to read from it:

- **Messaging never knows the network.** Records build and test with no link and no mesh.
- **The live session belongs to the network side.** It sits on reach, below calls, and knows nothing of conversations.
- **Calls are the one join** of the two planes: records for who is in the call, the live session for the frames.

## Units and repositories

The graph names units, not repositories (DG003):

- **The ground is a layer, in several repositories:** pp-cpp-common, pp-cpp-crypto, the mesh's vocabulary and the
  identity part of pp-cpp-core. They are not merged: some users take pp-cpp-common alone, and pp-cpp-crypto carries
  heavy vendored libraries and a slower, security-reviewed pace.
- **Link is pp-cpp-amp and reach is pp-cpp-mesh,** and they stay two repositories: the ledger and the bank use links
  without reach.
- **pp-cpp-comms holds two halves:** records, and realtime (live and calls; media too, until DG013 moved it). They
  are cut by ports inside the repository; a repository of its own for either is decided later (DG011).
- **Media gets a repository of its own, pp-cpp-media** (DG013, accepted): it stands alone in the graph, on the
  ground, and moves with its history. Live and calls stay in pp-cpp-comms until a decision of their own.
- **Live and calls get a repository of their own** (DG014, accepted), beside pp-cpp-comms, neither pinning the other;
  the two joining modules go to the app, which binds the ports.
- **The live session is one unit, in pp-cpp-comms' `live` module.** It was in two places: pp-cpp-mesh had `live`,
  the relay attach client and three call-only pieces of `reach`. That half moved to pp-cpp-comms (DG007, done with
  pp-cpp-mesh v15.0.0); the relay server, the media frame and the mesh's wiring of the relay client stay in the mesh.

A repository is split, merged or moved only by a decision of its own, with a plan; DG007 is the first.

## Where the code differed on 2026-12-22

Counted from `#include` lines on each repository's `main`, test files left out:

| Gap | Size |
|-----|------|
| Records include Amp or the mesh | delivery: 11 of 163 files; messaging: 11 of 166; account, content, conversation: none |
| Calls reach past live into the network | 15 of 111 files (hop planning, peer capabilities) |
| The live session's mesh half | about 3,900 lines of pp-cpp-mesh; pp-node uses none of them |
| Identity includes the mesh's vocabulary | 12 files of pp-cpp-core's people, for the directory's client and types |
| The app sees Amp and mesh headers through pp-cpp-comms' facade | one public header |

## The order

Modules first, repositories after (DG005). No step changes the wire.

1. **Records off the network,** inside pp-cpp-comms. Delivery and messaging reach Amp and the mesh only through their
   own ports. Everything that binds lives in one module, `net_binding`, and the module check allows Amp and mesh
   includes only there and in `live`.
2. **Calls reach the network only through live,** inside pp-cpp-comms: path choice is the live session's job.
3. **The live session as one unit:** the mesh's half joins pp-cpp-comms' `live`. This moves the call path across
   repositories; its plan and order are DG007. Done 2026-12-24.
4. **Identity as its own unit** in pp-cpp-core, with the directory's client out of it, and the people directory's
   words in a contract below both (DG008, accepted; [design](DESIGN.md)). Done 2026-12-25.
   Beside it, **the ledger's rules and formats off Amp:** pp-ledger's rules link the wire's words instead of its client,
   and its client reaches Amp only through the binding (DG009, accepted).
5. **Path and relay choice out of core:** hop policy, relay sets and their memory go to pp-cpp-mesh's reach, the
   call's relay ranking to pp-cpp-comms' `live`, and core keeps the contacts as plain PeerId sets (DG010, accepted).
   Done 2026-12-25.
6. **pp-cpp-comms' halves cut inside the repository:** the module check and the runs by part, voice off media, then
   calls onto ports of their own (DG011, accepted). Done 2026-12-26; a repository of its own for either half is
   still to be decided.
7. **Media to a repository of its own,** pp-cpp-media, after it stops using pp-cpp-core and Opus has moved to
   pp-cpp-third-party (DG013, accepted). Live and calls are not part of it.
8. **Live and calls to a repository of their own,** beside pp-cpp-comms, with the joining modules in the app (DG014,
   accepted).

Beside the order, **how a lower change reaches the app:** pp-node's library is released for its own changes, and the
app may pin a lower library ahead of it on a recorded proof (DG012, in force since 2026-12-25). That ends when the
app links nothing of pp-node: the node a person runs beside the app is a pp-node release, built by the app's build
and started as a process of its own, and the app tests the release it carries (DG015, accepted; not built).

## Holding the line

The steps move code. Between them, each repository's owner keeps it from drifting (DG006): every change leaves the
repository closer to this graph or no further from it, and a repository exposes the smallest surface that meets a
named need. Both are rules of the [common agent guide](../../agents/COMMON.md) (17 and 18).
