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
**Status:** Accepted (Hongwei, 2026-12-10); the names are Proposed in [FORMATS § 2](FORMATS.md#2-names-ba002)
(`pp-bank:<call>` and `pp-bank:receipt` at version 1, `/pp/rpc/bank/1.0.0`, `POST <base>/<call>`)  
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
**Status:** Accepted (Hongwei, 2026-12-10); the period is Proposed in [FORMATS § 3](FORMATS.md#3-periods-ba006)
(12,343 slots, about a day, set per network; the anchor due within 3,086 slots after) and the formats in BA012  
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
**Status:** Accepted (Hongwei, 2026-12-11)  
**Decision:** A small bank holds `pp_credit` only, 1:1 with the ledger token (NS009). Each account has a balance cap and
a daily withdrawal limit, stated in `describe`. A deposit on the ledger cannot be refused: one that would pass the cap is
credited up to it and the rest returned to the sender (`return_excess`, the ledger's fee taken from it).  
**Rationale:** Small limits bound what a custodial bank can lose and keep the hot account small; they also keep a small
bank on the side of everyday amounts that some regimes treat lightly (to confirm with legal advice before mainnet).  
**Alternatives rejected:** holding the excess as a pending balance (money above the cap still in custody).

## BA008 — Deposits recent then final; withdrawals only of final money

**Date:** 2026-12-10  
**Status:** Accepted (Hongwei, 2026-12-11)  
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
bond a fraud proof slashes (pp-ledger LS004, open); until then, adding one is the person's own choice.  
**Rationale:** The proofs make cheating visible; only a bond makes it costly. The org's bank answers to its operator's
reputation in the meantime.

## BA011 — `pp-bank`: a repository of its own, on the mesh, Amp, core and ledger libraries

**Date:** 2026-12-10; amended 2026-12-12  
**Status:** Accepted (Hongwei, 2026-12-10); what it links amended by
[mesh-node-boundary MB007](../mesh-node-boundary/DECISIONS.md#mb007--what-another-host-needs-from-pp-node-for-registration) (direction accepted, Hongwei, 2026-12-12)  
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

**Date:** 2026-12-10; the formats 2026-12-11  
**Status:** Proposed (2026-12-11; was Open); the ledger's side is pp-ledger's to agree (LS004, LS005)  
**Decision:** The formats are [FORMATS.md](FORMATS.md):
1. **SHA-256, tagged** `pp-bank/<name>/v1`, for everything the ledger checks: the ledger's own hash, so its checks need
   nothing new.
2. **The journal entry** lists a leg per account it touches, each with the account's balance after it; its hash chains
   the journal. **The receipt** is the entry's body signed under `pp-bank:receipt` with a receipt key the bond record
   lists (keys are only added, so old receipts keep checking).
3. **Two trees per anchor:** the period's entries (so an entry is shown with a short path), and the balances as a Merkle
   sum tree whose nodes hash both children's values (so no parent claims a sum its children don't make). A leaf's id is
   salted per account and per period: only the account can find its leaf, and leaves don't link across periods.
4. **Generic bonds on the ledger** (with pp-ledger's review): seven transaction types named by what they do
   (`T_BOND_LOCK` … `T_CLAIM_SHARE`), each with a `u8 kind` (1 = a bank) and a kind-versioned body, so a sequencer
   or a keeper is a new kind later, not new types. A bond fixes its schedule when locked (periods never move under a
   running bond); a reserve account co-signs and backs one bond only; the reserve check is a snapshot at each anchor.
5. **The anchor** (`T_SERVICE_ANCHOR`, kind 1) carries the bank id, the period, the last `seq`, the journal's head, the
   entry count, both roots and the total. The ledger refuses one out of order, out of its window, or with a total above
   the reserve accounts or `ratio × amount`.
6. **Challenges** carry the bank's own receipt; the ledger rebuilds the entry hash and the leaf from it, so the bank
   answers with a path only. **A customer claims its share** of a slash with its own account proof, its key (from which
   the ledger computes its Account ID) and its signature. The parameters are per network in seconds (LS010), with caps
   on what the ledger checks.

Two needs are the bond's (pp-ledger LS004): the anchor's entries root, and the receipt's balance after its entry.

**Rationale:** Each check the ledger makes stays mechanical: a signature, a hash, a path, a sum. A salted, per-period
leaf id keeps an account's balance private while letting it prove its own inclusion.  
**Alternatives rejected:** BLAKE2b-256 (the app's identity hash, but new to the ledger's checks); one salt for all
periods (an account's leaves would link across anchors to anyone who saw one); a sum tree hashing only the node's own
value (a parent could claim a sum its children don't make).
