# Node services: design

The services a network of nodes provides, derived from first principles rather than from today's code. This is the
master idea; each repository keeps its part's details and links here:

- pp-ledger [projects/ledger-services](https://github.com/people-post/pp-ledger/tree/main/projects/ledger-services):
  what the ledger provides (LS decisions).
- pp-node [projects/node-services](https://github.com/people-post/pp-node/tree/main/projects/node-services): the
  nodes' catalogue and the per-service contract (SV decisions).

Decisions are in [DECISIONS.md](DECISIONS.md) (NS), status in [CURRENT_STATE.md](CURRENT_STATE.md). Decision ids repeat
across projects, so this program always cites a project with its id (pricing P001 is not privacy P001).

## 1. The method: what a server does

Take the central server away from an app and ask what it was doing. It comes down to five functions:

| Function | What it means |
|---|---|
| **Move** | Get bytes from A to B when A and B can't reach each other directly, or aren't online at the same time |
| **Keep** | Hold data longer, or more reliably, than the owner's devices can |
| **Find** | Turn a name, a question or a topic into something reachable |
| **Compute** | Do work the device can't do, or do it while the owner is away |
| **Attest** | Act as a third party: prove, order, decide or settle something both sides accept |

Each function applies across two more dimensions:

- **Who the data relates to:** self (one account's own devices), pair (two people), group (known members), or public
  (anyone).
- **When:** live (both online), deferred (a bounded wait, then it expires), or durable (indefinite).

Every service is a cell of function × who × when, or a composition of cells ([NS001](DECISIONS.md#ns001--a-service-is-a-cell-of-function--who--when)).

| | **Self** | **Pair** | **Group** | **Public** |
|---|---|---|---|---|
| **Move** | device-to-device sync | live: call and data forwarding · deferred: mailbox | live: conference fan-out · deferred: group mailbox | broadcast, content distribution |
| **Keep** | personal store and backup | shared files with expiry | shared group state and files | public hosting and archive |
| **Find** | my devices, my keys | contact lookup, presence | group directory, invites | names, search, indexes |
| **Compute** | personal agent, AI, transcoding | matching, negotiation | moderation, group automation | indexing, ranking, recommendation |
| **Attest** | key custody and recovery, timestamps | receipts, settlement, contracts | membership, **ordering** | name ownership, key transparency, attested facts, the ledger |

**How it relates to CR029.** pp-dude's
[capability-repos CR029](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md#cr029--two-axes-audience-layers-and-planes-below-thin-products)
already splits communication on two axes: plane (records | live) and audience (known members | open audience). The
grid agrees with it: *live* is the live plane; *deferred* and *durable* are the records plane; *pair* and *group* are
known members; *public* is the open audience. *Self* is the account writing to itself
([multi-device-account M022](https://github.com/people-post/pp-dude/blob/main/projects/multi-device-account/DECISIONS.md#m022--one-relay-record-per-account-carries-every-devices-copy-an-account-writes-to-itself)).
CR029 stays the model for code layers in the app; this grid is the model for services.

Three consequences of the grid ([NS002](DECISIONS.md#ns002--notifications-are-a-property-of-move-the-mailbox-and-the-live-relays-are-separate-services)):

- **Notifications are not a service.** They are a property of Move with two parts: *subscribe* (tell me when this
  topic changes: Find plus Move) and *wake* (get a tiny signal through to a sleeping, OS-gated device). They apply to
  every Move cell, not only to messages. The wake stays opaque
  ([push P001](https://github.com/people-post/pp-dude/blob/main/projects/push-notifications/DECISIONS.md#p001--opaque-wake-only),
  [P021](https://github.com/people-post/pp-dude/blob/main/projects/push-notifications/DECISIONS.md#p021--the-relay-pushes-by-wakehint-and-urgent-no-message-class-is-sent)),
  alerts are not sync ([P005](https://github.com/people-post/pp-dude/blob/main/projects/push-notifications/DECISIONS.md#p005--alerts--sync)),
  and the push gateway is the org's bridge to the platforms' push services, carrying no content
  ([P002](https://github.com/people-post/pp-dude/blob/main/projects/push-notifications/DECISIONS.md#p002--no-commercial-push-saas)).
- **What was once all called "relay" is two kinds of service.** The **mailbox** (store-and-forward) decouples sender
  and receiver in time and is priced as bytes × time. The **circuit and media relays** (live hops) decouple them in
  space and are priced as bandwidth, in real time. The split is already in the mesh's decisions
  ([p2p-mesh N017](https://github.com/people-post/pp-dude/blob/main/projects/p2p-mesh/DECISIONS.md#n017--split-n4-media-sfu-first-message-relay-separate-pricing-later),
  [N018](https://github.com/people-post/pp-dude/blob/main/projects/p2p-mesh/DECISIONS.md#n018--blind-mediarelay-bandwidth-budgets-volunteer-default-on))
  and the node relay's limits
  ([node-relay NR007](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr007--light-by-default-and-every-limit-a-setting)).
  A file sent through a relay
  ([NR010](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr010--messages-carry-no-files-files-are-a-relay-service-of-their-own))
  is a blob the store keeps with an expiry
  ([NS017](DECISIONS.md#ns017--one-store-opaque-blobs-holders-a-lifetime-and-a-read-rule-per-hold)).
- **Storage is a whole row, served by one store.** The cells differ in who holds, how long and who may read: a
  person's own things kept until they let go, a file shared with an expiry, a group's files, a public photo. Those
  are settings of a hold. The store itself holds opaque blobs and does not know which cell it serves (NS017).

## 2. Checking the grid is complete: decomposing products

Break real products into cells. A feature that won't decompose is a missing primitive. Fourteen products were broken
down; the full table is in [DECOMPOSITION.md](DECOMPOSITION.md).

**The most shared hard primitive:** group membership and ordering (seven of fourteen products: chat, calls, drive,
forums, documents, calendar, games).

**Primitives outside the grid** (each needed something the cells don't express on their own):

1. **Admission cost:** a price, proof or standing a stranger shows before Move reaches someone. Needed almost
   everywhere something is open to strangers.
2. **Custody of value:** hold money until a condition is met, then release or refund it.
3. **Delegation:** a service acts for someone with limited, revocable rights.
4. **Clock:** something must happen at a time when none of the owner's devices is on.
5. **Tally:** many users' inputs aggregated into a number others can trust, ideally without revealing who voted.
6. **Moderation authority:** who may remove what in a shared or public space, and how that right is granted.
7. **Credentials:** others attesting facts about someone, shown selectively.
8. **Dispute:** a third party deciding a disagreement over a settlement or custody.
9. **Rich queries:** Find by attribute or by proximity, not only by name.
10. **Bridges:** crossing to systems outside the network (email, fiat, SMS, the internet: a VPN's egress,
    [NS015](DECISIONS.md#ns015--egress-a-reach-service-for-a-vpn-on-amp)).

## 3. Four layers

| Layer | Job | What lives there |
|---|---|---|
| **Ledger** (pp-ledger) | shared truth: order, time, value, rules, uniqueness, proofs | names, escrow, dispute, bonds, credentials and revocation, anchored commitments, private tallies |
| **Banks and exchanges** | fast value | everyday payments, holds, metering of paid services, admission deposits; settled on the ledger |
| **Nodes** | data and availability | Move, Keep, Find, Compute; sequencing for communities; keepers, watchtowers, delegates |
| **Devices** | keys and private state | the account's own data; private groups, pairwise |

**A node is never trusted for truth or value, only for availability and capacity**
([NS003](DECISIONS.md#ns003--four-layers-nodes-are-trusted-for-availability-never-for-truth-or-value)). Anything a
node might be dishonest about is checked on the ledger (anchors, bonds) or doesn't matter because the data is
encrypted. This is M023's "trust is the account key; availability is an untrusted, encrypted locker any provider can
hold", widened to every service.

**A layer is a role, not a machine.** The ledger role runs inside core pp-node
([platform-integration PI001](https://github.com/people-post/pp-ledger/blob/main/projects/platform-integration/DECISIONS.md#pi001--a-ledger-role-runs-on-the-nodes-mesh-runtime),
[node-relay NR001](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr001--two-tiers-pp-node-and-pp-node-plus-one-build-for-every-add-on)),
and a provider may run several roles ([profile-model PM014](https://github.com/people-post/pp-dude/blob/main/projects/profile-model/DECISIONS.md#pm014--providers-run-services-an-account-registers-once-per-provider)).

**Core nodes stay stateless.** Every service that keeps data or acts for accounts (Keep services, the community
sequencer, keepers, watchtowers, delegates) is a pp-node-plus add-on: its own capability, off by default, offered by
its owner (NR001). That is where the durability, quota and abuse duties that kept lockers off pp-node
([multi-device-account M023](https://github.com/people-post/pp-dude/blob/main/projects/multi-device-account/DECISIONS.md#m023--account-state-a-recovery-phrase-is-the-root-an-encrypted-account-locker-any-provider-can-hold)
§6) are met, as requirements of the per-service contract
([NS005](DECISIONS.md#ns005--services-that-keep-data-or-act-for-accounts-are-pp-node-plus-add-ons)).

### The ledger's role

What naturally fits the ledger goes there, even where pp-ledger doesn't have it yet
([NS004](DECISIONS.md#ns004--what-naturally-fits-the-ledger-goes-to-the-ledger)). The ledger is a **slow, global,
public, final** clock and order: a 5 s slot, inclusion within seconds, finality at a block's `finalAt` (a day by
default), a fee per transaction. So it suits timestamps, deadlines, global uniqueness, value and custody, and is wrong
for anything live, anything private, or per-event payments.

Most primitives work as **two layers: fast and local, anchored globally.** A node does the work in real time (orders a
community, meters bytes, counts a tally); the ledger periodically holds a commitment (a Merkle root) to what it did,
plus money and deadlines where those are involved. The anchor costs one transaction per batch and gives
accountability: a sequencer that shows members two different orders can't match both to the anchored root. Social
posts already use anchors this way
([social-posts S006](https://github.com/people-post/pp-dude/blob/main/projects/social-posts/DECISIONS.md#s006--anchors-prove-no-later-than-nothing-more)).

**Honest limits, today:**

- Bonds, slashing, smart contracts and zero-knowledge proofs are new pp-ledger work. There is no slashing yet: a
  miner's cool-down is the penalty.
- The epoch seed is public but the beacon can predict it, and it changes once per epoch (about 7 days). It is not
  randomness for anything that moves value; that waits for a verifiable random function or commit-reveal.
- Each network's ledger is chosen by its network card
  ([profile-model PM013](https://github.com/people-post/pp-dude/blob/main/projects/profile-model/DECISIONS.md#pm013--the-ledger-network-is-a-choice-of-its-own-pinned-by-network-card)),
  so ledger-first never makes our network a dependency.

The ledger's part is listed, with its decisions, in pp-ledger's ledger-services project.

### Deadlines

A contract on a ledger is passive: time passing does nothing by itself. In layers, the simplest first
([NS010](DECISIONS.md#ns010--deadlines-in-layers-lazy-first)):

1. **Lazy by default.** A condition (an expiry, a validity) is evaluated against ledger time when read. No
   transaction. A read that moves value uses the finalized height
   ([finality FN007](https://github.com/people-post/pp-ledger/blob/main/projects/finality/DECISIONS.md#fn007--each-blocks-header-carries-when-it-is-final)),
   since a node may rewind above it.
2. **Claimable after T.** A value-moving contract is claimed by whoever benefits.
3. **Bounty keepers.** Where the beneficiary can't be expected to act, the contract carries a small fee for anyone who
   triggers it after the deadline. Keeping is a node service anyone may offer.
4. **Ledger timers,** applied by block producers. The ledger already runs some (account renewals, recovery takeovers,
   removing miners that miss their slots); new ones are a short list of system actions, paid when created.

Off-ledger expiries keep their own clocks: invites
([NR008](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr008--admission-by-invite)),
contact grants
([multi-relay MR005](https://github.com/people-post/pp-dude/blob/main/projects/multi-relay/DECISIONS.md#mr005--strangers-pay-the-receivers-price-contacts-carry-a-grant)),
mailbox retention (NR007).

### Banks

Fast payments keep balances off the ledger
([NS008](DECISIONS.md#ns008--banks-are-the-fast-value-tier-custodial-first)). Banks start **custodial**: the bank
holds the funds, with proof of reserves anchored on the ledger (each customer can check their balance is included), a
bond slashed if the proof fails, and small default limits. The ledger's lock and timeout features are designed so
**non-custodial payment channels** can come later, with watchtowers as a node service.

- **Settlement: bank first, ledger final.** Metering of node services and admission deposits bill bank accounts, never
  a ledger transaction per event. A bank lets a deposit leave its books only at finality.
- **Custody: a bank hold first,** as the exchange already does; ledger escrow later, for uses that must not rely on
  trust in the bank.
- **The unit:** `pp_credit` is the unit that prices and bank balances are in; the ledger token is what banks settle
  in, 1:1, the issuer named on each payment ([NS009](DECISIONS.md#ns009--credits-price-and-hold-balances-the-ledger-token-settles)).

### Groups

The kind of group is chosen at creation and never changes silently
([NS006](DECISIONS.md#ns006--groups-by-kind-private-groups-and-communities)).

- A **private group** is what groups are today: pairwise between peers
  ([e2e E022](https://github.com/people-post/pp-cpp-comms/blob/main/projects/e2e-message-crypto/DECISIONS.md#e022--group-e2e-pairwise-sender-keys)),
  state on devices, the owner-signed roster
  ([group-chat G012](https://github.com/people-post/pp-cpp-comms/blob/main/projects/group-chat/DECISIONS.md#g012--owner-signed-roster-statement-any-online-member-can-relay-it)),
  each sender ordering its own messages (`sender_seq`; causal order across senders is later work), no sequencer and
  no anchor, so nothing outside the group learns of it. Its size cap is
  [G014](https://github.com/people-post/pp-cpp-comms/blob/main/projects/group-chat/DECISIONS.md#g014--group-size-limit-50-and-refused-accept)'s
  50.
- A **community** is sequenced by a node from the start, its log anchored on the ledger. Its membership and activity
  may be visible, or public, and it can have a public directory and public join. Its encryption is its own decision,
  still open ([NS007](DECISIONS.md#ns007--a-communitys-encryption-is-its-own-decision)).
- **Growing past the cap is an explicit step:** the owner proposes turning the group into a community, the app says
  plainly what changes (the node will see who's in it), and members consent or leave.
- A later option, not at launch: a private group on a sequencer that sees only ciphertext.

### Reputation

Reputation stays each user's own view
([NS011](DECISIONS.md#ns011--reputation-stays-each-users-own-view-the-ledger-holds-attested-facts);
[p2p-mesh N032](https://github.com/people-post/pp-dude/blob/main/projects/p2p-mesh/DECISIONS.md#n032--node-versions-claims-only-exclude-verification-promotes)
item 8). What's shared are facts others vouched for: receipts, anchored tallies that name their log
([social-posts S009](https://github.com/people-post/pp-dude/blob/main/projects/social-posts/DECISIONS.md#s009--counts-are-always-as-seen-by)),
credentials. Each client scores them itself.

## 4. Tiers, by aim

The aim is essential services: communication first, then item exchange
([NS012](DECISIONS.md#ns012--tiers-by-aim-group-ordering-and-admission-cost-first), proposed).

| Tier | For | Cells and primitives |
|---|---|---|
| **1. Communication** | chat, calls, groups | Move pair and group (deferred and live) · wake · names and presence (to an audience) · personal store · group membership and ordering · **admission cost** |
| **2. Item exchange** | marketplace, payments | rich queries · public listings · settlement · **custody** · standing (a **tally**) · **dispute** |
| **3. Richer apps** | drive, documents, social, calendar, assistant | shared group state · public fan-out · **delegation** and **clock** · public ranking · **credentials** · **moderation authority** |
| **Later** | streaming at scale, games, legacy systems | live public fan-out, a live referee, transcoding, **bridges** |

Presence is shown to an audience, never public by role
([privacy P011](https://github.com/people-post/pp-dude/blob/main/projects/privacy/DECISIONS.md#p011--a-nodes-uptime-is-not-public-by-role),
[P002](https://github.com/people-post/pp-dude/blob/main/projects/privacy/DECISIONS.md#p002--default-audience-contacts)).
A listing's place is entered by its author, never inferred from an address
([privacy P001](https://github.com/people-post/pp-dude/blob/main/projects/privacy/DECISIONS.md#p001--the-unit-is-address-disclosure)).
Admission cost already has its first shape: the receiver's price for strangers
([pricing P001](https://github.com/people-post/pp-dude/blob/main/projects/pricing/DECISIONS.md#p001--initiation-floor--media-quote-gates-no-payment-rails-yet),
MR005), with bank deposits as the rail that MR005 waits for.

## 4b. What users see: six service types

Users never see cells. They see six types, each named by what it promises, each grouping several cells
([NS014](DECISIONS.md#ns014--six-user-facing-service-types-shown-by-type-and-by-provider)):

| Type | The promise | Cells underneath |
|---|---|---|
| **Reach** | "People can reach me, even when I'm away, and I can reach out" | mailbox, wake, circuit and media relays, presence; egress, the exit of a VPN on Amp ([NS015](DECISIONS.md#ns015--egress-a-reach-service-for-a-vpn-on-amp)) |
| **Keep** | "My things are safe, and I can share them" | the store ([STORE.md](../../contracts/relay/STORE.md), NS017): files waiting to be fetched, a person's own files, account backup, group files, hosting |
| **Find** | "People can find me; I can find things" | names, directory, listings and search |
| **Help** | "Something works for me while I'm away" | assistant (AI), scheduled actions, delegates, transcoding |
| **Value** | "I can pay, trade and prove things" | bank, exchange, the ledger, credentials, keepers, watchtowers |
| **Host** (for owners) | "I can run a community" | sequencer, shared state, moderation |

- **Two views of the same services.** By type ("My services": for each type, who serves me and how well; pp-dude's
  "My relays" is the Reach page) and by provider ("My providers": who I'm registered with, once per provider, what each
  gives and what I pay; pp-dude profile-model PM014).
- **Three questions per type,** answered in the app from each service's form: who provides it (myself, a friend, the
  org by default, a paid provider), what is promised (durability, availability, what the operator sees), what it costs.
- **A missing type is never silent:** the app says in one line what is lost ("You get messages only while the app is
  open"). That is how the org's services stay defaults, not dependencies.
- **The same types, offered:** a node's owner offers "Let friends reach each other through my node" (Reach), "Keep
  backups for my family" (Keep), "Host our community" (Host), each as one owner-signed offer.

## 5. What every service shares

Every service needs the same machinery. Designed once, a new service is a one-page form, not a new design. The parts:
admission (one registration per provider, the provider receipt:
[contracts/relay/PROVIDER_RECEIPT.md](../../contracts/relay/PROVIDER_RECEIPT.md),
[NS016](DECISIONS.md#ns016--the-provider-receipt-one-registration-every-service-of-the-provider-accepts)); offers and a price in `pp_credit`; limits as settings; metering and signed receipts; retention and expiry; a
privacy statement (what the operator sees); redundancy (one provider, several, or a threshold); exit and portability;
abuse handling and revocation; how the service is advertised (the `features` a node lists, N032, and its load level,
[N033](https://github.com/people-post/pp-dude/blob/main/projects/p2p-mesh/DECISIONS.md#n033--nodes-say-how-busy-they-are-per-service-clients-act-on-the-level));
version compatibility. The node relay already has most of these
([NR007](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr007--light-by-default-and-every-limit-a-setting),
NR008, [NR011](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr011--ownership-and-offers-ready-for-org-accounts)).
The form and the catalogue are in pp-node's node-services project.

## 6. The rule behind the choices

The simplest option first, leaving room for the stronger one later
([NS013](DECISIONS.md#ns013--the-simplest-option-first-room-for-the-stronger-one-later)): lazy deadlines before
ledger timers, custodial banks before channels, bank holds before ledger escrow, two clear group kinds before a middle
one.

## 7. Names

"Relay" has had several meanings across the repositories; this program uses them as
[contracts/relay § Names](../../contracts/relay/README.md#names) defines them: a **provider** (an operator's authority)
owns **relays** (its serving endpoints, which accounts register with and the app lists as "My relays"); each relay
serves **services** (the mailbox first). The rest are written in full:

| Say | For | Not |
|---|---|---|
| **mailbox** | a relay's store-and-forward service | "message relay", retired |
| **circuit relay**, **media relay** | live hops (`circuit_relay`, `media_relay` on the wire) | "relay" alone |
| **ledger relay** | pp-ledger's full-chain gateway | "relay" alone |
| **personal store** | Keep·self | "vault", which is the app's at-rest PIN vault |
| **private group**, **community** | the two group kinds | "open group", which is a group-chat preset (G017) |
| **aim tier** | the tiers in § 4 | "tier" alone (node tiers NR001, chat tiers, recovery tiers) |
| **smart contract** | code the ledger runs | "contract" alone, which is a spec in `contracts/` |
| **stranger admission**, **provider admission** | a price before Move reaches someone; registering with a provider | "admission" alone |
