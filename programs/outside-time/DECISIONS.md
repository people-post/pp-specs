# Time from outside — decisions

Rationale for [README.md](README.md). Ids `OT` (outside time). An entry is **Accepted** when Hongwei agreed it.
Decisions in other programs are cited with their program, since ids repeat.

## OT001 — Our own clock says what time it is; a time from outside is a claim

**Date:** 2027-01-01  
**Status:** Accepted (Hongwei, 2027-01-01)  
**Decision:** What time it is now is read from the device's own clock. A time another party wrote is used in one of
four stated ways and no other: fresh or not within a stated width; a window its giver set, its end held against our
clock; a version of one proven writer's record, compared only with that writer's other versions and bounded ahead of
our clock; or shown, never later than when we got it. No decision compares times that two different writers wrote;
where the order of two parties' acts matters, the later act names what it follows, or a count is used. Lengths and
counts from outside are held to stated ranges. A reader does not refuse what a released writer sends.
[README § 2](README.md#2-the-rule) has the rule, [§ 3](README.md#3-a-chains-times) what holds for a chain's times.  
**Builds on:** cpp-source-layout [CS028](../cpp-source-layout/DECISIONS.md#cs028--a-component-is-handed-its-time).  
**Rationale:** Devices, relays and nodes are run by anyone, and each writes times. A time is only as right as its
writer's clock and only as honest as its writer, so a decision that rests on one belongs to whoever wrote it. Two
such times from two writers share no clock at all: which came first cannot be read from them. Giving each time one
stated job keeps every decision with the party that should make it, and makes the answer to "what if this clock is
wrong" the same everywhere: a width, a cap, a skew.  
**What a person will notice:** a device whose clock is more than five minutes ahead of the one looking for it, or of
the node that would hold its record, is not found through the DHT until the two agree. Links it already has are not
affected.  
**Alternatives rejected:** a shared network time every program follows (one more party to trust, and a program
without it cannot start); fixing each comparison where it is found (the same question answered differently in each
repository); refusing every time from outside (an invite could not end, and a record could not be told from its
older copy).  
**Amended:** 2027-01-01 (accepted, Hongwei, 2027-01-01): use c, a writer's keeping of its last version across restarts.
A contract may leave it out where the version is the writer's clock time alone and it states the cost. A version that is
the clock's time is above every earlier one after a restart by itself, on a clock that was not set back; and a kept one
more than the skew ahead is dropped by the rule anyway. So keeping it buys only a set-back of less than the skew, and a
store of its own on every host is not worth that. The DHT record's `seq` is the case.

## OT002 — A ledger node's clock is its own

**Date:** 2027-01-01  
**Status:** Accepted (Hongwei, 2027-01-01)  
**Decision:** A ledger node reads its slot time from its own clock, corrected by what its upstream says the time is
by no more than 15 seconds. Past that bound it does not mine, does not say what is final and gives others no time
to correct by, and it says why. It checks again at a stated interval. [README § 4](README.md#4-a-ledger-nodes-clock).  
**Replaces:** invariant I5 of pp-ledger's
[topology](https://github.com/people-post/pp-ledger/blob/main/docs/architecture/LEDGER_TOPOLOGY.md) (slot time from
the upstream's clock).  
**Rationale:** With its own clock and a bound, what an upstream can move is the bound: 15 seconds against an hour or
more to finality. The bound is the chain's least slack for a block from the future, so it adds no new number; a
correction inside it still does the fine work of meeting a slot.  
**What an operator will notice:** a machine whose clock is more than 15 seconds away from every upstream of its
that answers does not mine, and says so; a relay past the bound reports no final height, so its clients wait. A
machine kept on network time is not affected while one of its upstreams is kept on it too.  
**Alternatives rejected:** a tighter bound, half the delivery window (it would stop every machine a second or two
off, for no gain to the chain); the middle of several upstreams' times without a bound (most miners have one
upstream); keeping I5 (a node's time would have no bound of its own).  
**Amended:** 2027-01-01 (accepted, Hongwei, 2027-01-01): several upstreams. A node asks the one it follows first, then
the others in turn, and takes the first answer within the bound; it is past the bound when at least one answers and none
of those is within it. One upstream with a wrong clock does not stop a node that can reach a right one. A node whose own
clock is wrong goes on while any one of its upstreams agrees with it, so its upstreams are the ones it trusts for time:
those its operator lists, and the addresses a beacon certificate it has verified names for reaching the beacon. What any
one upstream can move stays the bound.

## OT003 — Chats and calls are ordered by when this device got them

**Date:** 2027-01-01  
**Status:** Accepted (Hongwei, 2027-01-01)  
**Decision:** Chats, calls and mentions are ordered by when this device got the thing, and "recent" is counted from
then. The chat list shows when this device got a chat's last message; a message shows its sender's time, never later
than when this device got it. [README § 5](README.md#5-chats-and-calls).  
**Rationale:** The order of a person's lists is a decision made on their device, so it rests on their device's clock
(OT001, use d). The sender's time is what the sender says, and is shown as that.  
**What a person will notice:** a message delivered late moves its chat to the top when it arrives: the chat's row
shows when it came, and the message shows the time it was sent.  
**Alternatives rejected:** ordering by the sender's time held to no later than receipt (a list would still move by
what senders write); showing the sender's time in the chat list (a chat on top could show an older time than the
chats below it).  
**Amended:** 2027-01-01 (accepted, Hongwei, 2027-01-01): the place of a message that fills a gap. It takes its number's
place only when every message after that place has a time of receipt within ten minutes of its own, and those are few;
older history the device asked for goes to its place; any other message is the chat's newest and is news. Where a
message stands in a chat is a decision made on the person's device too, so it rests on that device's clock: a writer's
number and time place no message, unasked, among messages that came longer ago than that. Messages that two paths bring
a moment apart still stand in the order they were written.
