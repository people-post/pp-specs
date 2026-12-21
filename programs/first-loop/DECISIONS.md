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
**Status:** Accepted (Hongwei, 2026-12-15); amended (Hongwei, 2026-12-16)  
**Decision:** In this loop the chat app holds no ledger key. It shows the amount, the owner's ledger account and the
signed reference, as text and as a QR code. The ledger wallet app scans it and sends the transfer. A wallet inside the
chat app comes later.  
**Rationale:** A wallet in the chat app means ledger keys, their backup, fees and a ledger client in an app that has
none of them today. The wallet app has them. Two apps are clumsy, and that is accepted to prove the loop first.  
**Cost:** a person needs both apps to pay.  
**Amended 2026-12-16 (Hongwei):** the wallet app runs on a desktop and has no camera and no QR reader. In this loop it
takes the payment request by paste, and the chat app shows the request as text with a copy button and no QR code: a
code that nothing can scan would mislead the person paying. Scanning, and the QR code with it, come when the wallet
can read an image. A request copied on a phone has to reach the desktop by the person's own means; that is part of
the cost above.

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
**Superseded in part by:** FL011, for the form of the reference. That each transfer counts once stays.  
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
**Amended by:** FL010 (who the first owner is).

## FL008 — A home node becomes reachable without the person configuring a router

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** A node behind an ordinary home router becomes reachable by itself, and tells the owner plainly when it
cannot be reached. The way (the router's own port protocols, reach through a public node, or both) is a design by the
mesh's and pp-node's maintainers, with its own decision. A public node used for reach is a default, not a dependency.  
**Design:** pp-cpp-mesh home-reach HR001–HR007 and pp-node home-node HN007–HN008 (accepted, Hongwei, 2026-12-15).  
**Rationale:** Most homes are behind such a router. A loop that starts with "forward a port" loses nearly everyone at
the first step, and silently.

## FL009 — In the first loop, messages go through the node; calls work as today

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** "They talk through it" means messages. A call between the owner and the friend works as it does today.
Making a call use their shared node is a later change of its own. The record of which relay carried a message stays in
the loop, because it is what shows a person that the node was used.  
**Amends:** the README's § 2 and § 4, which said messages and calls.  
**Rationale:** The designs for the first phases found that nothing chooses the shared node as a call's hop, and that a
call's state does not name the relay it used. Changing that is work on the call path, the code where a mistake costs
most, in two repositories. What the friend pays for is the registration and its mailbox, which is messages. Calls keep
working between the two either way.  
**Alternatives rejected:** calls through the node in this loop (the largest and riskiest piece, for a loop whose point
is to be finished).

## FL010 — The first owner has a home server: the container path first

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** In this loop the node is a container started from a home server's own screens. A ready image for a small
box is decided after the loop has been walked once.  
**Amends:** FL007. "Without a shell" holds. "A person who is not an expert" is, for this loop, one who has a home
server that runs containers.  
**Design:** pp-node home-node HN002.  
**Rationale:** Installing anything on a box with no screen takes a shell, so the only path for a person with no such
server is an operating-system image we would build for each release. Writing a new image to the box wipes the node's
identity, so that image would also need its own update channel, a signing key and automatic node updates, which this
program leaves out. A container has none of that: the server's "update" brings the new version and keeps the data.  
**Cost:** the first owners are fewer. Whether the box is the real barrier is one of the things walking the loop will
show.

## FL011 — The reference is a short id the node issued; the signed request stays off the ledger

**Date:** 2026-12-16  
**Status:** Accepted (Hongwei, 2026-12-16)  
**Decision:**
- **The price is the owner's signed offer** (node-relay NR011's record, its price above zero for the first time),
  with one new entry naming the ledger network and the account to pay. The owner's app signs it and hands it to the
  node. The node cannot change the price or where the money goes, and the friend's app checks both.
- **The quote.** The friend's app asks the node for a quote in a call signed by the friend's account. The node
  answers with a random reference it keeps for that account, the ledger account to pay, the amount and an end time.
- **The transfer carries only the reference.** The node credits the account it issued the reference to. Transfers
  for one reference add up, each counts once, and a late payment is still counted for 7 days.
- **Paying buys time, not entry.** A friend needs the owner's invite as today (NR008), and paid time as well when the
  node has a price. Paying as a way to get an invite stays with offers to anyone, later.

The bytes are the contract [Paying a relay](../../contracts/relay/PAYMENT.md).  
**Supersedes:** FL005's form of the reference (the payer's account and its signature inside the transfer). FL005's
aim stays: nobody can claim another person's payment.  
**Rationale:** Writing the contract showed two faults in FL005's form. An account's signature is several kilobytes,
far more than a payment reference should put on a ledger. And the ledger is public: a reference naming the account
would tell everyone which account pays which node. A reference the node issues over a signed call gives the same
guarantee, since it pays only for the account it was issued to, and the ledger learns nothing about that account.  
The price already had a signed home in the offer, so no new setting is needed, and a node that is broken into
cannot send friends' money elsewhere.  
**Cost:** one more call before paying, and the node keeps a small table of open quotes, bounded per account and in
all. An app from before this shows a plain failure when it registers with a priced node, so an owner who sets a price
shuts out friends who have not updated. A node is free until its owner sets a price.  
**Alternatives rejected:** FL005's form (above); a reference the app chooses and registers with the node afterwards
(the node would have to accept a claim on a payment already made, which is the lifting FL005 set out to prevent).

## FL012 — A payer is admitted when the payment is in a block; it is credited when final

**Date:** 2026-12-17  
**Status:** Accepted (Hongwei, 2026-12-17)  
**Decision:** The node admits a friend as soon as the payment is in a block of the ledger, until an hour after that
block's finality time. Credit stays as it was: once, when the payment is final, and never taken back. If the ledger
drops the block, the admission runs out and nothing has to be undone
([PAYMENT.md § Admitted before it is final](../../contracts/relay/PAYMENT.md#admitted-before-it-is-final)).  
**Rationale:** A ledger's finality is a time bound, an hour at the least and a day by default. Counting only final
payments, as the contract first said, made a friend who had paid wait that long to use the node; building the node's
side showed it. A relay's service is delivered over a month, so what the owner risks by not waiting is small: service
for the finality bound, on a payment that never settles, and a payer cannot make the ledger drop a block.  
**Cost:** the ledger's read of transfers reaches blocks that are not final yet, for a reader that asks; the node
keeps a second, provisional view; the quote's answer says what is seen.  
**Alternatives rejected:** accepting the wait and shortening the networks' finality (a network's security setting
chosen for one feature, and still an hour); crediting on sight and taking it back on a rewind (paid time,
registrations and receipts to undo, for the same speed).

## FL013 — Files through the node are the next phase; the walk does not wait

**Date:** 2026-12-18  
**Status:** Accepted (Hongwei, 2026-12-18)  
**Decision:** After messages, the next thing the loop moves to a person's node is files: an attachment is kept on the
node the two share until the friend fetches it (pp-node
[NR010](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr010--messages-carry-no-files-files-are-a-relay-service-of-their-own)'s
files service). It is phase fl6 and its design starts now. The walk (fl5) does not wait for it, and it does not wait
for the walk: whichever is ready first goes first, and files is in the first walk only if it is ready by then. The
first cut:

- one node holds the file, the one both people are registered on;
- the node sees sealed bytes only;
- files have limits of their own, which the node reports;
- the monthly price covers files too, with no metering (FL006), and paid time and admission gate them as they gate
  the mailbox;
- when the node cannot serve a file, the app uses today's path, so nothing that works today stops working.

It is not a personal store: nothing is promised to be kept beyond delivery.
*(Amended 2026-12-18, [FL014](#fl014--files-through-the-node-are-the-stores-first-use-a-new-reference-carries-the-blobs-id):
no first cut, and the node keeps the file in its one store, which also keeps without an expiry.)*  
**Rationale:** In this loop a message goes through the owner's node while its picture goes between the two devices or
through the organisation's relay. It is the first thing two people who send each other photos would notice. Files
after the mailbox is already pp-node's order (NR010). The loop's building is done and waits on a network and on
releases, so the design costs the walk nothing.  
**Open in the design:** whether a node that is itself reached through other nodes serves files; the limits; what a
released app does with a reference that names a node.  
**Alternatives rejected:** holding the walk until files is built (the walk is there to learn from two real people, and
it is nearly ready); leaving the choice to the walk's findings (this finding is known in advance); a personal store (a
promise to keep, and a question of what happens when an owner stops, for something messaging does not need); push
notifications first (they need the platforms' credentials and a gateway, a larger design).

## FL014 — Files through the node are the store's first use; a new reference carries the blob's id

**Date:** 2026-12-18  
**Status:** Accepted (Hongwei, 2026-12-18); amends FL013  
**Decision:**
1. **No first cut.** The phase is designed for the best service and gives way only to limitations that exist, never
   to the schedule. The limitations it gives way to are named where they bite.
2. **The node keeps a file in its store** ([node-services NS017](../node-services/DECISIONS.md#ns017--one-store-opaque-blobs-holders-a-lifetime-and-a-read-rule-per-hold)):
   a blob with an expiry, held by the sender. The same store keeps a blob with no expiry, so FL013's "not a personal
   store" no longer describes the node. What this loop uses is the hold with an expiry. A person's own storage in
   the app is a project of its own, after the walk, on the same contract.
3. **The message's file reference gets a new version** that carries the blob's id, names how the file is sealed, and
   ends with room to grow. It is sent only when every device that will read it says, on its account's card, that it
   understands it. Otherwise the message goes exactly as it does today, and the node is not used for it.
4. FL013's order stands: this is fl6, the walk does not wait for it, and it does not wait for the walk.

5. **A file goes to the node alone** when every reader can get it there: every recipient is registered on the node,
   every device that will read it understands the new reference and can ask for a file again, every recipient's
   delivery setting is the default, and the node says it can be reached directly. Otherwise the organisation's relay
   keeps a copy as well. The rule's detail is pp-cpp-comms'
   ([file-delivery](https://github.com/people-post/pp-cpp-comms/blob/main/projects/file-delivery/DECISIONS.md)).
6. **Two costs are accepted.** With the node alone, a reader waits when the node is off or out of its reach and the
   sender's devices are off too; it can then ask the sender's device for the file. And a device linked later, or a
   member who joins a group later, with an app from before the new reference sees "update the app to view" for such
   a file until it updates.  
**Rationale:** A delivery-only files service would have shipped assumptions that a store must then undo: one owner
per file, a fixed keep time, a fetch counted per file. A released app's reference holds the hash of the file before
sealing and cannot gain a field, so the first design found the file by an id made from its key; that is a workaround
in every call. A reference version sent only between apps that understand it needs none.  
**Alternatives rejected:** both copies always (chosen first for the schedule; it is never worse than today, but
every file is uploaded twice and the organisation still carries every file, so the node's service adds little); the id made from the key
(above); a file reference that is the name of a place (it stops working when the file moves; the new reference is
the blob's id, and may say where the sender put it as a hint).


## FL015 — The relay holds membership; an invite only admits

**Date:** 2026-12-21  
**Status:** Accepted (Hongwei, 2026-12-21). Not built.  
**Decision:**
1. **An invite admits.** A node relay checks the owner's invite when an account that holds no registration arrives.
   From then on the relay keeps the account: a registration that is held and not revoked renews with no fresh
   invite, to at most 90 days ahead and no further than the paid time.
2. **A lapse ends it.** A registration that ran out, or that the account ended itself, needs an invite again.
3. **The owner ends it at the relay**, as today, and the relay tells the account on its own next calls. A new owner
   keeps no member it did not admit. The operator can list and remove members at the node.
4. **Between apps only the invitation travels**: one message in the chat between the owner and the friend. That a
   friend joined, the owner's app reads from its relay. That an invite ended, the friend's app learns from the relay.
   "Not now" hides the invitation on that device and tells nobody.

The bytes are in [node relay records § Membership](../../contracts/relay/NODE_RELAY_RECORDS.md#membership).  
**Rationale:** The owner's invite lasted 90 days and capped the registration, so the owner's app had to renew it and
send it to the friend, and the two apps kept five states of one invite in step: issued, renewed, ended, revoked,
answered. That was most of the feature's code, and it failed in ways the relay never would: a friend who had paid for
a year was cut off at 90 days when the owner's app was not there to renew, and an app could go on believing in a
revoked invite for most of its registration. The relay already decides at every registration and is always on. With
membership kept where it is enforced, the apps have one message to exchange and nothing to keep in step.  
**Costs accepted:** the owner no longer sees that a friend chose "Not now". An account away for longer than its
registration must be invited again. An app that follows this rule, at a relay that does not yet, sees the invite
end after its 90 days until the node is updated or the owner invites again. A member revoked at such a relay learns
at its next renewal, as today.  
**Alternatives rejected:** a shared mechanism in the app for keeping such states in step between two accounts (one
feature would have used it); a members list at the relay that outlives a lapse (an account that stopped using the
relay would stay a member for ever, and its mail and store with it); a new refusal on the revoked account's calls (an
app already released has not met it; an added field asks nothing of it).

## FL016 — The owner reads its relay over Amp: status and members

**Date:** 2026-12-21  
**Status:** Proposed. That the owner's app shows the node's status is accepted (pp-node home-node HN005, HN006); the
lines below are for acceptance.  
**Decision:**
1. **Two read-only calls, the owner's alone:** `owner-status`, a small snapshot (version, whether an update is due,
   since when it runs, how it is reached and why, counts, the store's use), and `owner-members`, the paged list of
   registrations with each one's standing and paid time. They mirror what the node's page and its operator commands
   show. Any other account is refused `owner_only`.
2. **Data, not words.** Times, bytes and kinds; the app words them.
3. **The owner is told of membership and payment, not of what members do:** nothing of a member's addresses, of when
   it connected, of its own traffic, or of the name it typed. Use is shown as totals.
4. **`owner-members` becomes how the owner's app reads who joined and who was revoked,** in place of one
   `account_card` call for each invite (FL015). It is the same on each of the owner's devices.

The bytes are in [OWNER_STATUS.md](../../contracts/relay/OWNER_STATUS.md).  
**Rationale:** The owner runs the node from the app, and without these calls the app can only say when it last
reached the node. Everything asked for is already kept by the node and shown on its own page; nothing new is
measured. A snapshot an app polls and a list that grows are two calls, as they are two commands at the node. Reading
"joined" from `account_card` cannot show a revoke and asks once for each invite; the list answers both in one call.
An owner could read the node's disk, so the third line is not a lock: it is what a product chooses to put on a
screen, and a friend who joins a node should not find that its owner's app lists when they were online.  
**Alternatives rejected:** one call with everything (an app that polls the status would carry the whole list each
time); the node's page read through the app (it is words, and a page on the home network only); a `membership` key
on `account_card` for the owner (a second, narrower way to what the list gives); storage and message counts for
each member (it is the start of watching members, and no screen needs it).
