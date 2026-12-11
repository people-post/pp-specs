# Traffic classes — design

Direction for [DECISIONS.md](DECISIONS.md). Code links are on `main` of each repository.

## 1. Today: two delivery modes, no priorities

Everything a device sends over Amp leaves through one UDP socket per endpoint, shared by every peer. On a link
(an association with one peer) a channel is either **Reliable** or **BestEffort**: Amp's channel classes Transactional,
Control, Bulk and RealtimeControl all map to Reliable, only Realtime to BestEffort
([`L3/Types.h`](https://github.com/people-post/pp-cpp-amp/blob/main/include/amp/L3/Types.h)).

| Kind | How it travels | What protects it |
|---|---|---|
| Control: session signals, heartbeats, relay attach and quotes, keepalives | Reliable channels ([`ProductChannelPolicies.h`](https://github.com/people-post/pp-cpp-mesh/blob/main/include/mesh/l4/shared/ProductChannelPolicies.h)); signalling between devices also through the relay's mailbox | nothing: RealtimeControl is scheduled exactly like Bulk |
| Audio | BestEffort, straight to the socket; through the media relay in groups | the call's adaptation gives audio the bitrate first ([`LiveAdaptation.cpp`](https://github.com/people-post/pp-cpp-comms/blob/main/modules/live/LiveAdaptation.cpp)) |
| Messaging | Reliable channels per request, or the relay's mailbox over HTTPS | nothing on the link |
| Video | BestEffort; a frame leaves as a burst of fragments, unpaced | adaptation turns video off under pressure; the media relay drops stale frames ([`MediaRelayServer.cpp`](https://github.com/people-post/pp-cpp-mesh/blob/main/src/l4/media_relay/serve/MediaRelayServer.cpp)) |
| Files | up to 4 MiB peer to peer as one Reliable message; larger ones over HTTPS to the relay, one transfer at a time ([`LargeTransferLane.h`](https://github.com/people-post/pp-cpp-comms/blob/main/modules/content/LargeTransferLane.h)) | nothing |

Where kinds meet, nothing decides:

1. **One reliable sequence per link.** The receiver delivers reliable packets in order across the whole connection
   ([`Connection.cpp`](https://github.com/people-post/pp-cpp-amp/blob/main/src/L1/Connection.cpp),
   `DeliverReliableInOrder`): one lost fragment of a file holds back every later control message, chat and heartbeat
   on that link by at least a retransmit timeout. Waiting channels share the 128-packet window round-robin, one frame
   each ([`ChannelMux.cpp`](https://github.com/people-post/pp-cpp-amp/blob/main/src/L3/ChannelMux.cpp)): fairness,
   not priority.
2. **No congestion control and no pacing.** No congestion window, no bandwidth estimate; a file or a video frame
   leaves as fast as the socket takes it, and audio is lost at the socket or in the network behind it. The call learns
   of it about a second later from the receiver's jitter buffer, and cuts its own bitrate, never the file's; on the
   relayed path that pressure reads zero.
3. **Priority, where there is any, is per link; the uplink is per device.** A file to one peer harms a call with
   another, and HTTPS transfers are invisible to Amp altogether.
4. **One first-in-first-out io lane** runs media posts, link work, chat and receive handlers alike
   ([`RuntimeCore.cpp`](https://github.com/people-post/pp-cpp-amp/blob/main/src/link/RuntimeCore.cpp)); audio and video
   share one 64-frame queue onto it ([`LaneFramePoster.h`](https://github.com/people-post/pp-cpp-mesh/blob/main/include/mesh/shared/LaneFramePoster.h)),
   so a burst of video can get audio refused.
5. **Relays forward in arrival order.** A circuit carries a whole nested link on one BestEffort carrier
   ([`CircuitChannelPolicy.h`](https://github.com/people-post/pp-cpp-mesh/blob/main/include/mesh/l4/circuit/CircuitChannelPolicy.h));
   the media relay fans out per subscriber without ranking audio over video beyond dropping stale video.

## 2. Classes and tiers

A class says how urgent bytes are and how they must arrive. It is a **preset** of a stream's scheduling attributes,
named so products can ask for it (TC001):

| Attribute | Meaning |
|---|---|
| tier | 1 never waits, 2 shares by weight, 3 leftovers only |
| delivery | reliable, or unreliable with a deadline (§ 3) |
| deadline | how long a message is worth sending (unreliable), or how urgent it is (reliable, for ordering in tier 1) |
| weight | its share within tier 2 |
| rate cap | the most it may take, so no stream starves the rest of its tier |

Seven presets in three tiers, and forwarded traffic with a budget of its own:

| Tier | Class | Examples | Delivery | Deadline / weight |
|---|---|---|---|---|
| 1 — never waits | **Control** | handshakes, keepalives, acks, path probes, session and call signalling, ringing, relay attach and quotes | reliable | ~0 (first) |
| | **Audio** | calls, voice in any live session | unreliable with a deadline | ~150 ms |
| | **Interactive** | in-session chat and reactions, captions, remote input, shared boards, app state kept in step | unreliable with a deadline; the live session's data track adds repair (§ 11) | the stream's lifetime, 0.1–2 s |
| 2 — shares by weight | **Live video** | camera; screen sharing, which wins over camera | unreliable with a deadline, keyframe-aware, paced | a frame interval; weight 4 (screen share more than camera) |
| | **Messages** | chat, receipts, payments and quotes, card exchange | reliable | weight 2 |
| | **Foreground transfer** | a file someone is waiting for: an opened attachment, a send in progress; a broadcast viewer's buffer | reliable, chunked, resumable | weight 2 |
| 3 — leftovers only | **Background** | history sync, prefetch, backups, card refresh, directory and DHT upkeep, metrics, crash reports | reliable, chunked, resumable | — |
| own budget | **Forwarded** | what a device or node relays for others: circuits, hops, the media relay | as its own preset | as its own |

- **Tier 1** is served earliest deadline first, each stream within its rate cap, so a busy DHT or a flood of reactions
  cannot starve a call, and tier 1 together cannot starve tier 2 entirely.
- **Tier 2** shares what tier 1 leaves by weight, so a call's video and a file someone waits for both progress.
- **Tier 3** gets only what tiers 1 and 2 don't use, and yields first when the path slows.
- **Network upkeep** (keepalives, probes, DHT and directory messages) is Control or Background by urgency: a keepalive
  is Control, a routing-table refresh is Background.
- The same model runs on devices and on relays (§ 5, § 7): tiers, deadlines, weights and caps; the class names are for
  products, the schedulers see only the attributes.

## 3. Delivery modes

Amp has two (TC005):

| Mode | Behaviour | Used by |
|---|---|---|
| **Reliable** | every message arrives; acknowledged; resent until it does; ordered within its stream only (TC004) | Control, Messages, transfers |
| **Unreliable with a deadline** | sent once; dropped in the queue once older than its deadline; no resend | Audio, Live video, Interactive |

Bounded-reliable delivery (every message within a bound, gaps repaired, no head-of-line wait) is not a third Amp mode:
it is the live session's data track, which asks for its own gaps end to end and uses the media relay's cache as a
shortcut (§ 11, TC009). Every case that needs it lives in a live session, and one owner keeps the mechanism in one
place. Applications may add redundancy above (repeating the last few small messages in each packet), so most losses
need no repair.

## 4. A request carries its class

A class belongs to what is asked for, not to a channel type or a protocol (TC002). Opening a stream, sending a
message or starting a transfer names a class; a request may be **raised** or **lowered** while it lasts:

- a prefetch becomes a foreground transfer when someone opens the file;
- a send in progress drops to background when its screen is left;
- a call's video is lowered to nothing when the call goes audio-only.

Products choose classes (calls, messaging, content, live sessions); the transport only honours the attributes they
stand for. Today's channel policies keep working: each maps to a default class (Control and RealtimeControl → Control, Transactional → Messages,
Bulk → Foreground transfer, Realtime → by the track: audio or video).

## 5. One scheduler per device

Priority is decided once per device, across all peers and paths, where the scarce resource is: the uplink
(TC003).

1. **Queues by tier**, and within a tier by stream, each stream belonging to a peer and carrying its preset's
   attributes.
2. **Each send opportunity** (from the pacer, § 6) goes to the highest tier with something ready: tier 1 earliest
   deadline first within each stream's rate cap; tier 2 by deficit round-robin over the weights; tier 3 only when
   tiers 1 and 2 have nothing ready.
3. **Within a tier**, streams of equal deadline or weight are served fairly (round-robin by bytes), so one peer cannot
   take a tier's whole share.
4. **Deadlines are enforced in the queue:** an audio or video frame past its deadline is dropped before it is sent,
   never after it took the link; a video frame's loss marks its dependants as droppable until the next keyframe.
5. **Fragments of one message stay together** in its stream, but streams interleave at fragment boundaries, so a 4 MiB
   file never holds the socket for the time it takes to send.

The scheduler lives in pp-cpp-amp beneath the links: links stop sending on their own, and hand their packets to it.

## 6. Congestion control and pacing

Each path has a congestion controller that estimates what it can carry, and a **pacer** spends that rate on the
scheduler's choices (TC006):

- **Delay-based, with loss as a backstop** (in the family of WebRTC's Google Congestion Control): queues building up
  show as rising delay before loss, which is what live classes need.
- **Tier 3 is a scavenger** (as LEDBAT): it backs off as soon as delay rises a little, so background traffic never
  causes the queueing that hurts tier 1.
- **Feedback:** reliable streams' acknowledgements carry timing; unreliable streams need receiver reports (arrival
  times of recent packets), a small addition sent as Control.
- **It budgets; it doesn't judge.** The estimate says how much to send, never whether a path is failing: deciding that
  a link is lost stays with pp-cpp-mesh's path set (pp-cpp-comms LS009's single Recovering trigger). A falling estimate
  lowers budgets; it starts no recovery.
- **One controller per bitrate.** The scheduler tells producers what their streams can have: the call's adaptation
  takes its audio and video budget from it and no longer estimates from the jitter buffer (which goes back to timing
  playout only); a transfer reads its rate; the media relay sends each subscriber what that subscriber's estimate
  allows.
- **Paths share one uplink:** when several paths (direct to one peer, relayed to another, HTTPS to a relay) leave
  through the same access link, the device's total is the sum the uplink allows; the scheduler splits it by tier first
  and by path second.

## 7. Relays and forwarded traffic

A relay schedules with the same model as a device: tiers, deadlines, weights and caps (TC008).

- **The media relay** schedules each subscriber's queue by tier and, within it, by deadline and weight (it knows
  audio from video and from the data track by track kind); it drops stale video for a subscriber whose path is slow
  (as today), and with the subscriber's estimate it chooses the video layer to send.
- **Circuits** carry the nested link in one carrier per tier instead of one BestEffort carrier, so the relay can
  forward tier 1 first without reading it (§ 8); within a tier it forwards in order, the sender's scheduler having
  ordered it already.
- **Forwarded traffic** has its own budget on the relaying device or node. On a user's device its own traffic comes
  first and forwarding takes a bounded share; a node whose service is relaying sets its share by its terms. Forwarded
  bytes keep their own attributes inside the forwarding budget, so a relayed call still beats a relayed file.
- **The media relay's cache** for the live session's data track is in § 11.

## 8. What a hop can see

A class on the wire tells an observer what kind of thing is happening — a call, a file, someone typing — even with
every payload sealed end to end, as all of them are. So (TC007):

1. **Nothing per packet in the clear.** Amp's stream fields are inside the sealed part of a packet; a network observer
   sees sizes and timing only, as today.
2. **A hop learns, per stream and once, only what it schedules with.** A circuit relay learns a stream's tier, by the
   carrier it comes on, and nothing else. The media relay, which already knows audio, video and the data track by
   track kind, is also told a stream's deadline or weight at attach.
3. **Padding and timing cover are not part of this program;** if needed later they are a policy above it.

## 9. Transfers outside the transport

HTTPS transfers to a relay (large files, profile photos) do not pass through Amp's scheduler, so they obey it from
outside (TC010):

- the transfer lane asks the scheduler for its budget, by class, and paces itself to it (chunked uploads at that
  rate; downloads pulled chunk by chunk, so the receiver's request rate is the pacing);
- while anything in tier 1 is active, background transfers stop and foreground transfers take only what tier 2
  leaves. "Stop" is at a transfer's start: a background transfer waits to start while tier 1 is active, one already
  running finishes, and one a person asked for goes ahead of it. Holding a running HTTP transfer for a whole call
  would risk the server's timeout, and one transfer thread would keep a tapped file behind it (Hongwei, 2026-12-10).

Moving large transfers onto Amp, so that one scheduler sees every byte, is left for later; the budget interface is the
same either way.

## 10. Producers and the io lane

The io lane is first-in-first-out (§1, item 4). With a scheduler beneath the links, producers need not pass through
it in order (TC014):

- tier-1 posts (control, audio frames) are taken before others in each turn;
- audio and video get separate queues onto the lane, each with its cap, so video can never get audio refused;
- sending media moves off the lane where it can: the scheduler's queues are the hand-off point, safe to fill from a
  media thread.

## 11. Live sessions: the data track

A live session (pp-cpp-comms `live`) gets a **data track kind** beside audio and video, defined in the media-channel
contract, and owns bounded-reliable delivery for it (TC009, from LD001–LD005):

- **Over Amp's unreliable mode, with the track's lifetime as the deadline.** Messages carry a sequence number per
  stream; the receiver asks for gaps (negative acknowledgements); the sender keeps each message for resend until its
  lifetime passes, then the receiver reports it lost; messages are handed over as they arrive, ordering the
  application's. A repair travels as the track's own class.
- **End to end on a direct link; the media relay's cache as a shortcut on a relayed one.** The media relay keeps the
  track's recent sealed frames, within the stream's lifetime and a byte budget per seat, and answers gap requests
  itself; what it doesn't hold goes on to the sender. pp-node sets the budget and reports repairs in its metrics.
- **Priced like any track:** the relay agrees to carry it in the attach and prices it by bitrate.
- The session sends and receives the track outside the media engine; its paths carry it as one more track kind.

**As designed (phase 5, 2026-12-10).** The contract is pp-specs [`contracts/media/`](../../contracts/media/README.md)
(moved from pp-dude with the data track):

- **The channel byte's kind 2 is data**: channels `0x20`–`0x2F`, the low nibble the application's data channel.
- **No new wire for a hop to refuse:** a data frame is a v4 media frame with channel type `Forward`, sent in class
  `Interactive` (its own lane queue beside audio's); a frame's `seq` counts messages, so a gap is a loss; the sealed
  payload carries the message's lifetime ahead of it, so a hop learns no more than the track's kind (TC007).
- **Repairs on the control channels a peer or relay already reads**, where an older one ignores what it does not know:
  the live session's pair control (`repair`) end to end, the media relay's control op `repair` through a relay. A
  resend is the sealed frame byte for byte (the send guard never seals a `seq` twice).
- **The relay** carries data only when its quote says `data: true` (an older relay doesn't: the session sees data is
  not carried there); its window is an age and a byte budget per seat, set by the node; what it doesn't hold it asks
  of the publisher; every frame fans out as it comes, and receivers drop duplicates.
- **The ends**, in pp-cpp-comms' live session: the receiver hands messages over as they come, asks for a gap after a
  short reorder wait and again while it is missing, and reports it lost once its lifetime has passed; the sender keeps
  each frame for its lifetime within a byte budget and sends its last frame once more when nothing follows.

Order of work: pp-cpp-mesh-types (the data kind), pp-cpp-mesh (frame helpers, the lane queue, the relay's carry,
window and `repair` op, the relay client's repair API) as one batch; then pp-cpp-comms (the data track and the session's
API, on both paths); pp-node (the window's budget, the repair counts) with its pins.

## 12. The wire and the rollout

Receiver reports and circuit carriers per tier add to Amp's wire; per-stream ordering and bounded-reliable delivery do
not (TC011):

- what is added is offered, never assumed: Amp's capability offer names it (`amp_features`); a peer that doesn't offer
  it gets today's behaviour, and the local scheduler still orders what this device sends;
- per-stream ordering is the receiver's alone: it reads each channel in its own sequence, which frames already carry,
  so a sender of any version is read the same way. It is a major version of pp-cpp-amp for its hosts (order across a
  link's channels is no longer kept), not for the wire;
- much of the gain needs no wire change at all (§ 14, phase 1): the scheduler, deadline drops, separate media queues
  and the HTTPS budget work against today's peers.

## 13. Metrics

From the first phase, per class on devices and relays (TC012): bytes sent, queueing delay (median and 95th
percentile), deadline drops, refusals, retransmissions, repairs from the relay, the path estimate. Without them nobody
can tell whether priorities work; the nightly lab runs report them.

## 14. Phases

| Phase | What | Wire change |
|---|---|---|
| 1 | Metrics; presets on requests and messages (defaults from channel policies); the scheduler over each link's waiting frames (tier queues, deadlines, work-conserving caps, weights, fair streams); separate audio and video queues; tier-1 first on the io lane; background HTTPS transfers held while tier 1 is active | none |
| 2 | Congestion control and pacing: delay-based estimate from reliable acknowledgements and receiver reports; the pacer's one budget per device, and the scheduler lifted to it (across links, best-effort frames queued, deadline drops); budgets to the call's adaptation (its jitter-buffer estimate goes) and to transfers | receiver reports (negotiated, additive) |
| 3 | Per-stream ordering | none (a major version for hosts) |
| 4 | Relays: circuit carriers per tier, the media relay scheduling by tier; forwarded budgets | carriers per tier (offered) |
| 5 | Live sessions' data track: gap requests end to end, the media relay's cache | contract addition |
| 6 | Policies above: metered networks, battery, background limits on phones; several paths shaped together | none |

Phase 1 schedules per link: without a pacer a link sends whenever its own window allows, so nothing waits across links
for a device-wide queue to order, and best-effort frames never queue, so none can pass a deadline in one. The device-wide
queue and deadline drops come with the pacer (Hongwei, 2026-12-10).

**Delivery: batches, so pins move up once** (Hongwei, 2026-12-10). Phases 2–4 live almost wholly in pp-cpp-amp and
pp-cpp-mesh, so they land there as one batch: Amp's steps first, a PR and a tag each; then the mesh moves its Amp pin
once and does its parts. pp-cpp-comms, pp-node and pp-dude do not move during the batch. At its end the pins move up
once: comms (the call's adaptation takes its budget; phase 5's data track if it is ready), then pp-node and its
library tag, then one pp-dude pins PR. Each lower-level PR is still built and tested locally against comms, pp-node and
pp-dude from source, and phase 3's new wire runs against the released app and node before it lands.

## 15. Later policies

On phones a policy layer sits above the scheduler (TC013): on a metered network background waits for an unmetered
one; on low battery background pauses; with the app in the background only Control and what the operating system
allows (push, an ongoing call) go on. The scheduler stays the same; the policy changes caps and admits classes.

**As designed (phase 6, 2026-12-10).** What the device is under, and what is held:

| The device | Held (waits; Amp's `TransferBudget` says paused) |
|---|---|
| Foreground, unmetered, not in low-power mode | nothing |
| Foreground (or Android's stay-connected), metered or in low-power mode | Background |
| Android's stay-connected, in the background | Background |
| Background | ForegroundTransfer, Forwarded, Background — a call's classes (Audio, Interactive, LiveVideo) carry traffic only while one runs and are never held, so with no call only Control and Messages go out |

- **Amp** (`AmpRuntime::SetTrafficPolicy`): the classes held wait — a reliable frame stays queued in its order, a lossy
  one waits until its deadline drops it — and `TransferBudget` reports them paused, so HTTPS transfers wait too. The
  scheduler is unchanged; a held class is one that may not go.
- **The mesh** (`MeshHost::SetDeviceConditions`): the device's conditions (metered, low power, background,
  stay-connected) and the table above, as a pure decision; it tells its Amp runtime. No call signal is needed: a call
  answered in the background goes on at once.
- **The app** reports them: the network monitor's `expensive` (metered or constrained), the operating system's
  low-power mode and its changes, the app's lifecycle and stay-connected mode.
- **Automatic downloads** already wait through the attachment workflow, which starts a download nobody tapped only
  while `TransferBudget(Background)` is not paused — over HTTPS or Amp alike; the policy holding Background pauses it.
- **Several paths shaped together:** Amp's direct and relayed paths already share one uplink (§ 6); HTTPS transfers
  follow its budget (§ 9). Pacing HTTPS bytes to that budget is left until a measurement shows it is needed.
