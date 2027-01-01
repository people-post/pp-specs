# Bank — decisions

Rationale for [DESIGN.md](DESIGN.md). An entry is **Accepted** when Hongwei agreed it, **Proposed** when it waits for
him, **Open** when its answer is still to be designed. Decisions in other projects are cited with their project, since
ids repeat (node-services `NS`, pp-ledger's ledger-services `LS`).

## BA001 — One bank API, two profiles

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10)  
**Decision:** There is one bank API, specified here and then in `contracts/bank`, in two profiles: **full**, for
institutions, and **small**, a subset of it, for a bank anyone runs beside a node (`pp-bank`). Apps and node
services are written against the small profile and work with either; a small bank answers the full profile's calls
`unsupported`. The API is designed from the start: neither the full bank for institutions (private) nor the exchange
is live, so neither's current interface binds it; both implement this one.  
**Rationale:** The two banks serve different users (institutions behind their products; people paying each other and
node services) but do the same thing for an app: hold a balance, pay, hold and settle. One API lets a payee take either,
and one conformance suite checks both.  
**Alternatives rejected:** a small bank with its own API (two clients in every app, two sets of vectors); taking the
full bank's current interface as the spec (its callers authenticate by token, which a bank open to anyone cannot).

## BA002 — Signed calls, two bindings

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10); the names accepted 2026-12-13 in
[FORMATS § 2](../../contracts/bank/FORMATS.md#2-names-ba002)
(`pp-bank:<call>` at version 1, the receipt's statement domain `pp-bank:balance`, `/pp/rpc/bank/1.0.0`,
`POST <base>/<call>`)  
**Decision:** A bank call is defined once (its signed bytes, fields, the order of its checks, its refusals) and carried
by two bindings, as the relay protocol's: HTTPS and Amp (`/pp/rpc/bank/1.0.0`, with `watch`). The signature covers a
domain, the version, the audience (the bank's transport PeerId, as its certificate says), the call's fields and a
timestamp.  
**Rationale:** A small bank runs beside a node and is reached over the mesh; a full bank sits behind HTTPS. The relay
showed one definition with two bindings works and keeps the bytes testable.  
**Alternatives rejected:** HTTPS only (a small bank on a home connection needs Amp); a binding-specific API.

## BA003 — Every request is signed; the caller is a key

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10)  
**Decision:** No bearer tokens, in either profile. In the small profile the caller is the account and its wallet is the
account itself: the request is signed with the account's signing key, and opening an account takes the provider's
registration receipt when the provider asks for one. In the full profile the caller is an institution's key (a key set)
acting on the wallets it names.  
**Rationale:** A signed request can be shown later (to an auditor, in a dispute); a token proves only that someone had it.
Since nothing is live, the full profile needs no token transition either.  
**Alternatives rejected:** tokens for institutions and signatures for accounts (two authentication paths for one API).

## BA004 — Idempotent calls; every movement answered by a signed receipt

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10)  
**Decision:** Every call that moves money carries the caller's key; the same key and fields return the first answer,
other fields are refused (`key_reused`). The answer is a receipt the bank signs: the entry's fields,
its journal number, its hash and the previous entry's hash. Both sides of a payment get one.  
**Rationale:** Retries are safe over any network, and a receipt is the customer's evidence: an entry the bank signed and
later left out of an anchored journal proves fraud (BA006).

## BA005 — The books are an append-only, hash-chained journal

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10)  
**Decision:** A bank's books are a journal one writer appends to, each entry naming the previous one's hash; balances
are derived and checked against it (invariants: the journal sums to the balances, every hold is covered, no balance
below zero). It is not a chain: no consensus, no blocks. pp-bank
reuses pp-ledger's library for keys, signatures, encodings and the Merkle tree, not its consensus.  
**Rationale:** A single writer is what makes a bank fast; the hash chain and the anchors (BA006) make its history fixed
once anchored.  
**Alternatives rejected:** a private chain (consensus with one party adds cost and no trust).

## BA006 — Anchors, per-account proofs, and a journal for auditors

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10); the period accepted 2026-12-13 in
[FORMATS § 3](../../contracts/bank/FORMATS.md#3-periods-ba006)
(the series' period, one day by default, its commitment due within 6 hours after, fixed per series) and the formats in
BA012  
**Decision:** Each period a bank anchors on the ledger, in one transaction, the journal's last number and hash and the
root and total of a Merkle sum tree of its accounts' balances (pp-ledger LS001, LS005). Anyone can compare the total
with the bank's reserve accounts; each account can fetch the proof its balance is included, its leaf hidden behind a
salt only it is given. The whole journal goes to the auditors the bank names, **not to everyone**. Required in the small
profile; optional in the full.  
**Rationale:** The journal shows who paid whom, when and how much: people's everyday spending. The anchors, totals and
each person's own proof are enough to check the bank without publishing that.  
**Alternatives rejected:** publishing the whole journal (a public record of everyone's spending); no anchors (a
custodial bank no one can check).

## BA007 — A small bank holds one token, under a cap per account

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-11); the daily withdrawal limit dropped by
[BA018](#ba018--deposits-are-credited-once-final-and-withdrawals-have-no-daily-limit); the cap counts only deposits
by [BA019](#ba019--the-cap-counts-only-deposits); several tokens by
[BA020](#ba020--a-small-bank-may-hold-several-tokens-and-offer-movement)  
**Decision:** A small bank holds `pp_credit` only, 1:1 with the ledger token (NS009). Each account has a balance cap and
a daily withdrawal limit, stated in `describe`. A deposit on the ledger cannot be refused: one that would pass the cap is
credited up to it and the rest returned to the sender (`return_excess`, the ledger's fee taken from it).  
**Rationale:** Small limits bound what a custodial bank can lose and keep the hot account small; they also keep a small
bank on the side of everyday amounts that some regimes treat lightly (to confirm with legal advice before mainnet).  
**Alternatives rejected:** holding the excess as a pending balance (money above the cap still in custody).

## BA008 — Deposits recent then final; withdrawals only of final money

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-11); superseded for the small bank by
[BA016](#ba016--reserves-sit-in-a-vault-the-bank-cant-spend) (the vault) and
[BA018](#ba018--deposits-are-credited-once-final-and-withdrawals-have-no-daily-limit)  
**Decision:** A deposit goes to a ledger account leased to the depositor for a while, is credited as unfinal once
in a checked block and as available at the chain's finality bound. Unfinal money may be spent inside the bank up to a
limit, never withdrawn. Withdrawals send available money from a hot account kept small;
the rest of the reserve is cold.  
**Rationale:** Waiting for finality before anything is spent would make a new deposit useless for minutes; letting it
leave before finality would let a reorganized deposit be withdrawn twice.

## BA009 — Holds for metering and deposits; `settle` pays a payment promise

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-11)  
**Decision:** The small profile has holds (`hold`, `capture`, `release`, expiry read lazily) for metering node services
(pp-node SV004) and admission deposits, and `settle`, which pays a payment promise (pp-dude pricing P002) once its
release rule is met, checking both signatures and that its settlement field names this bank. That field is NS009's
consequence: the promise gets it before real payments.  
**Rationale:** Node services bill banks, never the ledger per event (NS008); a hold is the simplest custody (a bank hold
first, ledger escrow later).

## BA010 — Anyone may run a bank; the org's is the default

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-10)  
**Decision:** The small bank is open source and anyone may run one. A payee's trusted issuers hold the org's bank and
the ledger by default (NS009); a person may add others. A third-party bank is trusted **by default** only once it holds a
bond a fraud proof slashes (pp-ledger LS004, accepted as pp-ledger's generic programs); until then, adding one is the
person's own choice.  
**Rationale:** The proofs make cheating visible; only a bond makes it costly. The org's bank answers to its operator's
reputation in the meantime.

## BA011 — `pp-bank`: a repository of its own, on the mesh, Amp, core and ledger libraries

**Date:** 2026-12-10; amended 2026-12-12  
**Status:** Accepted (Hongwei, 2026-12-10); what it links amended by
[mesh-node-boundary MB007](../mesh-node-boundary/DECISIONS.md#mb007--what-another-host-needs-from-pp-node-for-registration) (direction accepted, Hongwei, 2026-12-12);
the repository's shape amended by [BA013](#ba013--the-bank-in-four-pieces-contract-client-engine-host) (a library and
its own host) and [BA014](#ba014--pp-bank-runs-like-a-node-for-one-purpose) (Hongwei, 2026-12-13)  
**Decision:** The small bank is `pp-bank`, a C++ repository of its own, linking:
- **pp-cpp-mesh:** the mesh;
- **pp-cpp-amp:** its request/reply server on an Amp port, for `/pp/rpc/bank/1.0.0` (mesh-node-boundary MB004);
- **pp-cpp-core:** checking the provider receipts accounts bring to `open` (node-services NS016), as it is;
- **pp-ledger's library:** keys, signatures, the Merkle tree, checking blocks itself (so no gateway).

One writer with an SQLite journal written before each answer, a standby fed the journal, every operator task on the
command line.

**No listing with the registration service:** a bank is found through its provider's backend, and `describe` says the
rest (DESIGN § 7). So pp-bank needs nothing more from pp-node; if a bank ever must be listed there too, it takes
pp-node's "register and keep registered" target then (mesh-node-boundary MB007).  
**Rationale:** A bank's surface (custody keys, a hot account) differs in kind from a node's, only bank operators run it,
and it needs its own releases and audits; library tags make a separate consumer the normal case (capability-repos
CR027: a repository is born when a second user needs one).  
**Alternatives rejected:** a pp-node-plus service (every node operator would ship custody code); TypeScript beside
the full bank (the small bank runs on the mesh, beside a node).

## BA012 — The anchor's and the proof's formats

**Date:** 2026-12-10; the formats 2026-12-11; reworked 2026-12-13  
**Status:** Accepted (Hongwei, 2026-12-13; was Open); on pp-ledger's
[programs](https://github.com/people-post/pp-ledger/blob/main/projects/programs/DESIGN.md) (PG001–PG017), with the
amendments Hongwei accepted on 2026-12-13 ([FORMATS § 9](../../contracts/bank/FORMATS.md#9-what-pp-ledger-adds))  
**Decision:** The formats are [FORMATS.md](../../contracts/bank/FORMATS.md).
On the ledger a bank is only a user of the generic programs:
1. **A receipt is one ledger statement per leg** (`pp-bank:balance`): it names the account's balance leaf, its
   balance after the entry, and the entry's hash, signed by one of the keys the bond answers for. Two statements for
   one `sequence` are equivocation; a balance the bank can't show in the period's tree, when challenged, is slashed.
   An entry's body carries its legs only as hashes salted per account, so the other side of a payment learns nothing of
   an account's balance.
2. **One sum tree per period,** in the ledger's leaf format: a balance leaf per open account (its amount the balance;
   its key the ledger's claimable key over a per-period salt from the account's seed and its raw Account ID). The
   series commits its root, total, depth and the last statement sequence it covers.
3. **A series with cover and a bond** (programs § 9.2, § 9.3): cover is what accounts pledge to the series, each by its
   own call and to one program at a time; a commitment it or the bond's ratio doesn't cover is refused. The bond is
   slashed on equivocation, a missed commitment or an unanswered challenge; the rest of a slash goes into distributions
   over the last good commitment, each customer claiming its leaf. Keys are fixed per bond: rotating them is a new
   series and bond.

**Rationale:** The ledger checks faults only in its own formats (PG009), and the bank's receipts, books and payouts fit
them, so the ledger needs nothing of the bank's own. A per-period salt keeps an account's balance private and its
leaves unlinked while letting it prove its own inclusion and claim.  
**Alternatives rejected:** bank-specific ledger transactions (the earlier draft; superseded by the generic programs);
one receipt per entry showing every leg (each side would see the other's balance); entry leaves in the tree (a balance
statement already proves what a customer needs, at the size of the customer list); a period encoded in the sequence
(the commitment's last sequence finds it with no bit layout); one salt for all periods (leaves would link).

## BA013 — The bank in four pieces: contract, client, engine, host

**Date:** 2026-12-13  
**Status:** Accepted (Hongwei, 2026-12-13); amends BA011  
**Decision:** Bank code lives by role, not in one place:
1. **The contract:** `contracts/bank` here, with vectors (BA002, BA012).
2. **The client:** its codecs, checks and flows in pp-cpp-core's payment capability, beside payment promises: build
   and sign calls, check receipts (the ledger's leaf statements), an account's entries (`statement`) and its proof,
   read `describe`, move to another bank and withdraw to the ledger. It sends calls through a transport its user gives
   it (the Amp binding in the app's stack over the mesh, the HTTPS binding through pp-cpp-core's net), since core has
   no mesh. Every app and every service that takes payment links it there; none pins `pp-bank`. Open, decided when the
   client is built: how it reads the finalized ledger to check an anchor (a small ledger-reading part of its own, or a
   proof a node fetches and the client checks); and the ledger's statement and leaf formats it checks, which
   pp-cpp-core can't take from pp-ledger (pp-ledger pins pp-cpp-core): preferably they move down into pp-cpp-core or
   pp-cpp-crypto and pp-ledger links them from there (one implementation, as BA014 moves the shell), else core
   implements them again from their specs and vectors.
3. **The engine:** the `pp-bank` repository's libraries (the journal, receipts, holds and `settle`, deposits and
   withdrawals, anchoring), released by library tags `lib-vX.Y.Z`; it names no host.
4. **The hosts:** `pp-bank`'s own single-purpose binary (BA014), the one a bank operator runs. Later, if wanted, a bank
   a person runs for friends: pp-node-plus links the engine as an add-on service, off by default and under small caps,
   which is a build decision (which services a build carries) and needs no code to move. Its friends trust it by their
   own choice, as BA010 allows any unbonded bank; it needs no bond at those caps. Until then pp-node links nothing of
   the bank.

**Rationale:** What a person needs most from a bank is to check it and to be able to leave it: proofs, receipts and
withdrawal to the ledger. So that code sits lowest, in the repository every app already pins. Banks will concentrate,
as liquidity does; a large bank stays harmless when leaving it is cheap and cheating is visible and costly (BA006,
BA010), and a small one stays viable at small amounts (BA007). Custody code ships only where someone runs a bank and
is audited at the engine's own pace; library tags keep the friends' bank open without moving code.  
**Alternatives rejected:** the bank inside pp-node (custody code in every node release and audit, the bank's pace tied
to the node's); a library only pp-node links (the bank above pp-node, and every bank operator runs a node); `pp-bank`
as a closed product (no friends' bank, and each app writes its own checks).

## BA014 — `pp-bank` runs like a node, for one purpose

**Date:** 2026-12-13  
**Status:** Accepted (Hongwei, 2026-12-13); amends BA011  
**Decision:** `pp-bank`'s binary is a host beside pp-node, not on top of it: a peer on the mesh that serves only the
bank (`/pp/rpc/bank/1.0.0`, and the HTTPS binding).
- **One purpose:** it carries no one else's traffic. Its mesh role is no serving node and it takes no part in the DHT,
  so the mesh builds no dial-back, circuit relay, directory or DHT server for it
  ([mesh-node-boundary MB006](../mesh-node-boundary/DECISIONS.md#mb006--a-host-builds-the-servers-it-serves)). Two
  mesh items come with `pp-bank`'s step: the media relay server, today built on every host and refusing what it
  doesn't serve, is built only on first need (served, or a call's local hop); and the punch server gets a switch to
  be a target only, since its introducer role (introducing one linked peer to another) has none today.
- **Run like a node:** for its operator it behaves as pp-node does: one config file with environment overrides, a data
  folder with a single-instance lock, `/status` and `/metrics`, a container image, and a command for every operator
  task (DESIGN § 8). Monitoring treats both alike. Open: where its version floor comes from, since pp-node's comes
  from the relay's client-compat answer to registration and heartbeat, and `pp-bank` makes neither call.
- **Shared by moving down, never by linking pp-node:** what both need and pp-cpp-core already has stays there (the data
  folder's lock, identity and keys, config sections). What moves to pp-cpp-core's product capability, when `pp-bank`'s
  build needs it and by the owning repositories: the environment-override mechanism with the mesh section's names; and
  the status server, which takes the sections and actions its host supplies, as a target of its own that apps don't
  link (it needs an HTTP server, so Windows 10). The mesh exports its own numbers and the host joins them to the
  status server, which takes metric sources through an interface of its own (the mesh names no core type); metric
  names stay as they are, and a rename is deliberate, with every reader told first. What only a node does stays in
  pp-node: its config names, its heartbeat, directory publishing, service asks, its bootstrap glue and its roles.
- **Accounts, shared through core and the receipt, never through pp-node's process:** the account itself (its ID, card
  and devices) is pp-cpp-core's, and a request is signed as relay calls are. Registration is the provider's receipt
  (node-services NS016), checked in-process with pp-cpp-core's net, so a provider running a relay and a bank registers
  an account once and the bank never calls pp-node. A bank whose provider runs no relay opens any signed account under
  its caps, with no receipt (DESIGN § 2.2). If a bank alone later needs admission control (invites, revoking), the
  receipt-issuing part of pp-node's relay library moves down into pp-cpp-core and both link it there. The bank's own
  accounts (balances, journal) are never shared. Open: how a revoke reaches a bank in another process sooner than a
  receipt's 7 days.
- **Beside a node on one machine:** its own process and identity; custody keys are never in a node's process. The one
  exception is the friends' bank (BA013), whose caps bound what a node's process holds.

**Rationale:** Operators run one kind of host; a single purpose keeps a custody host's surface small; moving the shell
to the repositories both already pin keeps `pp-bank` and pp-node side by side, with no layer between them.  
**Alternatives rejected:** linking pp-node's shell (the bank above pp-node, waiting on its releases); a copy of the
shell in `pp-bank` (two copies drifting); a shared service-framework repository (one more layer, and a bank re-audited
for a framework's changes).

## BA015 — A late bank is frozen for new money, never for withdrawals

**Date:** 2026-12-13  
**Status:** Accepted (Hongwei, 2026-12-13, with the grace it builds on, pp-ledger's
[PG024–PG026](https://github.com/people-post/pp-ledger/blob/main/projects/programs/DECISIONS.md#pg024--a-series-may-commit-late-within-a-grace-for-a-fee))  
**Decision:** A bank's series names its bond and takes a `grace` of 72 hours and a `lateFee` of 1 % of the bond's
`held` a day late (FORMATS § 3, § 10). `pp-bank` commits a late period as soon as it can, paying the fee from its own
account, never a pledged reserve. A bank closes, or rotates its keys, by a final commitment and the release delay
(FORMATS § 7). The client (BA013) reads the series' standing from the ledger when it needs it, and while it is not
`current`:
1. starts no deposit, transfer, hold or `settle` at that bank, and never stops a withdrawal, a move to another bank or
   a hold's release;
2. refuses, as a payee, a promise settled there (the issuer check);
3. shows late apart from missed, slashed and closed, each with its time: when the grace ends, when the bond becomes
   payable, until when a share can be claimed.

**Rationale:** Late isn't fraud, and the ledger now says so; but a late bank may be failing, so it gets no new money
until it is current again, while its customers keep every way out. Freezing withdrawals would protect the bank, not
its customers. The client does it so every app and service agrees, and reads it from the ledger so a bank can't hide
it. Showing times, not rules, tells a customer what to do and when.  
**Alternatives rejected:** treating late as failed (the grace would mean nothing to customers, and a few hours' outage
would empty a bank); the bank announcing its own lateness (it is the party with a reason not to); freezing
withdrawals while late (traps customers in the bank that may fail); each app's own rule (a payee and a payer could
disagree about one bank).

## BA016 — Reserves sit in a vault the bank can't spend

**Date:** 2026-12-14  
**Status:** Accepted (Hongwei, 2026-12-14; the direction is his: a bank only takes deposits and pays withdrawals, and
never moves its customers' money for any other purpose; slower withdrawals are accepted for it. His too: no deep
rollback, and no cap on a period's withdrawals); the opening statement and how a deposit is checked amended by
[BA017](#ba017--every-credit-is-listed-by-its-id); a late challenge pays only the prover's share, as pp-ledger's PG044
(accepted 2026-12-20) has it  
**Decision:** Two rules ([DESIGN § 6.7](DESIGN.md#67-the-vault)):
1. **The reserves are held by a ledger program, a vault,** not by accounts whose keys the bank holds. Money enters as a
   deposit and leaves only as a payout the ledger checks: to the ledger account an account's own key names, or back to a
   deposit's sender. A withdrawal is paid only once the commitment covering its debit has stood a check window (2 days
   by default), the series is `current` (or `closed` after a final commitment), and no timely challenge is open against
   that commitment or an earlier one. A commitment is covered by the vault less the pending payouts it covers, so a bank
   is fully reserved, with no leverage. Every due payout is paid, in any order, with no cap on a period. On a fault, the
   vault goes to the customers by their balances in the newest commitment that stood its check window unchallenged,
   never a tree chosen as the bank fails; payments older than that are final, and a later challenge slashes the bank
   but is paid only the prover's share.
2. **No balance is lowered without its owner:** every entry that lowers a leaf carries the owner's signature, counted
   for its period only, and a challenge is answered by a lower later statement only with the owner's authorization; a
   deposit the bank never credits is provable from its reference. Each account uses a key of its own for each bank, so
   the identity key never reaches the ledger.

The ledger's part is generic and pp-ledger's: PG033–PG038 (accepted with it, pp-ledger #218); the bank's formats follow
it. It replaces the pledged reserve accounts and the cover ratio (FORMATS § 7, PG021), the deposit accounts and the hot
and cold accounts (BA008, DESIGN § 4), and the bond becomes the prover's reward, the late fee's base and the price of a
fault, no longer a cover for the deposits.  
**Rationale:** With the reserves under the bank's keys, a bank is caught moving customers' money, not prevented, and the
customers recover only its bond: about a tenth of what they hold at the default ratio, and no bond the size of the
deposits is affordable. A vault alone isn't enough: a bank could lower a balance with an entry nobody asked for, credit
a key it made and withdraw, and answer the owner's challenge with that very entry; or commit a forged tree and fail at
once, so the vault paid out by it. With both rules and a settled base, the money leaves only as signed, delayed, public
payouts, a lowered balance is either the owner's doing or a slash, and a fault returns the reserves by a tree the
customers had time to check.  
**Costs accepted:** a withdrawal waits for the next commitment and the check window (2 to 3 days), longer while the bank
is late or a timely challenge of its commitment or an earlier one is open; a customer who doesn't check within the check
window is protected by a watcher that checks for it (the next design), not by the bond: a late challenge gets the bank
punished and its opener the prover's share, and the customer only its base leaf's share of what is distributed; a debit
that crosses a period boundary is signed again; an account deposits only after `open` gave it an opening statement; a
hold gets a leaf of its own, and a promise settled at a bank is backed by a hold placed when it is made (the payer is
online then); one more ledger program and rules on answers and slashes; a disputed answer shows the bank key and its
salt for that period, which links the account's later leaves and legs, so after one the account's next signed entry
moves its balance to a leaf under a fresh salt.  
**Alternatives rejected:** a bond as large as the deposits (as safe, but a bank must lock its own money equal to
everything it holds); the reserves under the bank's keys with a daily check (today's design: a cheat is proven within
days, but the money is gone); a payout checked against the signer's leaf in the last commitment (the bank makes the
tree; it is the authorized debit that counts); a short freeze window after each commitment (it let a payout be paid
and then undone, and a slash pay out by a tree nobody had checked); pausing payouts while any challenge is open (a
bank challenging itself could stall every withdrawal); deep rollback to a far-back challenge (Hongwei, 2026-12-14:
it would undo a month of payments and let paid withdrawals be claimed twice); the identity key signing withdrawals (it
would publish who withdraws where); a cap on a period's withdrawals at the bond (Hongwei, 2026-12-14; pp-ledger
PG037: it only slowed a bank that kept running, since a slash pays a tree that stood its check window uncapped and,
with no deep rollback, the delay recovered nothing, while it made every exit slow in a run).

## BA017 — Every credit is listed by its id

**Date:** 2026-12-14  
**Status:** Accepted (Hongwei, 2026-12-14)  
**Decision:** Each leaf in a commitment lists the credits it took in that period, each by its id with its amount, on
pp-ledger's PG039–PG041 (accepted with it, pp-ledger #219) ([DESIGN § 6.7](DESIGN.md#67-the-vault)). Every debit's
purpose names where its money goes: a `transfer` names the payee's bank-key Account ID, the amount credited and a nonce;
a hold names its payer, payee and expiry; a capture, release, `settle` or move names the leaf it pays. The payee's leaf
lists it by the authorization's hash in the debit's period, and the bank's fee is listed in the bank's own leaf by the
same id. A deposit is listed by its number in the vault, at the latest in the first period that starts after it is
final. A debit's receipt names the authorization it applied (`lastAuth`). The payer's app sends the payee a payment note
(the authorization's hash, the amount credited and the nonce), never its receipt; the receipt leaves the payer only for
a dispute, and only the payee, by its key's consent, can challenge for its credit. The app signs an account's next debit
only after the last one's receipt. This amends BA016: no opening statement, and a deposit is checked by its own
challenge.  
**Rationale:** BA016 holds the bank to the debits an owner signs, but not to where the money went: a bank could debit a
payer as asked and keep the money, telling neither side, and a deposit checked against the payee's lifetime total could
be masked by another credit the payee hadn't heard of. A credit checked by its id can't be masked, and one path answers
it however busy the leaf. Naming the payee's Account ID needs no invoice or published code and survives a move to a
fresh salt. A payment note lets the payee check its list without seeing the payer's balance (§ 3.3), and the payee's
consent keeps its own balance, which an answer shows, from being published at a payer's or depositor's asking.  
**Costs accepted:** the bank keeps a credit list per leaf per period and gives each credit's path with its receipt; the
payer's app waits for each receipt before signing the next debit, which serializes an account's payments across its
devices; a dispute shows the payer's and payee's salts for that period and that payment's link, and links nothing
later; a payer can't challenge for a credit alone (its receipt already shows it paid), so a credit the payee was never
told of is caught only if the payer hands the payee its receipt; a payee that doesn't check its list within the check
window loses that credit, as a late `credited` challenge gets the prover's share only.  
**Alternatives rejected:** the payee's lifetime total checked against the receipts it names (another credit masks a
withheld one, and a busy payee would name nearly all of them); the answer accounting for the whole rise (megabytes for
a busy merchant); a pay-to code or invoice the payee publishes (nothing the Account ID doesn't give); forwarding the
receipt to the payee with every payment (it shows the payer's balance).

## BA018 — Deposits are credited once final, and withdrawals have no daily limit

**Date:** 2026-12-21  
**Status:** Accepted (Hongwei, 2026-12-21)  
**Decision:** With the vault (BA016) and credit lists (BA017), a small bank credits a deposit to the account's leaf
only once it is final, listed by its number in the vault; until then `balance` shows it as pending, spendable nowhere.
There is no daily withdrawal limit. This supersedes BA008 for the small bank (deposit accounts, unfinal money spent
inside the bank, hot and cold accounts) and drops BA007's daily limit; the balance cap stays.  
**Rationale:** A deposit's credit id is its number in the vault, and a rewind before finality can give that number to
another deposit, so a deposit credited early and then lost leaves a credit the vault doesn't back, which the bank must
front from its own leaf (the deposit renumbered into its place is backed by its own money). Crediting once final keeps
every leaf backed by the vault, with no rewind path in the bank. pp-ledger already lets a holder credit early at its own
risk, so crediting early later is a bank-side change with no ledger change. BA007's daily limit bounded what a
custodial bank could lose and kept its hot account small; the vault removes both reasons. The cap still bounds an
account, a refused withdrawal keeps a customer's money in against BA015 (every way out stays open), and it is one rule
and one refusal fewer. BA007's third reason, everyday amounts and legal advice before mainnet, stays open with the
cap.  
**Costs accepted:** a deposit is spendable only at the network's finality bound: an hour at the least, a day on a
default network; a customer can empty its account in one withdrawal.  
**Alternatives rejected:** crediting a recent deposit at the bank's own risk, under a limit (more code and a rewind path
for a faster first spend; it can be added later without the ledger); keeping a daily limit on withdrawals (its reasons
went with the hot account).

## BA019 — The cap counts only deposits

**Date:** 2026-12-22  
**Status:** Accepted (Hongwei, 2026-12-22)  
**Decision:** An account's cap (BA007) counts only what it loads from the ledger. A deposit past it is credited up to
the cap and the rest returned, as before (DESIGN § 4.1); no call is refused for the cap. A `transfer` or a `capture`
credits its payee whatever the payee's balance, and money coming back (a `release`, a `refund`, the release signed
ahead) credits its payer the same way, so a balance passes the cap by what is paid to it. This amends BA007; CALLS drops
`over_cap`, which no call of either profile answers now (the full profile has no cap).  
**Rationale:** The cap is public (`describe`) and a refusal is free to ask for, so a payer whose `transfer` is refused
`over_cap` learns that the payee's balance is within the amount of the cap, and trying amounts finds it: against DESIGN
§ 3.3, where neither side of a payment learns the other's balance. And a payee many people pay, a node selling a
service say, becomes unpayable once its balance reaches the cap, until it withdraws. What the cap still bounds is
what one account loads from the ledger, the only way money enters the bank.  
**Costs accepted:** the cap no longer bounds a balance: it is a limit on loading, not on holding. Money deposited
under one account and transferred to another passes the cap, and a busy payee can hold more than it until it
withdraws.
If the legal advice before mainnet (BA007's third reason, kept open by BA018) needs a bound on a balance, the fallback
is the cap on payments in with the probe blunted, decided with that advice in hand.  
**Alternatives rejected:** keeping the cap on payments in and blunting the probe (a coarse refusal, a delay or a
fee for a refused call: each leaks less but still leaks, and the busy payee stays unpayable); keeping it and stating the
leak (a payee's balance found by anyone who can pay it); a cap per payment in (bounds nothing a balance does).

## BA020 — A small bank may hold several tokens and offer `movement`

**Date:** 2026-12-31  
**Status:** Accepted (Hongwei, 2026-12-31); design only ([DESIGN § 11](DESIGN.md#11-several-tokens-and-movement)).
Amends BA007's "a small bank holds `pp_credit` only". Rests on pp-ledger's
[PG052](https://github.com/people-post/pp-ledger/blob/main/projects/programs/DECISIONS.md#pg052--a-program-instance-names-its-token-held-money-and-a-calls-payment-are-maps)
(accepted).  
**Decision:**
1. **A small bank may hold the tokens its operator lists** in `describe`, `pp_credit` among them, and may offer
   `movement`. These are the full profile's (§ 2.4), so the small profile stays a subset of it (BA001). A bank that
   offers neither answers them `unsupported`.
2. **One set per token:** its own series, vault and bond, each naming the token, held to it by the ledger (PG052: linked
   instances of two tokens refused at creation, a call paying an instance only in its token), its series with a
   **statement domain of its own**: `pp-bank:balance` for `pp_credit`, `pp-bank:balance:<tokenId>` for another token,
   its id in plain decimal with no leading zero (`pp-bank:balance:0` is never used). The cap (BA007, BA019) is per
   token.
3. **An account per token:** the key and chain states already derived per series (FORMATS § 1). `open` names the token;
   every other call acts in the token of the account that signs it.
4. **One journal and one schedule:** every series of a bank has the same period, deadline, grace, grid and number of
   commitments kept (the last by BA021), and every commitment of a period covers the same journal cut.
5. **A trade is a `movement`,** one entry with legs in several tokens, all or nothing. How a trade's legs are held
   together is BA021: fills of order leaves.
6. **Services still price only in `pp_credit`** (NS009): promises, `settle` and metering holds stay native.

**Rationale:** A bank and the light exchange share one engine, and an exchange needs wallets in several tokens and one
entry that moves two of them. § 2.4 already names both for the full profile; offering them in the small one adds no
call kind. One set per token keeps every frozen format and needs no price for the bond (PG052). A domain per series is
needed because a statement names its domain, not its series: with one domain and a key two bonds answer for, a
statement made for one token could be opened as a challenge against another token's set, which has no leaf to answer
it, and an honest bank would be slashed. The ledger takes a challenge's statement only in the series' own domain, but
checks neither that an owner's domains differ nor its bonds' keys, so the rule is the bank's. `pp_credit` keeps
`pp-bank:balance`, so no frozen string or vector changes.  
**Costs accepted:** Three program accounts' native rent, and a bond in the token, for each token a bank lists. A
person has a key per token at one bank.  
**Open:**
- **The tie between a movement's legs:** designed as BA021, on pp-ledger's PG053 (order leaves). Offering trades for
  real money before PG053 is built and switched on is the release owner's choice, not a default.
- **BA007's third reason** (everyday amounts; legal advice before mainnet) stays open, and trading makes it weigh more.
- **The order log** is designed after the tie (DESIGN § 11.5).

**Alternatives rejected:** a trade call of its own (a one-off where a generic call serves); several tokens in one
series (a root per token in one commitment, against frozen formats); one account key across tokens (it would link a
person's leaves across tokens' trees, and the derivation already gives one per series).

## BA021 — A trade fills order leaves

**Date:** 2026-12-31  
**Status:** Accepted (Hongwei, 2027-01-01); design only ([DESIGN § 11.3](DESIGN.md#113-movement-and-orders)).
Amends BA020 items 4 and 5.
Rests on pp-ledger's
[PG053](https://github.com/people-post/pp-ledger/blob/main/projects/programs/DECISIONS.md#pg053--an-order-leaf-is-lowered-only-with-a-credit-in-another-series-period-by-period)
(accepted).  
**Decision:**
1. **An order is an order leaf** (PG053) in the series of the token its owner gives, placed by the owner's
   authorization paying into it. Its key carries the owner's account to credit in the other token, a rate in base
   units and an expiry.
2. **The bank fills it without a signature,** crediting the owner's account in the other token, in each period, one
   fill credit of at least that period's fills at the rate, rounded up. A trade is one `movement` filling one order per
   party.
3. **Refused at placing, one to one with PG053's edges** (DESIGN § 11.3):
   - an order whose other token isn't the bank's;
   - one whose account to credit isn't open there, or isn't the owner's own (the pay-in call is signed by that
     account as well);
   - one whose rate has a zero, or whose total ever paid in, at the rate, would pass 2⁶³ − 1;
   - one whose expiry is missing, or past the largest `describe` states.

   `describe` also states the most open orders per account and the least pay-in. The bank keeps every order leaf it
   took until a period after its expiry.
4. **A take-back is applied as soon as it arrives,** in arrival order; the ledger takes one a period, so a second waits
   for the next.
5. **Every series of a bank keeps the same number of commitments** (BA020 item 4), so a challenge reading two tokens'
   series has the same ring in both.
6. **An order's pay-in is its entry in the order log,** bound to the order key of its first pay-in period.
7. **The bank's fee on a trade:** either the difference between two orders' fills and their fill credits, up to the
   share `describe` states, or a fee leg its owner signs. A fill credit is never below the order's least.

**Rationale:** PG053 holds each party to its own order's terms, period by period, whatever the other legs are, so a
bank and one party can no longer take the other party's side of a trade. An order signed once rests before its
counterparty is known and fills in parts with no further signature. The bank's part is what PG053 leaves to the
holder: the orders it takes, how long it keeps them, and when it applies a take-back.  
**Costs accepted:** an order leaf in every period's tree until its expiry, even at 0, bounded by what `describe` caps
(the expiry, open orders per account, the least pay-in); a second signature on each pay-in, by the account to credit;
one token for one other per order, with no basket; the expiry held by the ledger only to the end of its period, the
exact slot being the bank's promise, provable from its journal; fills at the owner's rate standing until a take-back is
applied.  
**Alternatives rejected:** an authorization naming its credit for each fill (one signature per fill, the trader online
at every match; pp-ledger rejected it in PG053); orders as holds (a hold's key has no room for a rate, and its capture
is signed by the payee, not the trader).
