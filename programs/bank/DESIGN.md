# Bank — design

**Status:** Design accepted (Hongwei, 2026-12-10 to 2026-12-13). Decisions: [DECISIONS.md](DECISIONS.md); formats:
[FORMATS.md](../../contracts/bank/FORMATS.md).

## 1. Two kinds of bank, one API

A bank keeps everyday balances off the ledger and settles on it
([NS008](../node-services/DECISIONS.md#ns008--banks-are-the-fast-value-tier-custodial-first)): a coffee, a minute of
a relay's time, a deposit to be let into a community are too small and too frequent for a block and its fee.

| | **Full bank** (private) | **Small bank** (`pp-bank`) |
|---|---|---|
| For | institutions: People Post's products, the exchange, large merchants | everyone on the mesh: daily spending, paying node services |
| Runs | the org's (or an institution's) servers, behind its products | beside a node, by anyone (the org's is the default) |
| Callers | institutions, acting on wallets they name | accounts, each its own wallet |
| Tokens | several | one: `pp_credit`, 1:1 with the ledger token |
| Size | large balances, back office, staff | a cap per account on what it deposits |
| Checkable by | auditors | anyone: anchors and per-account proofs on the ledger |

Both speak **one API**: a set of calls in two profiles, the small one a subset of the full one
([BA001](DECISIONS.md#ba001--one-bank-api-two-profiles)). An app or a node service is written against the small
profile and works with either bank. The full profile adds what institutions need; a small bank answers those calls
`unsupported`.

The layers stay as node-services drew them: **the ledger is truth** (order, time, value, proofs), **banks are fast
value**, nodes carry data and never hold value, devices hold the keys.

## 2. Calls

### 2.1 Signed, whatever carries them

A bank call is a request and its answer, the same whatever carries it
([BA002](DECISIONS.md#ba002--signed-calls-two-bindings)), as the relay protocol's
([contracts/relay PROTOCOL](../../contracts/relay/PROTOCOL.md)):

```
domain ‖ 00 ‖ u8 version ‖ LenUtf8 audience ‖ …the call's fields… ‖ i64 timestamp ‖ ext area
```

- **domain:** `pp-bank:<call>` (§ 2.4). **audience:** the bank's transport PeerId, the one its certificate certifies;
  a call signed for another bank is refused (`wrong_audience`).
- **Two bindings:** HTTPS (`POST <base>/<call>`, JSON) and Amp (`/pp/rpc/bank/1.0.0`, the same request and answer
  objects as frames, plus `watch`, § 2.5). Over Amp the audience must also be the PeerId the session authenticated.
- **The bank signs its answers** to money calls: the receipt (§ 3.3) is the answer.
- **A call that lowers a balance carries the owner's authorization** besides the call's signature: the ledger's
  `pp-ledger:leaf-debit`, signed by the account's key for this bank (§ 6.7), naming where the money goes. The call's
  signature says who asks; the authorization is what the ledger holds the bank to.

### 2.2 Who calls

Every request is signed; there are no bearer tokens
([BA003](DECISIONS.md#ba003--every-request-is-signed-the-caller-is-a-key)).

- **Small profile: the account calls for itself.** The wallet is the account (`account:…`); the request is signed by the
  account's key for this bank (its Account ID is that key's hash; § 6.7). Opening an account takes the provider's
  registration receipt ([contracts/relay PROVIDER_RECEIPT](../../contracts/relay/PROVIDER_RECEIPT.md)) when the bank's
  provider asks for one.
- **Full profile: an institution calls for wallets it names.** The caller is the institution's key (a key set, as a
  provider's authority); each call names the wallet it acts on, and the bank checks the caller may act on it.

### 2.3 Idempotent, and answered by a receipt

Every call that moves money carries the caller's `key` (unique per caller). The same key with the same fields returns
the first answer again; the same key with other fields is refused (`key_reused`). A movement's answer is a **receipt**
signed by the bank ([BA004](DECISIONS.md#ba004--idempotent-calls-every-movement-answered-by-a-signed-receipt)).

### 2.4 The calls

| Call | What it does | Small | Full |
|---|---|:-:|:-:|
| `describe` | Profile, token, limits, keys, anchor account, current anchor period (unsigned, cacheable) | ✓ | ✓ |
| `open` | Open the caller's account (small) or a wallet (full) | ✓ | ✓ |
| `balance` | Available, held, pending (§ 3.2) | ✓ | ✓ |
| `statement` | The caller's own entries, paged by journal number, with their receipts | ✓ | ✓ |
| `deposit_ref` | A reference for a deposit into the bank's vault for this account (§ 4.1) | ✓ | ✓ |
| `transfer` | Pay another account at this bank | ✓ | ✓ |
| `hold` / `capture` / `release` | Set money aside, pay from it, give back what is left (§ 5) | ✓ | ✓ |
| `refund` | A movement back, linked to the original, never more than it | ✓ | ✓ |
| `settle` | Pay a payment promise (§ 5.1) | ✓ | ✓ |
| `withdraw` | Pay out from the vault to a ledger account (§ 4.2) | ✓ | ✓ |
| `anchors`, `proof` | The anchors; this account's inclusion in one (§ 6) | ✓ | ✓ |
| `watch` (Amp) | A live signal when a receipt for this account is written | ✓ | ✓ |
| `movement` | One movement of several legs, from several holds | | ✓ |
| tokens other than `pp_credit` | Wallets in several tokens | | ✓ |
| `freeze` / `unfreeze` | Nothing out, money in, owed settlements still paid | | ✓ |
| operators and staff | Roles, approvals above a threshold, the back office | | ✓ |
| `reconciliation` | The invariants' report at one point in time | | ✓ |

A small bank's operator does the operator's part from the command line (§ 8), not through calls.

### 2.5 Refusals

One list for both profiles, each refusal a status and its own code: [contracts/bank CALLS §
Refusals](../../contracts/bank/CALLS.md#refusals). No call is refused for the cap: it counts only deposits (§ 4.1,
[BA019](DECISIONS.md#ba019--the-cap-counts-only-deposits)).

## 3. The money model

### 3.1 The journal

The books are a **journal**: one writer appends entries; each entry names the previous one's hash
([BA005](DECISIONS.md#ba005--the-books-are-an-append-only-hash-chained-journal)). Balances are derived from it and
kept beside it for speed, checked against it (the reconciliation invariants: the journal sums to the
balances, every hold is covered, no balance below zero). It is not a chain: no consensus, no blocks, which is what makes
a bank fast; the ledger anchors it (§ 6).

An entry: `seq` (the journal's number), `kind`, the leaves it changes and by how much, the caller's `key`, the time,
the previous entry's hash, and its own hash. Kinds: `deposit`, `transfer`, `hold`, `capture`, `release`, `refund`,
`settle`, `withdraw`, `payout_paid`, `payout_refused`, `payout_redirected`, `return_excess`, `move`
([FORMATS § 4](../../contracts/bank/FORMATS.md#4-the-journal-entry-ba005)).

### 3.2 Balances

An account has three numbers:

- **available:** what it may spend now, its own leaf's amount (§ 6.7);
- **held:** set aside by its holds, each a leaf of its own, payable only through them;
- **pending:** deposits seen on the ledger but not yet final (§ 4.1): shown, not spendable, in no leaf.

### 3.3 The receipt

Every entry that moves money is answered by a receipt to each account it touches: the entry (its legs as hashes), the
account's own legs, and for each leaf of its that changed a statement the bank signs naming the leaf's amount, its
`debited` and the authorization it applied ([FORMATS § 5](../../contracts/bank/FORMATS.md#5-the-receipt-ba004)). Neither
side of a payment learns the other's balance. A receipt is the customer's evidence: a balance the bank signed and then
left out of its committed books proves the bank cheated (§ 6.4).

## 4. Deposits and withdrawals

### 4.1 Deposits: into the vault, credited once final

A small bank holds one token: `pp_credit`, 1:1 with the ledger token, minor for minor
([NS009](../node-services/DECISIONS.md#ns009--credits-price-and-hold-balances-the-ledger-token-settles)). Money
comes in as a **deposit into the bank's vault** (§ 6.7): anyone pays in with a reference the bank gave the account
(`deposit_ref`), which only that account can open, so a deposit needs no memo and no account of its own. The bank
follows the ledger itself: `pp-bank` links pp-ledger's library and checks blocks as pp-ledger's finality gateway does
([finality](https://github.com/people-post/pp-ledger/blob/main/projects/finality/DESIGN.md)).

1. **Pending:** a deposit in a block the bank has checked is shown in `balance`, and spendable nowhere.
2. **Credited:** once final, the bank credits it to the account's leaf (`deposit`), listed by its number in the vault,
   in the period it is credited and at the latest the first one that starts after it is final; each commitment states
   how many of the vault's deposits it has credited
   ([BA018](DECISIONS.md#ba018--deposits-are-credited-once-final-and-withdrawals-have-no-daily-limit)).

**The cap.** A deposit on the ledger cannot be refused. If it would take an account past its cap, the bank credits up
to the cap and queues a **return** of the rest to the sender (`return_excess`, the vault's `return`), recorded in the
journal ([BA007](DECISIONS.md#ba007--a-small-bank-holds-one-token-under-a-cap-per-account)). The cap counts only
deposits: a payment in (`transfer`, `capture`) and money coming back (`release`, `refund`) are never refused for it,
so a balance passes the cap by what is paid to it, and a deposit into an account already past it is returned whole
([BA019](DECISIONS.md#ba019--the-cap-counts-only-deposits)).

### 4.2 Withdrawals

`withdraw` carries the owner's authorization naming the vault, an amount of available money and a destination ledger
account (which must exist). The bank lowers the leaf (`withdraw`) and proposes the payout to the vault with the debit's
statement; if it doesn't, the owner proposes it itself with its committed leaf. The vault pays the destination once the
commitment covering the debit has stood the check window (§ 6.7): `payout_paid`, or `payout_refused` when the ledger
refuses the payment, which stays owed until the owner points it elsewhere (`payout_redirected`). There is no daily
withdrawal limit: the cap bounds what an account loads, and the vault removed the limit's reasons (BA018).

## 5. Holds, and paying for services

A **hold** sets an amount aside for a `reference` until a deadline, in a leaf of its own that names its payer, its
payee and its expiry (§ 6.7): `capture` pays the payee from it, by the payee's authorization; `release` gives back
what is left, by the payee's at any time or by the payer's after the expiry, which the payer's app signs when it places
the hold, so the bank releases an expired hold when next read (node-services' lazy deadlines). Holds are what node
services need
([BA009](DECISIONS.md#ba009--holds-for-metering-and-deposits-settle-pays-a-payment-promise)):

- **Metering** (pp-node [SV004](https://github.com/people-post/pp-node/blob/main/projects/node-services/DECISIONS.md#sv004--metering-bills-bank-accounts-against-signed-receipts)):
  a user holds an amount for a service; the service captures what it served, against the signed receipts it gave the
  user; the rest is released.
- **Admission deposits:** a hold a community or a relay takes as the cost of admission, released when the member
  leaves in good standing.

### 5.1 Paying a payment promise

A paid offer (a node relay's offer, NR011; any priced service) is paid through pricing's **payment promise** (pp-dude
pricing P002; pp-cpp-core's `PaymentPromise`): payer and payee both sign it, with an amount in `pp_credit`, a
`service_ref` and a release rule. NS009 asks it for a **settlement** field before real payments: where it is paid (a
bank's id, or the ledger). With it:

- `settle` takes the promise and its release (the outcome the release rule asks for: the payer's ack, both acks, or an
  expiry with evidence), checks both signatures, that the settlement names this bank, and that the payer has the
  money, and pays the payee. It is idempotent by the promise's id.
- A payee accepts promises at the issuers it trusts (NS009): by default the org's bank and the ledger; a small bank of
  its own choosing (§ 7).

## 6. Checking a bank

What makes a custodial bank accountable without trusting it
([BA006](DECISIONS.md#ba006--anchors-per-account-proofs-and-a-journal-for-auditors)).

### 6.1 Anchors

Each period (a day to start; the period is in `describe`), the bank commits once on the ledger, through its series
(pp-ledger
[LS001](https://github.com/people-post/pp-ledger/blob/main/projects/ledger-services/DECISIONS.md#ls001--services-anchor-on-the-ledger-the-ledger-does-not-host-them),
programs § 9.2): the root and total of a **Merkle sum tree** of every account's leaf and every hold's (LS005), its
depth, the last receipt statement it covers, and how many of the vault's deposits it has credited. One commitment per
period, whatever the traffic ([FORMATS § 6](../../contracts/bank/FORMATS.md#6-the-periods-tree)).

### 6.2 Proof of reserves

- **Liabilities:** the sum tree's total, what the bank owes its customers.
- **Reserves:** what the bank's vault holds, less the payouts it still owes (§ 6.7).
- **The check:** reserves ≥ liabilities. The ledger makes it on every commitment and refuses one that fails, so a bank
  that is short can't commit.

### 6.3 Each account's proof

`proof` gives an account its leaf and the path to an anchor's root: its balance is included, and the total it adds up
to is the one anchored. A leaf hides the account behind a salt only that account is given, so a path reveals nothing
about the others but the sums along it. The app checks its proof after each anchor, quietly, and says so only when one
fails.

### 6.4 What is public, and what is for auditors

- **Public:** the anchors, the totals, the vault and its deposits and payouts (all on the ledger), and each account's
  own proof and receipts (to that account).
- **For auditors:** the whole journal, which shows who paid whom, when and how much: people's everyday spending.
  A bank hands it to the auditors it names, not to everyone.
- **Fraud is provable by its holder:** a balance the bank signed and can't show in the period's tree, or lowered
  without its owner; a credit it never listed; two receipts with one number; a missed commitment. A commitment the
  vault doesn't cover is refused outright.

### 6.5 The bond

A proof that a bank cheated is worth something only if cheating costs the bank. The bank locks a **bond** on the
ledger that a fraud proof slashes (pp-ledger's
[programs](https://github.com/people-post/pp-ledger/blob/main/docs/contracts/PROGRAMS.md), § 9.3). With the vault
(§ 6.7) the bond no longer covers the deposits:

- **What it is for:** the prover's reward (a share, within the network's maximum of 10 %), the late fee's base, and
  the price of a fault. Any amount above zero. It also sets the **check window**, the time customers have to check a
  commitment and challenge it (2 days by default): a bank's own dial, trading withdrawal time for checking time.
- **Proofs the ledger checks alone:** a missed commitment; two receipts with one number, or a leaf's `debited` going
  down; a leaf whose credits don't add up; a balance, or a credit, the bank couldn't show when challenged
  ([FORMATS § 8](../../contracts/bank/FORMATS.md#8-faults-challenges-and-claims)).
- **The slash** pays the prover's share at once and stops the vault. Once every kept commitment has stood the check
  window, it settles over the **last good commitment**, the newest with no timely challenge left unanswered: the
  vault pays what that commitment covers and refunds later deposits, and the rest goes to the customers by their
  leaves in it, each claiming its own.
- **Late is not slashed:** a commitment after its deadline is still accepted within a grace (72 hours by default) for
  a fee per day late, which the bank pays and which never comes out of the bond (pp-ledger PG024). Only a commitment
  missed past the grace is a fault: slashable about 96 hours after the deadline.
- **Release** needs the bank's **final commitment**, then the release delay (7 days) and the check window, with no
  challenge open, and the vault closed: its customers paid out first (PG025, PG047). A bank closes, or rotates its
  keys, that way.

### 6.6 A late bank

What a client does when a bank is late
([BA015](DECISIONS.md#ba015--a-late-bank-is-frozen-for-new-money-never-for-withdrawals)). The client in pp-cpp-core
(BA013) does it, so every app and service behaves alike:

- **Late is read, never told.** The client reads the series' standing (`current`, `late`, `missed`, `closed`) from
  the ledger when it needs it, under a checked tip, computed from the deadline, the grace and the later of the tip
  block's slot and the slot the client's own clock is in ([FORMATS § 3](../../contracts/bank/FORMATS.md#3-periods-ba006)):
  an old tip cannot show a bank that has since gone late as current.
  Nothing is stored and nobody announces it; the bank can't hide it.
  How the client reads the ledger is
  [BA013](DECISIONS.md#ba013--the-bank-in-four-pieces-contract-client-engine-host)'s open item
  ([CURRENT_STATE](CURRENT_STATE.md)).
- **New money stops, withdrawals never do.** While the bank's series is anything but `current`, the client starts no
  deposit, transfer, hold or `settle` there. Withdrawals, moving to another bank, and a hold's release or refund go on
  in every standing: a late bank is the moment a customer may want its money out. With a vault (§ 6.7) the client
  still asks for them; it is the vault's payment that waits while the series is `late`, and the client shows that.
- **A payee refuses a late bank.** The payee's issuer check (§ 7) accepts a promise settled at a bank only while that
  bank's series is `current`, as it refuses a bank it doesn't trust.
- **Late is shown apart from slashed.** Late says the bank may still catch up, and when its grace ends. Missed says it
  failed and when its bond becomes slashable (deadline + grace + the finality lag); the client then slashes it itself
  (below). Slashed says a distribution exists, the customer's share in it, and until when it can be claimed. Closed says
  the bank is leaving, and until when the customer can still challenge its last tree.
- **The payout time is shown,** in each of these, as a time, not a rule: the earliest the bond could pay out if the bank
  doesn't recover.
- **A missed bank is slashed by its customers.** Once the miss is final, the series, vault and bond have their rent
  for at least a check window more (PG046), which `pp-bank` keeps weeks ahead (FORMATS § 7). The client slashes as soon
  as it reads a slashable miss: the prover's share pays for the call, any one customer or watcher is enough, and anyone
  may top up the rent meanwhile. If nobody slashes before the rent runs out, the vault ends into the recycle account
  with its customers' money (pp-ledger PG047): the limit of a bank whose operator simply disappears and whose
  customers all stay away.

### 6.7 The vault

Accepted ([BA016](DECISIONS.md#ba016--reserves-sit-in-a-vault-the-bank-cant-spend)): a small bank only takes deposits
and pays withdrawals, so its reserves are kept where it can't spend them, and no balance can be lowered without its
owner. pp-ledger built it as one more generic program, the **vault**, and rules on challenges (PG033–PG047); this is
the bank's side, and the names, bytes and limits are pp-ledger's
([PROGRAMS § 9.6](https://github.com/people-post/pp-ledger/blob/main/docs/contracts/PROGRAMS.md#96-vault)).

**The vault**

- **What it holds:** the reserves, in `held`, linked to the bank's series and bond, made in that order: the series,
  then the vault, then the bond, the stake last, each refusing one that doesn't name it and isn't its owner's (PG047).
- **In, a deposit:** anyone pays into the vault, at least the vault's least deposit (a term), with a reference
  `H("pp-ledger/deposit-ref/v1" ‖ accountId ‖ refNonce)` the bank gave the account: opaque to others, and openable by
  the owner, so a deposit the bank never credits is provable (below). The vault numbers deposits; each commitment
  states how many it has credited, at least every one final before its period starts (PG047). The vault keeps a record
  until the commitment that first counts it has stood the check window with no timely challenge open against it or an
  earlier period, and no return of it is pending; a full record ring refuses deposits.
- **Out, a payout,** paid by the ledger, in one of two forms:
  - **A withdrawal:** the debit's own authorization, which the account's key signed naming the vault, the amount and the
    destination ledger account (which must exist). The bank proposes it with the debit's statement; if it doesn't,
    the owner proposes it itself with its leaf and path in a commitment of the authorization's own period, the leaf
    naming that authorization as its last. The ledger pays the destination, and only it, once, when it is
    **payable** (below). A payment the destination refuses stays owed and is skipped; the owner points it elsewhere
    by a signed redirect.
  - **A return:** up to a recorded deposit's amount, to the account it came from, for a deposit past its account's cap
    (`return_excess`, BA007). The bank queues it when it credits the deposit; it waits for the next commitment, and is
    payable like a withdrawal.
- **Cover:** a commitment is refused when its total exceeds the vault's `held` less the pending payouts it covers
  (debited at or before its `lastSequence`); later ones are still in their leaves. So a bank can never owe more than its
  vault can pay: fully reserved, with no leverage.
- **A payout is payable** once the commitment covering its debit has **stood a check window** (the bond's `checkWindow`,
  the bank's default 2 days, so a withdrawal takes 2 to 3 days), the series is `current` (or `closed` after its final
  commitment), the bond is open, and no timely challenge is open against its covering commitment's period or an
  earlier one (pp-ledger PG038, PG047). While the series is `late` or `missed`, or such a challenge is open, payouts
  wait; a late challenge, or one against a newer commitment, never holds them. A timely challenge against an earlier
  period was opened within that period's check window and ends within an answer window, answered or slashable, so a
  withdrawal waits at most about the check window and an answer window, and no one, the bank included, can stall it
  by challenging over and over. A bank that stops committing pays nothing new, and nothing is paid from a tree its
  customers haven't had time to check.
- **On a slash** (PG038), the vault moves nothing until the settlement (PG047), which waits until every kept
  commitment has had its check window, then takes as its
  **base** the newest commitment with no timely challenge left unanswered: never a tree the bank chose at the moment
  it failed. Deposits recorded after the base are refunded to their senders, the payouts the base covers are paid,
  and the rest of the vault goes into distributions over the base, with the bond's rest; each customer claims its own
  leaf. A challenge opened in time thus moves the base back before a forged tree, and the customers recover their
  money.
- **Older payments are final:** a challenge opened after its commitment's check window still slashes the bank but never
  moves the base back, so payments older than the check window and an answer window are final. Its opener gets the
  prover's share and nothing more is paid for it: lost credits found after the window are not paid, since a late
  claim's only evidence is the bank's own signature or tree, which a failing bank could forge for an accomplice
  (pp-ledger PG044). The owner still takes its base leaf's share of everything distributed. So a customer who doesn't
  check within the check window is protected by a watcher that checks for it ([CURRENT_STATE](CURRENT_STATE.md)), not
  by the bond.
- **At the end,** once the final commitment has stood the release delay and the check window with no challenge open,
  anyone closes the vault: as a drain over the final commitment, it keeps every payout still owed and every deposit that
  commitment didn't count, paid out afterwards by `pay` and `refund`, and puts only what is free after that into
  distributions over it, never to the owner; only then can the bond be released (PG047). The bank's own money is a leaf
  like any customer's.
- **Nothing else moves it.** No method pays the owner, and the vault's `onEnd` is the recycle account (PG029).
- **What it can't force:** an owner's own payout covers a bank that applied a debit and kept back the payout or its
  statement, not one that won't apply it. A bank that keeps committing and refuses one customer's `withdraw` holds that
  money until it closes or is slashed: nothing on the ledger makes it apply an authorization. A forced withdrawal would
  be a new challenge kind in pp-ledger ([CURRENT_STATE](CURRENT_STATE.md)).

**No balance lowered without its owner**

A vault keeps money from leaving except as payouts, but a bank could still lower a customer's balance with an entry
the customer never asked for and credit a key it made, which then withdraws. Today a challenge can't catch that: the
bank answers it with its own later statement (PG020). So:

- **A later statement that lowers a leaf answers a challenge only with the owner's authorization:** a signature, by the
  key whose Account ID rebuilds the leaf key (as a claim proves it, PG017), that covers the decrease and can't be
  used twice. A rule on pp-ledger's `holds` answer for claimable leaves, generic, with a bounded answer: one
  authorization answers alone, whatever the account's activity (pp-ledger PG033). Each leaf carries a running total
  of its debits, `debited`, and the owner signs the series, the leaf, its `debited` before, the decrease and the
  debit's purpose, so credits never make it sign again. An answer may lower neither `debited` nor `amount + debited`
  (everything ever credited). Credits need no signature; each is listed by its id (below).
- **An authorization counts only for the leaf key it names,** so only in the period it was signed in: an entry that
  slips past a period boundary is signed again. That keeps an owner's own withdrawal from being replayed later.
- **The app signs a debit only over a state it has checked:** every change to its leaf since its last receipt is a
  credit or a debit it signed; otherwise it signs nothing and challenges.
- **A challenge reaches across periods** (pp-ledger PG036, PG041): an account's period salts come from a chain state
  it got at `open`, each state hashed forward, so a challenge from its last receipt may name any later period still
  kept, and catches a leaf lowered in a period the account made no entry in. The app checks its proof each period it
  can, within the check window to be fully protected, and challenges the first period whose leaf it can't verify. A
  claim, a withdrawal or an answer reveals one period's salt only, which links nothing; a challenge across periods
  reveals the state, which links the account's later leaves, so after one the account's next signed entry is a
  **move**: its whole balance, by its own authorization, to a leaf under a fresh state, leaving a 0 statement on the
  old chain that answers any receipt still out on it.
- **A key per bank:** an account opens with a key of its own for that bank, derived from the person's identity seed
  and the bank's id (so a restored identity finds it again). Its leaf binds that key's Account ID; it signs the
  account's debits and withdrawals and claims its shares. The identity key never reaches the ledger: a withdrawal or a
  disputed answer shows only the bank key.

Every kind that lowers a leaf, and what authorizes it:

| Entry | Lowers | Authorized by | Credits (listed by the authorization's id) |
|---|---|---|---|
| `transfer` | the payer's leaf | the payer's signature | the payee's leaf, the purpose naming its Account ID |
| `withdraw_pending` | the account's leaf | its signature, which names the vault, the amount and the destination; the vault pays out that same authorization | none: a payout |
| `hold` | the payer's leaf, into the hold's own leaf | the payer's signature | the hold's leaf, the purpose naming its payer, payee and expiry |
| `capture` | the hold's leaf | the payee the hold names, by its signature | the payee's leaf |
| `release` | the hold's leaf | the payee's signature at any time; the payer's after the hold's expiry (the app signs it when it places the hold) | the payer's leaf |
| `settle` | the hold's leaf | a capture: a promise settled at a bank is backed by a hold placed when it is made | the payee's leaf |
| a move to a fresh salt | the account's old leaf | its signature | its new leaf |
| a bank's fee | the account's leaf | part of the amount the account signed; a bank takes no fee otherwise | the bank's own leaf, by the same id |
| a deposit undone by a rewind | none | nothing: a deposit is credited only once final (BA018) | |

**Every credit is checkable**

Accepted ([BA017](DECISIONS.md#ba017--every-credit-is-listed-by-its-id)): a debit the owner signs must arrive
somewhere, but a bank could debit a payer as asked and keep the money, telling neither side, or never credit a
deposit. So each leaf in a commitment lists the credits it took in that period, each by its id with its amount, and a
`credited` challenge holds the bank to one credit with one path, however busy the leaf (pp-ledger PG039):
- **A debit's purpose names where it goes:** a `transfer`'s purpose names the payee's bank-key Account ID, the amount
  credited and a nonce, which hides the payee until a dispute; the rest of the debit is the bank's fee. Every entry
  that moves money between leaves does the same (the table above). The payee's leaf lists the credit by the
  authorization's hash, in the debit's period; any leaf of that Account ID will do, and an answer's salt is all its
  owner needs to claim or withdraw from it.
- **A deposit is listed by its number in the vault,** in the period the bank credits it, at the latest the first one
  that starts after it is final; its reference's opening is the evidence. No opening statement is needed.
- **The list adds up:** a leaf's `amount + debited` is its `creditedBefore` plus the list's total, and
  `creditedBefore` is never below the leaf's `amount + debited` in an earlier period. A `holds` answer must pass both,
  so a timely challenge also recovers a credit the bank hid by lowering what came before.
- **A receipt names the authorization it applied:** a debit's leaf statement carries `lastAuth`, that authorization's
  hash (pp-ledger PG040), so it proves that one was applied and not another with the same numbers.
- **A payment note, not the receipt:** the payer's app sends the payee the authorization's hash, the amount credited
  and the nonce, and the payee's app finds that id in its own list. The receipt shows the payer's balance, so it stays
  with the payer and goes to the payee only if the payee's list lacks the credit. Neither side learns the other's
  balance (§ 3.3).
- **Only the payee asks:** a `credited` challenge carries the payee's consent, its key's signature over the credit's id
  (the owner's, for a deposit), since the answer shows the payee's leaf and balance; a payer of one unit can't make the
  bank publish a merchant's balance. The payee challenges with the receipt it was handed, or a watcher does with its
  consent: a standing one, a delegation the account's key signs naming the series, the watcher's public key and an
  expiry, which lets the watcher sign for any credit of that account until it expires and grants nothing else.
- **One debit at a time:** the app signs an account's next debit only after the last one's receipt, or a commitment
  showing it as `lastAuth`, so every debit it signed has a proof. That serializes an account's payments across its
  devices; two devices signing at once is safe, since the bank refuses the stale one and a refused authorization is in
  no statement or leaf.

**What the client shows:** a withdrawal's payout time; a bank counted as reserved only with a vault; when payouts are
paused by an open challenge; and, for each credit it expects, whether the payee's list has it.

## 7. Who runs banks

Anyone may run a small bank; the org's is the default
([BA010](DECISIONS.md#ba010--anyone-may-run-a-bank-the-orgs-is-the-default)). A payee's list of trusted issuers holds
the org's bank and the ledger by default; a person may add other banks. A third-party bank becomes trustworthy **by
default** only once it has a vault and a bond (§ 6.7, § 6.5): until then, adding one is the person's own choice. A
trusted bank whose series is late, missed or closed is refused for new payments ([§ 6.6](#66-a-late-bank)).

A bank is found through its provider, as other services are: the provider's backend lists it, and its `describe` says
its profile, token, limits and keys.

## 8. Running a small bank (`pp-bank`)

`pp-bank` is its own repository: C++, built on pp-cpp-mesh (the mesh), pp-cpp-amp (its request/reply server, for the
Amp binding), pp-cpp-core (checking the provider receipts accounts bring) and pp-ledger's library (keys, signatures,
the Merkle tree, checking blocks)
([BA011](DECISIONS.md#ba011--pp-bank-a-repository-of-its-own-on-the-mesh-amp-core-and-ledger-libraries);
mesh-node-boundary [MB004](../mesh-node-boundary/DECISIONS.md#mb004--one-requestreply-server-on-an-amp-port-in-pp-cpp-amp), [MB007](../mesh-node-boundary/DECISIONS.md#mb007--what-another-host-needs-from-pp-node-for-registration)). It needs no listing with the
registration service (§ 7), so nothing from pp-node.

Bank code lives by role ([BA013](DECISIONS.md#ba013--the-bank-in-four-pieces-contract-client-engine-host)):

| Piece | What it is | Where |
|---|---|---|
| Contract | calls, receipts, proofs, with vectors | `contracts/bank` here |
| Client | sign calls; check receipts (the ledger's leaf statements), an account's entries (`statement`) and its proof; move banks; withdraw; over a transport its user gives it | pp-cpp-core's payment capability, for every app and paid service |
| Engine | the journal, receipts, holds and `settle`, deposits and withdrawals, anchoring | `pp-bank`'s libraries, tagged `lib-vX.Y.Z` |
| Hosts | `pp-bank`'s own binary; later, if wanted, a friends' bank as a pp-node-plus add-on, off by default and capped | `pp-bank`; pp-node-plus by a build decision |

The binary runs like a node, for one purpose
([BA014](DECISIONS.md#ba014--pp-bank-runs-like-a-node-for-one-purpose)): a mesh peer beside pp-node that serves only
the bank and carries no one else's traffic, with pp-node's operator shape (one config file with environment
overrides, a data folder with a single-instance lock, `/status` and `/metrics`, a container image). Its own process
and identity, even on a node's machine.

- **One writer:** the journal is SQLite, written before each answer; a **standby** is fed the journal as it is written
  and takes over when told. A crash recovers by replaying the journal.
- **Keys:** the bank's receipt keys and its ledger account's key (commitments, proposing payouts and returns),
  online. No key moves the reserves: they are in the vault. A receipt key is fixed for its bond's life, so rotating one
  is a new series, vault and bond (FORMATS § 7), announced in `describe`, the customers withdrawing from the old vault
  and depositing into the new.
- **The operator's command line** (every operator task has one): start, limits and caps, the anchor period, an anchor
  now, the vault's cover and owed payouts, answer a challenge, export the journal for an auditor, rotate keys, close.
- **Limits are policy, not API:** `describe` states them; the calls are the same whatever they are. The longest a
  hold lives is one: the payer sets a hold's end, and the bank's clock judges it when the hold is placed
  ([outside-time](../outside-time/README.md#2-the-rule) rule 2b).
- **The slot scale is the chain's** ([outside-time § 3](../outside-time/README.md#3-a-chains-times)): the bank
  places its own clock on slots by the genesis time and slot length in its config, and checks both against the chain's
  config as a checked tip proves it, before its setup makes anything on the ledger and each time it reads the ledger.
  A scale that is not the chain's would place every period wrong, so the bank stops its work with the ledger and says
  why; a config it could not read is read again before anything else is. Nothing from the chain moves the bank's clock.

## 9. What changes elsewhere

- **pp-cpp-core:** the payment promise's settlement field (NS009); the bank client's codecs, checks and flows in the
  payment capability, over a transport its user gives it (BA013), and perhaps the ledger's statement and leaf formats
  moved down from pp-ledger; when `pp-bank` needs them, the environment-override mechanism and a status server that
  takes its host's sections, in the product capability, the server as a target apps don't link (BA014).
- **pp-cpp-mesh:** its own numbers exported, which a host joins to its status server; the media relay server built
  only on first need; a switch to make the punch server a target only (BA014).
- **pp-ledger:** its generic programs (series, vault, bond, challenge, distribution) with the amendments FORMATS § 9
  lists, and the finality bound a bank follows. Built (pg1–pg7); switching them on per network is pp-ledger's pg8.
- **The full bank for institutions (private):** implements the full profile (it is not live, so its own API may
  simply change).
- **pp-node services:** bill through holds and settle promises, with the client in pp-cpp-core; offers price in
  `pp_credit` (NR011). pp-node links nothing of the bank, unless pp-node-plus later carries a friends' bank (BA013).
- **The app:** a balance and the account's proof check, moving to another bank; paying with a promise settled at a
  bank. All through the client in pp-cpp-core; the app pins no `pp-bank`.

## 10. Phases

1. **The calls:** this design accepted; `contracts/bank` with vectors (signing bytes, receipts, the sum tree's leaves).
2. **The journal and receipts** in `pp-bank`'s engine, with its host: accounts, transfers, holds, statements, the
   standby. The client's calls and receipt checks in pp-cpp-core, beside them.
3. **Commitments, the vault and the bond** on the testnet, once pp-ledger switches its programs on there: the series,
   vault and bond; the sum tree with owned leaves and credit lists; deposits by reference, withdrawals as payouts;
   each account's proof and the app's quiet check; answering challenges.
4. **Paying for services:** the promise's settlement field, `settle`, holds for metering.
5. **The watcher** for absent customers (CURRENT_STATE).

The full profile follows in the full bank when it is taken up.

## 11. Several tokens, and `movement`

**Status:** Accepted ([BA020](DECISIONS.md#ba020--a-small-bank-may-hold-several-tokens-and-offer-movement), Hongwei,
2026-12-31); design only, not built; it amends BA007. It rests on pp-ledger's
[PG052](https://github.com/people-post/pp-ledger/blob/main/projects/programs/DECISIONS.md#pg052--a-program-instance-names-its-token-held-money-and-a-calls-payment-are-maps)
(accepted, amending its PG008): each series, vault, bond and distribution names one token in its terms, and a program
account's `held` and the amount a create or a call pays in are maps by token.

§ 2.4 names two things for the full profile only: wallets in tokens other than `pp_credit`, and `movement`, one
movement of several legs. A small bank may offer both, saying so in `describe`; one that doesn't answers them
`unsupported`, as today. The small profile stays a subset of the full one (BA001). A trade between two tokens is a
`movement` with legs in both, not a call of its own: an exchange anyone runs is this engine under a host of its own
(§ 11.5).

### 11.1 One set per token

- **Each token the bank holds has its own series, vault and bond,** each naming that token. The ledger holds a set to
  one token (PG052): a vault or a bond linked to an instance of another token is refused at creation, and a call pays an
  instance only in its token. `pp_credit`'s set is the native token's, as today. Per token, then: its own sum tree and
  total, the ledger's cover check (reserves ≥ liabilities, § 6.2), its own bond, slashed and paying its prover's share
  and late fee in that token. No amount is ever priced in another token, so nothing needs a price.
- **Each token's series has a statement domain of its own:** `pp-bank:balance` for `pp_credit`, as today, and
  `pp-bank:balance:<tokenId>` for another token, its id in plain decimal with no leading zero (`pp-bank:balance:0` is
  never used). A statement names its domain but not its series (FORMATS § 5), and the ledger takes a challenge's
  statement, and an equivocation's, only in the series' own domain (pp-ledger PROGRAMS § 9.3, § 9.4). With one domain
  for two tokens and a receipt key both bonds answer for, a statement made for one token could be opened as an
  `included` challenge against the other set, whose tree has no leaf for it: an honest bank slashed. The ledger checks
  neither that an owner's domains differ nor that its bonds' keys do, so the bank keeps the domains apart. A bank may
  still give each set receipt keys of its own.
- **An account in each token.** An account's key and its leaves' chain states already come from the identity seed and
  the series (FORMATS § 1), so a person has a key, an Account ID and a salt chain per token at one bank. `open` names
  the token; every other call acts in the token of the account that signs it. A `transfer` whose payee is in another
  token is refused. No leaf links a person's accounts across tokens.
- **Rent and fees stay native** (PG052): each set's three accounts pay native rent, and the bank commits each series
  from its own ledger account, in native. The bank's creates and calls carry their amounts as PG052's map; `pp-bank`'s
  setup and commitments follow in their own change, once a pp-ledger library tag has the new forms. A bank listing a
  token so pays three accounts' rent and a bond in it: the operator's price for each token it offers.
- **The client checks the set belongs together:** the ledger ties no two series, so a client counts a bank's tokens
  as one bank (FORMATS § 7) only when every series it uses is owned by the bank's one ledger account and has the same
  period, deadline, grace, grid and number of commitments kept, read at `describe` and on each read.
- **Standing:** each series has its own. A client counts the bank `current` for new money (§ 6.6) only while every
  series it uses is: a `movement` needs all of its tokens current. Withdrawals go on in every standing, per token. A
  fault slashes its own set only: the other vaults keep their customers' money, and those customers check their own
  trees.

### 11.2 One journal, one schedule

- **One journal for every token** (§ 3.1). An entry's legs may fall in several tokens; each leg is a leaf of one set.
  A leg's statement is in its own set's domain, signed by a key that set's bond answers for, numbered `seq · 16 + i`
  as today (FORMATS § 5), so the statements of one entry share its `seq` whatever their token.
- **Every series of a bank has the same schedule:** the same period, deadline and grace, the same number of
  commitments kept (*K*, FORMATS § 10), and first starts on one grid, so an entry falls in the same period in every
  series it touches, an authorization signed for that period counts in each, and no token's ring is shorter than
  another's for a challenge that reads both (pp-ledger PG053's `kept`).
- **Every commitment of a period covers the same journal cut:** its `lastSequence` is the period's last entry, `seq ·
  16 + 15`, in every series. A trade's legs are then in one period of each token's tree, and an auditor's journal
  shows the entry that ties them.
- **Balances per token:** `balance` answers available, held and pending in the account's own token.

### 11.3 `movement`, and orders

Accepted ([BA021](DECISIONS.md#ba021--a-trade-fills-order-leaves), Hongwei, 2027-01-01); design only, not built; on
pp-ledger's
[PG053](https://github.com/people-post/pp-ledger/blob/main/projects/programs/DECISIONS.md#pg053--an-order-leaf-is-lowered-only-with-a-credit-in-another-series-period-by-period).

- **One entry, all or nothing:** up to 16 legs (FORMATS § 4), each lowering a leaf and crediting another, in any of the
  bank's tokens. Legs in one token sum to zero, the bank's fee in that token being a leg on its own leaf. Either every
  leg is applied or none is.
- **A leaf is lowered in one of two ways.** An account's leaf or a hold's, by its owner's authorization in its own
  series (§ 6.7), as every other debit is: paying in several tokens at once is such a `movement`, with no order. An
  **order leaf** (PG053), by a fill, with no signature, the ledger holding each fill to the order's own terms; or by
  its owner's take-back, an authorization, at most one a period.
- **Every credit is listed by its id** (BA017), per token: an authorization's, or an order's fill credit. Each party's
  receipt carries the payment notes of the credits it is owed.

**Orders.** A trade is fills of orders, one order per party, each in the token its owner gives:

- **An order is an order leaf** in the series of the token it gives. Its key carries the owner, the account to credit
  in the other token (the owner's own account there, BA020 item 3), a rate and an expiry. The rate is a least credit
  per unit filled, `rateNum / rateDen`, in base units of the two tokens: the app converts a price by each token's
  decimals (NS021) before the owner signs.
- **Placed by paying in:** the owner's authorization lowers its account's leaf with a credit purpose naming the order
  (PG053's kind 4). That pay-in is one journal entry with its `seq`: the order's place in the order log (§ 11.5),
  bound to the order key of its first pay-in period. The order leaf's chain state is derived as a hold's is (FORMATS
  § 1), from the owner's identity seed, the series and the pay-in's `key`, under a tag of its own given with the build;
  only the owner holds it.
- **The account to credit is the owner's own.** The ledger takes any Account ID the owner signs (PG053), and a person's
  accounts in two tokens share no key (BA020 item 3), so the bank can't tell them apart by the id. The pay-in call is
  therefore signed by the account to credit as well as by the paying account. The bank refuses a pay-in without that
  second signature. It keeps a slip from handing the fills to someone else. And only with the credit account its own can
  the order's owner read that leaf's proof and check its fill credits, the check a `filled` challenge rests on.
- **Refused at placing, one to one with PG053's edges.** The ledger reads an order's terms only when a `filled`
  challenge opens them. So the bank checks them at every pay-in and refuses any order it could never fill without a
  fault:

  | PG053's edge | The bank |
  |---|---|
  | `creditSeries` no series of this bank's, the order's own, one of the same token | refused at placing: it is always one of the bank's other tokens' series, which have a bond, the bank's owner and its one schedule (§ 11.1, § 11.2) |
  | `creditSeries` ended or missed for good | never met while the bank runs: a fill of that period is a fault, as any missed commitment is |
  | `rateNum` or `rateDen` 0 | refused at placing |
  | `⌈filled × rateNum / rateDen⌉` above 2⁶³ − 1 | refused at each pay-in when everything ever paid into the order (`amount + debited` after it), at the rate, would pass that bound |
  | `expirySlot` before the period, or at its largest (no expiry) | refused at placing, as is any expiry past the largest `describe` states |
  | `creditAccountId` all zeros, or not an account open in that token | refused at placing |
  | `creditAccountId` another's | refused at placing: the second signature above |
- **Orders one account keeps open are bounded.** Each order leaf stays in every period's tree until after its expiry,
  even at 0. So `describe` states the most open orders per account and the least pay-in, besides the largest expiry.
  A pay-in past any of them is refused, its code given with the build. An order counts as open until a period starts
  after its expiry, whether or not its owner took back what was left.
- **The bank's fee on a trade.** It comes from one of two places. One is the difference between what two orders' fills
  give and what their fill credits need, up to the share `describe` states, with what is above it credited to the
  orders' owners. The other is a fee leg on an owner's own account, by its own authorization. A fill credit is never
  below the order's least, `⌈filled × rateNum / rateDen⌉`, fee or not.
- **Filled by the bank,** in any period up to the one that holds its expiry. In each period, the owner's account in
  the other token gets one fill credit for that order, at least the period's fills at its rate, rounded up
  (`⌈filled × rateNum / rateDen⌉`). The bank never fills an order after its exact expiry slot. The ledger holds the
  expiry only to the end of that period, so that promise is provable from the journal, not slashable.
- **Taken back by its owner** with an authorization, at any time. The ledger takes one owner's lowering of an order a
  period, so a second take-back waits for the next period. The bank applies a take-back as soon as it arrives, in
  arrival order, and the journal shows on which side each fill fell. Until the take-back is applied, fills at the
  owner's rate stand: the same limit as PG053 states.
- **Kept until it ends:** the bank keeps an order leaf in every period's tree, even at 0, until a period that starts
  after its expiry (PG053). That is why `describe` states the largest expiry it takes.
- **Checked by its owner, or a watcher it trusts:** a `filled` challenge on a period both series still keep (*K*
  periods, FORMATS § 10) needs only the order's ids and its chain state, no signature or consent. The app gives them
  to its watcher with its other leaves' (CURRENT_STATE).
  After a slash or a close, the owner claims the order leaf's share as a hold's payer does.
- **What the ledger checks:** each order's terms, period by period, whatever the other legs are. A bank and one party
  together cannot take the other party's side of a trade: that other party's own order is held to its rate.
- **What it doesn't:** which orders were matched with which, in what order, or at what price beyond each order's
  limit. An order filled at its limit while a better one waited is the order log's to show (§ 11.5), and an order
  never filled is taken back. An order gives one token for one other: several tokens against one in a single order (a
  basket) is not covered, and two orders for it can fill one without the other (PG053).
- **Real money:** until PG053 is built and switched on in a network, the ledger checks no trade there. Offering
  trades for real money before then is the release owner's choice, not a default (BA020).

### 11.4 What stays as it is

- **Services price only in `pp_credit`** (NS009 item 4). A payment promise keeps its amount in `pp_credit`, `settle`
  stays native, and holds for metering are native holds.
- **Amounts are integers in the token's base unit** on the wire; a screen reads them by the token's decimals (NS021).
- **Credited once final, for every token** (BA018), with the open finality item (BA013) carried over: a trade on a
  deposit rests on the bank knowing that deposit is final.
- **The cap is per token,** on what an account loads from the ledger (BA019), stated in `describe` with each token.
  `describe` names one `token` today (CALLS); its list of tokens is an addition to the contract, made with the build.

### 11.5 An exchange on this engine

The light exchange (anyone runs it, a few pairs its operator picks, deposits and withdrawals like a bank's) is this
engine with several tokens, `movement` and orders, under its own binary. The order book and matching are a library above
the engine, linked only by that binary: a bank's binary carries none of it. Same repository until code shows a need for
another. The client stays in pp-cpp-core's payment capability (BA013). The institutional exchange implements the full
profile and is not designed here.

The order log is designed next. An order is already an entry of the one journal: its pay-in, signed by its owner and
answered by the bank's receipt with its `seq` (§ 11.3). Its limits are stated now:

- **It proves a fill out of turn** against the log, to whoever holds the log: an auditor, or a party with the entries
  it needs.
- **It does not stop** the operator from seeing an order and filing its own just ahead, nor from delaying or dropping
  an order before it has a `seq`. A client takes the operator to be the worst one.
- **"Challengeable against the bond"** needs a proof the ledger checks without knowing what an order is. That is later,
  and separate from "provable".
