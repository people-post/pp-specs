# Play: a small kit for turn-based play between people

**Status:** proposed. The direction is Hongwei's (2026-12-22): the aim below, a small kit first with one simple game
to prove it, and turn-based before real-time. The decisions are in [DECISIONS.md](DECISIONS.md) (PL001–PL009).  
**Scope:** a new public repository for the kit (its name is open), a small part in pp-cpp-comms' conversation layer,
and the app that shows it.  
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

- **A match.** An invitation naming the game, its rules version and the players; an acceptance.
- **The moves, in order.** One log per match. Each move names the match, its place in the log and the move before
  it, so every player holds the same history or knows at once that they do not (PL005).
- **Rules as a pure function.** A game is a function from a state and a move to the next state or a refusal. It reads
  no clock, no network and no randomness of its own, so every player computes the same state (PL006).
- **Fair randomness.** Who starts, or a roll of dice, comes from a commit-then-reveal exchange in the log, so no
  player chooses it (PL007).
- **An end.** The result is what the rules say of the final state; giving up is a move every game has.

## What it leaves out

Finding strangers to play, rankings, anything with money or stakes, hidden hands (cards), clocks, and everything
drawn on a screen (PL003). Real-time play comes later as the kit's second half (PL008).

## Where it sits

| Unit | Its job | Depends on | Asks for through a port |
|------|---------|------------|-------------------------|
| **Play** | A match among known players: its moves in order, and its result | ground (ids, hashes) | a carrier: deliver this move to the match's players, tell me who sent each one, keep them |

The product binds the carrier to a conversation: a move travels, is stored and reaches a person's other devices the
way a message does, and waits on their node while they are away. The conversation carries it as a record of a kind it
does not read; nothing below play knows play exists (PL004).

Privacy follows from that: a match is as private as the conversation it is in, and nothing about it is public.

## The proving game

One small classic board game for two with everything in the open and no chance beyond who starts: four in a row. Its
rules ship with the kit as the worked example and as the kit's own test of itself; the board is drawn by the app
(PL009).

## Phases

| Phase | What | Where |
|-------|------|-------|
| **1. The kit alone** | The log, the rules interface, fair randomness, the game's rules; tests with a carrier that is a list in memory; a fuzz target for the decoder | the new repository, on the ground only |
| **2. Carried by a conversation** | The record kind a conversation carries without reading it; the binding; the bytes as a contract with frozen vectors | pp-cpp-comms (its own design first), pp-specs `contracts/play` |
| **3. Shown** | A match in a chat: invite, board, result line; plain first | the app |
| **4. Later** | Real-time play on the live session; more than two players | after the live session is its own unit |

Phase 1 needs nothing that is not built, and does not wait for any other program. It does not come before the
[first loop](../first-loop/README.md): it is a side track of small steps.

## Open

- The repository's name and who looks after it.
- The proving game, if another is preferred.
