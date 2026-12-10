# Traffic classes — decisions

Rationale for [DESIGN.md](DESIGN.md). An entry is **Accepted** when Hongwei agreed it, **Proposed** when it waits for
him. LD = the live-data proposal (pp-specs PR #27, never merged), which this program takes over.

## TC001 — Seven classes in three tiers, and forwarded traffic with its own budget

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10)  
**Decision:** Every byte a device sends belongs to one class: tier 1, never waits (Control, Audio, Interactive, each
capped); tier 2, shares by weight (Live video, Messages, Foreground transfer); tier 3, leftovers only (Background).
Traffic relayed for others is Forwarded, scheduled inside a budget of its own by its own class (DESIGN § 2).  
**Rationale:** Five kinds by product (control, audio, messaging, video, files) mix things with opposite needs: a game
command and a chat message are both "messaging" but one is worthless after half a second and the other must survive
an offline recipient; a file someone is waiting for and a background backup are both "files". Classes by urgency and
delivery keep each kind's needs together.  
**Alternatives rejected:** the five product kinds (above); one class per protocol (the same protocol carries urgent and
background requests).

## TC002 — A request carries its class, and may be raised or lowered

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10)  
**Decision:** A stream, a message or a transfer names its class when it is asked for, and can be moved while it lasts
(a prefetch raised when the file is opened; a send lowered when its screen is left). Products choose classes; the
transport honours them. Today's channel policies map to default classes until products choose (DESIGN § 4).  
**Rationale:** Urgency belongs to who is waiting, not to what the bytes are.

## TC003 — One scheduler per device, across all peers and paths

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10)  
**Decision:** pp-cpp-amp gets one scheduler per device beneath the links: queues by class and stream; tier 1 strictly in
class order within caps, tier 2 by weighted deficit round-robin, tier 3 when nothing else is ready; fair between streams
within a class; deadlines enforced in the queue; streams interleaved at fragment boundaries (DESIGN § 5).  
**Rationale:** The scarce resource is the device's uplink, shared by every peer: priority per link would let a file to
one peer harm a call with another.  
**Alternatives rejected:** priority per link (above); priority only at the producers (they cannot see each other).

## TC004 — Ordering per stream, never per link

**Date:** 2026-12-10  
**Status:** Proposed  
**Decision:** A reliable stream's messages are delivered in order within that stream; streams, and so classes, never
wait for each other's losses. Replaces today's single reliable sequence per link.  
**Rationale:** One lost fragment of a file now holds back every control message, chat and heartbeat on its link
(DESIGN § 1, item 1).  
**Alternatives rejected:** one sequence per class (a stream's loss still delays the other streams of its class).

## TC005 — Three delivery modes: reliable, bounded-reliable, unreliable with a deadline

**Date:** 2026-12-10  
**Status:** Proposed (takes over LD001 and LD004)  
**Decision:** Reliable (acknowledged, resent, ordered within its stream); bounded-reliable (sequence numbers per stream,
negative acknowledgements, a lifetime per stream after which a loss is reported, no head-of-line wait, ordering the
application's); unreliable with a deadline (sent once, dropped in the queue past its deadline). Each class has a
default (DESIGN § 3).  
**Rationale:** In-session chat, captions, shared boards, remote input and state kept in step need every message within
a bound: best effort loses them, reliable delivery stalls behind one loss and floods a thin uplink with
acknowledgements.  
**Alternatives rejected:** redundancy alone on best effort (a burst loss leaves a permanent gap); carrying such data on
control (one loss stalls everything after it).

## TC006 — Congestion control and pacing per path; budgets reported upward

**Date:** 2026-12-10  
**Status:** Proposed  
**Decision:** Each path has a delay-based congestion controller with loss as a backstop; a pacer spends its rate on the
scheduler's choices; tier 3 is a scavenger that backs off at the first rise in delay. Receiver reports give unreliable
streams their feedback. The scheduler tells producers each class's budget (the call's adaptation, transfers, a relay's
subscribers) (DESIGN § 6).  
**Rationale:** Today nothing paces a file or a video frame's fragments, and the call learns of trouble a second late
from the jitter buffer, cutting its own bitrate instead of the file's.  
**Alternatives rejected:** loss-based control alone (queues fill before loss shows, which is what hurts live classes).

## TC007 — No class in the clear; a relay learns a coarse lane per stream, once

**Date:** 2026-12-10  
**Status:** Proposed  
**Decision:** Class and stream fields travel inside the sealed part of a packet. A relay is told a stream's lane
(urgent, normal or background) when the stream is set up on that hop, never per packet; the media relay keeps knowing
audio from video by track kind. Padding and timing cover are out of scope (DESIGN § 8).  
**Rationale:** A readable class tells an observer when someone is in a call, sending a file or typing, even with every
payload sealed; a relay needs only enough to schedule.  
**Alternatives rejected:** a class byte in each packet's header (the leak above); no class at relays (they could not
put a call before a file).

## TC008 — Relays schedule by lane; forwarded traffic has its own budget

**Date:** 2026-12-10  
**Status:** Proposed  
**Decision:** The media relay schedules each subscriber's queue by class (audio, interactive, video); circuits carry a
nested link in one lane per tier instead of one carrier; a device or node that relays gives forwarded traffic a budget
of its own, on a user's device a bounded share after its own traffic, on a relaying node by its service terms, and
forwarded bytes keep their class inside that budget (DESIGN § 7).  
**Rationale:** Relays forward in arrival order today; a relayed call must still beat a relayed file, and a user's device
must not give its uplink away.

## TC009 — Live sessions carry an interactive track, repaired at the relay

**Date:** 2026-12-10  
**Status:** Proposed (takes over LD002, LD003, LD005)  
**Decision:** One of the media-channel contract's reserved track kinds becomes interactive data, bounded-reliable, sent
and received by the session outside the media engine. The media relay keeps recent sealed frames within each stream's
lifetime and a byte budget per seat and answers gap requests; misses go on to the sender. pp-node sets the budget and
reports repairs. The relay agrees to carry the track in the attach and prices it by bitrate like any track (DESIGN
§ 7, § 11).  
**Rationale:** Participants, keys, seats and paths are already the session's; repair from the relay is one hop instead
of a round trip to the sender, and a resend goes only to whoever missed it.

## TC010 — Transfers outside the transport obey the scheduler's budget

**Date:** 2026-12-10  
**Status:** Proposed  
**Decision:** HTTPS transfers ask the scheduler for their class's budget and pace to it (uploads by chunk rate,
downloads pulled chunk by chunk); while tier 1 is active, background transfers stop and foreground transfers take only
what tier 2 leaves. Moving large transfers onto Amp is left for later (DESIGN § 9).  
**Rationale:** Today they share the uplink with calls and nothing coordinates them.

## TC011 — Negotiated per link; a new major version of Amp's wire

**Date:** 2026-12-10  
**Status:** Proposed  
**Decision:** Per-stream ordering, bounded-reliable delivery, receiver reports and circuit lanes are offered in the
handshake; a peer without them gets today's behaviour, and the local scheduler still orders what is sent to it. The
change ships as a new major version of pp-cpp-amp, the old wire kept while peers in use speak only it (DESIGN § 12).  
**Rationale:** Released apps and deployed nodes keep working through the change.

## TC012 — Metrics per class from the first phase

**Date:** 2026-12-10  
**Status:** Proposed  
**Decision:** Devices and relays count, per class: bytes, queueing delay (median, 95th percentile), deadline drops,
refusals, retransmissions, relay repairs and the path estimate; the nightly lab runs report them (DESIGN § 13).  
**Rationale:** Without them, nobody can tell whether the priorities work.

## TC013 — Phone policies above the scheduler, later

**Date:** 2026-12-10  
**Status:** Proposed  
**Decision:** A policy layer changes caps and admits classes: background waits for an unmetered network, pauses on low
battery; in the background only Control and what the operating system allows go on. Several paths shaped together is
in the same later phase (DESIGN § 15).  
**Rationale:** The scheduler is the same everywhere; what a phone allows is policy.

## TC014 — Tier 1 first on the io lane; audio and video queued apart

**Date:** 2026-12-10  
**Status:** Proposed  
**Decision:** Each io-lane turn takes tier-1 posts before others; audio and video get separate queues onto the lane,
each capped; media sending moves off the lane where the scheduler's queues allow it (DESIGN § 10).  
**Rationale:** Today one first-in-first-out lane runs everything, and audio and video share one 64-frame queue, so a
burst of video can get audio refused.
