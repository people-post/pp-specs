# Node services — decisions

Rationale for [DESIGN.md](DESIGN.md). This program is direction, not shipped behavior: an entry is **Accepted** when
Hongwei agreed it, **Proposed** when it waits for him, **Open** when its answer is still to be designed. Decisions in
other projects are cited with their project, since ids repeat.

PB = pp-dude (formerly pp-browser) `projects/`, PN = pp-node `projects/`, PL = pp-ledger `projects/` (links are absolute, on `main`).

## NS001 — A service is a cell of function × who × when

**Date:** 2026-11-29  
**Status:** Accepted (Hongwei, 2026-11-29)  
**Decision:** Every node service is described as a cell, or a composition of cells, of three dimensions: function
(Move, Keep, Find, Compute, Attest) × who (self, pair, group, public) × when (live, deferred, durable). A design is
checked for completeness by decomposing real products into cells ([DECOMPOSITION.md](DECOMPOSITION.md)); a feature
that won't decompose is a missing primitive. The grid is the model for services; PB capability-repos
[CR029](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md#cr029--two-axes-audience-layers-and-planes-below-thin-products)
stays the model for the app's code layers, and the two map onto each other (DESIGN § 1).  
**Rationale:** Listing services one by one (storage, relay, notifications) misses what wasn't thought of and mixes
different things under one name. Asking what a central server did, for whom and for how long, gives a closed space to
check against.  
**Alternatives rejected:** a list of services from today's code (it bakes in its gaps); CR029's two axes alone (they
cover communication; services also keep, find, compute and attest).

## NS002 — Notifications are a property of Move; the mailbox and the live relays are separate services

**Date:** 2026-11-29  
**Status:** Accepted (Hongwei, 2026-11-29)  
**Decision:**
1. A notification is not a service of its own: it is *subscribe* (Find plus Move) and *wake* (a tiny signal to a
   sleeping device), available on every Move cell. The wake stays opaque (PB push-notifications
   [P001](https://github.com/people-post/pp-dude/blob/main/projects/push-notifications/DECISIONS.md#p001--opaque-wake-only),
   [P021](https://github.com/people-post/pp-dude/blob/main/projects/push-notifications/DECISIONS.md#p021--the-relay-pushes-by-wakehint-and-urgent-no-message-class-is-sent));
   the push gateway is the org's bridge to the platforms' push services and carries no content
   ([P002](https://github.com/people-post/pp-dude/blob/main/projects/push-notifications/DECISIONS.md#p002--no-commercial-push-saas)).
   PB profile-model PM014's "the push gateway is a provider's service" is read this way: a bridge the provider runs,
   not a Move service.
2. The **mailbox** (store-and-forward, priced as bytes × time) and the **circuit and media relays** (live hops, priced
   as bandwidth) are separate services with separate prices, limits and privacy statements, as PB p2p-mesh
   [N017](https://github.com/people-post/pp-dude/blob/main/projects/p2p-mesh/DECISIONS.md#n017--split-n4-media-sfu-first-message-relay-separate-pricing-later)
   and [N018](https://github.com/people-post/pp-dude/blob/main/projects/p2p-mesh/DECISIONS.md#n018--blind-mediarelay-bandwidth-budgets-volunteer-default-on)
   already split them. Files through a relay (PN node-relay
   [NR010](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr010--messages-carry-no-files-files-are-a-relay-service-of-their-own))
   are deferred Move. *(Amended 2026-12-18, [NS017](#ns017--one-store-opaque-blobs-holders-a-lifetime-and-a-read-rule-per-hold):
   a file waiting to be fetched is a blob in the store with an expiry; there is no separate files service.)*
3. Names (amended 2026-11-29, Hongwei; [contracts/relay § Names](../../contracts/relay/README.md#names); DESIGN § 7):
   a **relay** is a provider's serving endpoint that accounts register with; the **mailbox** is one of its services
   (store-and-forward; "message relay" is retired); **circuit relay**, **media relay** and **ledger relay** are always
   written in full.

**Rationale:** Store-and-forward decouples in time, forwarding in space; one name for both hid that they cost and
reveal different things. Treating notifications as a service would have built them for messages only.  
**Alternatives rejected:** a notification service per product; one "relay" service with one price.

## NS003 — Four layers; nodes are trusted for availability, never for truth or value

**Date:** 2026-11-29  
**Status:** Accepted (Hongwei, 2026-11-29)  
**Decision:** The ledger holds shared truth (order, time, value, rules, uniqueness, proofs); banks and exchanges hold
fast value; nodes provide data and availability (Move, Keep, Find, Compute, community sequencing, keepers,
watchtowers, delegates); devices hold keys, private state and private groups. A node is never trusted for truth or
value: what it could lie about is checked on the ledger (anchors, bonds) or is encrypted. A layer is a role, not a
machine: the ledger role runs inside core pp-node (PL platform-integration
[PI001](https://github.com/people-post/pp-ledger/blob/main/projects/platform-integration/DECISIONS.md#pi001--a-ledger-role-runs-on-the-nodes-mesh-runtime)),
and one provider may run several roles (PB profile-model
[PM014](https://github.com/people-post/pp-dude/blob/main/projects/profile-model/DECISIONS.md#pm014--providers-run-services-an-account-registers-once-per-provider)).  
**Rationale:** It widens PB multi-device-account
[M023](https://github.com/people-post/pp-dude/blob/main/projects/multi-device-account/DECISIONS.md#m023--account-state-a-recovery-phrase-is-the-root-an-encrypted-account-locker-any-provider-can-hold)
§1 ("trust is the account key; availability is an untrusted, encrypted locker any provider can hold") and PB
multi-relay [MR003](https://github.com/people-post/pp-dude/blob/main/projects/multi-relay/DECISIONS.md#mr003--cross-relay-delivery-is-an-account-signed-send)
(no trust between relays) to every service. Each layer does what its properties suit: the ledger is slow, global,
public and final; banks are fast and accountable; nodes are many and replaceable; devices are private.  
**Alternatives rejected:** trusted operator nodes (one bad operator breaks every user of it); everything on the ledger
(too slow, too public, a fee per event).

## NS004 — What naturally fits the ledger goes to the ledger

**Date:** 2026-11-29  
**Status:** Accepted (Hongwei, 2026-11-29: "if any feature naturally fits in ledger, we will leave it to the ledger
even though we don't have it today, including smart contracts or zero knowledge proof")  
**Decision:** Custody and escrow, dispute, bonds and slashing, names, credentials and revocation, anchored
commitments, private tallies, and the locks and timeouts payment channels need are ledger features, specified in PL
ledger-services (LS decisions), even where pp-ledger lacks them today. Nodes do the fast, local half and anchor it
(DESIGN § 3). Limits stated plainly:
- bonds, slashing, smart contracts and zero-knowledge proofs are new pp-ledger work (there is no slashing today);
- the epoch seed is not randomness for value (the beacon can predict it; it changes once per epoch) until a verifiable
  random function or commit-reveal exists;
- each network's ledger is chosen by its network card (PB profile-model
  [PM013](https://github.com/people-post/pp-dude/blob/main/projects/profile-model/DECISIONS.md#pm013--the-ledger-network-is-a-choice-of-its-own-pinned-by-network-card)),
  so no service depends on our network's ledger.

**Rationale:** One place for truth and value, instead of each service inventing its own escrow, timestamp or registry
with weaker guarantees. Names already head there (PB p2p-mesh
[N029](https://github.com/people-post/pp-dude/blob/main/projects/p2p-mesh/DECISIONS.md#n029--name-directory-north-star-chain-later-http-now)).  
**Alternatives rejected:** a node or the org as the trusted third party (NS003); waiting to design a feature until the
ledger has it.

## NS005 — Services that keep data or act for accounts are pp-node-plus add-ons

**Date:** 2026-11-29  
**Status:** Accepted (Hongwei, 2026-11-29)  
**Decision:** Core pp-node stays stateless and holds nothing for anyone (PN node-relay
[NR001](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr001--two-tiers-pp-node-and-pp-node-plus-one-build-for-every-add-on)).
Every Keep service (a personal store, group files, public hosting), the community sequencer, keepers, watchtowers and
delegates are pp-node-plus add-ons: each its own capability, off by default, offered by its owner under the
per-service contract (PN node-services). **This amends PB multi-device-account M023 §6's 2026-10-30 amendment ("pp-node
holds no lockers") for pp-node-plus:** a plus node may offer Keep, account lockers included. Core pp-node still holds no
lockers. M023 §6's reasons become requirements of every Keep service: a stated durability (and what happens when the
operator stops), quotas, abuse handling, and redundancy across providers so losing one node never loses an account.  
**Rationale:** Keep is a whole row of the grid; leaving all of it to the org's relay makes the org a dependency
(post-release-1 direction: org services are defaults, not dependencies). NR001 already puts "a service that keeps data
or acts for accounts" in pp-node-plus. The duties M023 §6 named are real; they belong to the operator who chose to
offer the service, not to every node.  
**Alternatives rejected:** keep M023 §6 for every node (Keep would stay the org's alone); Keep in core pp-node (every
node would take on durability duties unasked).

## NS006 — Groups by kind: private groups and communities

**Date:** 2026-11-29  
**Status:** Accepted (Hongwei, 2026-11-29)  
**Decision:** A group's kind is chosen at creation and never changes silently.
- A **private group** is today's group: pairwise ciphertexts (PB e2e
  [E022](https://github.com/people-post/pp-cpp-comms/blob/main/projects/e2e-message-crypto/DECISIONS.md#e022--group-e2e-pairwise-sender-keys)),
  the owner-signed roster (comms group-chat
  [G012](https://github.com/people-post/pp-cpp-comms/blob/main/projects/group-chat/DECISIONS.md#g012--owner-signed-roster-statement-any-online-member-can-relay-it),
  [G018](https://github.com/people-post/pp-cpp-comms/blob/main/projects/group-chat/DECISIONS.md#g018--members-and-admins-sign-roster-changes-on-top-of-the-owners-statement)),
  per-sender order (`sender_seq`, comms group-chat
  [G006](https://github.com/people-post/pp-cpp-comms/blob/main/projects/group-chat/DECISIONS.md#g006--membership-authority-vs-message-sync)),
  no sequencer, no anchor, and
  [G014](https://github.com/people-post/pp-cpp-comms/blob/main/projects/group-chat/DECISIONS.md#g014--group-size-limit-50-and-refused-accept)'s
  limit of 50 (Kenneth's; a change is his). Causal order across senders is later work.
- A **community** is sequenced by a node (NS005) from the start, its log anchored on the ledger; its membership and
  activity may be visible or public, and it may have a public directory and public join. For communities only, this
  lifts comms group-chat
  [G017](https://github.com/people-post/pp-cpp-comms/blob/main/projects/group-chat/DECISIONS.md#g017--open-groups-roles-and-two-presets)'s
  "no group directory or public join, for now" and G006's rejection of a sync authority.
- Growing past the limit is explicit: the owner proposes turning the group into a community, the app says what
  changes (the node will see who's in it), and members consent or leave. Until then, G014's refusal stands.
- Later, not at launch: a private group on a sequencer that sees only ciphertext.

**Rationale:** Small groups keep their privacy by having no server that knows them; large groups need an orderer and
can afford to be less private, or are public by nature. A group that turned into the other kind without asking would
break what its members agreed to.  
**Alternatives rejected:** one kind for all sizes (either private groups lose privacy or large groups can't scale);
converting automatically at a size.

## NS007 — A community's encryption is its own decision

**Date:** 2026-11-29  
**Status:** Open (Hongwei agreed on 2026-11-29 that it is a decision of its own, still to be designed)  
**Decision:** PB e2e E022 (pairwise sender keys; no single group key; no plaintext group relay) and PB chat-storage
[D090](https://github.com/people-post/pp-dude/blob/main/projects/chat-storage-and-memory/DECISIONS.md#d090--no-publicrelay--plaintext-direct-wire)
stay as they are, for private groups and direct chats. A community gets its own encryption decision before it is
built. Candidates: sender keys rotated on membership change; MLS (which E022 deferred); plaintext for communities that
are public by nature.  
**Rationale:** N pairwise copies don't scale to a community, and a community's sequencer sees membership anyway; but
choosing here would decide too early.

## NS008 — Banks are the fast value tier, custodial first

**Date:** 2026-11-29  
**Status:** Accepted (Hongwei, 2026-11-29)  
**Decision:**
1. Banks and exchanges hold everyday balances off the ledger and settle on it. They start **custodial**, with proof of
   reserves anchored on the ledger (each customer can check their balance is included), a bond slashed if the proof
   fails, and small default limits. The ledger's locks and timeouts are designed so non-custodial payment channels,
   with watchtowers as a node service, can come later.
2. **Settlement is bank first, ledger final.** Metering of node services and admission deposits bill bank accounts,
   never a ledger transaction per event; a bank lets a deposit leave its books only at finality (PL finality). This
   replaces the settlement wording of PB p2p-mesh
   [N022](https://github.com/people-post/pp-dude/blob/main/projects/p2p-mesh/DECISIONS.md#n022--libp2p-investment-http-settle-preferred-chain-backup)
   ("HTTP settle preferred; chain backup") and
   [N010](https://github.com/people-post/pp-dude/blob/main/projects/p2p-mesh/DECISIONS.md#n010--monetization-per-capability-pricing-primary-paid-jobs-secondary)
   item 1 ("on-chain settlement"), and rules out relay escrow (PB pricing P001 item 9, P002 item 5).
3. **Custody is a bank hold first,** as the exchange's orders already hold funds at the bank; ledger escrow later, for
   uses that must not rely on trust in the bank.
4. Billing relay bytes never becomes a per-message charge to contacts (PB pricing
   [P001](https://github.com/people-post/pp-dude/blob/main/projects/pricing/DECISIONS.md#p001--initiation-floor--media-quote-gates-no-payment-rails-yet)).

**Rationale:** The ledger's fee and finality make it wrong for per-event payments; a custodial bank is the simplest
fast tier, and proof of reserves plus a bond make it accountable. Channels remove the custody risk but cost a design
and watchtowers; they can wait.  
**Alternatives rejected:** channels first; per-event ledger payments; relays holding escrow.

## NS009 — Credits price and hold balances; the ledger token settles

**Date:** 2026-11-29  
**Status:** Accepted (Hongwei, 2026-11-30)  
**Decision:**
1. **One unit.** `pp_credit` (fixed for good as the currency's protocol id, PB release-compatibility
   [RC017](https://github.com/people-post/pp-dude/blob/main/projects/release-compatibility/DECISIONS.md#rc017--p0s-decisions-a-clean-local-start-the-currency-id-fixed-two-features-after-release-1)
   item 2) is what service prices (PN node-relay NR011), offers and the balances users see are in. How an amount reads on a
   screen is [NS021](#ns021--an-amount-reads-in-its-tokens-units-six-decimals-pp-token-for-now).
2. **Fixed at 1:1 with the ledger token,** minor unit for minor unit: one `pp_credit` minor unit is the ledger token's
   smallest unit, so the peg needs no rounding. A bank's credits are its liability, backed 1:1 by tokens it holds
   (NS008's proof of reserves); the ledger token keeps its own `tokenId` on the ledger.
3. **Who owes it is named on the payment, not in the unit.** A payment says how it settles: at a bank (the bank's id)
   or on the ledger. A second bank is the same unit with another issuer, not a new currency. A payee accepts by a list
   of issuers it trusts (default: the default bank and the ledger), without changing its prices.
4. **Services price only in `pp_credit`.** Other tokens (issued on the ledger or elsewhere) do not price services. When
   they matter, the payer's side converts through an exchange (NS008) and the payee still receives `pp_credit`.

**Consequence:** pp-dude's payment promise (pricing P002) carries `currency` but no issuer: it needs a settlement
field (the bank's id, or the ledger) before real payments ship, a signed-format change.  
**Rationale:** Prices and balances need one stable unit apps can show; settlement needs the ledger's token. Keeping
them apart lets the bank tier absorb the ledger's fees and finality. A credit at one bank is a claim on that bank, so
the issuer must be visible where risk is decided (the payee's acceptance), while the unit stays one.  
**Alternatives rejected:** one currency id per bank (prices would change with the issuer); a floating rate between
credits and the token (users would see value move); pricing services in any token (exchange rates and volatility in
the app).

## NS010 — Deadlines in layers, lazy first

**Date:** 2026-11-29  
**Status:** Accepted (Hongwei, 2026-11-29)  
**Decision:**
1. **Lazy:** a condition such as an expiry or a validity is evaluated against ledger time when read, with no
   transaction. A read that moves value uses the finalized height (PL finality
   [FN007](https://github.com/people-post/pp-ledger/blob/main/projects/finality/DECISIONS.md#fn007--each-blocks-header-carries-when-it-is-final)).
2. **Claimable after T:** a value-moving contract is claimed by its beneficiary.
3. **Bounty keepers:** where the beneficiary can't be expected to act (a delegate's work, a refund to someone
   offline), the contract carries a small fee for anyone who triggers it after the deadline. Keeping is a pp-node-plus
   service (NS005).
4. **Ledger timers,** applied by block producers, for a short list of system actions. The ledger already runs some
   (account renewals, each paying for the period after it; recovery takeovers, PL account-recovery
   [AR005](https://github.com/people-post/pp-ledger/blob/main/projects/account-recovery/DECISIONS.md#ar005--applied-at-an-epochs-first-block-after-its-records);
   removing miners that miss their slots). New ones are paid when created.

**Rationale:** A ledger contract is passive. Most deadlines need no action at all if read lazily; the rest are cheapest
when whoever benefits acts. Automatic timers cost every block producer work, so they stay few.  
**Alternatives rejected:** ledger timers for every deadline; a trusted scheduler node.

## NS011 — Reputation stays each user's own view; the ledger holds attested facts

**Date:** 2026-11-29  
**Status:** Accepted (Hongwei, 2026-11-29)  
**Decision:** No shared reputation score. PB p2p-mesh
[N032](https://github.com/people-post/pp-dude/blob/main/projects/p2p-mesh/DECISIONS.md#n032--node-versions-claims-only-exclude-verification-promotes)
item 8 stands: scores are local. What's shared are facts others vouched for: signed receipts, anchored tallies that
name their log (PB social-posts
[S009](https://github.com/people-post/pp-dude/blob/main/projects/social-posts/DECISIONS.md#s009--counts-are-always-as-seen-by)),
credentials. Each client scores them itself; standing as an admission proof is the receiver's own view.  
**Rationale:** A shared score is a target for fake ratings; attested facts can be checked, and each client can weigh
them its own way.  
**Alternatives rejected:** a global reputation on the ledger.

## NS012 — Tiers by aim: group ordering and admission cost first

**Date:** 2026-11-29  
**Status:** Proposed  
**Decision:** Services are built in aim tiers: 1 communication (mailbox, circuit and media relays for pairs and groups, wake,
names and presence to an audience, personal store, group membership and ordering, admission cost); 2 item exchange
(rich queries, public listings, settlement, custody, standing, dispute); 3 richer apps; later, streaming at scale,
games and bridges (DESIGN § 4). Group membership and ordering is designed first (the most shared primitive, seven of
fourteen products), and admission cost is tier 1, not a pricing add-on.  
**Rationale:** Hongwei's aim is essential services, communication then item exchange. Without admission cost every
open Move cell attracts spam; item exchange needs custody and dispute, which communication doesn't.

## NS013 — The simplest option first, room for the stronger one later

**Date:** 2026-11-29  
**Status:** Accepted (Hongwei, 2026-11-29)  
**Decision:** Each choice starts with the simplest option that works and keeps the door open for the stronger one:
lazy deadlines before ledger timers, custodial banks before channels, bank holds before ledger escrow, two clear group
kinds before a middle one. This is the rule PN node-relay
[NR011](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr011--ownership-and-offers-ready-for-org-accounts)
("keep the door open at no cost"), PB pricing P001 (gates and wire exist so the free and paid paths don't fork) and PB
p2p-mesh N029 (one interface, HTTP now and the chain later) already follow.  
**Rationale:** Every stronger option costs design, code and users' understanding; paying for it before it's needed
delays the essential services.

## NS014 — Six user-facing service types, shown by type and by provider

**Date:** 2026-11-29  
**Status:** Accepted (Hongwei, 2026-11-29: "Keep all six")  
**Decision:** Users see services as six types, each named by its promise: **Reach**, **Keep**, **Find**, **Help**,
**Value**, and **Host** for owners (DESIGN § 4b). Every service names the one type it belongs to (pp-node node-services
SV008). The app shows them two ways, by type and by provider (one registration per provider, pp-dude profile-model
PM014), answers for each who provides it, what is promised and what it costs, and says in one line what a user loses
while a type has no provider. The same types are what a node's owner offers.  
**Rationale:** The grid is for designing services; users need a few promises they can choose providers for. Six
types cover the aim tiers (Reach is communication, Value is item exchange, Keep and Find serve both) and the owner's
side (Host), without exposing cells.  
**Alternatives rejected:** showing services one by one (too many, and they change); fewer types (Help into Keep, Host
into Reach), which would hide what a community owner and an assistant need.


## NS015 — Egress: a Reach service for a VPN on Amp

**Date:** 2026-11-30  
**Status:** Accepted (Hongwei, 2026-11-30): the defaults for a later second app; nothing is built  
**Decision:** A later second app may be a **VPN on Amp and the mesh**: a device's traffic carried over Amp to a node
that sends it on to the internet. PB capability-repos
[CR005](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md#cr005--move-a-capability-only-when-a-second-app-needs-it)
and [CR020](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md#cr020--secure-delivery-below-messaging-and-realtime)
already anticipate its "VPN client". Its defaults:
1. **The exit is a pp-node-plus add-on named `egress`,** off by default, offered by its owner like every add-on
   (NS005; PN node-services
   [SV001](https://github.com/people-post/pp-node/blob/main/projects/node-services/DECISIONS.md#sv001--core-holds-nothing-for-anyone-every-stateful-service-is-a-plus-add-on)),
   filling in the per-service form
   ([SV002](https://github.com/people-post/pp-node/blob/main/projects/node-services/DECISIONS.md#sv002--every-service-fills-in-one-form))
   in its own folder ([SV007](https://github.com/people-post/pp-node/blob/main/projects/node-services/DECISIONS.md#sv007--the-relay-role-lives-in-capabilitiesrelay-each-service-in-a-folder-of-its-own)).
   Not "exit": that word is already a part of SV002's form (how a user leaves with their data). PN node-relay
   [NR001](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr001--two-tiers-pp-node-and-pp-node-plus-one-build-for-every-add-on)'s
   third-build rule holds (Hongwei: "the exit's legal exposure may qualify later; an add-on for now").
2. **An L4 proxy, not an L3 tunnel.** Each TCP connection is its own Amp stream and each UDP flow its own datagrams;
   the egress opens plain sockets for them. Amp's datagram is at most 1 232 B of UDP payload, and a direct link
   carries 1 203 B of payload, a nested link less (1 168 B; pp-cpp-amp
   [A029](https://github.com/people-post/pp-cpp-amp/blob/main/docs/architecture/DECISIONS.md#a029--a-smaller-packet-one-sealed-header-derived-nonces-no-second-tag)):
   below IPv6's 1 280 B minimum, so IP packets would not fit whole. L4 carries byte streams and needs no root on the
   egress (no TUN device, no raw sockets).
3. **Who may use an egress:** the owner's own account first; then friends, by invite (PN node-relay
   [NR008](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr008--admission-by-invite));
   then paid (an offer with a price, [NR011](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr011--ownership-and-offers-ready-for-org-accounts),
   billed as NS008). The egress admits by the provider's receipt naming `egress` (NS016).
4. **The VPN client is a new repository from day one,** pinning pp-cpp-core and pp-cpp-mesh (PB capability-repos
   [CR027](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md#cr027--layered-repos-each-born-on-demand-instead-of-one-capabilities-repo):
   repositories born on demand); not a target of pp-dude.
5. **Egress is type Reach** (NS014), its promise widened to reaching out ("People can reach me, even when I'm away,
   and I can reach the internet through a node I trust"), not a seventh type. Its cell is Move·self·live, and it is
   the first **bridge** (DESIGN § 2, primitive 10): to the internet outside the network.

**Open risks** (not decided; each needs an answer in the egress's form before it ships):
- **Exit operators' legal and abuse exposure:** traffic leaves from the owner's address, and complaints land on the
  owner. The owner-and-friends default limits it; paid or wider use needs an abuse policy, a privacy statement on
  logs, and limits as settings.
- **iOS:** a system-wide VPN needs a Network Extension (packet tunnel) entitlement and App Store guideline 5.4 (VPN
  apps). The packet tunnel hands the client IP packets, so the client turns them into L4 flows itself (a userspace
  TCP/IP stack); the egress stays L4.
- **Android:** `VpnService` hands the client IP packets from a TUN descriptor (one VPN at a time); the same userspace
  stack.
- **Desktop:** a TUN device needs administrator rights; a local SOCKS proxy needs none, but covers only the apps that
  use it.
- **Volunteer circuit relays' bandwidth:** an egress the client can't dial directly is reached through circuit relays,
  whose volunteer default scopes are `link`, `site` and `social`, `public` only paid and opted in (PB p2p-mesh
  [N023](https://github.com/people-post/pp-dude/blob/main/projects/p2p-mesh/DECISIONS.md#n023--relay-scope-and-domain-bridging-not-geography-tiers),
  [N018](https://github.com/people-post/pp-dude/blob/main/projects/p2p-mesh/DECISIONS.md#n018--blind-mediarelay-bandwidth-budgets-volunteer-default-on)'s
  budgets). A VPN's bulk traffic would use them up; it needs its own budget, or a direct or paid path.

**Rationale:** The exit keeps data for no one, but it acts for accounts and carries their traffic under its owner's
address: an add-on its owner chooses, never core. An L4 proxy fits Amp's datagram as it is and runs as a plain
process; the device side, which gets IP packets on mobile anyway, does the conversion. Reach already promises getting
bytes between people; reaching out is the same promise from the other side, so users get no new type to learn.  
**Alternatives rejected:** an L3 tunnel (packets above Amp's datagram, root on the egress); egress in core pp-node
(core holds nothing and acts for no one, NS005); a third build now (NR001: not until its dependencies, size or
security surface are of another order); "exit" as its name; a seventh type; the VPN client inside pp-dude.

## NS016 — The provider receipt: one registration every service of the provider accepts

**Date:** 2026-11-30  
**Status:** Accepted as PB profile-model PM014 (Hongwei, 2026-11-29); this entry is its format (Hongwei, 2026-11-30),
not frozen until its vectors  
**Decision:** The receipt PM014 chose (option A) is [contracts/relay/PROVIDER_RECEIPT.md](../../contracts/relay/PROVIDER_RECEIPT.md):
- **The record:** provider, signer, account, services (`all` or a list), a receipt id, `issued_at`, `expires_at`, the
  extension area; signed as `"pp-browser:provider-receipt" 00 ‖ u8 1 ‖ …`. Account-level: the request's own
  signature proves the account (its key) or a device on its card (a device key, the card listing it), as
  multi-device-account M006, now per provider.
- **Who signs:** the provider's own key, or the certified signing key of a relay the provider owns (proven both ways,
  NR011), so a registrar that never holds the owner's account key can issue receipts. An organisation's key set and
  delegates come later in the reserved `authority` entry, with no format change.
- **Short-lived:** 7 days, renewed by the app with 2 left; at most 30.
- **Revoke:** a signed record (`provider-receipt-revoke`) that every service of the provider honours: receipts of
  that account issued at or before `revoked_at` are refused. Not NR008's revoke, which is a call to one relay signed
  by the owner's key; a relay that takes that call issues the receipt revoke to the provider's other services.
- **The transition** (PM014's option C, the relay as registrar and the relay-minted LLM token) stays per provider
  until its registrar answers register/finish with a receipt.
- Every service that needs registration checks it in-process: the relay protocol (`relay`), the LLM gateway (`llm`),
  an egress (`egress`, NS015). It answers the form's **admission** part (SV002) for services after the mailbox.
- **Vectors:** pp-cpp-core writes `provider_receipt_vectors.json` with its first implementation; the contract lists
  the cases.

Settled (Hongwei, 2026-11-30): the relay's signing key is the provider's day-to-day signer (the alternative, every
receipt signed by the owner's account key, makes renewal wait for the owner's app); the lifetime is 7 days; the org
stays on the transition (the relay as registrar) until organisation ids exist.  
**Rationale:** One record checked in-process gives a fleet of servers and one node the same answer with nothing
shared at runtime (PM014). Reusing the relay certificate's signing key and the two-way ownership adds no key and no
format to certify it.  
**Alternatives rejected:** an invite-length receipt (90 days: a revoke that misses a service would last months);
NR008's revoke call for every service (it names one relay); a new delegation record now (the certificate already
certifies a hot key; organisations get theirs in the `authority` entry).

## NS017 — One store: opaque blobs, holders, a lifetime and a read rule per hold

**Date:** 2026-12-18  
**Status:** Accepted (Hongwei, 2026-12-18). The bytes are [contracts/relay/STORE.md](../../contracts/relay/STORE.md),
accepted the same day  
**Decision:** Keeping data on a node is one service, the **store**, whatever the data is for. It does not know the
use: a file waiting to be fetched, a person's own files and a public photo are the same thing to it.
1. **The node stores blobs only.** A blob is immutable, opaque bytes. The node never knows or asks whether they are
   sealed. A **file** is an app's record that points at a blob (a name, a type, a key); the node holds no such record.
   Anything that changes (a current picture, a folder) is a signed record that points at blobs, never a blob.
2. **One id rule.** A blob's id is a hash of its bytes as stored, which the node checks when it takes them. The hash
   is a tree over fixed chunks, so one chunk can be checked against the id alone: a reader checks what it gets as it
   arrives, and a holder checks that a provider still has a blob by asking for one chunk.
3. **Holders.** An account holds a blob for a lifetime (an expiry, or until it lets go) against its quota. Holding
   bytes the node already has needs no upload. A blob lives while anyone holds it.
4. **One read rule per hold:** the provider's accounts, or anyone. An operator decides whether its node lets anyone
   be chosen at all (nobody by default, the owner, or its accounts). The operator's duties (withholding a blob,
   taking reports, a bound on what strangers fetch) attach only to holds that anyone may read.
5. **What the uses get without the node knowing them.** Sealed data has a fresh key, so its bytes and its id are its
   own, known only to those told. Public data with the same bytes has the same id and is stored once however many
   hold it; a signature belongs to the record that points at the blob, not to the blob.
6. **Plans by quota.** A provider's price covers a quota; nothing is metered. "Until it lets go" means no expiry
   while the holder's time with the provider is paid, not a promise that a node lasts.
7. **When it ends.** An account whose paid time ended, or that was removed, adds nothing more and can still read and
   let go for a grace period the provider states; then its holds end. A provider that stops says when, in a signed
   notice. A node lost without notice loses what only it held: an app that wants a blob safe keeps it with more
   than one provider and checks them.
8. **One contract, two transports.** It is written apart from its transport, as the relay protocol is. A node serves
   it over Amp first.

**Rationale:** A node that holds sealed bytes for an account for a time does one thing; how long, who may read and
who pays are settings of a hold, not different services. One contract means one engine on a node, one client in an
app, and a reference that names content and not a place, so moving to another provider is putting the blob there
again. Cloud object stores work this way; what is added here is that the id proves the bytes, so a provider need not
be trusted for them.  
**Alternatives rejected:** a files service for delivery and a personal store apart (two engines and two contracts
for one mechanism, and a file a reader wants to keep must be uploaded again); two kinds of blob, sealed and public,
with their own id rules (the node would know the use); the key made from the content, so that equal private files
share storage (a node could test who holds a known file); an id made from a file's key, to leave a released
message's reference unchanged (a workaround in every call; a new reference version carries the id instead, sent only
when every reader understands it); one blob per part of a large file (the tree hash already lets a reader check and
resume by chunk).


## NS018 — A node contacts only who contacts it and the parties its operator named; a host asks a node only for what it offers

**Date:** 2026-12-19  
**Status:** Accepted as a direction (Hongwei, 2026-12-19). Not built. The settings and the owner's words are
pp-node's to write, the mesh's rules pp-cpp-mesh's  
**Context:** A home node that was reached directly still reserved a place on two public seeds about once a minute,
and a seed dialled it every 60 seconds to ask for a service it does not offer. Two causes. The organisation's seeds
are compiled into a node, and a node uses them whether it needs them or not. And every host treats every listed node
as a seed for everything, so the asking grows as every host times every listed home node. Someone may also want to
run a node only to receive and to serve its own accounts, sending nothing out on its own.  
**Decision:** one rule, seen from the node and from whoever asks it.

1. **The node's side.** A node contacts only who contacts it, and the parties its operator named, each for a named
   purpose. Nothing else is built in.
2. **Helpers.** The public nodes a node may use: to look others up, to have its reach checked from outside, and to
   hold a place where it can be reached when it cannot be dialled (parking). A node parks on its helpers and on no
   other node. Not set: a default list, the organisation's seeds, written where the operator sees it and can replace
   it. Empty: none. Any node that offers the service can be a helper; the organisation's are a default, not a
   dependency.
3. **Listed.** Whether the node tells the world it exists: its directory row, and a heartbeat or a DHT record only
   where the operator turned those on. A node that is not listed is found by those it serves from what they
   already hold (its address in a relay link and in their cards). It is not announced, but it is not secret: whoever
   can read the card of someone it serves can read its address there.
4. **Two settings, no mode.** They are independent, and each has one meaning. Both on is today's node. Helpers
   without listing is a home that cannot forward a port and wants no stranger to find it. Neither is a **private**
   node: it contacts nobody on its own, and its page says so.
5. **Helpers are used on need.** A node whose reach is known to be direct does not park. A direct link that
   someone outside the home network opened unasked is itself proof of reach (which links count is the mesh's to
   say: not a relayed or punched one, and not an answer to something the node sent first); a helper is asked to
   check only when the node has seen none in the period, and a node without helpers gets its answer this way
   alone. It looks others up only when it has someone to dial: looking up in the background belongs to taking part
   in the DHT, which is the operator's choice. It calls a backend only to publish its row; a note that an update is
   due rides that call's answer, and a node that is not listed learns it from its owner's app. This point is where
   a node is to get to, not what released nodes do.
6. **The asking side.** A host asks a node only for what the node says it offers: a DHT question only of a row that
   says it serves the DHT, a parking place only from one that says it relays. A listed node is not a seed for
   everything. The parties an operator named are asked whatever their rows say. "Not served" is remembered with
   growing waits, and forgotten when the row changes what it offers. A row that does not say it offers a service is
   not asked for it: while a directory's rows do not carry the DHT flag, DHT questions go to named parties only. Whom a
   host parks on stays the host's own choice among those that offer it.
7. **A node says who it talks to.** Its status, on the page and from a shell, lists every outside party it contacts
   or that contacts it on a schedule, with the purpose. A private node's page says what it gives up: reach behind a
   router without a forward or a mapping; being found again after its address changes, unless it has a stable name;
   being found by strangers; a second opinion on its reach.
8. **Router mapping stays automatic.** The router is the home's own device, and a mapping tells nobody outside
   anything. The page says the port is open.
9. **Later parties follow the same rule.** A service that wakes phones is one more named party when a node relay
   uses one (none does today: an account on a node relay receives on a phone while its app is open). Payment
   networks are already named by the operator in its offers.

**Rationale:** The organisation's services are defaults, not dependencies, and a default the operator cannot see is
a dependency. A node that helps nobody should cost nobody a dial, and a node that offers nothing to strangers should
not be asked by them. Two settings cover the three kinds of node people run, and everything else a node does
outward derives from them, so an operator need not know the mesh to choose. Saying who the node talks to makes the
choice checkable.  
**Alternatives rejected:** one "private mode" (it hides two things, and makes a home that cannot forward a port
choose between being reachable and being unlisted); a switch per behaviour (parking, the reach check, lookups, the
row, the heartbeat: the operator would have to know what each is for); a "serves the directory" flag on a row (no
node can turn that on today; the flag comes with the capability); keeping the seeds compiled in with an override
(the default stays invisible).  
**Where it is built:** pp-cpp-mesh (the asking side; parking and lookups from named helpers only; the reach answer
from links seen) and pp-node's home-node project (the two settings, the page's words, the list of parties).

## NS019 — The store over HTTPS: the same store, with the bytes by chunk

**Date:** 2026-12-24  
**Status:** Accepted (Hongwei, 2026-12-24). Not built. The bytes are [contracts/relay/STORE.md § Over HTTPS](../../contracts/relay/STORE.md#over-https)  
**Context:** The store ([NS017](#ns017--one-store-opaque-blobs-holders-a-lifetime-and-a-read-rule-per-hold)) was
written apart from its transport and given an Amp binding. A relay reached only over HTTPS keeps files for days,
not for as long as they are wanted, and nothing it keeps can belong to a group. The first need is small and
long-lived: a group's picture, which a member who joins a year later must still find. The same store on such a
relay means an app keeps a long-lived file one way everywhere, and a blob id names the same bytes at each provider.  
**Decision:** a relay may serve the store over HTTPS, and it is the same store.

1. **Nothing of the model changes:** the blob id, holds, lifetimes, read rules, gates, limits and refusals are
   NS017's. The signed bytes are the same and so are their vectors. The audience is the relay's PeerId on both
   transports.
2. **The calls that move no bytes** are plain requests with the call's body.
3. **A chunk is put by one request** that carries the signed open and the chunk's proof beside the bytes. HTTP has
   no channel, so there is no session to ride. One open serves any chunk of its blob while the relay takes its
   timestamp: only bytes that check against the id are ever taken, so nothing is gained by binding an open to a
   chunk, and a signature per megabyte is saved. A client signs a fresh open every 60 seconds, so it need not know
   a relay's time window.
4. **Chunks are fetched from URLs the relay gives,** each with its proof. A read may begin for a short stated time,
   60 to 300 seconds. Where a relay keeps the bytes is then its own matter, and the relay need not carry them
   itself. The reader trusts no URL: https only, a host that is the relay's own or public, nothing sent that names
   it, no redirect, no more than the chunk's length, every chunk checked against the id.
5. **A relay says it has no store over HTTPS by answering 404,** and what it offers in `store-list`'s `usage`. No
   new call announces it.
6. **Over HTTPS every link counts as direct.**

**Consequences:** a URL already given cannot be taken back, so a blob withheld or released can still be begun
through it for up to its stated time, 300 seconds at most. Accepted: the time is short, and the reader already had
the right to read when it asked. The host a URL names, which may not be the relay, learns the reader's address and
when it read; for a blob many read, that is each of them. It learns no account, and the relay chose it. The "4 in
flight" bound is the client's to keep; a relay that cannot count requests in flight bounds by rate and answers
`rate_limited`.  
**Alternatives rejected:** a second store contract for HTTPS relays (two models, and a blob id that means two
things); the relay carrying every chunk itself on a get (it would fix where a relay may keep its bytes); a session
token given by an open call (state to keep and expire, for nothing a signature does not already give); one upload
URL per chunk given by the relay (the relay would keep bytes it has not checked).  
**Where it is built:** the relay that serves it; the client in pp-cpp-core beside the Amp one; a first use in
pp-cpp-comms.

---

## NS020 — The store asks of a relay only what a client can check

**Date:** 2026-12-25  
**Status:** Accepted (Hongwei, 2026-12-25). Amends [NS017](#ns017--one-store-opaque-blobs-holders-a-lifetime-and-a-read-rule-per-hold) and
[NS019](#ns019--the-store-over-https-the-same-store-with-the-bytes-by-chunk); the text is
[contracts/relay/STORE.md § What a client counts on](../../contracts/relay/STORE.md#what-a-client-counts-on)  
**Context:** The store's contract said what a relay does with a blob where no client sees it: that it removes the
bytes when the last hold ends, keeps one copy, bounds reads, and lets a URL run out. A relay that does otherwise
cannot be told from one that keeps to it, and a relay that means harm keeps what it was given whatever a contract
says. An app's safety was never in those lines: it seals what is not public and checks every chunk against the id.
Lines nobody can check fix how a relay is built for nothing in return.  
**Decision:** the contract requires of a relay only what a client can check: the answers it gives and the bytes it
serves. The rest is written as what a relay does or may do, and no app depends on it.

1. **Stays required:** the blob id, chunks and proofs; the calls, their answers and refusals; that an account with
   standing gets a blob by its id without holding it; that the unsigned open is never given a blob no hold marks
   `anyone`; that a blob whose last hold has ended is given to no new asker; that each holder is charged the blob's
   full length; that a hold the relay took is not refused for quota while its upload goes on; that `store-report`
   answers `{}`.
2. **A relay may keep a chunk URL good for longer than it states.** `url_ttl_s` stays within 60 to 300 and is the
   least time, so clients built to NS019 read every such relay.
3. **The read rule says whom the relay gives a blob to,** not who can read the bytes after that.
4. **The end of a hold is the end of the hold and its charge.** Whether and when the bytes go is the relay's own
   matter.
5. **A relay may keep each holder's bytes apart** and ask a new holder for bytes it already has from another. An
   answer that stands at once told the asker that someone holds the blob; such a relay tells nobody.
6. **A relay may bound reads or not,** and may count an account's use roughly.
7. **A relay does with a report what it chooses,** nothing where nobody may publish.

**Consequences:** an app treats a URL as the bytes: it keeps one to itself, for one read, and never sends one on
or signs one. An app that lets a blob go does not tell its person the bytes are gone. Nothing changes for a client
built to NS017 and NS019: no call, no answer and no signed bytes differ, and the vectors stand.  
**Alternatives rejected:** `url_ttl_s` 0 for a URL with no end (clients built to NS019 refuse a get answer outside
60 to 300); leaving `store-report` out where nobody may publish (one more case for a client, for a path that costs a
relay nothing); a get for holders only (a file's readers and a group's members do not hold, and a relay would learn
who reads together).  
**Where it is built:** nowhere new. Relays and clients as they are keep to it.

## NS021 — An amount reads in its token's units: six decimals, "PP token" for now

**Date:** 2026-12-30  
**Status:** Accepted (Hongwei, 2026-12-30); amended 2026-12-31 (item 5: one and many, the names in Simplified
Chinese). Settles the "major unit, decided later" of pp-dude pricing P001 as amended
by release-compatibility
[RC017](https://github.com/people-post/pp-dude/blob/main/projects/release-compatibility/DECISIONS.md#rc017--p0s-decisions-a-clean-local-start-the-currency-id-fixed-two-features-after-release-1);
the text is [contracts/relay/PAYMENT.md § The price](../../contracts/relay/PAYMENT.md#the-price)  
**Context:** An amount on the ledger is an integer in a token's smallest unit, and `pp_credit` is the id of that
smallest unit of the native token, 1 to 1 ([NS009](#ns009--credits-price-and-hold-balances-the-ledger-token-settles)).
Three places wrote the same number for people in three ways: as whole smallest units, with two decimals, and with six.
They meet on a payment request, which one app shows and another takes
([PAYMENT.md § The payment request](../../contracts/relay/PAYMENT.md#the-payment-request)): the same request would
read a millionfold apart on the two screens.  
**Decision:**
1. **One reading everywhere.** Wherever a person reads or types an amount (an offer's price, a quote, a payment
   request, a balance, a fee), it is in the token's units: the smallest-unit number with its last `d` digits after the
   point, where `d` is the token's decimals.
2. **Six decimals for every token today.** The ledger holds no decimals for a token. Each app asks one lookup of its
   own, by token, which answers 6 for every token. When a token says otherwise one day, that lookup is the only place
   that changes. A token's decimals never change.
3. **Exact both ways.** Written: the whole part with or without grouping, trailing zeros dropped, no point when whole
   (`1500000` reads `1.5`, `1000000` reads `1`, `1` reads `0.000001`). Typed: at most `d` digits after the point; more
   are refused, never rounded.
4. **Nothing on the wire changes.** Offers, quotes, payment requests, transfers, configs and metrics stay integers in
   the smallest unit (`amount_minor`, `amount`, `received`, `seen`). None of this is on the ledger or in any format,
   signed or not.
5. **Working names, none official yet, each held once.** The unit is called "PP token" for now and its smallest unit
   the "base unit": 1 PP token is 1,000,000 base units. A screen uses no other name for either. `pp_credit` is a
   protocol id and is shown only where an id is meant; the symbol a network gives its native token (`PPL` by default)
   says which token, not which unit, so it does not stand beside an amount as the unit. No screen puts "base unit"
   beside an amount in units. Each app holds the two names once, one text each (with its plural) that every screen
   takes, so an official name replaces them in one place per app. The wallet and the admin apps use these names. A
   screen that names no unit shows the amount as a number. **One and many:** in English the singular stands beside
   exactly one ("1 PP token", "1 base unit") and every other amount takes the plural, 0 and fractions included
   ("0.5 PP tokens", "0 base units"). **Another language** has its own working names, held in the same one place
   per app, and a language with no plural holds one form. In Simplified Chinese they are "PP 代币" (PP token) and
   "基本单位" (base unit); neither is a word for credit.

**Consequences:** a price that read `1000000` on a screen reads `1`; offers already signed keep their numbers. An
owner who sets a price types it in units, decimals allowed. The id `pp_credit` is shown only where a protocol id is
meant (a config key, a metric, a log line), never beside an amount in units. Where RC017 says "the minor unit is one
credit", a screen says base unit; the id and the amounts stand.  
**Rationale:** Six decimals is the convention for the native token, so whole smallest units read a millionfold too
large. Asking per token from the start keeps every screen right when a token with other decimals comes. One word for
both the smallest unit's id and the larger unit would have people a millionfold apart again, in speech. Both names
are working names. "Base unit" describes the smallest unit instead of naming it: it is this repo's word for it
already, it stays true whatever the official names become, and it is in no other use here ("credit" is also the id,
and what happens to an account; the symbol names the token).  
**Alternatives rejected:** whole smallest units everywhere (every price in the millions, and the wallet's token
amounts beside them in another reading); decimals read from the ledger (it has none to give yet; an app that links no
ledger code would need a call for a constant); naming the larger unit "credit" (the id names the smallest unit).  
**Where it is built:** pp-ledger-apps (the wallet and the admin apps: every amount shown and typed), pp-dude (the
relay's price, quote and payment request texts, the offer's price input, the price on a call's ring), pp-node (the
owner's status text). Each in its own change; the wire and the vectors stand.
