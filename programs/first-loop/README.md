# The first loop

**Status:** Accepted (Hongwei, 2026-12-15; [DECISIONS.md](DECISIONS.md) FL001–FL010, FL011 on 2026-12-16, FL012 on
2026-12-17, FL013 and FL014 on 2026-12-18).
Order: [PHASES.md](PHASES.md). What is built: [CURRENT_STATE.md](CURRENT_STATE.md)  
**Scope:** pp-node, pp-dude, pp-ledger, pp-ledger-apps, and the mesh for reachability  
**Builds on:** pp-node [node-relay](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md)
(NR001 the two builds, NR008 admission by invite, NR011 ownership and offers, NR012 certifying from the shell);
[node-services](../node-services/DECISIONS.md) NS009 (the ledger token settles);
[mesh-node-boundary](../mesh-node-boundary/DECISIONS.md) MB005 (the host's terms reach the quote); pp-ledger's
[SERVICE_API](https://github.com/people-post/pp-ledger/blob/main/docs/contracts/SERVICE_API.md) (finalized blocks);
pp-ledger-apps' [wallet app](https://github.com/people-post/pp-ledger-apps/blob/main/projects/wallet-app/DESIGN.md)  
**Designs made for it:** pp-node [home-node](https://github.com/people-post/pp-node/blob/main/projects/home-node/DECISIONS.md)
(HN001–HN008: the container, the first run, the claim, the owner's status); pp-cpp-mesh
[home-reach](https://github.com/people-post/pp-cpp-mesh/blob/main/projects/home-reach/DECISIONS.md) (HR001–HR007:
reachability at home)

---

## 1. Why

The aim of the whole work ([VISION.md](../../VISION.md)) is a network that does not depend on one organisation:
anyone can run the service, others can use it, and they can pay for it. Each of those pieces exists today, apart. A
node relays messages and calls. The app can use a person's own node. The ledger moves tokens. But nobody has gone
round the whole loop, and a person who is not an expert cannot start it at all.

One loop finished teaches more than many pieces half-finished, and it is the smallest thing that shows the aim is
real. So this loop is finished before the work widens (FL001).

## 2. The loop

Two people, neither an expert:

1. **The owner runs a node** at home.
2. **They talk through it.** The owner's app uses the node. The owner invites a friend; the friend's app registers
   with the node. Messages between them go through it. Calls work as they do today (FL009).
3. **The friend pays the owner.** The node states a price for a registration period. The friend pays it on the ledger,
   ahead of time. The node sees the payment and extends the friend's registration.

**The loop is done** when two people who are not experts complete all three steps on ordinary home networks without a
shell (FL007). In this first loop the owner is someone with a home server that runs containers (FL010). Payments are
in test tokens, which carry no value.

## 3. Step 1: the owner runs a node

The design is pp-node's home-node project; this section says what the loop needs from it.

- **Getting it.** A container image, for arm64 and amd64, started from the home server's own container screens. That
  path needs no shell, and the server's own "update" keeps the node's identity and data. A ready image for a small box
  is decided after the loop has been walked once (FL010). An installer, other systems and automatic updates are not in
  this loop.
- **First run.** A node with no identity serves a setup page on the home network: set a PIN, check that the node can
  be reached, and show a claim code (home-node HN003).
- **Claiming.** The owner's app scans or pastes the claim code. The app makes and keeps the operator's key, signs the
  certificate that names the owner's account, and sends it to the node. A node is claimed once, and its page then shows
  who owns it (home-node HN005). The claim code and the claim are a contract in
  [`contracts/`](../../contracts/README.md), written with that phase.
- **Reachability.** Most homes are behind a router that lets nothing in. The node tries three ways in order (FL008;
  home-reach HR001–HR007): it is already reachable; it asks the router to open a port, and advertises the address only
  after checking it from outside; it parks on two reachable nodes, which carry traffic to it. If none works, the owner
  reads the reason and one thing to try. A public node used this way is a default, not a dependency: any reachable
  node can do it, and the owner may name others. One limit (home-reach HR007): an app on an already released version
  reaches a parked node only when it is parked on a relay that app already knows.
- **Status.** The same page tells the owner, in words, that the node is up, reachable and in use.

## 4. Step 2: they talk through it

The app's engine for a person's own node exists: a node is added by its link, the owner registers without an invite,
friends join by an invite, and messages go through it. What is missing is everything a person touches:

- a screen to claim the node, or to add one by its link, and to see its status;
- inviting a friend to the node, and the friend's side of joining. They are built plain first, and the app's design
  arranges them after;
- a plain sign that a message went through the node. The engine does not record which relay carried a message today;
  that record is part of this step.

**Calls are not part of this loop** (FL009). A call between the two works as it does today: directly when it can,
through a relay otherwise. Nothing yet makes a call use their shared node, and a node that is itself reached through
another node relays no call media (home-node HN007). Calls through the shared node are a later change of their own.

**What still uses the organisation's relay** after this loop: files, push notifications, the directory and the
assistant. The loop makes messages independent of it, not everything. Files are next ([§ 7](#7-files-through-the-node),
FL013); each of the others is a later change of its own.

## 5. Step 3: the friend pays the owner

A plain ledger transfer, paid ahead for a period (FL002). No bank, no hold and no promise.

The bytes are the contract [Paying a relay](../../contracts/relay/PAYMENT.md).

1. **The price.** The owner's app signs an offer for the node: a price for 30 days and the ledger account to be paid
   at. The node serves it and cannot change it. No offer, or a price of zero, keeps today's behaviour: an invite is
   enough. The node holds no ledger key and no money.
2. **The quote.** The friend's app asks the node for a quote, in a call signed by the friend's account. The node
   answers with where to pay, how much, when the quote ends, and a short random reference it keeps for that account
   (FL011). The app checks the quote against the owner's offer.
3. **Paying.** The friend's app shows the quote as a payment request, as text to copy. The ledger wallet app
   takes it by paste and sends a plain transfer that carries only the reference (FL003). The chat app holds no ledger key in
   this loop, and the friend's account never appears on the ledger.
4. **Seeing it.** The node reads transfers to the owner's ledger account. A transfer with a reference the node
   issued adds to that quote; transfers add up, and each counts once, when it is final.
5. **Admission.** The friend is admitted as soon as the payment is in a block, without waiting for it to be final
   (FL012). When it is final, the friend's paid time moves forward, and a registration or a renewal runs
   inside it. Without paid time the node refuses with "payment required". The invite is still needed, as today.

What this payment does not give, said plainly (FL006):

- **No refund.** If the node disappears, the time paid for is lost. The loss is bounded by what was paid ahead.
- **No metering.** A price per period, not per minute or per message.
- **No privacy.** The transfer is public and links the friend's ledger account to the owner's. It does not name the
  friend's account in the app, but the owner's node learns which ledger account paid for it.

Those three are what the [bank](../bank/README.md) is for (BA009, holds for metering). It is built when a paying use
needs it, not before.

## 6. Not in this program

- The bank, and the ledger programs it stands on.
- Per-use metering.
- A wallet inside the chat app.
- Calls through the shared node.
- A ready image for a small box; node packages for macOS and Windows; an installer; automatic updates.
- Moving push, the directory or the assistant off the organisation's relay. Files are phase fl6
  ([§ 7](#7-files-through-the-node)).
- A personal store on the node: backups, history for a new device, anything promised to be kept.

## 7. Files through the node

The phase after payment (fl6,
[FL013](DECISIONS.md#fl013--files-through-the-node-are-the-next-phase-the-walk-does-not-wait),
[FL014](DECISIONS.md#fl014--files-through-the-node-are-the-stores-first-use-a-new-reference-carries-the-blobs-id)).
Today a message between the two goes through the owner's node, and a file does not: it goes from device to device
when both are online, and otherwise through the sender's relay at the organisation, with the message carrying only a
reference. This phase lets the shared node keep the file until the friend fetches it.

- **The node's store keeps it.** The store holds opaque blobs for its accounts, each with a lifetime
  ([node-services NS017](../node-services/DECISIONS.md#ns017--one-store-opaque-blobs-holders-a-lifetime-and-a-read-rule-per-hold)).
  A file in a message is a sealed blob the sender holds there for some days. The node cannot read it.
- **The reference names the blob, not a place.** A new version of the message's file reference carries the blob's
  id. The friend's app asks the node the two share for that id.
- **Between updated apps.** The new reference is sent only when every device that will read it understands it.
  Otherwise the message goes exactly as it does today.
- **Limits of its own:** how much an account may keep and how large a blob may be. The node reports them, and they
  are not the mailbox's.
- **Covered by the monthly price.** A plan is a quota; nothing is metered
  ([§ 5](#5-step-3-the-friend-pays-the-owner), FL006). Paid time and admission gate the store as they gate the
  mailbox.
- **When the node cannot serve a file** (it is full, out of reach, or reached only through other nodes), the app
  uses the organisation's relay as it does today, and a reader who can get a file nowhere can ask the sender's
  device for it.

A person's own storage in the app (what to keep, copies with more than one provider, getting it back) is not in this
loop. It is a project of its own on the same store.

The contract is [the store](../../contracts/relay/STORE.md), beside [paying a relay](../../contracts/relay/PAYMENT.md).
