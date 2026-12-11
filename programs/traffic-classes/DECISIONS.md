# Traffic classes — decisions

Rationale for [DESIGN.md](DESIGN.md). An entry is **Accepted** when Hongwei agreed it, **Proposed** when it waits for
him; all are accepted. LD = the live-data proposal (pp-specs PR #27, closed in favour of this program). LS = pp-cpp-comms
live-sessions.

## TC001 — Seven classes in three tiers, each a preset of stream attributes; forwarded traffic with its own budget

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10); amended 2026-12-10 after review on PR #28 (classes as presets)  
**Decision:** Every byte a device sends belongs to one class: tier 1, never waits (Control, Audio, Interactive); tier 2,
shares by weight (Live video, Messages, Foreground transfer); tier 3, leftovers only (Background). Traffic relayed for
others is Forwarded, inside a budget of its own. A class is a named preset of a stream's scheduling attributes — tier,
delivery mode, deadline or lifetime, weight, rate cap — so products ask by name and schedulers, on devices and relays
alike, see only the attributes (DESIGN § 2).  
**Rationale:** Five kinds by product (control, audio, messaging, video, files) mix things with opposite needs: an
in-session command and a chat message are both "messaging" but one is worthless after half a second and the other must
survive an offline recipient; a file someone is waiting for and a background backup are both "files". Classes by
urgency and delivery keep each kind's needs together. As presets, they leave one scheduling model for devices and
relays, with no class-order rule and no mapping tables between models.  
**Alternatives rejected:** the five product kinds (above); one class per protocol (the same protocol carries urgent and
background requests); classes as the scheduler's own unit (relays, told less for privacy, would need a second model).

## TC002 — A request carries its class, and may be raised or lowered

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10)  
**Decision:** A stream, a message or a transfer names its class when it is asked for, and can be moved while it lasts
(a prefetch raised when the file is opened; a send lowered when its screen is left). Products choose classes; the
transport honours them. Today's channel policies map to default classes until products choose (DESIGN § 4).  
**Rationale:** Urgency belongs to who is waiting, not to what the bytes are.

## TC003 — One scheduler per device, across all peers and paths

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10); amended 2026-12-10 (scheduling by the presets' attributes; per link
until the pacer, DESIGN § 14)  
**Decision:** pp-cpp-amp gets one scheduler per device beneath the links: queues by tier and stream; tier 1 earliest
deadline first within each stream's rate cap, tier 2 by weighted deficit round-robin, tier 3 when nothing else is
ready; fair between streams; deadlines enforced in the queue; streams interleaved at fragment boundaries (DESIGN § 5).  
**Rationale:** The scarce resource is the device's uplink, shared by every peer: priority per link would let a file to
one peer harm a call with another.  
**Alternatives rejected:** priority per link (above); priority only at the producers (they cannot see each other).

## TC004 — Ordering per stream, never per link

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10); how, decided 2026-12-10: receiver-side, no wire change (TC011 amended)  
**Decision:** A reliable stream's messages are delivered in order within that stream; streams, and so classes, never
wait for each other's losses. Replaces today's single reliable sequence per link. Built receiver-side: the link hands
its packets up as they arrive and each channel reads its own frames in its own sequence, which frames already carry
(pp-cpp-amp v9.0.0, its A030). Order across channels of one link is no longer kept: a host that relied on it says so in
its own protocol.  
**Rationale:** One lost fragment of a file now holds back every control message, chat and heartbeat on its link
(DESIGN § 1, item 1), long enough (3 s) for a path to declare its link lost when it isn't. With ordering per stream,
"link lost" — the path's single Recovering trigger in LS009 — means what it says.  
**Alternatives rejected:** one sequence per class (a stream's loss still delays the other streams of its class).

## TC005 — Amp has two delivery modes: reliable per stream, unreliable with a deadline

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10); amended 2026-12-10 after review on PR #28 (bounded-reliable moved to TC009)  
**Decision:** Reliable (acknowledged, resent, ordered within its stream) and unreliable with a deadline (sent once,
dropped in the queue past its deadline). Each class has a default (DESIGN § 3). Bounded-reliable delivery is not an Amp
mode: it belongs to the live session's data track (TC009).  
**Rationale:** Every case that needs bounded-reliable delivery (in-session chat, captions, remote input, shared boards,
state kept in step) lives inside a live session, whose data track already designs gap requests, lifetimes and the
relay's repair. Building it into Amp too would give one mechanism two owners.  
**Alternatives rejected:** a third Amp mode (above); redundancy alone on best effort (a burst loss leaves a permanent
gap); such data on reliable control (one loss stalls everything after it).

## TC006 — Congestion control and pacing per path: it budgets, it doesn't judge

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10); amended 2026-12-10 after review on PR #28  
**Decision:** Each path has a delay-based congestion controller with loss as a backstop; a pacer spends its rate on the
scheduler's choices; tier 3 is a scavenger that backs off at the first rise in delay. Receiver reports give unreliable
streams their feedback. The estimate sets budgets and nothing else: deciding a link is lost stays with pp-cpp-mesh's
path set (LS009's Recovering trigger). Producers take their budgets from the scheduler: the call's adaptation drops its
own estimate from the jitter buffer, which goes back to timing playout; transfers and the media relay's subscribers
likewise (DESIGN § 6).  
**Rationale:** Today nothing paces a file or a video frame's fragments, and the call learns of trouble a second late
from the jitter buffer, cutting its own bitrate instead of the file's. A second detector of failing paths, or a second
controller steering one bitrate, would keep two things in step.  
**Alternatives rejected:** loss-based control alone (queues fill before loss shows, which is what hurts live classes);
the adaptation keeping its estimate beside the budget (two controllers for one bitrate).

## TC007 — Nothing per packet in the clear; a hop learns per stream only what it schedules with

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10); amended 2026-12-10 (one scheduling model)  
**Decision:** Stream fields travel inside the sealed part of a packet. A circuit relay learns a stream's tier, by the
carrier it arrives on, and nothing else; the media relay, which knows audio, video and the data track by track kind,
is told a stream's deadline or weight at attach. Padding and timing cover are out of scope (DESIGN § 8).  
**Rationale:** A readable class tells an observer when someone is in a call, sending a file or typing, even with every
payload sealed; a relay needs only enough to schedule.  
**Alternatives rejected:** a class byte in each packet's header (the leak above); no scheduling at relays (they could
not put a call before a file).

## TC008 — Relays schedule with the device's model; forwarded traffic has its own budget

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10); amended 2026-12-10 (one scheduling model)  
**Decision:** Relays schedule by tier, deadline, weight and cap, as devices do: the media relay per subscriber, with
the subscriber's estimate choosing the video layer; circuits with one carrier per tier, forwarding in order within a
tier. A device or node that relays gives forwarded traffic a budget of its own — on a user's device a bounded share
after its own traffic, on a relaying node by its service terms — and forwarded bytes keep their attributes inside it
(DESIGN § 7).  
**Rationale:** Relays forward in arrival order today; a relayed call must still beat a relayed file, and a user's device
must not give its uplink away.

## TC009 — The live session's data track owns bounded-reliable delivery

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10; takes over LD001–LD005); amended 2026-12-10 after review on PR #28  
**Decision:** One of the media-channel contract's reserved track kinds becomes the data track. Over Amp's unreliable
mode, with the stream's lifetime as the deadline, it numbers messages per stream, asks for gaps, keeps each message
for resend until its lifetime passes and then reports it lost, and hands messages over as they arrive, ordering the
application's. Gap requests go end to end on a direct link; on a relayed one the media relay answers from a cache of
recent sealed frames (within the lifetime and a byte budget per seat) and passes on what it doesn't hold. pp-node sets
the budget and reports repairs. The relay agrees to carry the track in the attach and prices it by bitrate (DESIGN
§ 11).  
**Rationale:** Participants, keys, seats and paths are already the session's; repair from the relay is one hop instead
of a round trip to the sender, and a resend goes only to whoever missed it. In LS009 the session's paths carry tracks
without special cases, so the data track adds no path state.

## TC010 — Transfers outside the transport obey the scheduler's budget

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10); amended 2026-12-10 (background held at its start)  
**Decision:** HTTPS transfers ask the scheduler for their class's budget and pace to it (uploads by chunk rate,
downloads pulled chunk by chunk); while tier 1 is active, background transfers stop and foreground transfers take only
what tier 2 leaves. A background transfer is held at its start, never mid-transfer: one already running finishes, and
one a person asked for goes first. Moving large transfers onto Amp is left for later (DESIGN § 9).  
**Rationale:** Today they share the uplink with calls and nothing coordinates them.

## TC011 — Negotiated per link; a new major version of Amp's wire

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10); amended 2026-12-10 (smaller: no bounded-reliable mode in Amp); amended
again 2026-12-10 (Hongwei: per-stream ordering needs no wire change)  
**Decision:** What changes the wire is offered, never assumed: receiver reports are named in Amp's capability offer
(`amp_features`, pp-cpp-amp v8.3), and circuit carriers per tier will be the same way; a peer without them gets today's
behaviour, and the local scheduler still orders what is sent to it. Per-stream ordering changes no wire at all: the
receiver reads each channel in its own sequence, which frames already carry, so a sender of any version is read the
same way (pp-cpp-amp v9.0.0, a major version for hosts only). No second wire is kept (DESIGN § 12).  
**Rationale:** Released apps and deployed nodes keep working through the change; one wire is less to keep than two.

## TC012 — Metrics per class from the first phase

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10)  
**Decision:** Devices and relays count, per class: bytes, queueing delay (median, 95th percentile), deadline drops,
refusals, retransmissions, relay repairs and the path estimate; the nightly lab runs report them (DESIGN § 13).  
**Rationale:** Without them, nobody can tell whether the priorities work.

## TC013 — Phone policies above the scheduler, later

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10); amended 2026-12-10 when phase 6 started  
**Decision:** A policy layer changes caps and admits classes: background waits for an unmetered network, pauses on low
battery; in the background only Control and what the operating system allows go on. Several paths shaped together is
in the same later phase (DESIGN § 15).  
**Amended (Hongwei, 2026-12-10):** with the app in the background and no call, Control and Messages go on (a message
sent just before switching apps still goes; history sync, transfers, relaying and video wait); with a call, its audio,
video and interactive data go on too. Android's stay-connected mode counts as the foreground, with Background held.
"Low battery" is the operating system's low-power mode (iOS Low Power Mode, Android Battery Saver), not a level of our
own.  
**Rationale:** The scheduler is the same everywhere; what a phone allows is policy.

## TC014 — Tier 1 first on the io lane; audio and video queued apart

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10)  
**Decision:** Each io-lane turn takes tier-1 posts before others; audio and video get separate queues onto the lane,
each capped; media sending moves off the lane where the scheduler's queues allow it (DESIGN § 10).  
**Rationale:** Today one first-in-first-out lane runs everything, and audio and video share one 64-frame queue, so a
burst of video can get audio refused.
