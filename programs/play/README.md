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

Phase 1 is built (`pp-cpp-play` v0.1.0, 2026-12-22; a device's restart state follows as v0.2.0). After that the kit
rests: nothing more is built in it until phase 2 opens, which waits for the first loop to be in people's hands.

## Open before the format freezes

Found while building phase 1. Each is decided when phase 2 opens, before `contracts/play` and its vectors exist;
none is urgent, because no product carries a match yet.

- **When a move is final (PL005).** A late second build can replace the log from a fork (the open point under
  PL005). Two proposals, which fit together:
  - *The secret of an exchange is derived, not drawn:* from a seed per person that the product hands in, the match,
    the exchange and the seat. A person's devices then make the same commitment, so the fork a product would make
    by itself in every chance exchange does not arise; any of the person's devices can reveal; and a device keeps no
    secrets for a match. It replaces "a random source handed in" for exchanges.
  - *A fork is settled by its branches, not by the next index alone:* the move whose branch has more changes of
    seat stands, the lower hash on a tie. One player cannot add a change of seat alone, so a branch both players
    played on cannot be replaced by one late move. Today's rule is its one-step case.
- **Who can reveal.** Today only the device that committed can reveal, which narrows "any device of the person
  may move" (PL005). The derived secret above removes the limit; without it, the limit becomes a decision line.
- **Giving up with more than two seats.** What a seat's giving up does to the match is the rules' to say; when they
  say nothing, the match ends, naming the seat that gave up and no winner. The sentence becomes a decision line; a
  rules function for playing on is added when a game needs it.
