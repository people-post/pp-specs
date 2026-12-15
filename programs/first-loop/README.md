# The first loop

**Status:** Direction accepted (Hongwei, 2026-12-15; [DECISIONS.md](DECISIONS.md) FL001–FL003); FL004–FL008 proposed.
Order: [PHASES.md](PHASES.md). What is built: [CURRENT_STATE.md](CURRENT_STATE.md)  
**Scope:** pp-node, pp-dude, pp-ledger, pp-ledger-apps, and the mesh for reachability  
**Builds on:** pp-node [node-relay](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md)
(NR001 the two builds, NR008 admission by invite, NR011 ownership and offers, NR012 certifying from the shell);
[node-services](../node-services/DECISIONS.md) NS009 (the ledger token settles);
[mesh-node-boundary](../mesh-node-boundary/DECISIONS.md) MB005 (the host's terms reach the quote); pp-ledger's
[SERVICE_API](https://github.com/people-post/pp-ledger/blob/main/docs/contracts/SERVICE_API.md) (finalized blocks);
pp-ledger-apps' [wallet app](https://github.com/people-post/pp-ledger-apps/blob/main/projects/wallet-app/DESIGN.md)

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
   with the node. Messages and calls between them go through it.
3. **The friend pays the owner.** The node states a price for a registration period. The friend pays it on the ledger,
   ahead of time. The node sees the payment and extends the friend's registration.

**The loop is done** when two people who are not experts complete all three steps on ordinary home networks without a
shell (FL007). Payments are in test tokens, which carry no value.

## 3. Step 1: the owner runs a node

- **Getting it.** A package for the small machines people keep at home comes first: Linux arm64 beside today's amd64.
  Other systems, an installer and automatic updates are not in this loop.
- **First run.** A guided start instead of a config file and a shell: it creates the node's identity, asks for a PIN,
  checks that the node can be reached, and shows the node's link as text and as a QR code.
- **Reachability.** Most homes are behind a router that lets nothing in. The node must become reachable without the
  person configuring the router, and must say plainly when it cannot be reached (FL008). How is a design of its own,
  by the mesh's and pp-node's maintainers: a port opened through the router's own protocols, reach through a public
  node, or both. A public node used this way is a default, not a dependency: any reachable node can do it.
- **Status.** The owner can see that the node is up, reachable and in use.

## 4. Step 2: they talk through it

The app's engine for a person's own node exists: a node is added by its link, the owner registers without an invite,
friends join by an invite, and messages and calls can go through it. What is missing is everything a person touches:

- a screen to add the node by pasting its link or scanning its QR code;
- inviting a friend to the node, and the friend's side of joining;
- a plain sign that a message or a call went through the node.

**What still uses the organisation's relay** after this loop: files, push notifications, the directory and the
assistant. The loop makes messages and calls independent of it, not everything. Each of the others is a later change
of its own.

## 5. Step 3: the friend pays the owner

A plain ledger transfer, paid ahead for a period (FL002). No bank, no hold and no promise.

1. **The price.** The node states a price for a registration period (an amount for 30 days) with its other terms. The
   owner sets it. A price of zero keeps today's behaviour: an invite is enough.
2. **The reference.** The friend's app makes a payment reference: it names the friend's account, the node and the
   period, and is signed by the friend's account key, so nobody can claim someone else's payment (FL005). Its bytes
   become a contract in [`contracts/`](../../contracts/README.md) when the payment phase starts.
3. **Paying.** The friend's app shows what to pay: the amount, the owner's ledger account and the reference, as text
   and as a QR code. The ledger wallet app scans it and sends a plain transfer carrying the reference (FL003). The chat
   app holds no ledger key in this loop.
4. **Seeing it.** The node watches its own ledger account for finalized transfers. A transfer with a valid reference
   adds to that account's credit at the node, and each transfer counts once.
5. **Admission.** A registration or a renewal is extended by what was paid. Without credit the node refuses with
   "payment required" and its price.

What this payment does not give, said plainly (FL006):

- **No refund.** If the node disappears, the period paid for is lost. The loss is bounded by one period's price.
- **No metering.** A price per period, not per minute or per message.
- **No privacy.** The transfer is public and links the friend's ledger account to the owner's.

Those three are what the [bank](../bank/README.md) is for (BA009, holds for metering). It is built when a paying use
needs it, not before.

## 6. Not in this program

- The bank, and the ledger programs it stands on.
- Per-use metering.
- A wallet inside the chat app.
- Node packages for macOS and Windows, an installer, automatic updates.
- Moving files, push, the directory or the assistant off the organisation's relay.
