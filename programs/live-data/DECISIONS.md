# Live data — decisions

Rationale for [DESIGN.md](DESIGN.md). An entry is **Accepted** when Hongwei agreed it, **Proposed** when it waits for
him. PB = pp-browser (now pp-dude) `projects/`.

## LD001 — A third delivery class between reliable and best effort

**Date:** 2026-12-07  
**Status:** Proposed  
**Decision:** Amp gets a bounded-reliable channel class: negative acknowledgements only, a per-channel message
lifetime after which a loss is given up and reported, no head-of-line wait, its own channel apart from media.  
**Rationale:** Chat, reactions, captions, whiteboards, remote input and shared state need every message within a
bound. Best effort loses them; reliable delivery stalls behind one loss and floods a thin uplink with
acknowledgements, the failure that moved media off the reliable lane.  
**Alternatives rejected:** carrying such data on the control lane (one loss stalls everything after it, and the
relay's control leg does not fan out); best effort with redundancy alone (enough for some cases, but a burst loss
leaves a permanent gap).

## LD002 — A data track kind in the live session

**Date:** 2026-12-07  
**Status:** Proposed  
**Decision:** One of the channel byte's reserved track kinds becomes application data, defined in the media-channel
contract; the session sends and receives it beside audio and video, outside the media engine.  
**Rationale:** Participants, keys, seats and paths are already the session's; a second session only to carry data
would double them.

## LD003 — The relay repairs from a short window

**Date:** 2026-12-07  
**Status:** Proposed  
**Decision:** For bounded-reliable streams the relay keeps recent sealed frames, within the stream's lifetime and a
byte budget per seat, and answers gap requests itself; requests it cannot answer go on to the sender. The logic is in
pp-cpp-mesh's media relay library; the budget is a pp-node setting, and the node reports repairs in its metrics.  
**Rationale:** Repair from the relay is one hop instead of a round trip through it to the sender, and a resend goes
only to the subscriber that missed it, not to everyone. Payloads stay sealed end to end.

## LD004 — Ordering belongs to the application

**Date:** 2026-12-07  
**Status:** Proposed  
**Decision:** The class delivers messages as they arrive with their sequence numbers; it does not reorder or hold
them.  
**Rationale:** Only the application knows which messages depend on which; transport-level ordering would bring back
head-of-line waits across unrelated messages.

## LD005 — Priced and admitted like any channel

**Date:** 2026-12-07  
**Status:** Proposed  
**Decision:** The relay agrees to carry the data kind in the attach and prices it by bitrate, as it does audio and
video; no per-kind fee.  
**Rationale:** The quote already prices bits; data streams are small, and a separate price would need a separate
negotiation for no gain.
