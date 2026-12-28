# Play — decisions

Ids `PL`. PL001–PL009 were accepted by Hongwei on 2026-12-22, from his direction of that day (the aim, a small kit
with one simple game, turn-based first). PL010–PL012 were accepted by him the same day: they close what building
phase 1 found, and amend PL005 and PL007 where they say so. PL013 was proposed and withdrawn the same day; its text
is in this file's history. PL014 and PL015 were accepted by him the same day: more than two seats, and the first
games for more than two, from his choice of that day. An amendment to PL014 (an end move names no seats) was
accepted by him the same day. PL016 (two commitments of one seat for one step end the match as its give-up) and an
amendment to PL015 (Echo's true option sealed with the guesses, in one exchange) were accepted by him the same day. A
second amendment to PL015 (in Echo, a seat that gives up is not among the winners) was accepted by him on 2026-12-23.
PL017 (what the kit needs from its carrier) was accepted by him on 2026-12-24, and an amendment to it (a match can
always end) the same day. PL018 (a device holds every record up to the carrier's bound; the log is settled with its
endings) was accepted by him on 2026-12-28, and PL019 (a reveal lists the moves of the step it names; every acceptance
is held; every seat that doubled is named), which corrects it, the same day.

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
**Status:** Accepted; read with PL019: a reveal after index 0 also lists the moves of the step it names  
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

## PL014 — More than two seats: an index holds a step, one move per seat of the turn

**Date:** 2026-12-22  
**Status:** Accepted (Hongwei, 2026-12-22; amends PL005: what an index holds; lifts PL011's two-seat limit; adds to
PL012's function what an ending scores); amended 2026-12-22: an end move names no seats (Hongwei, 2026-12-22); read
with PL019: the step a reveal names is formed from the moves the reveal lists  
**Decision:** An index of the log holds a **step**: the moves of the seats the turn names, one per seat, each naming
the step before it and made in the state after it. A step is complete when it holds a move of every seat its turn
names; the next step begins only after it. Its position is its moves applied in seat order.

- **A step of one is today's move.** Every turn of four in a row, and every move outside the turn (offering a draw,
  accepting one, giving up), is a step of one, and the hash a later move names for it is that move's hash, so those
  bytes do not change. For a step of more than one, the hash named is a labelled hash of its moves' hashes in seat
  order.
- **Seats that move at once no longer fork.** A sealed or chance exchange is one step of commitments and one of
  reveals, open to all its seats at once, so none of them makes its move again. The kit as built chains such moves
  one after another, so seats that cross fork and make their moves again. Measured there, three seats answering one
  sealed round at once took 24 records; as two steps they take 6.
- **The only forks left** are two moves at one index that are not of one step: one seat's two moves for the same
  step (a person choosing on two devices), or a turn step against a move outside the turn. PL011 settles them as it
  is, counting changes of seat along the branch, with the moves of each step read in seat order. For a step of one
  that is PL011 word for word: a match of two seats taking turns settles as it does now, and four in a row and its
  tests are the proof.
- **No step goes on without a seat.** A branch that leaves out a seat's move can grow only through steps whose turns
  do not name that seat, so some seats together cannot rewind another's moves past the next step that names it. A
  branch every seat built on stands against later moves of some seats alone, unless the rules give some seats turns
  without the others; a game with such turns says so in its rules.
- **A step a seat does not complete may end the match.** It is not a move that competes at its index: PL011 settles
  the log there as though no end moves were held, and end moves are not weighed and add no changes of seat; the ending
  then stops the log.
  - **Who may end, and when an ending is complete.** An end move names no seats. An ending at an index is complete
    with end moves from at least two seats. The kit does not check that any seat was missing, so any two seats can end
    a match of more than two at its top. The rules cannot refuse an ending, only score it: one seat already ends an
    Echo match alone by giving up, and an ending is scored so that no seat gains by it.
  - **When it stands.** A complete ending at index k stands unless every seat still in the match has moved above the
    log's step at k: a match comes back only when every seat in it has played on. One seat alone, the missing one
    included, never brings a match back.
  - **Where the log stops.** The match ends after the log's step at k if the moves held complete one there, a missing
    seat's late move included, and otherwise after the step before; of several standing endings, the one at the lowest
    index stops the match. So a late move counts by itself, and nobody chooses anything after seeing it.
  - **The limit.** An ending drops the steps above its index, and each of them lacks a move of some seat still in the
    match (a step holding a move of every seat would have voided it). So two or more seats together can drop the steps
    above an index that only the others made, such as a later turn of one seat; a game whose turns of one seat can
    decide a result says how its rules score an ending (PL006, PL012).
  - **What the rules are handed.** The rules' function for an ending (PL012's) is handed the log and, when the step at
    the ending's index is not complete, the moves held for it after the log's last step, one per seat (the lower hash
    if a seat holds two), a late one included once it arrives: a seat that answers late is scored on its answer, and
    one that never does is counted as the rules say, so that no seat gains by being the one missing. Every device that
    holds the same moves hands over the same ones. When the rules say nothing, the outcome names the seats with no
    move held for that step: like the hand-over, it follows what is held, so a late move changes it, which is
    intended; an ending above a complete step names no seat.
  - **Two seats, and no clock.** One seat alone never ends a match this way, so a match of two ends as it does now
    (giving up, a draw agreed). There is no clock: when the others end is theirs, and an app may nudge them.
- **Giving up while a step is open** is a step of one at that index; it stands over the incomplete step (PL011), and
  what follows is PL012's: the match ends, or the rules go on without the seat and the step starts again after the
  give-up, its moves made again. An ending at the same index stops the match after the give-up, in either order of
  arrival.
- **The refusal of more than two seats is lifted.** The players' list in the invitation is already in the bytes
  (PL002), and it alone names the seats: a group's membership, which converges over time, is never read by the log.
- **Secrets and the open chance points.** PL010's "the move before the exchange" is the step before it, the same
  meaning. The three open chance cases stay what they are, read with steps: a seat's second commitment is a second
  move for the same step, and the proof rule's "after the same move" is "in one step".

**What changes in a match of two seats:** turns of one seat keep their bytes. Sealed and chance exchanges become
two steps of two moves each, with fewer records and no crossing; no vectors are frozen yet.  
**Tested:** with a model of this text, not the kit, on its own sets of held moves (three and four seats; the log a
function of the moves held, the same in every order of arrival). Ten full steps, then two seats fork at step 3 keeping
the third seat's move: their branch cannot pass one step and the log stands. Two seats end a match at step 3 under
seven steps all three built: the ending is void. They end it at the top step while the third seat is missing: the
match ends; that seat's move then arrives and counts, and the match stays ended when it plays the next turn alone,
when one or both of the others build on it, and comes back only when all three have played on. Two seats ending at
step 5 or step 6, where the third played 5 and not 6, give the same log; at step 4 the ending is void. An ending put
below a step two seats completed, by the seat that was missing there and one other, gives the log the other pair's
ending gives. With four seats and two complete endings, the lower one stops the match unless every seat played on
above it, and then the higher one does. A give-up and an ending at one index give the same log in every order: the
give-up counts and the match ends. What an ending hands the rules, four seats, two devices holding different parts of
the open step and the end moves (200 splits): the same once the records are given again, a late answer included once
it arrives. One seat alone ends: nothing changes. After the amendment (an end move names no seats), every ending case
was run again both ways, with names and without: the results were the same in every case.  
**Rationale:** the games chosen (PL015) are rounds of answers given at the same moment, not turns in a ring. Reading
such a round as one step takes away the forks that crossing makes, instead of a rule for how three or more seats
order themselves. What is left is the fork PL011 already settles, so no rule for more seats is added. A seat that
does not answer ends the match instead of being left behind, the simple case kept and the hard one not entered.  
**Alternatives rejected:** keeping one move per index and extending PL011 to more seats (every crossing is a fork, and
some seats together can order themselves against another); a fixed order of seats inside a round (it waits on the
slowest seat in turn, and the last seat sees the others' commitments first); going on without a seat. In the model,
two seats going on without a third from step 3 of ten and building twenty steps rewind the log to their branch. A rule
that a step every seat has built on is final stops that, but by itself still let the two rewind the third seat's last
step once it stopped answering, and a fix for that adds a case for every seat's latest move. Two completions of one
step (with the seat and without) add a further rule. Ending the match needs none of them. An ending that competes at
its index (it stands over a step not built on by a seat it does not wait for): once the missing seat's late move
arrives, the seats that ended choose, knowing that move, whether the match comes back. End moves that name the seats
an ending waits for: two seats' names had to agree, so differing names left no ending; and any limit on how many end
moves a seat may hold at an index let a seat push out its own end move, and take the ending back, after seeing a late
move. Without names a seat has one end move per index and step before, the same on all its devices, and the count of two
gives the same power.

## PL015 — The first games for more than two: Echo, then Ghost Line, then Harbours

**Date:** 2026-12-22  
**Status:** Accepted (Hongwei, 2026-12-22; the games and their order are Hongwei's choice); amended 2026-12-22:
Echo's true option is sealed with the guesses, in one exchange (Hongwei, 2026-12-22); amended 2026-12-23: in Echo, a
seat that gives up is not among the winners (Hongwei, 2026-12-23)  
**Decision:** Three games, in this order. The names are working names: each is checked before anything a user sees
carries it. Each game's rules live in `pp-cpp-play` as versioned rules (PL006), as four in a row's do, not in the
contract.

- **Echo, first.** A round:
  - a setter writes one to three topics, in their own words;
  - the next seat, the picker, takes one of them or writes their own, and in one move puts up three to seven
    different options, open;
  - then every seat seals at once, in one step: the picker the true option, the other seats a guess among the
    options; to the picker, writing the options and marking the true one can be one action in the app;
  - the guesses and the picker's true option are revealed together, and the rules score: the picker scores when
    some but not all guess right, the setter when the round used one of the setter's topics and the picker
    scored.

  The picker becomes the next round's setter. An ending scores the open round from the moves held for it: a guesser with
  no reveal counts as wrong, so a guesser gains nothing by holding back its reveal once it has seen the others'; with no
  reveal of the picker, every guess that was revealed counts as right and the picker scores nothing, so a picker gains
  nothing by holding back once it has seen the guesses. Giving up ends the match, scored as an ending, and the seat that
  gave up is not among the winners: of the other seats, those with the most points win, and it is not a draw. So a seat
  in the lead cannot end the match alone to win it, a seat behind the leaders that quits leaves the others' result as it
  stands then (when is its choice, as when to end is the choice of the seats that end), and a double (PL016), being a
  give-up, never wins; a reveal the seat holds back counts as any missing one does. A seat left alone when the others
  are gone closes the match by giving up and does not win it: with three seats and both guessers missing, the picker
  alone cannot end the match (an ending needs two), and giving up is its way out. What it needs from the kit: more than
  two seats (PL014) and one sealed number per seat. It needs no chance in play and no matching of text.
- **Where the options come from.** The picker writes them, or a model on the picker's device suggests them. The
  rules read the options as a payload and not where they came from; no device needs a model to check a move.
- **Ghost Line, second,** on Echo's round: it adds a second sealed step to a round (a vote) and a host role. Its
  machine-written line is the host's sealed payload, like any other. Designed when it is next.
- **Harbours, third:** it adds chance in play, so it waits for the open chance points to be decided (README § Open
  before the format freezes). Designed then.

**Rationale:** why play exists is the README's. Of the three, Echo asks least of the kit, and the other two are built
on what it proves.  
**Alternatives rejected:** none weighed in the kit; the three and their order are Hongwei's choice, from a shortlist.
For Echo's round, the picker's true option sealed in the move that puts up the options (the text first accepted): it
needs a commitment that carries open bytes and an exchange whose commitments come in two steps. Sealed with the
guesses, the truth is still fixed and hidden before any guess is seen: no commitment's content is seen before every
seat has committed. What changes is the picker's second commitment. In the simple shape the picker is in the exchange,
so a second commitment after seeing the guesses is a double (PL016) as a guesser's is: the match ends as the picker's
give-up, scored as an ending with no reveal of the picker, so every revealed guess counts as right and the picker
scores nothing. In the text first accepted, a second options' move after seeing the guesses is a second move at an
index the guesses already built on, a fork the guesses' branch wins (PL011). The picker gains nothing in either
shape. For a give-up in Echo, scoring it as an ending with the seat that gave up ranked among the others (the text
accepted first): a seat in the lead could end the match alone at any time and win it, while an ending needs two seats.
Ranking only the others with all of them level a draw: a seat behind two level leaders could quit and turn its loss
into a draw. A game with chance in play that scores a give-up on points can take Echo's line: it takes away the
doubler's own gain, which PL016 leaves to the rules; with three or more seats the doubler's chosen roll still stands in
the state the others are ranked on, so which of the others wins is that game's to weigh.

## PL016 — Two commitments of one seat for one step end the match as its give-up

**Date:** 2026-12-22  
**Status:** Accepted (Hongwei, 2026-12-22; closes the first case of README § Open before the format freezes: for sealed
choices always, for chance wherever giving up loses; a game with chance in play that scores a give-up on points is left
to its rules, below); amended by PL019: every seat that doubled in one step is named  
**Decision:** A seat that holds two different commitments at one index, both naming the log's step before it and both
fitting there, has given up. The two moves are the whole proof: no other move, seed or clock is read. A double ends the
match, scored as that seat's give-up (PL012's function, handed what an ending is handed; when the rules say nothing, the
outcome names the seat). It ends the match in every game: whether a game that plays on after a give-up may also play on
after a double, and what then happens to chance already revealed, is decided with that function when a game needs it
(PL012).

- **Where the log stops.** The give-up counts at the exchange's reveal index. The log stops after the step of reveals if
  the moves held complete it; otherwise after the step of commitments if one is complete; otherwise after the step
  before them.
- **What the rules are handed.** As for an ending (PL014), leaving out the moves of every seat that holds two
  commitments at that index. With the step of reveals open, each of them is scored as not revealing, so a seat that
  doubles after another did is not scored on its changed choice; with it complete, nothing is handed and the state
  already holds every reveal in it, a doubler's included. With the step of reveals open, the others' reveals held for it
  are handed over whichever of the two steps of commitments they name: the others' commitments are the same bytes in
  both, so a seat that revealed is scored on its reveal. With the step of commitments open, the others' commitments held
  for it.
- **When it stands.** As an ending does: it stands unless every seat has moved above the step of reveals. A proof that
  arrives after every seat played on changes nothing, so it cannot undo a round the match went on from.
- **An outcome already reached stays.** If the log had ended the match where it stops, that outcome is kept: a seat
  cannot turn a result into its give-up. Otherwise the seat gets what giving up there would give it, and no more.
- **Order.** Of a double and an ending at the same reveal index, the double is taken; otherwise the lowest index stops
  the match, as between endings. Of seats doubling in one step, every one is named as given up and the rules are not
  asked (PL019: the scoring above is for one seat's double), and none of them is handed over.
- **The kit's own duties.** A device makes no second sealed commitment after the same step; one after another step is a
  new commitment (its branch lost), not a second. It makes none either when it holds its seat's commitment for that
  step, from any device: another device's, or its own given back after a restore of older kept bytes. It stores its kept
  bytes, the sealed choice among them, before the carrier gets the commitment, as the kit already does. A device commits
  for chance by itself only on its seat's seed, the one the seat started the match with (the inviter's start commitment,
  or the acceptance the start names); a device on another seed does not commit, and waits.
- **It leans on the carrier** naming who gave a move and refusing a move given under another seat's name, so that one
  seat cannot make another's double; that is the carriage point still open (§ Read with the app's group conversations in
  the README).
- **What it leaves to the rules.** A sealed choice is revealed only by the device that made it, so a doubler's changed
  choice never reaches a complete step of reveals: the others' devices that revealed are stuck on the first step. A
  chance secret is revealed by any device, so with a second device of the other person holding only the second step, a
  doubler's chosen roll can complete the step of reveals and be in the state its give-up is scored on. Where giving up
  loses, it loses. A game with chance in play whose rules score a give-up on the points so far must not let the seat
  that gave up gain from the exchange it doubled in; that is settled with the first such game (Harbours waits for the
  open chance points already). Where the log stops does not close it: stopping before the reveals whenever a doubler's
  commitment is in the step opens the opposite gain (roll honestly, see a bad roll, double, and the roll is gone).

**What it costs:** an honest person whose two devices seal different choices for the same step, before either has heard
of the other, ends the match as their give-up; in a game where giving up loses, they lose it. The duties leave only that
case. After a change of the account's key, a device on the new seed is stuck in a match with chance; the person goes on
from a device on the old seed, or gives up. Chance commitments of one seed are the same bytes on every device (PL010),
so an honest person doubles on chance only across seeds, which the duty on the seed prevents.  
**Tested:** in the kit's prototype (`pp-cpp-play`, `tests/double_test.cpp`), two and three seats, high card and every
seat rolling at once: a double after the others' reveals ends the match as the seat's give-up, on whichever of the two
steps the log took; the others' reveals are handed over from either step; a double while the step of commitments is open
ends the match before that step; devices given the records in every order agree; a double after an honest round stands
until every seat plays on, then is void, and before that gives exactly what giving up would (a loss, or the points so
far); two seats doubling name the lower seat (PL019: both are named now); a commitment given under another seat's name
is refused and proves nothing; a double and an ending at one index give the double; a device on another seed does not
commit for chance; two devices of one person sealing different choices end the match as its give-up; a second seat that
doubles after another, sealing a changed choice on a device that never heard its first and revealing it there, is not
scored on it, whichever step the log took (and a hand-over that left it in fails that test); a device given its seat's
commitment for the step makes none; in a chance game, a doubler that picks its second secret from the other's reveal,
with the other person's second device revealing on its step, has its chosen roll in the state: it loses where giving up
loses, and wins on points where the rules score a give-up on points.  
**Rationale:** with a stall, a seat that has seen the others' reveals commits again; when the second step of commitments
has the lower hash the log goes over to it and the devices that revealed are stuck, since a device reveals only on the
step it first revealed on and a sealed choice only on the device that made it. The others could then only end the match,
and an ending on that branch holds none of their reveals, so any seat could void a round after seeing how it came out
(in Echo a guesser or the picker). With a second device of every other person, the seat could set a chance outcome. The
double is what every such case leaves behind, so reading it as the seat's give-up closes them, and the match ends rather
than the kit entering the case: for sealed choices always, and for chance wherever giving up loses. What the double does
not take away, a chosen roll in a game that scores a give-up on points, is the rules' to weigh.  
**Alternatives rejected:** a rule for chance alone (the README's first reading): it leaves a sealed second commitment
its stall, and a voided round. Counting the moves held in an incomplete step in PL011's weighing: by changes of seat an
honest reveal after the step's last seat adds nothing, and counted per seat the seat that doubled reveals alone on its
own step and weighs the same, so the lower hash decides again. Taking the move a commitment follows as an input of the
secret: it only turns the case into a choice among answered outcomes, as in the second case.

## PL017 — What the kit needs from its carrier, each with the case that breaks it

**Date:** 2026-12-24  
**Status:** Accepted (Hongwei, 2026-12-24); amended 2026-12-24: a match can always end (below; Hongwei, 2026-12-24)  
**Decision:** PL004's carrier is held to seven requirements, said in the kit's words (a record, a person, a device, a
match) and naming no way of meeting them; how a conversation meets them is the carrier's design. Each comes with the
case that shows it broken, which a test carrier built to break it can play against the kit.

- **Who may lie.** Anything between the sending device and a receiving device, or holding a copy for later, may lie in
  every way it is not made to prove: name any sender, drop, delay, reorder, repeat, give old records again, give some
  of a match's records and say that is all. That includes other players and their devices, members of the
  conversation who are not seats, every machine that passes or holds a copy, and the person's own other devices in all
  but one way: what a device of the person makes is the person's. For C1 all of a person's devices are one sender (two
  of them making different commitments is PL016's double, which the kit judges); as passers of copies they may drop,
  delay, repeat and reorder like anyone. Only the sending person's devices, each speaking for the person, and the
  receiving device, for itself, are trusted. The kit copes with order, repeats and old
  records itself. Who sent a record it cannot check: C1 is the one requirement whose failure changes a result.
  Dropping and withholding (C2, C3, C5) delay a match, and can lead the seats that still hear each other to end it
  without the one they do not hear (PL014); they cannot make a record say what its sender did not.
- **C1 — Who sent a record, and nobody else can say so.** For every record it gives a match, the carrier names the
  person who first sent it, and the receiving device can tell that for itself, from what only the sender could have
  made, whoever gave it the copy. A record it cannot tell this for is not given to the match. One person has one id on
  every device of theirs (PL010), and C1 asks no proof of which of them made a record. *Broken when* anyone else can get
  a record given as the person's: a copy of seat A's commitment with another choice, given to B's device as from A,
  makes two commitments of A at one index, A's give-up (PL016), and A loses a match it played honestly. The same lie
  gives a seat an end move it never made (PL014) or fills its held moves at an index.
- **C2 — Every device of every seat, the sender's own included.** Seats are the invitation's, not the conversation's
  membership: a seat's records are not dropped because the person's membership changed after they sent them; members
  who are not seats may receive them, and the kit ignores what they send. The carrier owes nothing to a person the
  conversation no longer has: the conversation's rule about who receives comes before the kit's wish. The kit does not
  need records to reach a member who was removed or left; their step stays incomplete, and the match goes on or ends
  without them (PL014). *Broken when* a person's other device does
  not get the person's own records: device 2 never hears device 1's commitment and commits with its own kept choice;
  if the two differ, the person has doubled and given up (PL016). PL016's duty "none when the seat's commitment for the
  step is held from any device" works only if the device can hold it.
- **C3 — A record refused for now comes again.** The carrier gives back every record of a match it holds when the
  match asks, in any order, repeats allowed; a record refused once (more than 64 past the log, its step below not yet
  held, or under the held-moves candidate refused before the move built on it) comes again after anything new arrives
  for the match, within a bounded time counted while the device is awake and the match open on it. *Broken when* it
  never comes again: a device back after a while gets move 70 before moves 6 to 69, refuses 70 as too far ahead, takes
  the rest and never sees 70 again; its log stops at 69 while the others play on, and two honest players' devices
  disagree for good on where the match is.
- **C4 — A record handed over is not lost.** Once the carrier takes a record, it delivers it and gives it back on this
  device too, through a restart. The carrier answers whether it took the record; one it did not take stays in the
  match's outbox, as one a failed store leaves (a change to the kit's port, below). *Broken when* a taken record is
  lost: a device commits, the carrier takes it, the next exchange stores kept bytes without it in the outbox, and the
  app closes before the record left; the kept bytes say the move was made, so the device never makes it again and the
  others never see it. The seat's step stays incomplete and the others can only end the match without it.
- **C5 — As long as the match, for a device that comes late.** A match's records can be had by any device of a seat for
  as long as any seat's device keeps the match, however old they are: C5 has no time limit, so a copy kept for a set
  time cannot be the only one. A device that comes later (a new device, one restored from nothing, one back after days)
  gets all of them, each with its sender as C1 says; never a state, since the kit rebuilds and checks every move.
  *Broken when* a record of a live match can no longer be had: a seat's only device is away 40 days and the carrier has
  forgotten records older than 30; the device asks, gets only recent ones with no step below them, and can never rebuild
  the log the others hold.
- **C6 — Records unread.** The carrier never reads a record: no seat, no turn, no state; whatever wakes a device decides
  without reading it. A record is at most 4096 bytes of its own; what the carrier adds to carry it is not counted. No
  order, no exactly-once, no acknowledgement, no clock, no presence, no membership read, and no turn order where those
  who carry can see it. *Broken when* the carrier acts on what a record says: it drops a seat's second commitment at an
  index as a repeat, so a device that got both names the double and ends the match while one that got one plays on.
- **C7 — A bound one sender cannot pass.** In one match the carrier takes and keeps at most 4096 different records from
  one person, counted without reading them: by the match a record is sent under (its id travels beside the record, given
  by the kit, never read from it), its sender, and its bytes. Its answer to a record it does not take tells "never"
  (past the bound) from "not now" (a store full or locked), and a holder of copies keeps no more past it. The number is
  8 records an index, the most the kit holds from one seat at an index (4 moves and 4 end moves), over a match of at
  most 512 indices (a new kit limit, below). An honest seat sends about one move per index, a move made again being the
  same bytes: four in a row's longest match is about 45 indices, Echo's at 64 rounds of four steps about 260, and three
  devices of one person each playing a whole match apart make at most 1536. At 4096 bytes a record, one sender's records
  in one match are at most 16 MiB. C7 bounds what a device keeps; it does not promise agreement past the bound (below).
  *Broken when* there is no such bound: C5 and C6 together make every device of the match, and everyone holding copies,
  keep whatever one seat sends for as long as the match, and the kit's own limits (64 past the log, 4096 bytes a record)
  bound what a device's kit holds, not what a carrier that may not read must keep. A seat that sends a new record every
  second, each an end move or a move far ahead, fills the other players' devices until they can take nothing more, in
  this match or any other.
- **Past the bound.** A device that is told "never" for a record of its own takes it out of the outbox, makes nothing
  more in that match, and waits; the others end the match without the seat (PL014). An honest device never gets there. A
  device whose carrier tells it that another seat has passed the bound makes the moves its seat still owes at the step
  open at its log's head, then waits, as it would for any seat it does not hear; the carrier's word is for the app to
  show the person why the match waits. It makes no end move by itself: an end move the kit made on a signal could be
  completed by the flooding seat, at an index that seat picked by when it flooded, and the match would end where one
  seat chose. Ending stays the person's act under PL014, on any device, two seats together at their own head.
  - *The case.* Seats H, B and C, one step each. H sends B's devices more than 4096 records and C fewer, so B's device
    refuses H's move at index j: its log stops at step j−1, it makes its move at j if the turn names it, and waits. C's
    and H's devices hold every move at j and play on; when B's seat makes no move above j, C and H can end the match at
    their head (PL014), and there B is the seat with no move held.
  - *What each device ends with.* B's device: the match waits at step j−1, showing why, until B's person ends it there
    with another seat or the match ends without it. C's and H's devices: the ending at their head, B named as the seat
    that stopped. B's other device: as C's if its own carrier held H's move at j, and then the person can play on from
    it, so B does not stop; as B's if not. No end move of B's seat lies at j for H to complete.
  - *What is not promised.* In a match a flooding seat wrecked, devices may show different outcomes, and other devices
    may show an honest seat as the one that stopped. No device is filled (C7). A join rule that let the others end at
    the flooded seat's index was tried and dropped: from any other device a flooded seat and a seat that ends early to
    escape a result look the same (moves at one index, nothing above), so the same rule would
    let any one seat choose where a match ends, which PL014 gives only to two seats together. This holds only while
    nothing of value rides on a result: agreement past the bound is decided before rankings, or anything else of
    value, depend on results (README § Open before the format freezes).
- **After days offline,** a seat's device resumes from its kept bytes and exchanges before the person moves (as the
  kit already asks): it sends what its outbox holds (C4), gets every record however old (C5), each with its sender
  (C1), and gets again what it refused as too far ahead (C3). It may find the match ended without it (an ending stands
  unless every seat moved above it, PL014), an exchange closed without its reveal (scored as not revealing), or the
  match open at its turn; its own moves the others did not have in time are forks the log settles (PL011). The carrier
  needs nothing for this beyond C1 to C5: no clock and no notion of being away.
- **The kit's side.** The port's `send` answers whether the carrier took the record: "not now" is treated as a failed
  store is (nothing more is sent, the outbox stays for the next exchange, and the error says so), "never" as above. A
  match is at most 512 indices long, a format limit set before the format freezes (a move at a later index is refused,
  and the kit's tests play each game's longest match under it); a later format version raises it if a game needs more. A
  device makes no more than 4096 records in one match. The port says which seats passed the bound in a match, and the
  kit makes the owed moves above and waits. The kit gains test carriers that each break one requirement and show the
  case above, and the matches that agree with a carrier meeting all seven; a carrier built elsewhere can run the same
  set against itself.
- **Amendment (2026-12-24, accepted): a match can always end.** Found in review of the kit's side. The count above took
  only the turn's steps, but a draw offer and an acceptance that does not complete the draw take an index each, outside
  the turn. A seat offering before every step filled all 512 indices of a 64-round Echo match of three seats one step
  before its end: nobody could play, give up or end it, so a losing seat could void the result alone. This amendment
  corrects two places above and keeps the rest. In C7, Echo's "about 260" is the turn's steps only (257). In the kit's
  side, "each game's longest match" is played under the turn's limit below. The 512 indices and C7's 4096 stand.
  - *The invariant.* A move that ends a match (a give-up, an acceptance that completes a draw, an end move) is never
    refused for want of an index, on any branch a device settles. *Broken when* the moves that do not end a match can
    fill every index, as in the case above.
  - *What takes an index.* Each step of the turn, the start included; a draw offer; an acceptance; a give-up. An end
    move takes none of its own: it stands at the step open at the head (PL014). A seat's two commitments take none
    either: its give-up stands at the reveal index (PL016).
  - *The turn.* At most 376 steps of the turn in a match, the start included. A match whose turn has had that many
    ends there, scored by the rules as an ending with no step open (PL014). Every game's rules end a match before that
    (four in a row in 43, Echo at 64 rounds in 257), and the kit's tests play each game's longest match under it. A
    seat cannot add a step of the turn: what the turn asks is the rules'.
  - *Outside the turn.* Each seat has 16 indices outside the turn in a match. A draw offer takes one for itself and one
    for each acceptance it can draw that does not complete the draw (players − 1 in all), counted against the seat that
    offers. That count holds because an acceptance is of the offer that stands, made once per seat for it, and never by
    the seat that offered, as the kit's rule for accepting already says: at most players − 2 acceptances come before the
    one that completes it. An offer past the 16 is refused; an acceptance never is. So two seats may offer 16 times
    each, three seats 8, eight seats 2, and one seat cannot spend another's.
  - *Giving up.* Each seat has one more index, for its giving up. Today a give-up ends the match (PL012's default). A
    game that plays on after a give-up (PL012's later function) gives each seat's give-up that index, and owes ending
    the match when one seat is left.
  - *The count.* 376 + 8 × 16 + 8 = 512: with eight seats, every index outside the turn spent and every seat's give-up
    but the last played on, the last ending still has an index below 512. With fewer seats, more is left. Eight is the
    most seats a match has: the format's limit on the players' list (2 to 8, the kit's FORMAT.md § Limits), stated here
    because the count rests on it. An invitation naming more is not made, and one received is refused, so no match of
    more exists; a later format version that raises it lowers the turn's limit with it.
  - *Counted on the log, as settled.* The counts are of the steps on the branch a device settles, so a fork counts on
    each branch apart: offers on a branch that loses spend nothing on the one that stands. Two devices of one person
    offering at the same place make the same record, counted once. An acceptance is never counted against the seat
    that accepts, so no seat is left unable to accept.
  - *A barred device's log.* A device told "never" (C7) takes the records not taken out of the match and settles
    again from the start. Its log is then the one a device that never held those records settles to, which is what
    the other devices can hold. A carrier answers "taken" for a record it already keeps, past the bound too, so a
    device never drops a record the others hold.
  - *The case, met.* Three seats, 64 rounds of Echo, one seat offering before every step and another accepting each
    offer: the offering seat's offers stop after 8, and the match ends where its rules say, 257 steps of the turn and
    16 indices outside it, 273 in all.

**Rationale:** PL004 asked little of the carrier so that a list in memory could be one; PL014 and PL016 then made who
sent a record decide a result (two end moves from two seats; two commitments of one seat), and the held-moves candidate
(README § Open before the format freezes) needs a refused record to come again. Stating each requirement with the case
that breaks it gives the carrier's design something to test against, and keeps the kit's words out of the carrier's
mechanism and the carrier's out of the kit. C7 is what lets C5 and C6 stand together: a carrier that may not read and
must keep for a match's life needs a number it can count by itself, and only the kit's rules know what an honest seat
sends. Agreement past the bound would take every device carrying on, inside its own records, the other seats' records
its log rests on (a double, an end move, a move built on), and a port to check a copy's sender: up to twice the traffic
and a new port, against a seat that has already shown itself. It is left for when results are worth more than that
(README § Open). The bounded time of C3 is counted while the device is awake and the match open, because a sleeping
device settles nothing either way.  
**Left to the carrier's design:** how a receiving device tells who sent a copy someone else held (one leaning: a
signature per record that travels with every copy), and what it does with a copy it cannot tell this for; the bound of
C3; who keeps a match's records for a seat with no device left (so far: each account keeps its own); how many matches
one person may start in a conversation, which C7 does not bound: that needs a bound on what one member may send in a
conversation, which the conversation does not have today, and phase 2's carrier design owes it.  
**Alternatives rejected:** the kit signing its own records (PL005: the conversation already authenticates a sender,
and signing again adds key handling to the kit for a proof nobody uses while rankings are out); a carrier that promises
order (PL004); requirements stated as a carrier's mechanism (they would tie the kit to one carrier, and a list in memory
could not meet them).

## PL018 — A device holds every record up to the carrier's bound; the log is settled with its endings

**Date:** 2026-12-24 (rewritten 2026-12-28)  
**Status:** Accepted (Hongwei, 2026-12-28; amends PL011: the change of seat into a step counts with it; PL014: an
ending in the pick, and how its void is read; PL016: the same for a double; PL017: C3's case and C7's reason);
corrected by PL019 in two places: acceptances after the start, and how a step a reveal names is formed  
**Decision:** A device holds every record of a match its carrier gives it, up to PL017 C7's bound, and pushes none out.
The log is settled from everything held, endings included: a step whose settled branch holds a standing ending or double
gives way only to a step on whose settled branch every seat has a move, and an ending's void is read on its step's
settled branch, not on any branch held.

- **What a device holds.** Every move, end move and acceptance of the match the carrier gives it, whatever its index,
  the log, or how many the seat has at that index, up to 4096 records of one person in one match (C7). The kit's own
  limits on what it holds go: 4 moves and 4 end moves of a seat at one index, 4 acceptances of a seat, and 64 indices
  past the log. An end move is held whatever the log is, and judged where it is used, as it is now. What a device holds
  is then the records it was given, in whatever order they came; two devices given the same records (C2, C5) hold the
  same, and the log, which depends only on what is held, is the same on both.
- **What another seat rests on is never pushed out.** Nothing held is pushed out, so a move another seat answered,
  directly or after further moves of the same seat, and a step an ending rests on, stay held whatever else arrives.
  *Broken when* holding is limited at an index and ranked: a seat that sends lower hashes at an index pushes out its
  move that another seat answered after the seat's own next move (a draw offer); and two seats together, one sending
  moves at the index and the other naming each of them from the index above, out of turn, make every one look answered,
  so the hash pushes out the move the third seat answered. A rank read from the records alone cannot tell a colluding
  seat's move from an answer: telling them apart takes the position, which depends on the indices below.
- **The bound, kind by kind.** Each index is below 512 (PL017); a move at a later one is refused for good. Of one
  person, at most 4096 records in a match, whatever their kinds and indices: a seat may send moves and end moves at any
  index below 512, ahead of the log or on any branch, until it has sent 4096, and nothing it sends pushes out anything
  held. Past 4096 the carrier answers "never" (C7). A device given more than that by a carrier that breaks C7 refuses
  the rest, and only there does what it holds depend on the order they came in. An acceptance is held whenever it
  comes, like any record of its person (PL019).
- **A step's weight counts the change of seat into it** (amends PL011). PL011 weighs a move by the changes of seat
  along the branch that starts with it; a step now also counts the change from the step it names to it. The weight a
  branch gives the fork below it then counts the same changes the pick above that fork counts, so the log never goes up
  a branch through a step its weight did not count. *Broken when* it does not: at one index a seat's give-up on another
  seat's move counts a change and that seat's own draw offer does not, but they weigh the same there, so the lower hash
  can put the offer on the log over the give-up that weighed the branch below. A seat's own moves still add no change of
  seat, and in a match of two the change into each move is the same at every fork of one seat's moves; where the turn
  seat's answer and the other seat's own offer compete, the answer counts its change and stands.
- **The settled branch.** Above a step, the log is settled the way it is at the top: at each index the same pick among
  the steps naming the one below, endings included, until the lowest standing ending stops it. That continuation is the
  step's settled branch. What a device settles is a function of everything it holds; how it keeps that up to date as
  records arrive is the kit's.
- **An ending's void is read on the settled branch** (amends how the kit read PL014). "Every seat still in the match has
  moved above the log's step at k" asks for a move of every seat on the settled branch of the ending's step, strictly
  above the log's step at k, as PL014's "the log's step" says. *Broken when* read on any branch held above k: the seats
  that ended play on above k on branches of their own, one seat's move on a branch nobody built on voids the ending,
  and the log comes back on a branch that seat never moved on. A double (PL016) stands
  and is voided the same way, with its step of reveals for the ending's step.
- **An ending in the pick.** A candidate at a fork is ended when its settled branch holds a standing ending or double.
  At a fork with an ended candidate, the candidates not ended on whose settled branch, the candidate included, every
  seat has a move stand first, by weight and then hash; when there is none, the ended candidates do, by weight and then
  hash. At a fork with no ended candidate, PL011 picks as it is. The weight compared is PL011's (any branch).
  End moves still add no weight and are not weighed: an ending decides only whether the candidate ended is passed over,
  and only a branch every seat played on passes over it. Every device that holds the same records reads the same end
  moves, so the pick is the same whatever the order.
  - *The case.* Seat A plays at an index; seats B and C end the match on that step. A sends another move at that index
    with a lower hash. The step with the ending stands.
  - *Through a seat's own move.* A plays, then offers a draw on its own move, and B and C end the match on the offer.
    A sends another move at the first index with a lower hash. The ending is on the first move's settled branch, so that
    move stands: A alone cannot step from under an ending by forking below it.
  - *What it costs.* A plays; C, whose turn it is next, answers. A sends another move at that index and A and B end the
    match on it. The branch C answered lacks B, so the ending stands over C's answer, which the log drops. That is
    PL014's limit read across a fork: two seats together drop steps above an index that only the others made. When B
    too has played on the branch C answered, every seat is on it and it stands; the ending is not on the log.
  - *An ending completed on a heavier branch.* Above the ending's step the log forks: one branch every seat moved on,
    another, heavier, that one seat did not. The ending stands, on the heavier branch. One seat's end move then
    completes an ending on the heavier branch: that branch is ended, the other has every seat on it, and the log comes
    back on it, where the first ending is void. One seat's record brought the match back, but only onto a branch every
    seat had played on above the ending, which is PL014's void.
  - *Taking an ending back.* An end move cannot be withdrawn, and one seat cannot stop an ending from standing: it takes
    end moves of two seats, and an ended candidate gives way only to a branch every seat moved on.
- **Steps of several moves.** A step of several is formed from each seat's lowest-hash move that fits there, and from
  the moves a reveal at the next index lists (PL019: a reveal lists the moves of the step it names, and the step is
  formed from exactly those). A seat has more than one fitting move for such a step only by doubling, so this forms the
  steps every round of reveals can rest on and bounds the work of forming steps by the records held, whatever a seat
  sends; every device holds the same moves, so it forms the same steps. A seat's second commitment
  for a step of commitments is its give-up (PL016), whichever of its commitments are formed. A state whose turn is open
  and names more than one seat ends the match drawn there, as a start the rules refuse does: no game has such a turn
  (none does today) until a decision says what several open moves of one seat in one step mean.
- **PL017 read with this.** Nothing in the kit is refused for now any more, so C3's case (a record too far past the log,
  never given again) no longer arises in this kit; C3 stays as the carrier's duty, for any kit that refuses for now.
  C7's 4096 stands; it is now the whole of what one person can make a device hold in a match, against an honest seat's
  need of about one record per index (three devices of one person playing a whole match apart make at most 1536). The
  most a device holds of one match is unchanged: 4096 records of each seat.
- **The kit's side.** The holding limits above leave docs/FORMAT.md § Limits, and their tests change with them. The
  cases above become tests, and the match fuzz targets gain a match of three seats with endings, gives-up, offers,
  acceptances and sealed rounds, on several devices of a person, before the kit releases this. Settling from the start
  on every record makes a flood cost the square of its size, so the kit keeps its tree of steps between records and
  updates the new record's path, keeps each person's count, and tests a full-size flood at eight seats.

**What changes in a match of two seats:** one pick. At an index where a seat's move on its own move (a draw offer, a
give-up) and the other seat's answer compete, PL011 weighs them the same and the lower hash stands; now the answer
counts its change of seat and stands. The move that loses is made again at the next index, on the answer, if it still
fits there, as PL011 says of a device that steps back. A give-up fits at any index, so it is not lost: the seat gives
up one index later, with the same outcome. A draw offer is made again the same way and stands on the answer. The kit's
tests show both, in every order of arrival. Nothing else changes: an ending needs both seats and its void asks for
both, as now; at a fork of one seat's moves the change into each is the same, so the window of PL011 is as it is; four
in a row's and Echo's tests do not change.  
**Tested:** in the kit's prototype (not released). A fuzz target of three seats on five devices (two of one person, one
of another, two of the third), with endings, gives-up, offers, acceptances, doubles in sealed rounds, partial delivery
and restarts, checks that devices given the same records agree, that the log is the same settled from the start, and
that once an ending stands, records of one seat alone never leave the match with no outcome unless every seat has a
move on the new log from where it leaves the old one. The rule as first drafted here, PL011 without the change into a
step, and the void read on any branch, each broke it, the first within minutes; this one held for an hour with each
weight, PL011's and the settled branch's, and the two gave the same log on every input tried. The cases above run in
every order of arrival; the fuzz targets of two seats, of Echo and of four in a row held unchanged.  
**Rationale:** the kit held a few moves per seat at an index so that one sender could not make a device keep moves
without end. PL017 C7 now bounds that at the carrier, counted without reading, so the kit's smaller limit only made what
a device holds depend on the order records came in, and honest devices could disagree. A rank within the limit was
tried, "answered first, then the lowest hash", and broken twice (above). Holding everything needs no rank. With
everything held, an ending has to hold the branch it stands on, or one seat steps from under it by a move below or
beside it; reading its void on any branch let one seat's move bring the match back where the others never played. The
settled branch reads both where the log would go, which is what PL014 meant by the log's step.  
**Alternatives rejected:** the first 4 moves a device saw (order decides); the 4 lowest hashes (a seat pushes out its
own move after another seat answered it); answered first, then the lowest hash, with answers read directly or through
the seat's own moves (two seats together push out the third's answered move); counting an end move as a change of seat
(any seat could add weight out of turn, and two seats could outweigh a third's answer); an ending as a tie-break only,
read at the next index or on the step's settled branch (one seat's own later move, an answer on another branch, takes
the ending back); weighing only the turn's steps (an offer of the other seat no longer closes PL011's window in a match
of two); the 4 lowest-hash moves of each seat in a step of several (the steps formed grow as a power of the seats);
ending the passes of giving again after a set number (no proof that devices then agree).

## PL019 — A reveal lists the moves of the step it names; every acceptance is held; every seat that doubled is named

**Date:** 2026-12-28  
**Status:** Accepted (Hongwei, 2026-12-28; corrects PL018 in two places its kit review found: how a step a reveal
names is formed, and acceptances after the start; amends PL007: what a reveal carries; PL014: how the step under a
round of reveals is found; PL016: who is named when several seats double in one step)  
**Decision:** A reveal after index 0 lists the moves of the step it names, and a device forms that step from exactly
those moves: nothing is searched. Every acceptance is held, and a start counts only the ones it names. Every seat that
doubled in one step is named as given up.

- **What PL018 had wrong.** It says "each reveal names its seat's commitment". A reveal does not: it carries the hash
  of the step of commitments it follows, its secret and its sealed payload. A step's hash is taken over all the step's
  moves, so no one commitment can be checked against it alone, and a seat can send several reveals for one step, each
  opening another commitment of its own. A device then has to find which commitments, one of each seat, make the step
  the reveals name, and the tries are the product of what the seats opened: two seats that each open two thousand make
  four million.
- **The list.** A reveal after index 0 carries, after its payload, the hashes of the moves of the step it names: a count
  from 1 to 8, then that many move hashes in seat order (`pp-cpp-play` docs/FORMAT.md § Move gives the bytes). The list,
  hashed as a step is (PL014), has to give the step the reveal names; a list of one is a step of one seat, whose hash is
  the move's own. The reveal's own hash is taken over the reveal as it travels, the list included. A reveal after index
  0 with no list, with more than 8 hashes, or with a list that does not hash to the step it names is refused for good,
  from its bytes alone. So is a list on any other move, and on the reveal at index 0, which names no step.
- **The step a reveal names.** A device forms it from exactly the listed moves, one of each seat of the turn, once it
  holds each of them and the reveal, each fits after one and the same step, and the reveal opens its own seat's
  commitment among them; whichever of them comes last. One reveal is enough. A reveal that lists a step it cannot
  stand on forms nothing; it is held and counted like any record (PL018).
  A step of several is then formed from each seat's lowest-hash move that fits, and from the moves such a reveal lists,
  and from nothing else. Each held reveal forms at most one step, so the work is bounded by the records held, and it
  reads only held bytes, so devices given the same records form the same steps.
- **What it replaces.** The kit first searched for the step while at most one seat had opened several commitments, and
  with two or more such seats formed only the lowest-hash step. That bounded the work and had a cost found in review:
  in a match of three or more seats, two seats that each send a second commitment and a reveal for each of their two,
  at any later time, even after the match ended, take away the step the others revealed on and everything played on
  it. In the kit's test a match the third seat had won ended as a give-up instead. Echo (PL015), where every seat seals
  at once, is such a game. With the list the step the honest reveals name is formed whatever else arrives, so it stays;
  where every seat played on, the two seats' doubles are void, and where the round ended the match its outcome is kept
  (PL016 § When it stands, § An outcome already reached stays).
- **What changes in the format.** Only reveals after index 0. A commitment is what it was: it covers the match, the
  exchange, the seat, the secret and the sealed payload, and not the list, which gives a seat no choice, since it has to
  hash to the step the reveal already names. The format is proposed, not frozen (README § Open before the format
  freezes), so its labels stay at version 1. A release of the kit from before this decision refuses a reveal with a list
  whole, as bytes after its payload, and this one refuses a reveal after index 0 without one, so the two do not play a
  match together. Nor does a match pass from one to the other: the release that brings the list refuses the bytes the
  one before kept for a match, whatever the game, so every match is finished on the release it began on.
- **Every acceptance is held** (corrects PL018 § The bound, kind by kind). PL018 refused for good an acceptance that
  arrived after the start, other than the one the start names. With two starts held that name different acceptances of
  one seat, which acceptance a device refused depended on which start it was given first. Every acceptance its seat's
  person gives is held, before the start or after it, inside that person's 4096 records; a start counts only the
  acceptances it names, and waits for one it names that is not held yet.
- **Every seat that doubled is named** (amends PL016 § Order). PL016 named the lower of the seats doubling in one step.
  Then two seats doubling together chose, by who is lower, which one of them the outcome names, and the other stood
  beside the honest seats. With one seat doubling, PL016 holds as written: its give-up is the rules' to score (PL012).
  With several, the outcome names every one of them as given up and the rules are not asked, their function being for
  one seat's give-up. The same in a match of two seats: when both double, both are named.

**What it costs:** 1 byte and 32 per move of the named step on every reveal after index 0: 65 bytes for a step of two
moves, 257 for one of eight, so a sealed round at eight seats carries about 2 kB more. The list sits outside the
sealed payload and takes nothing from its room. A match begun before the release that brings the list is finished
there or abandoned, in every game, those with no sealed round included: a product moves all its devices to that
release together. A start that names an acceptance never given waits for it, as it did before; that is not new. A game
that scores a give-up on the points so far is not asked when several seats double in one step: the outcome is the
kit's, naming them, and whatever such a game wants for that case is decided with it (as PL016 leaves chance in play to
the first such game).  
**Tested:** in the kit at its pull request's head (not released). The case above, two seats of three each sending a
second commitment and a reveal for each, in all 24 orders of those four records, before and after the rest: the round's
step stays and both doubles are void; the match goes on, or keeps the third seat's win, whether that came after the next
round or from the doubled round itself. A reveal whose list hashes to the step it names but is not a step of the turn
forms nothing, and the match is as it was: lists out of seat order, with a seat twice, with a seat missing or outside
the turn, with a move of another index, a move that is not a commitment, or a commitment after another step. A step is
formed by a reveal that opens its seat's commitment in it, in each of 240 orders of its records, and a reveal that opens
nothing forms nothing. Random records of three seats on held steps, hostile lists among them, give the same match in ten
orders each, the reverse among them so that reveals come before what they list, and the same as settling from the start:
100,000 cases. A reviewer's probe of doubling seats gives the same: 400,000 cases of ten orders, none different. A flood
of eight seats in a sealed round, each reveal listing its seat's commitment and the others' first, hashes at most one
step of several per record held, in any order, with nothing searched: one seat sending 2,047 commitments makes 2,049 to
4,095 steps from 4,108 records, two seats 4,095 to 8,187 from 8,200, seven seats 14,325 to 28,647 from 28,660; the lower
counts, one step per reveal, are of the three orders run beside that of falling hash: the reveals first, the commitments
first, and last the one commitment every reveal lists. PL018's fuzz target of three seats on five devices gains a seat's
second commitment with a reveal that copies another seat's list, a reveal listing a step that is not there, and the
check that no other record takes away a step a reveal of the kit names: an hour on six workers, 974,848 runs, no
failure; the targets of two seats and of Echo ran 20 minutes each with none. A release before this one refuses a reveal
with a list as a record followed by bytes: a reveal's bytes were given to that release's decoder. Bytes that release
kept for a match are refused whole on resume, and this release resumes its own. Every acceptance a seat's person gives
is held, a start before the acceptance it names waits for it, devices given two starts that name different acceptances
agree in every order, and an acceptance counts in its person's 4096. Two seats doubling in one step are both named, in a
match of two and of three; with several, the rules are not asked.  
**Rationale:** the step a round of reveals rests on has to be formed on every device from what it holds, whatever a
seat sends beside it. A reveal named that step only by its hash, so a device had to rebuild it by trying, and any limit
on the tries is a place where enough sent records change what is formed, at any later time. Saying the step in full
costs a few hashes and leaves nothing to try: the step is formed, or its moves are not all held yet. An acceptance
that is held whenever it comes follows PL018's own rule, that what a device holds is what it was given, in any order.
Naming every seat that doubled leaves two seats nothing to choose by doubling together.  
**Alternatives rejected:** the search, limited to one seat with several opened commitments (above: two seats take a step
away later); a cap on the tries (what is formed then depends on how much was sent); the list inside the sealed payload
(it takes room from the choice, and the commitment covers the payload while the list holds the hash of the move that
carries the commitment, so neither could be made first); on each reveal the hash of its own seat's commitment alone (a
seat can still send several for one step, and the tries are a product again); new versions of the labels (nothing is
frozen yet, and an earlier release refuses the new reveal anyway); naming the lower seat, or scoring each doubling seat
by the rules in turn (the rules' function scores one give-up from one state, and the order of scoring would be one more
thing to agree on).
