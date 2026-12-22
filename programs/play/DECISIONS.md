# Play — decisions

Ids `PL`. All proposed on 2026-12-22 from Hongwei's direction of that day (the aim, a small kit with one simple game,
turn-based first).

## PL001 — The aim is ordinary use, not a games product

**Date:** 2026-12-22  
**Status:** Proposed (the aim is Hongwei's, 2026-12-22)  
**Decision:** Play exists to give people everyday reasons to use the network with the people they know, and to be the
first thing built on it through a small public surface. Its success is measured by matches played between contacts,
not by the number of games.  
**Rationale:** a network used only for private messages marks its users; ordinary use protects everyone on it. A
catalogue of games is a product with no end, and a poor one does more harm than none.  
**Alternatives rejected:** a games product; a game shipped inside one app with no kit (nothing for others to build
on).

## PL002 — The kit holds play, the games sit on it

**Date:** 2026-12-22  
**Status:** Proposed  
**Decision:** The kit holds what every turn-based game shares: the match and its invitation, the ordered log of
moves, the rules interface, fair randomness, and the end of a match. A game is a set of rules given to the kit.  
**Rationale:** the shared part is small and can be checked once; each game then adds only its rules.

## PL003 — Left out

**Date:** 2026-12-22  
**Status:** Proposed  
**Decision:** The kit has no matching of strangers, no rankings, nothing with money or stakes, no hidden hands, no
clocks, and draws nothing. Each is a later decision of its own, not an extension to slip in.  
**Rationale:** matching and rankings need public services and bring abuse; stakes bring law; hidden hands need
cryptography of a different size; a clock makes a turn-based game depend on who is online. Drawing is the app's
(cpp-source-layout CS026).

## PL004 — Play asks for a carrier; a conversation is the first one

**Date:** 2026-12-22  
**Status:** Proposed  
**Decision:** The kit depends on the ground only and declares one port, the carrier: deliver a move to the match's
players, say who sent each move received, and keep them. The product binds it to a conversation, which carries a
move as a record of a kind it does not read. pp-cpp-comms gains no type that names play: if its conversation cannot
yet carry a record it does not read, it gains that, designed in its own repository. The match's invitation and
result show on the conversation's timeline as that layer decides.  
**Rationale:** dependency-graph DG001 (a need is a port) and the rule that a lower repository names nothing above
it. Riding a conversation gives a match what a message already has: encryption, a person's other devices, delivery
through their node while they are away.  
**Alternatives rejected:** the kit including the messaging code (it could not be tested or reused alone); a play
message type inside pp-cpp-comms (a lower repository serving one product).

## PL005 — One log per match, each move naming the one before

**Date:** 2026-12-22  
**Status:** Proposed  
**Decision:** A match's id is the hash of its invitation. A move carries the match's id, its index and the hash of
the move before it. A move that does not attach to the log a player holds is not applied; the kit reports that the
players are out of step and the carrier's history brings them back. Two moves at one index are settled by the next
mover: the log is what the next move builds on. The kit adds no signatures of its own: the carrier says who sent a
move.  
**Rationale:** the chain is the smallest thing that makes agreement checkable. The conversation already
authenticates a sender, so signing again would add key handling to the kit for a proof nobody uses while rankings
are out (PL003).  
**Alternatives rejected:** moves signed by the kit (a portable proof of a result: a need that comes with rankings,
decided then).

## PL006 — Rules are a pure function with a version

**Date:** 2026-12-22  
**Status:** Proposed  
**Decision:** A game is a function from (state, move) to the next state or a refusal, with a game id and a rules
version named in the invitation. It uses no clock, no input or output, no randomness of its own and no
floating-point arithmetic. Players on different rules versions cannot start a match; the app says an update is
needed.  
**Rationale:** every player must compute the same state from the same log on any platform, and a rule function can
be tested and fuzzed with no network.

## PL007 — Chance comes from commit and reveal

**Date:** 2026-12-22  
**Status:** Proposed  
**Decision:** A random value in a match is made in the log: each player commits to a secret number, then reveals it,
and the value is the hash of all of them. A player who does not reveal has not moved; the match waits, as for any
move.  
**Rationale:** neither player can choose or predict the value, and anyone holding the log can check it.

## PL008 — Turn-based first; real-time later, on the live session

**Date:** 2026-12-22  
**Status:** Proposed (turn-based first is Hongwei's choice, 2026-12-22)  
**Decision:** The first kit is turn-based over deferred delivery. Real-time play is the kit's second half, built on
the live session once that is a unit of its own (dependency-graph DG005 step 3), as calls are.  
**Rationale:** turn-based play needs nothing that is not built and works when the other person is offline; real-time
play stands on a part that is still being separated.

## PL009 — One game proves the kit: four in a row

**Date:** 2026-12-22  
**Status:** Proposed  
**Decision:** The kit ships the rules of four in a row for two players as its worked example and its own test. The
board is drawn by the app.  
**Rationale:** small state, open information, no chance beyond who starts (which exercises PL007), and known to
most people without explanation.  
**Alternatives rejected:** a game with hidden hands or dice-heavy play (out of the first kit, PL003); several games
at once (PL001).
