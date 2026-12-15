# The first loop — decisions

Rationale for [README.md](README.md). An entry is **Accepted** when Hongwei agreed it, **Proposed** while it waits for
him. Decisions in other projects are cited with their project, since ids repeat.

## FL001 — One loop is finished before the work widens

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** The loop "a person runs a node, people talk through it, and one pays the other" is finished before work
that is not on it. What waits is listed in the README's § 6.  
**Rationale:** Every piece of the loop exists, and no person can go round it. Finishing it shows whether the aim holds
in practice, and what is hard, before more is built on guesses.  
**Alternatives rejected:** continuing on every front (each stays half-finished, and none is tried by a person).

## FL002 — The first payment: a friend pays the node's owner ahead, by a plain transfer

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** The friend who uses someone's node pays its owner for a registration period ahead of time, by a plain
ledger transfer in test tokens. The node states the price; zero keeps an invite enough.  
**Builds on:** [node-services](../node-services/DECISIONS.md) NS009 (the ledger token settles).  
**Rationale:** It is the smallest payment that is honest: money really moves, and the node really checks it. A period
paid ahead is a meaningful amount, paid rarely, which a ledger transfer handles. Paying per minute is too small and
too frequent for a block and its fee, and is what the bank is for.  
**Alternatives rejected:** metering through the bank first (the most complex and riskiest part of the work, before
any payment has been tried); settling usage receipts on the ledger each period (it needs the receipts and trust for a
period's credit, for no gain over paying ahead).

## FL003 — The ledger wallet app pays; the chat app shows what to pay

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** In this loop the chat app holds no ledger key. It shows the amount, the owner's ledger account and the
signed reference, as text and as a QR code. The ledger wallet app scans it and sends the transfer. A wallet inside the
chat app comes later.  
**Rationale:** A wallet in the chat app means ledger keys, their backup, fees and a ledger client in an app that has
none of them today. The wallet app has them. Two apps are clumsy, and that is accepted to prove the loop first.  
**Cost:** a person needs both apps to pay.

## FL004 — Order: the app's screens, the node's start, reachability, payment

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** The phases run in the order of [PHASES.md](PHASES.md): the app's screens, getting and starting a node,
reachability at home, payment, then the whole loop by two people. The first two run side by side; design for the later
two may start early.  
**Rationale:** The order a person meets the gaps in. The screens are the smallest piece and make half the loop real
for anyone who can already run a node. Payment comes last because it has nothing to charge for until people can
connect.

## FL005 — The payment reference is signed by the paying account, and each transfer counts once

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** The reference in a transfer names the payer's account, the node and the period, and carries the payer's
account signature over them. The node credits a transfer only with a valid reference for itself, and records each
transfer so that it counts once. The reference's bytes are a contract in this repository.  
**Rationale:** A transfer is public. Without the signature, anyone could point at another person's payment and claim
its credit. Naming the node stops one payment being shown to two nodes.  
**Alternatives rejected:** paying from a ledger key bound in the account's card (it needs the card binding and a
ledger key in the chat app, which FL003 leaves out for now); an unsigned reference (it can be lifted).

## FL006 — No refund, no metering and no privacy in the first loop

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** The first payment gives none of the three, and says so to the person paying. The loss from a node that
disappears is bounded by one period's price. The transfer is public and links the payer's ledger account to the
owner's.  
**Rationale:** Each of the three needs the bank ([bank](../bank/DECISIONS.md) BA009) and the ledger programs under
it. They are designed and wait for a use that needs them. Between friends, for a small amount in test tokens, the
plain transfer is enough, and its limits are better stated than hidden.

## FL007 — Done means two people who are not experts, on home networks, without a shell

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** The program ends when two people who are not experts complete all three steps on ordinary home networks
without a shell. Earlier phases show smaller things (PHASES).  
**Rationale:** The loop exists for people, not for operators. A loop that works only from a shell would repeat what the
tests already show.  
**Cost:** it makes the node's packaging, first run and reachability part of the loop, which is most of the work.

## FL008 — A home node becomes reachable without the person configuring a router

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** A node behind an ordinary home router becomes reachable by itself, and tells the owner plainly when it
cannot be reached. The way (the router's own port protocols, reach through a public node, or both) is a design by the
mesh's and pp-node's maintainers, with its own decision. A public node used for reach is a default, not a dependency.  
**Rationale:** Most homes are behind such a router. A loop that starts with "forward a port" loses nearly everyone at
the first step, and silently.
