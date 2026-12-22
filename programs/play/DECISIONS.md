# Play — decisions

Ids `PL`. PL001–PL009 were accepted by Hongwei on 2026-12-22, from his direction of that day (the aim, a small kit
with one simple game, turn-based first). PL010–PL012 were accepted by him the same day: they close what building
phase 1 found, and amend PL005 and PL007 where they say so. PL013 is proposed: it changes one input of PL010's exchange
secret, found while reading the build of PL010.

## PL001 — The aim is ordinary use, not a games product

**Date:** 2026-12-22  
**Status:** Accepted (the aim is Hongwei's, 2026-12-22)  
**Decision:** Play exists to give people everyday reasons to use the network with the people they know, and to be the
first thing built on it through a small public surface. Its success is measured by matches played between contacts,
not by the number of games.  
**Rationale:** a network used only for private messages marks its users; ordinary use protects everyone on it. A
catalogue of games is a product with no end, and a poor one does more harm than none.  
**Alternatives rejected:** a games product; a game shipped inside one app with no kit (nothing for others to build
on).

## PL002 — The kit holds play, the games sit on it

**Date:** 2026-12-22  
**Status:** Accepted  
**Decision:** The kit holds what every turn-based game shares: the match and its invitation (the game, its rules
version, its options, and the players in seat order), the ordered log of moves, the rules interface, commit and
reveal, and the end of a match: a result by the rules, giving up, or a draw offered and accepted. A game is a set of
rules given to the kit. The format carries a list of players from the first day, though the first game seats two.  
**Rationale:** the shared part is small and can be checked once; each game then adds only its rules. A player list
added later would change every stored match.

## PL003 — Left out

**Date:** 2026-12-22  
**Status:** Accepted  
**Decision:** The kit has no matching of strangers, no rankings, nothing with money or stakes, no hidden hands, no
clocks, no taking a move back, and draws nothing. Each is a later decision of its own, not an extension to slip
in.  
**Rationale:** matching and rankings need public services and bring abuse; stakes bring law; hidden hands need
cryptography of a different size; a clock makes a turn-based game depend on who is online; a move taken back rewrites
a log whose worth is that it is not rewritten. Drawing is the app's (cpp-source-layout CS026).

## PL004 — Play asks for a carrier; a conversation is the first one

**Date:** 2026-12-22  
**Status:** Accepted  
**Decision:** The kit depends on the ground only and declares one port, the carrier: deliver a move to the match's
players, say which person sent each move received, keep them, and give back a match's kept moves when asked. The kit
expects no more of it than that: a move may arrive twice, late, or before the one it follows, and the kit puts them
in order itself. The product binds the port to a conversation, which carries a move as a record of a kind it does not
read. pp-cpp-comms gains no type that names play: if its conversation cannot yet carry a record it does not read, it
gains that, designed in its own repository. The match's invitation and result show on the conversation's timeline as
that layer decides. In a conversation of more than the players, the others see the match; a move from someone who is
not a player is refused.  
**Rationale:** dependency-graph DG001 (a need is a port) and the rule that a lower repository names nothing above
it. Riding a conversation gives a match what a message already has: encryption, a person's other devices, delivery
through their node while they are away. A port that asks for little can also be a list in memory: two people at one
screen, or a person against the machine, need no network.  
**Alternatives rejected:** the kit including the messaging code (it could not be tested or reused alone); a play
message type inside pp-cpp-comms (a lower repository serving one product); a carrier that promises order (it would
move the kit's one hard part into every binding).

## PL005 — One log per match, each move naming the one before

**Date:** 2026-12-22  
**Status:** Accepted  
**Decision:** A match's id is the hash of its invitation. A move carries the match's id, its index, the hash of the
move before it, the seat that makes it, and the hash of the state it was made in (PL006). Its hash is taken over the
bytes as they travel, under a label of its own, in one fixed encoding with a version and a size limit; the exact
bytes are a contract with frozen vectors (phase 2).

- **A player is a person, not a device.** A move from any device of the seat's account counts, and a new device
  rebuilds the match by replaying the kept log from the invitation.
- **A move is checked three ways:** it attaches to the log, its seat is the person the carrier says sent it, and the
  rules say that seat may move and accept the move. A move that fails is not part of the log and nothing may build
  on it; the kit reports it.
- **Two valid moves at one index** (a person moved on two devices, or two seats moved at once where the rules let
  several move) are settled without anyone choosing: the one that a valid move of another player has already built
  on stands; otherwise, or when both were built on, the one with the lower hash does. A device that held the other
  one steps back to it, and sends its own move again at the next index if the rules still accept it there: the
  usual path when several seats move at once.
- **Out of step.** A move whose state hash differs from the receiver's own is reported as the players being out of
  step, not as a bad move: the rules computed differently on two machines, which is a fault to find, not a move to
  refuse.

The kit adds no signatures of its own: the carrier says who sent a move.  
**Rationale:** the chain is the smallest thing that makes agreement checkable, and the seat inside the hashed bytes
keeps two players from holding one chain and disagreeing on who moved. Letting the next mover pick between two moves
would hand a player the choice of the opponent's move; the lower hash alone would let a player replace a move after
seeing the answer. The state hash catches what the chain cannot: equal moves, different results. The conversation
already authenticates a sender, so signing again would add key handling to the kit for a proof nobody uses while
rankings are out (PL003).  
**Alternatives rejected:** moves signed by the kit (a portable proof of a result: a need that comes with rankings,
decided then); the next mover choosing between two moves at one index.

**Found building phase 1 (2026-12-22), settled by PL010 and PL011:** under the rule above, being built on does not
make a move final.
When one seat has two valid moves at an index and another player builds on the one with the higher hash, a later
move of that player built on the other one (a device that was offline, or on purpose) leaves both built on; the lower
hash then stands, and the log from that index is replaced, however far the match had gone. That is a take-back by
the opponent, which the kit is not meant to have (PL007). The kit documents it and keeps a test on it
(`pp-cpp-play` docs/KIT.md, "Known gap") until the two are built; no product carries a match yet. PL010 removes
the forks a product would make by itself, PL011 replaces the tie rule above.

## PL006 — Rules are pure functions with a version

**Date:** 2026-12-22  
**Status:** Accepted  
**Decision:** A game gives the kit, under a game id and a rules version named in the invitation: the first state
from the invitation's players and options; which seats may move now (more than one while choices are sealed, PL007);
the next state or a refusal for a state and a move; whether a state ends the match and with what result; and one
fixed encoding of a move and of a state, each with a size limit. Listing the moves a seat may make is optional. The
rules use no clock, no input or output, no randomness of their own and no floating-point arithmetic, and nothing
whose result depends on the machine or the build: the order of an unordered container, an address, memory never
set, arithmetic that overflows.

A match ends under the version it began with. A new rules version is a new function beside the old one, and an old
one leaves a game only by a stated release. Players without a common version cannot start a match, and a match whose
version an app no longer has can only be given up; the app says which.  
**Rationale:** every player must compute the same state from the same log on any platform, and a rule function can
be tested and fuzzed with no network: replaying a random log twice, and on every platform the kit builds for, must
give the same state. A match lasts days, so an update arrives in the middle of one.

## PL007 — Commit and reveal, for chance and for sealed choices

**Date:** 2026-12-22  
**Status:** Accepted  
**Decision:** The kit has one commit-then-reveal exchange in the log, over any small payload. For chance, each seat
commits to a 32-byte random secret by a labelled hash over the match, the seat and the secret, then reveals it; the
value is the hash of the secrets in seat order. For a choice made at the same time by several seats, the payload is
the choice with such a secret. A seat that does not reveal has not moved: the match waits, as for any move, and
giving up is the only other way on. Who starts is settled with no extra round: the invitation carries the inviter's
commitment, the acceptance carries the accepter's secret, and the inviter reveals with the first move or before it.

A game that needs chance at every turn would pay one exchange per roll. That is not built now; the exchange is kept
general enough to take a cheaper scheme later.  
**Rationale:** no seat can choose or predict the value, and anyone holding the log can check it. A secret of full
size cannot be guessed from its commitment, as a small number could. The last to reveal sees the outcome first and
may stall; with nothing at stake (PL003) that costs the other player only the match.

## PL008 — Turn-based first; real-time later, on the live session

**Date:** 2026-12-22  
**Status:** Accepted (turn-based first is Hongwei's choice, 2026-12-22)  
**Decision:** The first kit is turn-based over deferred delivery. Real-time play is the kit's second half, built on
the live session once that is a unit of its own (dependency-graph DG005 step 3), as calls are. It gets a rules
interface of its own (a step per tick from every seat's input), not this one stretched; what carries over is the
discipline of PL006: pure rules, a version, and a state hash at each step.  
**Rationale:** turn-based play needs nothing that is not built and works when the other person is offline; real-time
play stands on a part that is still being separated, and its rules have a different shape.

## PL009 — One game proves the kit: four in a row

**Date:** 2026-12-22  
**Status:** Accepted  
**Decision:** The kit ships the rules of four in a row for two players as its worked example and its own test. The
board is drawn by the app.  
**Rationale:** small state, open information, no chance beyond who starts (which exercises PL007), and known to
most people without explanation.  
**Alternatives rejected:** a game with hidden hands (PL003) or dice-heavy play (PL007); several games
at once (PL001).

## PL010 — A secret is derived from a seed the person holds, not drawn

**Date:** 2026-12-22  
**Status:** Accepted (amends PL007: where secrets come from; and PL005: which device may reveal)  
**Decision:** A product hands the kit a seed: 32 secret bytes, the same on every device of the person, derived by
the product from the account's own key material under a label used for play alone, so that the seed never equals
and never reveals a key used for anything else, and nothing new is stored or carried between devices. The kit never
stores it, sends it, or puts it in what a device keeps. Every secret of a match is a keyed hash of what it is for,
under the seed, with one label of its own and a purpose:

- the inviter's start secret, from a nonce the invitation carries (drawn at random; the only use of the random
  source that remains);
- an acceptance's secret, from the match and the seat;
- an exchange's secret, from the match, the index where the exchange began, the hash of the move just before that
  index, the seat, and the sealed choice (empty for chance).

The commitments and the chance value keep their formulas (PL007); only where the secrets come from changes. The
exact bytes are part of the contract (phase 2).

- **A secret names everything it is for.** The move before the exchange is there so that a secret belongs to one
  branch of the log: were the log replaced from a fork before the exchange, the exchange would begin again at the
  same index, and a secret already revealed on the first branch would be the seat's secret on the second; the other
  player would commit knowing it and choose the outcome. The sealed choice is there so that two different choices
  of one seat never share a secret.
- **A person's devices agree.** At the same place in the same match they make the same acceptance, the same start
  and the same commitment for chance: one record, not two that must be settled. Any of them can reveal a chance
  secret.
- **One exception to "any device of the person may move" (PL005):** a sealed choice is revealed only by the device
  that made it, because the choice exists only there; that device keeps it until its exchange has ended. Chance
  needs nothing kept.
- **What a device keeps to go on after a restart holds no secrets:** the hashes of its own latest moves, the
  records not yet handed to the carrier, and its sealed choices not yet revealed.
- **A change of the account's key:** a match uses the seed it began with, and a product does not keep old key
  material for play. After the change, a match that still waits on one of that person's secrets cannot go on for
  that seat, which gives up; a match not yet started, whose start the inviter can no longer make, does not start; a
  match that needs none (all in the open, already started) goes on. The kit needs no word from the product for
  this: a secret it derives that no longer opens its own commitment tells it.

**Rationale:** drawn secrets made every device of a person different, so a product that commits for chance on all
of a person's devices would fork the log at every exchange; they tied a reveal to one device; and they had to be
kept safe through a restart, which grew a rule for each way a kept secret can be lost, replaced or left over.
Deriving them removes all of that with one rule. No one but the person can predict a secret, a revealed secret
tells nothing about the seed or about any other secret, and nothing in the checks depends on another player
deriving honestly.  
**Cost:** a leaked seed exposes every unrevealed secret of that person in every match, where a device's leak today
exposes only what that device keeps. The seed is as safe as the account key it comes from, and nothing is at stake
(PL003).  
**Alternatives rejected:** drawn secrets copied between a person's devices (a record and keys of its own for a rare
case); drawn secrets with only one device allowed to commit (the kit cannot know a person's devices); another
device revealing a sealed choice by trying each move the game lists (who can reveal would depend on the game).

## PL011 — A fork is settled by changes of seat

**Date:** 2026-12-22  
**Status:** Accepted (replaces PL005's rule for two valid moves at one index)  
**Decision:** At an index with more than one valid move, each gets a weight: the most changes of seat along any
branch of held, valid moves that starts with it. The move with the highest weight stands; on equal weight, the one
with the lower hash. A device that held another one steps back, and sends its own move again at the next index if
the rules still accept it there, as before. The rule depends only on the moves held, not on the order they came in.

- **A branch both players played on cannot be replaced by one late move.** A seat cannot add a change of seat
  alone: its own moves, a draw offer included, add none.
- **The window that stays, said plainly.** Call the seat that made two moves at an index the forking seat. Until
  it answers on the branch the other seat built on, the other seat decides between the two: it may pick either,
  the one with the higher hash included, by building only on it. The window is one step long, it closes with that
  answer, and what is decided between are two moves the forking seat made itself. A move the forking seat makes
  after its own move (an offer, giving up) is no answer: it adds no change of seat. Once it is closed, neither
  seat goes back alone. The other seat cannot switch to the move it did not build on: a branch both seats went on
  outweighs any move it adds alone to the other. The forking seat cannot switch between its two moves: it cannot
  add a change of seat to a branch the other seat did not build on. If the other seat built on both, its two moves
  are a fork of its own, and the same window applies to them, one index later and the other way round. With PL010
  the window opens only when a person really moved on two devices at once.
- **For two seats, and only two until decided for more.** With more seats, two together can add changes of seat
  without the third. The kit refuses a match of more than two seats until this rule is decided for more; the format
  still carries a list of players (PL002), so nothing in the bytes changes when it is.

**Rationale:** the accepted rule looked one index ahead: a move stood once another player had built on it, the lower
hash when both were built on. A late second build, from a device that was offline or on purpose, then left both
built on, and the log from that index was replaced however far the match had gone: a take-back by the opponent,
which the kit is not meant to have (PL007). Found building phase 1 and kept under a test there. Counting changes of
seat is the same idea carried along the branch, and the accepted rule is its one-step case.  
**Alternatives rejected:** the longer branch (a seat can lengthen its own branch alone with a draw offer, reach a
tie and win it on a hash it searched for); the first build a device saw (devices would disagree by arrival order);
counting changes only after the first answer (the window passes to the move's author, who could then replace a
move after seeing the answer: what PL005 rejected).

## PL012 — What giving up does is the rules' to say

**Date:** 2026-12-22  
**Status:** Accepted  
**Decision:** What a seat's giving up does to a match is the rules' to say. When they say nothing, the match ends:
the result names the seat that gave up, and nobody wins. A rules function for playing on without that seat is added
when a game for more than two needs it; a match ends under the rules version it began with (PL006), so adding it
later breaks nothing.  
**Rationale:** with two seats the answer is plain; with more it belongs to the game. Saying so before the format
freezes keeps the kit from fixing an answer for games that do not exist yet.  
**Alternatives rejected:** the kit deciding for every game (ends for all, or the others play on); building the
function before a game needs it.

## PL013 — An exchange's secret names the move its commitment follows

**Date:** 2026-12-22  
**Status:** Proposed (amends PL010: one input of an exchange's secret)  
**Decision:** An exchange's secret is derived from the match, the index where the exchange began, the hash of the
move the seat's commitment follows (the commit move's `previous`), the seat, and the sealed choice. PL010 took the
move just before the exchange's first index. For the seat that commits first the two are the same move; for a seat
that commits after another, it is now that seat's commitment. Nothing else of PL010 changes.

- **A person's devices still agree.** On the same log they follow the same move, so they make the same commitment.
- **A commitment made again** after it lost its index follows another move: it has another secret and is another
  commitment, to the same choice. The one that lost was never revealed.
- **Revealing** reads what the seat's commitment followed from the log, which every device holds. Nothing more is
  kept.

**Rationale:** with PL010's input, a seat's secret is the same on every branch that forks inside the exchange, and
a secret is revealed as soon as all have committed, in no fixed order. So a seat can make a commitment, let one
device of the other person answer it and reveal, and now it knows that person's secret for the whole exchange. It
then makes a second commitment at the same index, with a secret picked so that the two give the outcome it wants,
and gets it answered by a second device of that person that has not yet held the first. Its own reveal there is a
second change of seat, so that branch stands (PL011): it has set the outcome of a chance turn. With the move the
commitment follows in the secret, the second device's secret is one the seat has not seen, and a secret revealed
on one branch is never the seat's secret on another, with no exception. It needs the other person on two devices
and the two commitments reaching them in a different order; a product's devices answer a chance turn by
themselves, so it needs nothing from the person.  
**What it leaves open:** the seat can still choose among the outcomes it got answered, one for each device of the
other person that answered a commitment of its own. That is listed in
[README § Open before the format freezes](README.md#open-before-the-format-freezes), with the rule that would
close it.  
**Costs accepted:** the kit as built for PL010 changes one input of one derivation, before its release and before
any vector exists.  
**Alternatives rejected:** leaving PL010's input until the format freezes (it is built now, and the gap is known
now); a fixed order of reveals, the seat that committed first revealing first (it takes the knowledge away but
adds a rule to every exchange, and the choice among answered branches stays); only the rule that ends a match
against a seat with two chance commitments at one place (it closes both, but it is a rule on the log with a
condition of its own, to decide with a game that has chance in play; this input costs nothing and holds without
it).
