# Live data — design

Proposed direction ([DECISIONS.md](DECISIONS.md)). Code links are on `main` of each repository.

## 1. Today: two lanes, nothing between

A live session (pp-cpp-comms `live`) moves two kinds of traffic:

| Lane | Delivery | Carries |
|---|---|---|
| Control | Reliable and ordered: every message acknowledged, a loss resent, later messages wait for it (Amp `ChannelClass::Control`; the relay's attach leg) | session signals, relay quote / attach / subscribe |
| Data | Best effort: each frame sent as it comes, no acknowledgement, no resend, no wait (Amp `ChannelClass::Realtime`; the relay data lane) | audio and video frames |

- [pp-cpp-amp `ChannelPolicy.h`](https://github.com/people-post/pp-cpp-amp/blob/main/include/amp/L3/ChannelPolicy.h)
- [pp-cpp-mesh `ProductChannelPolicies.h`](https://github.com/people-post/pp-cpp-mesh/blob/main/include/mesh/l4/shared/ProductChannelPolicies.h)

The split is deliberate. Media once shared one reliable channel with control: on a phone's thin uplink the
acknowledgements and resends filled the link, and one loss stalled every stream. The data lane now says "no frame is
resent, on any path" ([MEDIA_CHANNELS.md](https://github.com/people-post/pp-dude/blob/main/docs/contracts/MEDIA_CHANNELS.md)).

Only audio and video ride the data lane. The channel byte's other track kinds are reserved, the relay drops a
channel it did not agree to carry
([`MediaRelayServer.cpp`](https://github.com/people-post/pp-cpp-mesh/blob/main/src/l4/media_relay/serve/MediaRelayServer.cpp)),
and the session's transport sends only audio and media
([`ILiveTransport.h`](https://github.com/people-post/pp-cpp-comms/blob/main/modules/live/types/ILiveTransport.h)).

## 2. The cases in the middle

Many things people do in a live session are small messages that must arrive, but are worthless if they arrive late,
and must never hold up the voice:

| Case | Why neither lane fits |
|---|---|
| Text chat and reactions inside a call or a broadcast | Best effort loses a message; reliable makes a burst of reactions queue behind one loss, and a viewer's reply arrive seconds late |
| Live captions and transcripts | A lost line is a gap in what was said; a line two seconds late is useless |
| A shared whiteboard, annotations on a shared screen, pointers | Strokes must all arrive to draw the same picture; a pointer that lags is worse than none |
| Remote input to a shared screen or app | A lost key press does the wrong thing; a delayed one does it at the wrong time |
| Audience replies, polls and questions in a broadcast (PB capability-repos CR029's "audience replies") | Thousands of small messages per show: per-message acknowledgements from every viewer cost more than the messages |
| Any app that keeps shared state in step among participants (a shared document's cursors, a collaborative tool, an interactive app) | Every change must arrive to stay in step, within a bound the app chooses |

The common shape: small (bytes to a few KiB), low rate, every message matters for a bounded time, each participant's
messages independent of the others'.

## 3. The bounded-reliable class

A third Amp channel class, between Control and Realtime (WebRTC data channels call the same idea "partially
reliable"):

1. **Ask for gaps, don't acknowledge everything.** Messages carry a sequence number per stream. The receiver notices a
   gap and sends a short negative acknowledgement; when nothing is lost, nothing flows back.
2. **Each message has a lifetime.** The sender keeps it for resend until its lifetime passes, then forgets it; the
   receiver, past that point, reports the gap to the application as lost. The application picks the lifetime per
   channel (captions: about a second; a whiteboard: longer).
3. **No head-of-line wait.** Messages are handed over as they arrive, each with its sequence number; ordering, if the
   application needs it, is the application's (it knows which messages depend on which). One participant's loss
   never delays another's.
4. **Separate from media.** Its own channel, so a repair never queues before an audio frame; its share of the uplink
   is bounded, and under pressure media wins.

Applications can still add redundancy on top (repeating the last few small messages in each packet) so that most
losses need no repair at all.

## 4. Relay repair

On the relay path a sender's message fans out to every subscriber. Repair end to end would send each request back
through the relay to the sender, and each resend out to everyone. Instead:

- The relay keeps the recent sealed frames of each bounded-reliable stream (by stream and sequence, for at most the
  stream's lifetime and a small byte budget per seat) and answers a subscriber's gap request itself: one short hop.
- It still never opens a payload: frames stay sealed end to end under the session key.
- If the relay no longer holds the frame, the request goes on to the sender, as on a direct pair path.

The relay logic is pp-cpp-mesh's media relay library; pp-node is the relay as it runs, so the window's budget is a
setting of the node and its repairs show in the node's metrics. The relay agrees to carry the data kind in the attach, as it agrees to video levels today, and prices it by bitrate
like any channel.

## 5. In the live session

- A **data track kind** in the channel byte (one of the reserved kinds), in the media-channel contract.
- `ILiveTransport` gains a send for data and the session a receive callback that bypasses the media engine (the
  engine decodes audio and video only).
- A product opens data streams on its session the way it publishes audio; the live seat subscribes them like audio.
- Calls and broadcast can use it as soon as it exists; any other product built on `live` gets it the same way.

## 6. Order of work

1. Amp: the bounded-reliable class, with fault cases for loss, reordering and lifetime expiry.
2. The contract: the data track kind and its frame rules (moves to pp-specs `contracts/` with the media-channel
   contract, or is added there).
3. pp-cpp-mesh: the media relay library carries the data kind and repairs from its window.
4. pp-node: the relay node picks up that library version, sets the window's per-seat budget in its configuration,
   and reports repairs (answered, passed on to the sender, too late) in its metrics.
5. pp-cpp-comms: the session's data path; a first product use (in-call chat or reactions) to prove it.
