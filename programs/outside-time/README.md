# Time from outside

**Status:** Accepted (Hongwei, 2027-01-01; [DECISIONS.md](DECISIONS.md) OT001–OT003). Each repository builds its part
in its own pull requests, and each contract that carries a time says which use below it makes  
**Scope:** Every `people-post` repository that reads a time another party wrote: pp-cpp-core, pp-cpp-amp, pp-cpp-mesh,
pp-cpp-comms, pp-cpp-realtime, pp-node, pp-ledger, pp-bank, pp-dude  
**Builds on:** cpp-source-layout [CS028](../cpp-source-layout/DECISIONS.md#cs028--a-component-is-handed-its-time) (a
component is handed its time). CS028 says where a program gets its own time; this says what a time from someone else
may be used for

---

## 1. Why

A program of ours runs on a person's device, beside relays, nodes and peers that anyone may run. Each of them writes
times: when a message was sent, when an invite was made, when a grant ends, what time a server thinks it is. Such a
time is only as right as its writer's clock, and only as honest as its writer. A decision that rests on it hands the
decision to the writer.

The rule below gives every such time a small, stated job. It was read by each repository's owner against its own
code.

## 2. The rule

**Our own clock says what time it is; a time from outside is a claim.**

A time "from outside" is any time of day this program did not read from its own clock or store itself: a field in a
peer's message, a relay's or node's answer, a signed record, a block, a file another device wrote.

1. **Now is ours.** What time it is now is read from the device's own clock and from nowhere else. No program sets
   its clock from a peer, a relay, a node or a file ([§ 4](#4-a-ledger-nodes-clock) says what a ledger node's
   calibration may do).
2. **Four uses, and no other.** A time from outside meets our own clock in one of the first three ways, or is shown,
   and the contract that carries the field says which:
   - **(a) Fresh or not.** It is admitted when it is within a stated width of our clock, and refused outside it.
     Nothing else is decided on it afterwards, unless it also serves as a version (c). Where a repeat inside the
     width does harm, the request is also told apart by what names it (a nonce, an id kept for the width), not by
     its time. A contract may state one further range that it reads as a wrong clock, and what is done then (a
     call's wake still rings, and the call's own age, a length one party measured, decides).
   - **(b) A window its giver set.** A giver may say from when and until when what it gives holds: an invite, a
     grant, a hold, a link, a certificate, a transaction. The start and the end are judged by our clock: before its
     start, less the stated skew, it is not yet; after its end it is over. When we take it, its end is held to no
     further ahead of our clock than the longest life its contract states, also where the end is worked out from
     the giver's "issued at" and a life: shortened in what we keep, or refused where the contract says so. "No end"
     exists only where the contract says so.
   - **(c) A version of one writer's record.** "Issued at" used to tell a writer's newer record from its older one
     is a version number, and each contract says who the writer is: a device, an account with its devices, or one
     end of one link for as long as the link lasts. It is compared only with that same writer's other versions:
     equal is the same record, greater is newer. It is taken only from a writer that is proven (its signature, or a
     key only it and we hold). A version so far ahead that nothing later can pass it must not take hold, so both
     ends guard against it. A writer issues the later of its clock and its last version plus one; it keeps its last
     version across restarts, but not one more than the stated skew ahead of its own clock; an account's devices
     each issue above the newest they know of the others'; a reader cannot check that side, it only bounds the top.
     A reader does not take, as the newest it holds a writer to, a version more than the stated skew ahead of its
     own clock: it refuses it, or reads it as its clock plus the skew where the contract says so (records our own
     devices share, so none is lost). A version a reader already holds further ahead than that gives way to the
     next one it takes. A contract may leave out the reader's bound where a version can block nothing but its own
     row (an edit of one message), or for a record of our own account where it says why (a device being linked).
     It may leave out the writer's keeping across restarts where the version is the writer's clock time alone and
     it states what a clock set back across a restart then costs (a DHT record: those who hold the older record
     keep to it until the writer's clock passes it, or it ends).
   - **(d) Shown.** A time kept to show to a person is kept as its writer wrote it, and shown never later than
     when we got it. What puts a person's rows in order on our device (chats, calls, mentions), and what counts as
     recent, rests on when we got the thing (our clock, or the order of arrival), not on the writer's time
     ([§ 5](#5-chats-and-calls)).
3. **Never two clocks.** No decision compares two times from outside that different writers wrote, or a time from
   outside with one we stored from a different writer. One writer's times may be compared with each other, and may
   order that writer's own things. A window's end, once taken and held against our clock (2b), is ours, and may be
   compared with another such end. Where the order of two parties' acts matters, the later act names what it
   follows: a removal names the invites it ends, those its writer knows of, and a re-admission names the removal it
   undoes; or the one party that saw both keeps the order in which it saw them. A count that each writer raises
   above every one it has seen (the first, then the highest held plus one) is an order, not a time: it may be
   compared across writers and is never judged against a clock.
4. **Lengths and counts.** A length of time or a count from outside (retry after, time to live, an interval, a
   window) is held to a stated range where it is read. A length between two times of one writer (a relay's "now"
   minus its "created"; an edit so long after its message), and a difference in which two clocks' offset cancels
   (how a peer's delay changed against its own lowest), are lengths, not times, and are held to a range the same
   way.
5. **Every number.** Each such field is tried at 0, at its type's least and at its most where it is first read.
6. **Released writers.** A reader does not refuse what a released writer sends for lacking what this rule adds (a
   name, a nonce, a length): the contract states the old behaviour as a limit, and when it ends. The stated widths
   and skews hold for a released writer as for any other.

## 3. A chain's times

**A chain's times are one writer's: the chain's.** Times a chain's blocks and accounts carry, read under proof at a
final block and compared as the chain's own code compares them (a block's slot, a record's window against a block's
slot, a program's deadline slot), are not compared with our clock and are not "two clocks". The time a block says it
is final at is the chain's too; whether that time has passed is judged by our clock, as a window's end is (2b). A
program may make the chain's comparison ahead of the chain to predict its answer; the chain's answer is final, and
where a chain program also judges a window (2b), our clock decides only what we do before it.

A chain's slot scale (its genesis time and slot length) is the chain's rule: a program that places its own clock on
slots takes the scale from the proven config, or checks its own config against it, never from a relay's word. A rule
every node checks in the same way (a block's time within its slot's bounds) stays as its contract states it.

## 4. A ledger node's clock

**A ledger node's clock is its own** (OT002). A node reads its slot time from its own clock, corrected by what its
upstream says the time is by no more than a stated bound. Past that bound the node does not mine, does not say what
is final and gives others no time to correct by, and it says why. It checks again at a stated interval, not only at
its start. Such a correction is a calibration within a bound, not a decision between parties.

A node with several upstreams asks the one it follows first, then the others in turn, and takes the first answer
within the bound: it is past the bound when at least one answers and none of those is within it. So one upstream with
a wrong clock does not stop a node that can reach a right one; and a node whose own clock is wrong goes on while any
one of its upstreams agrees with it, so its upstreams are the ones the node trusts for time: those its operator lists,
and the addresses a beacon certificate it has verified names for reaching the beacon.

An upstream that is itself past the bound gives no time, so it counts as not answering. While none answers, a node
keeps what it had, its correction and whether it is past the bound, and asks again. At its start with none answering,
a relay runs on its own clock and a miner does not start.

The bound is 15 seconds: the chain's least slack for a block from the future. The correction inside it does the fine
work of meeting a slot; the bound is what an upstream's wrong time can move.

This replaces invariant I5 of pp-ledger's
[topology](https://github.com/people-post/pp-ledger/blob/main/docs/architecture/LEDGER_TOPOLOGY.md) ("slot time comes
from the terminal's clock … not the local wall clock"), which that document takes up when the change is built.

## 5. Chats and calls

What a person sees follows rule 2d (OT003):

1. Chats, calls and mentions are ordered by when this device got the thing, and "recent" is counted from then.
2. The chat list shows, for each chat, when this device got its last message. A message shows its sender's time,
   never later than when this device got it. Day headings inside a chat go by the time shown.
3. What fills a gap in a numbered sequence goes to its number's place only when every message after that place
   has a time of receipt within ten minutes of its own, and those are few (an implementation states how many). What
   one catch-up brings has one time of receipt, the catch-up's start. It is then not news: its chat keeps its place
   in the list, and the message is still unread. Older history the device asked for goes to its place too. Any other
   message is the chat's newest and is news: no writer can place a message, unasked, among messages that came longer
   ago than that.
4. In those lists, older things taken in one catch-up (history on a new device) are ordered among themselves by
   their writers' times, none later than the catch-up, and below whatever arrives after it. That order is for show
   only and decides nothing else: the one place where several writers' times stand side by side (rule 3). Inside a
   chat, messages are in the order they reached this device, but for what item 3 places.
5. Rows kept before this rule have no time of receipt. They keep the order they have, a time ahead of now held to
   now, until something new arrives.

## 6. What a person or an operator will notice

- A device whose clock is more than five minutes ahead of the one looking for it, or of the node that would hold its
  record, is not found through the DHT until the two agree, as its cards are not taken either. Links it already has
  are not affected.
- A ledger machine whose clock is more than the bound away from every upstream of its that answers does not mine,
  and says why; a relay past the bound reports no final height, so its clients wait. A machine kept on network time
  is not affected while one of its upstreams is kept on it too.
- A message delivered late moves its chat to the top when it arrives: the chat's row shows when it came, and the
  message shows the time it was sent. It is the chat's newest message, also when it was written before others the
  chat shows.

## 7. Not in this rule

Each is its own item: our own clock stepping back or forward; counters that are not times (a certificate's sequence,
a locker's version, a frame's number); a media session's capture clock, which is no time of day; what a relay's
https service does with times on its own side.

## 8. How it is built

Each repository changes its own code in its own pull requests, a contract's text with its code. A contract that
carries a time names its use (2a–2d), its width, its longest life or its skew, and who its writer is. Where a change
needs a new field, it is additive, and rule 6 holds for writers already released. Existing code moves when its owner
takes up its part; nothing here changes a released format.

**Review questions:** Who wrote this time, and is that proven? Which of the four uses is it, and where does its
contract say so? What is the furthest ahead of our clock it can be when we take it? Is it compared with a time
another party wrote? What does a writer already released send here?
