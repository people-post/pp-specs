# Traffic classes — current state

**As of:** 2026-12-11 (phases 1–6 built)

Designed with Hongwei on 2026-12-10, and built in batches (DESIGN § 14, *Delivery*).

## Settled (Accepted)

TC001 seven classes in three tiers, each a preset of stream attributes; forwarded with its own budget · TC002 a
request carries its class · TC003 one scheduler per device, across peers and paths · TC004 ordering per stream · TC005 two delivery modes in Amp · TC006 congestion control and pacing: it budgets, it
doesn't judge · TC007 nothing per packet in the clear, a hop told only what it schedules with · TC008 relays schedule
with the device's model, forwarded budgets · TC009 the live session's data track owns bounded-reliable delivery (takes
over LD001–LD005) · TC010 HTTPS transfers budgeted · TC011 negotiated per link, a new major wire version · TC012 metrics
per class · TC013 phone policies, later · TC014 tier 1 first on the io lane.

All accepted by Hongwei on 2026-12-10, TC004–TC014 after the review amendments below. Amended 2026-12-10 after the review on PR #28 from pp-cpp-comms' live-session design (LS009): classes as presets, one
scheduling model for devices and relays; bounded-reliable delivery owned by the live session's data track, not Amp;
the congestion controller budgets but never decides that a link is lost, and the call's adaptation takes its budget
instead of estimating beside it.

## Phase 1 (built 2026-12-10)

No wire change; a peer on any release reads the same frames.

| Repository | What | Version |
|---|---|---|
| pp-cpp-amp ([#93](https://github.com/people-post/pp-cpp-amp/pull/93), v8.1.0 tagged) | `TrafficClass` presets; `ChannelPolicy::traffic`, `ChannelSession::SetTrafficClass` and a class per message; the `SendScheduler` in place of each link's round-robin queue (tier 1 earliest deadline first, tier 2 by weight, tier 3 last, work-conserving rate caps); per-class counts (`TrafficByClass`); `TransferBudget` (Background paused while audio or interactive frames flow); tier-1 posts first on the io lane | 8.1.0 |
| pp-cpp-mesh ([#50](https://github.com/people-post/pp-cpp-mesh/pull/50)) | Audio and video posted to the lane apart, each capped, audio as tier 1; each media frame sent as its class (Audio, LiveVideo; Forwarded at the relay); the operator snapshot's per-class traffic | 12.1.0 |
| pp-cpp-comms ([#16](https://github.com/people-post/pp-cpp-comms/pull/16)) | Direct chat and account cards are Messages, history sync Background | 0.6.0 |
| pp-node ([#54](https://github.com/people-post/pp-node/pull/54)) | `/metrics` by class (frames, bytes, queue delay p50/p95); a dashboard row | lib-v2.1.0 |

## Phases 2 and 3 in pp-cpp-amp (the lower-level batch, from 2026-12-10)

| Step | What | Amp |
|---|---|---|
| 2a | One pacer per device: a rate shared by every link; best-effort frames queued past it, dropped past their deadline | v8.2.0 |
| 2b | Receiver reports (channel 0, leading byte 5), offered in `amp_features` | v8.3.0 |
| 2c | A delay-based controller per path, acting only on congestion; tier 3 a scavenger; `congestion_control` | v8.4.0 |
| 2d | Send budgets to producers (`SendBudget(link)`) | v8.5.0 |
| 3 | Each channel keeps its own order, receiver-side, no wire change | v9.0.0 |

The first batch's pins moved up once: pp-cpp-mesh v13.0.0 (live paths' and the media relay's send budgets), pp-cpp-comms
v0.8.0 (the call's adaptation takes the relay's budget), pp-node lib-v2.3.0, then pp-dude.

Per-stream ordering drops order across a link's channels. An audit of pp-cpp-mesh and pp-cpp-comms found four places
that leaned on it, each fixed before a consumer takes Amp v9: in comms, a 1:1 call's glare refusal overtaking the
offerer's hello, and a redial's hello overtaking the old set's close; in the mesh, a live path's `path_add`/`migrate`
overtaking an old standby's close, and a media-relay data lane's open overtaking the old attach's close.

**Decided (Hongwei, 2026-12-10):** the device-wide queue and deadline drops move to phase 2 with the pacer (DESIGN
§ 14; TC003 amended); a background HTTPS transfer is held at its start while tier 1 is active, never mid-transfer, and
a tapped file goes first (TC010 amended); per-stream ordering is receiver-side, with no wire change (TC004, TC011
amended).

## Phase 4: relays (the second lower-level batch, from 2026-12-10)

| Step | What | Where |
|---|---|---|
| 4a | Forwarded traffic keeps its class; at a tier this side's own goes first; forwarded bytes within `forwarded_share` of a limited uplink | pp-cpp-amp v9.1.0 |
| 4b | The media relay sends each frame in its class, marked forwarded when relayed for another; a congested subscriber gets the lowest video level it asked for | pp-cpp-mesh v13.1.0 |
| 4c | Circuit carriers per tier: a nested link adds a tier-1 and a tier-3 carrier through its hop, each joined with a sealed Join and with its own lane and packet spaces; offered on the nested link's channel 0; lanes hand frames over as they arrive. The relay forwards each carrier in its tier's class (the request's `tier`, acked `tiers`), and every bridge as forwarded | pp-cpp-amp v9.2.0 (A031); pp-cpp-mesh v13.1.0 |

How 4c joins carriers was ours to choose (pp-cpp-amp A031): a Join whose tag only the link's two ends can make, so the
hop learns a carrier's tier and nothing that names the circuit (TC007); no tier mark per packet. A peer or relay on an
earlier release gets today's one carrier.

Their pins move up with each repository's own next change (pp-node #59; pp-cpp-comms and pp-dude by their sessions).

## Phase 5: the live session's data track (built 2026-12-10)

Designed in DESIGN § 11 (*As designed*), on the contract in [`contracts/media/`](../../contracts/media/README.md).

| Where | What | Version |
|---|---|---|
| pp-cpp-mesh-types | Data channels: the channel byte's kind 2 (`0x20`–`0x2F`) | v2.1.0 |
| pp-cpp-mesh | Data frames `Forward` in class `Interactive`, their own lane queue; the media relay carries them when its quote agreed `data: true`, keeps a window per seat (age, bytes) and answers the `repair` op, asking the publisher for the rest | v13.2.0 |
| pp-cpp-comms | The session's data track on both paths (numbering, kept frames, gaps asked and given up at the lifetime; the relay's `repair`, the pair control's `repair`); data marks no one heard and steps no path. Its events and its own wake (`DataMessage`, `DataLost`, `DataWake`) | v0.12.0 |
| pp-cpp-comms | Calls' first use: each call's data channel 0 — `CallUiBackend::SendCallData`, `SetOnCallData` (the sender by identity; a message given up says so) | v0.13.0 |
| pp-node | The relay's data track with the mesh's window defaults (3 s, 256 KiB per seat); repairs on the dashboard | lib-v2.4.0 |

## Phase 6: phone policies (built 2026-12-11)

Designed in DESIGN § 15 (*As designed*), on Hongwei's choices of 2026-12-10: in the background with no call only
Control and Messages go on; Android's stay-connected counts as the foreground, with Background held; low battery is the
operating system's low-power mode (iOS Low Power Mode, Android Battery Saver).

| Where | What | Version |
|---|---|---|
| pp-cpp-amp | `TrafficPolicy` (classes held) and `AmpRuntime::SetTrafficPolicy`: a held class waits in the scheduler, its transfers' `TransferBudget` paused | v9.3.0 |
| pp-cpp-mesh | `MeshHost::SetDeviceConditions` (metered, low power, background, stay-connected) and `DecideDeviceTrafficPolicy`, told to its Amp runtime | v13.3.0 |
| pp-node | Pins only | lib-v2.5.0 |
| pp-dude ([#1001](https://github.com/people-post/pp-dude/pull/1001)) | The device's conditions reported: the network monitor's `expensive`, the operating system's low-power mode (iOS and macOS `NSProcessInfo`, Android Battery Saver), the app's lifecycle and stay-connected mode | — |

## Next

Every phase is built. Left until something asks for them:

- Pacing HTTPS bytes to Amp's budget (DESIGN § 15), when a measurement shows it is needed.
- A screen on the live session's data track (an in-call chat or reactions: the app's).
- A node setting for the relay's data window (a field in pp-cpp-core's `MeshConfig`), if operators need one.
