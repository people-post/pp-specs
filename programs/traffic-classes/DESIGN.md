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

A class says how urgent bytes are and how they must arrive. Seven classes in three tiers, and forwarded traffic with a
budget of its own (TC001):

| Tier | Class | Examples | Delivery (default) | Deadline |
|---|---|---|---|---|
| 1 — never waits (strict, each capped) | **Control** | handshakes, keepalives, acks, path probes, session and call signalling, ringing, relay attach and quotes | reliable, its own stream | at once |
| | **Audio** | calls, voice in any live session | unreliable, dropped past its deadline | ~150 ms |
| | **Interactive** | in-session chat and reactions, captions, remote input, shared boards, game and app state kept in step | bounded-reliable | the stream's lifetime, 0.1–2 s |
| 2 — shares by weight | **Live video** | camera; screen sharing, which wins over camera | unreliable, keyframe-aware, paced | a frame interval |
| | **Messages** | chat, receipts, payments and quotes, card exchange | reliable, its own stream | seconds |
| | **Foreground transfer** | a file someone is waiting for: an opened attachment, a send in progress; a broadcast viewer's buffer | reliable, chunked, resumable | none, but someone waits |
| 3 — leftovers only | **Background** | history sync, prefetch, backups, card refresh, directory and DHT upkeep, metrics, crash reports | reliable, chunked, resumable | none |
| own budget | **Forwarded** | what a device or node relays for others: circuits, hops, the media relay | as the traffic's own class | as its own |

- **Within tier 1**, Control first, then Audio, then Interactive. Each has a rate cap (a token bucket), so a busy DHT
  or a flood of reactions cannot starve a call, and none can starve tier 2 entirely.
- **Tier 2** shares what tier 1 leaves by weight (defaults: live video 4, messages 2, foreground transfer 2), so a
  call's video and a file someone waits for both progress.
- **Tier 3** gets only what tiers 1 and 2 don't use, and yields first when the path slows.
- **Network upkeep** (keepalives, probes, DHT and directory messages) is Control or Background by urgency: a keepalive
  is Control, a routing-table refresh is Background.

## 3. Delivery modes

Each class has a default; a stream may choose another where its product needs it (TC005):

| Mode | Behaviour | Used by |
|---|---|---|
| **Reliable** | every message arrives; acknowledged; resent until it does; ordered within its stream only | Control, Messages, transfers |
| **Bounded-reliable** | sequence numbers per stream, gaps asked for (negative acknowledgements), each message kept for resend until its lifetime ends, then reported lost; handed over as it arrives, ordering the application's | Interactive |
| **Unreliable with a deadline** | sent once; dropped at the sender's queue once older than its deadline; no resend | Audio, Live video |

Applications may add redundancy above (repeating the last few small messages in each packet), so most losses need no
repair. A bounded-reliable stream's lifetime is the application's: captions about a second, a shared board longer, a
lockstep simulation about its input delay.

## 4. A request carries its class

A class belongs to what is asked for, not to a channel type or a protocol (TC002). Opening a stream, sending a
message or starting a transfer names a class; a request may be **raised** or **lowered** while it lasts:

- a prefetch becomes a foreground transfer when someone opens the file;
- a send in progress drops to background when its screen is left;
- a call's video is lowered to nothing when the call goes audio-only.

Products choose classes (calls, messaging, content, live sessions); the transport only honours them. Today's channel
policies keep working: each maps to a default class (Control and RealtimeControl → Control, Transactional → Messages,
Bulk → Foreground transfer, Realtime → by the track: audio or video).

## 5. One scheduler per device

Priority is decided once per device, across all peers and paths, where the scarce resource is: the uplink
(TC003).

1. **Queues by class**, and within a class by stream, each stream belonging to a peer.
2. **Each send opportunity** (from the pacer, §6) goes to the highest tier with something ready: tier 1 strictly in
   class order within its caps; tier 2 by deficit round-robin over the weights; tier 3 only when tiers 1 and 2 have
   nothing ready.
3. **Within a class**, streams are served fairly (round-robin by bytes), so one peer cannot take a class's whole share.
4. **Deadlines are enforced in the queue:** an audio frame or a video frame past its deadline is dropped before it is
   sent, never after it took the link; a video frame's loss marks its dependants as droppable until the next keyframe.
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
- **Budgets upward:** the scheduler tells producers what their class can have: the call's adaptation reads the audio
  and video budget instead of guessing from the jitter buffer; a transfer reads its rate; a relay's budget for a
  subscriber is the subscriber's path estimate.
- **Paths share one uplink:** when several paths (direct to one peer, relayed to another, HTTPS to a relay) leave
  through the same access link, the device's total is the sum the uplink allows; the scheduler splits it by class first
  and by path second.

## 7. Relays and forwarded traffic

A relay is a scheduler too (TC008):

- **The media relay** schedules each subscriber's outgoing queue by class: audio before interactive before video; it
  drops stale video for a subscriber whose path is slow (as today), and with the subscriber's estimate it can choose
  the video layer to send.
- **Circuits** carry the nested link in **lanes** instead of one BestEffort carrier: one per tier (urgent, normal,
  background), so the relay can forward urgent traffic first without reading it (§8).
- **Forwarded traffic** has its own budget on the relaying device or node. On a user's device its own traffic comes
  first and forwarding takes a bounded share; a node whose service is relaying sets its share by its terms. Forwarded
  bytes keep their own class inside the forwarding budget, so a relayed call still beats a relayed file.
- **Repair at the relay:** for bounded-reliable streams the media relay keeps a short window of sealed frames per seat
  (within the stream's lifetime and a byte budget) and answers gap requests itself; misses go on to the sender (LD003,
  now TC009). pp-node sets the budget and reports repairs in its metrics.

## 8. What a hop can see

A class on the wire tells an observer what kind of thing is happening — a call, a file, someone typing — even with
every payload sealed end to end, as all of them are. So (TC007):

1. **No per-packet class in the clear.** Amp's class and stream fields are inside the sealed part of a packet; a
   network observer sees sizes and timing only, as today.
2. **A relay learns a coarse lane per stream, once.** What a relay needs to schedule (urgent, normal or background) is
   told when the stream is set up on that hop, never per packet; the media relay already knows audio from video by its
   track kinds.
3. **Padding and timing cover are not part of this program;** if needed later they are a policy above it.

The cost: a relay schedules in three lanes, not seven classes. Within a lane the sender's own scheduler has already
put things in order.

## 9. Transfers outside the transport

HTTPS transfers to a relay (large files, profile photos) do not pass through Amp's scheduler, so they obey it from
outside (TC010):

- the transfer lane asks the scheduler for its budget, by class, and paces itself to it (chunked uploads at that
  rate; downloads pulled chunk by chunk, so the receiver's request rate is the pacing);
- while anything in tier 1 is active, background transfers stop and foreground transfers take only what tier 2
  leaves.

Moving large transfers onto Amp, so that one scheduler sees every byte, is left for later; the budget interface is the
same either way.

## 10. Producers and the io lane

The io lane is first-in-first-out (§1, item 4). With a scheduler beneath the links, producers need not pass through
it in order (TC014):

- tier-1 posts (control, audio frames) are taken before others in each turn;
- audio and video get separate queues onto the lane, each with its cap, so video can never get audio refused;
- sending media moves off the lane where it can: the scheduler's queues are the hand-off point, safe to fill from a
  media thread.

## 11. Live sessions

A live session (pp-cpp-comms `live`) gets an **interactive track kind** beside audio and video, defined in the
media-channel contract, with bounded-reliable delivery; the session sends and receives it outside the media engine,
and the media relay carries and repairs it (TC009, from LD001–LD004). The relay agrees to carry it in the attach and
prices it by bitrate like any track (LD005).

## 12. The wire and the rollout

Per-stream ordering, bounded-reliable delivery, receiver reports and circuit lanes change Amp's wire (TC011):

- a link negotiates the new behaviour in its handshake; a peer that doesn't offer it gets today's behaviour, and the
  local scheduler still orders what this device sends;
- the change ships as a new major version of pp-cpp-amp, and pp-cpp-mesh, pp-node and the apps move together
  (release-compatibility's usual path), the old wire kept as long as peers in use speak only it;
- much of the gain needs no wire change at all (§14, phase 1): the scheduler, deadline drops, separate media queues
  and the HTTPS budget work against today's peers.

## 13. Metrics

From the first phase, per class on devices and relays (TC012): bytes sent, queueing delay (median and 95th
percentile), deadline drops, refusals, retransmissions, repairs from the relay, the path estimate. Without them nobody
can tell whether priorities work; the nightly lab runs report them.

## 14. Phases

| Phase | What | Wire change |
|---|---|---|
| 1 | Metrics; class on requests (defaults from channel policies); the device scheduler over today's links (class queues, tier order, caps, weights, fair streams); deadline drops; separate audio and video queues; tier-1 first on the io lane; HTTPS transfers budgeted | none |
| 2 | Congestion control and pacing: delay-based estimate from reliable acknowledgements and receiver reports; budgets to the call's adaptation and to transfers | receiver reports (negotiated, additive) |
| 3 | Per-stream ordering and bounded-reliable delivery | new major version |
| 4 | Relays: circuit lanes, the media relay scheduling by class, repair windows; forwarded budgets | with phase 3 |
| 5 | Live sessions' interactive track | contract addition |
| 6 | Policies above: metered networks, battery, background limits on phones; several paths shaped together | none |

## 15. Later policies

On phones a policy layer sits above the scheduler (TC013): on a metered network background waits for an unmetered
one; on low battery background pauses; with the app in the background only Control and what the operating system
allows (push, an ongoing call) go on. The scheduler stays the same; the policy changes caps and admits classes.
