# Play: a small kit for turn-based play between people

**Status:** accepted (2026-12-22). The direction is Hongwei's (2026-12-22): the aim below, a small kit first with one simple game
to prove it, and turn-based before real-time. The decisions are in [DECISIONS.md](DECISIONS.md) (PL001–PL009).  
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
| **2. Carried by a conversation** | The record kind a conversation carries without reading it; the binding; the bytes as a contract with frozen vectors | pp-cpp-comms (its own design first), pp-specs `contracts/play` |
| **3. Shown** | A match in a chat: invite, board, result line; plain first | the app |
| **4. Later** | Real-time play on the live session, with a rules interface of its own; a game for more than two; cheaper chance for dice-heavy games | after the live session is its own unit |

Phase 1 needs nothing that is not built, and does not wait for any other program. It does not come before the
[first loop](../first-loop/README.md): it is a side track of small steps.

Phase 1 is built (`pp-cpp-play` v0.1.0, 2026-12-22; a device's restart state follows as v0.2.0). Work on play goes
on at a lower priority than the first loop and than the work on how the repos depend on each other.

## Decided, to build before the format freezes

Found while building phase 1 and decided in [DECISIONS.md](DECISIONS.md) (PL010–PL012, accepted 2026-12-22). Each
is built in the kit before `contracts/play` and its vectors exist. No product carries a match yet.

- **When a move is final.** A late second build can replace the log from a fork (the open point under PL005).
  PL010 derives every secret from a seed the person holds, so a person's devices make one record where they made
  two; PL011 settles the forks that remain by changes of seat along the branch.
- **Who can reveal.** With PL010 any device of the person reveals a chance secret; a sealed choice is revealed by
  the device that made it, the one stated exception.
- **Giving up with more than two seats.** PL012: the rules' to say; the match ends when they say nothing.

## Open before the format freezes

Found while building PL010–PL012 (2026-12-22); not decided. No game in the kit is exposed: four in a row has no
chance after the start, and the start is not open to it (a person's devices make one acceptance).

- **A fork inside a chance exchange.** PL011's window, the other way round, lets a seat that made two moves decide
  between them once the other seat built on both. For open moves that needs the other person to move on two devices
  at once. In a chance exchange the devices answer by themselves: a seat that makes two commitments at one index,
  and gets each answered and revealed on by a different device of the other person (each held one of the two
  first), then reveals on the branch whose outcome it likes. With PL010's input it does more: one answer shows it
  the other person's secret for the whole exchange, so it picks its second commitment to set the outcome
  ([PL013](DECISIONS.md#pl013--an-exchanges-secret-names-the-move-its-commitment-follows), proposed, takes that
  away). What stays after PL013 is a choice among as many outcomes as devices of the other person answered. With
  one device on the other side neither can happen: once it answered one commitment that branch has a change of
  seat, a second commitment has none, and the device writes down what it made before the carrier gets it, so a
  restart does not make it a second device.
- **A rule that would close it, without new bytes.** With derived secrets (PL010) every device of a person makes
  the same commitment for chance at one place, so two different ones by one seat there are proof against that
  seat, and the match can end naming it, as for giving up (PL012). It has a condition: during a change of the
  account's key, a device on the new seed and one still on the old commit differently and both are honest. So the
  kit would check its seed against the seat's earlier secret on the log (the start secret, or the acceptance's)
  before it commits, and a device whose seed no longer gives it does not commit. To decide with the first game
  that has chance in play.
