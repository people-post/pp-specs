# Play: a small kit for turn-based play between people

**Status:** accepted (2026-12-22). The direction is Hongwei's (2026-12-22): the aim below, a small kit first with one simple game
to prove it, and turn-based before real-time. The decisions are in [DECISIONS.md](DECISIONS.md) (PL001–PL012
and PL014–PL017 accepted, with both amendments to PL015).  
**Scope:** a new public repository for the kit, `pp-cpp-play` (name agreed 2026-12-22), a small part in pp-cpp-comms'
conversation layer, and the app that shows it.  
**Builds on:** [VISION.md](../../VISION.md); the [dependency graph](../dependency-graph/README.md) (DG001: a need is
a port); pp-dude's
[capability-repos](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md) CR029 (a
product sits on one audience and one plane); [node-services](../node-services/DECOMPOSITION.md), whose "multiplayer
game" row this covers one small corner of.

## Why

A network that people join only to exchange private messages marks the people who join it. Ordinary things to do
together make it an ordinary place, give someone a reason to bring a second person, and put everyday load on the same
parts that carry the serious use. The aim is that, not a games product (PL001).

Play is also the first thing built on the network through a small public surface by something that is neither
messaging nor a call. If that works for a board game, it works for other shared activities.

## What the kit holds

Only what every turn-based game between people needs (PL002):

- **A match.** An invitation naming the game, its rules version and options, and the players in seat order; an
  acceptance. A player is a person: any of their devices may move, and a new device replays the match (PL002,
  PL005).
- **The moves, in order.** One log per match. Each move names the match, its place in the log, the move before it,
  the seat that makes it and the state it was made in, so every player holds the same history and the same board, or
  knows at once that they do not. Moves may arrive late, twice or out of order; the kit orders them. Two moves made
  at one place from two devices are settled by a fixed rule, with nobody choosing (PL005).
- **Rules as pure functions.** A game says how a match starts, who may move, what a move does, and when it ends. It
  reads no clock, no network and no randomness of its own, and nothing that differs from one machine to another, so
  every player computes the same state. A match ends under the rules version it began with (PL006).
- **Commit and reveal.** Who starts, a roll of dice, or a choice two players make at the same moment, comes from a
  commit-then-reveal exchange in the log, so no player chooses or peeks (PL007).
- **An end.** The result is what the rules say of the final state; giving up, and a draw offered and accepted, are
  moves every game has.

## What it leaves out

Finding strangers to play, rankings, anything with money or stakes, hidden hands (cards), clocks, taking a move
back, and everything drawn on a screen (PL003). Real-time play comes later as the kit's second half (PL008).

## Where it sits

| Unit | Its job | Depends on | Asks for through a port |
|------|---------|------------|-------------------------|
| **Play** | A match among known players: its moves in order, and its result | ground (ids, hashes) | a carrier: deliver this move to the match's players, tell me who sent each one, keep them and give them back |

The product binds the carrier to a conversation: a move travels, is stored and reaches a person's other devices the
way a message does, and waits on their node while they are away. The conversation carries it as a record of a kind it
does not read; nothing below play knows play exists (PL004).

Privacy follows from that: a match is as private as the conversation it is in, and nothing about it is public. In a
group, the members who are not playing can watch.

The same port bound to a list in memory gives two people at one screen, or a person against the machine, with no
network at all.

## The proving game

One small classic board game for two with everything in the open and no chance beyond who starts: four in a row. Its
rules ship with the kit as the worked example and as the kit's own test of itself; the board is drawn by the app
(PL009).

## Phases

| Phase | What | Where |
|-------|------|-------|
| **1. The kit alone** | The log, the rules interface, commit and reveal, the game's rules; tests with a carrier that is a list in memory (late, repeated and out-of-order moves, two devices of one player); fuzz targets for the decoder and for the rules (the same log replayed gives the same state) | `pp-cpp-play`, on the ground only |
| **2. Carried by a conversation** | The record kind a conversation carries without reading it, meeting PL017's requirements; the binding; the bytes as a contract with frozen vectors | pp-cpp-comms (its own design first), pp-specs `contracts/play` |
| **3. Shown** | A match in a chat: invite, board, result line; plain first | the app |
| **4. Later** | Real-time play on the live session, with a rules interface of its own; cheaper chance for dice-heavy games | after the live session is its own unit |

Phase 1 needs nothing that is not built, and does not wait for any other program. It does not come before the
[first loop](../first-loop/README.md): it is a side track of small steps.

Phase 1 is built (`pp-cpp-play` v0.3.0, 2026-12-22, with a device's restart state and PL010–PL012). A game for more
than two moves out of phase 4 into the kit's own work, before the format freezes (PL014, PL015, accepted 2026-12-22).
Work on play goes on at a lower priority than the first loop and than the work on how the repos depend on each other.

## Decided, to build before the format freezes

Found while building phase 1 and decided in [DECISIONS.md](DECISIONS.md) (PL010–PL012, accepted 2026-12-22). Each
is built in the kit before `contracts/play` and its vectors exist. No product carries a match yet.

- **When a move is final.** A late second build can replace the log from a fork (the open point under PL005).
  PL010 derives every secret from a seed the person holds, so a person's devices make one record where they made
  two; PL011 settles the forks that remain by changes of seat along the branch.
- **Who can reveal.** With PL010 any device of the person reveals a chance secret; a sealed choice is revealed by
  the device that made it, the one stated exception.
- **Giving up with more than two seats.** PL012: the rules' to say; the match ends when they say nothing.

## More than two seats, and the first games for them

Hongwei chose the first games for more than two on 2026-12-22 (PL015, accepted 2026-12-22): Echo, then Ghost Line,
then Harbours. They are rounds of answers given at the same moment. PL014 (accepted the same day) carries them by
letting an index of the log hold a step, one move per seat of the turn. A step of one is today's move, so four in a
row is unchanged. A seat that does not answer a step ends the match rather than being left behind. Echo needs nothing
more: its options are an open move, and its guesses and true option one sealed exchange (PL015 as amended, accepted
2026-12-22).

### Read with the app's group conversations (2026-12-22)

A match among some members of a group, read against the app and comms' message categories (`pp-cpp-comms`
docs/architecture/MESSAGE_CATEGORIES.md). Design only; nothing waits on it.

- **A move needs its own carriage in comms.** Today a kind with no line rides the control lane, which keeps nothing
  and never reaches a new device; a kind with a line shows older apps a fallback row per move. A record the
  conversation carries without reading it needs a rule of its own: stored, sent again, reaching every device of the
  players, no line, and dropped unseen by an older app. That is the phase 2 record kind, designed by comms (its
  direction, not yet a decision: a Fact with no line that rides the stream, once comms has checked that released apps
  drop an unknown stream kind unseen), and it is settled before the format freezes. Two clocks stay apart: a copy
  lives on the stream for the kind's lifetime, within comms' tiers, while a match lives as long as the players'
  devices keep it and give their kept moves back. A new device gets no group history from before it was added, so a
  match reaches it as a snapshot of the log in the node's store
  ([NS017](../node-services/DECISIONS.md#ns017--one-store-opaque-blobs-holders-a-lifetime-and-a-read-rule-per-hold)),
  then the moves after it.
- **Invitation and result are conversation messages with a line,** like a group or node invite; inside a group what
  shows is a local line each receiver writes. One local line per match, redrawn in place as moves arrive, instead
  of a row per move.
- **No new signals.** Group chats have no typing or read marks to share. Whose turn it is stays the match's: each
  receiver's line for the match is written from the rules, so comms never knows the turn. Whether a sleeping device
  wakes for a move (the sender saying so per copy, which shows a relay the turn order, or one setting per message) is
  comms' to propose and Hongwei's to accept.
- **Seats are the invitation's, never the group's membership.** Membership converges over time, so a log that read
  it could differ between devices. Moves are admitted as "a seat of this match", not by the group's member rule.
  Leaving a group with an open match gives up first, as a move. A member removed from the group stops receiving,
  its step stays incomplete, and the others end the match (PL014).
- **On screen, the app's:** an ending is agreement with no clock ("waiting for", "end without", how many agreed); a seat
  left alone with every other seat gone closes the match by giving up, which in Echo keeps the rounds already scored and
  does not win it (PL015 as amended); a device puts away a match whose seat is no longer a member of the
  group, or whose group it left or that was dissolved. The look is the app's designers'.

## Open before the format freezes

Found while building PL010–PL012 and the steps of PL014 (2026-12-22); not decided except where it says. No game in
the kit is exposed yet: four in a row has no chance after the start, and the start is not open to it (a person's
devices make one acceptance). Echo is, through its sealed exchange.

**Chance and sealed choices, when the other person's devices answer by themselves.** PL011's window, the other way
round, lets a seat that made two moves decide between them once the other seats built on both. For open moves that takes
a person moving on two devices at once. In an exchange a product's devices commit and reveal by themselves, so a seat
can have both of its moves answered without the person doing anything. Two cases:

- **A second commitment: PL016 (accepted 2026-12-22).** All seats commit in one step, a secret is revealed once that
  step is complete, and with PL010's inputs a seat's secret is the same on every branch built on the step before. The
  seat sees the others' reveals, then commits again at the same index; the others' commitments make a second complete
  step with it. When that step has the lower hash the log goes over to it, and the devices that revealed are stuck
  there: a device reveals in an exchange only on the step of commitments it first revealed on, and a sealed choice only
  on the device that made it. Left so, the others could only end the match with none of their reveals, so any seat could
  void a round after seeing it; with a second device of every other person, the seat could set a chance outcome. PL016
  reads the two commitments as the seat's give-up, scored with the others' reveals. What stays open of it: in a game
  with chance in play that scores a give-up on points, a doubler's chosen roll can be in the state its give-up is scored
  on; that game's rules settle it (PL016).
- **Two open moves before an exchange.** Each of the other person's devices answers the exchange on the branch it holds;
  the secrets differ by branch (PL010), so the seat cannot set an outcome, but it sees one on each branch and reveals on
  the one it likes: a choice among as many outcomes as devices answered. It needs the other person on two devices at
  once, each holding a different one of the seat's two moves first. It is not proof of anything: two open moves at one
  index are what a person on two devices can make honestly. It is narrowed by which devices of a person answer a chance
  turn by themselves (one at a time), which is a product's behaviour as much as the kit's. Open.

**Which moves a device holds past the limit at one index.** A device holds a few moves per seat at one index, and which
ones depends on the order they came in, so honest devices can disagree from there on; a person on several devices out
of touch with each other can get there across forks and restarts. The kit's candidate rule and why it is not yet closed
are in `pp-cpp-play` docs/KIT.md § Open. What is held is part of the format, so it is settled before the format
freezes, for every game. PL018 (accepted 2026-12-28) closes it: a device holds every record up to the carrier's bound.
PL019 (accepted 2026-12-28) corrects two places in it: every acceptance is held, and a reveal lists the moves of
the step it names.

**Two seats taking back a third's move with an offer and an acceptance** (PL011, PL014). An offer and an acceptance
are each a change of seat, so two seats can add weight together out of turn. In a ring of three, A plays, B and C
answer. A sends another move at its index, B answers it, A offers a draw and B accepts (an acceptance of one seat, not
the draw): that branch counts more changes of seat than the one C answered, and the log drops C's move.
Weighing only the turn's steps closes it, but then the other seat's offer no longer closes PL011's window in a match
of two. Decided before the first game with a turn of one seat among three or more; the kit keeps the case as a test
(`pp-cpp-play` tests, two seats take back with an offer and an acceptance).

**Agreement past a flooding seat's bound** (PL017, C7). A seat that sends more records than the bound lets in cannot
fill a device; it can make devices show different outcomes for the match it wrecked, an honest seat shown as the one
that stopped included. That is enough while nothing of value rides on a result. Before rankings, or anything else
of value, depend on results, agreement past the bound is decided: every device carrying on, inside its own records,
the other seats' records its log rests on, or another route.
