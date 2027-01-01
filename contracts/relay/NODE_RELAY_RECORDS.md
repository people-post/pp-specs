# Node relay records: invites, revokes, offers and ownership

**Status:** Draft (pp-node node-relay NR008, NR011). The codecs and the invite check are pp-cpp-core's; the invite in
a registration and `invite-revoke` are sent over Amp by pp-cpp-comms and taken by pp-node. Their bytes are frozen by
[`node_relay_vectors.json`](../../vectors/node_relay_vectors.json), written by pp-cpp-core and published here
2026-12-17 (pp-specs v1.6.0). The priced offer, its `pay_to` entry and the `offer-set` check are built in pp-cpp-core,
and pp-node serves a priced offer and takes `offer-set` (first-loop fl4). What is marked **new with the store** (accepted 2026-12-18) is not built.

Every record names its **provider** by an id (an Account ID today, `account:…`; an organisation's id later) and is
checked as **signed with the provider's authority**: today, by the account's signing key (its Account ID is that key's
hash, so the record proves itself against the provider's card). Every record keeps its extension area for a later
chain of authority (an organisation's key set and its delegates); no record assumes a single owner.

## Ownership

Proven both ways; both halves must agree:

- **The account's half:** its card's `owned_relays` entry ([CARD_ENTRIES.md](CARD_ENTRIES.md)) lists the relay id.
- **The relay's half:** its certificate (either version) carries a non-critical extension entry:

| Type | Critical | Name | Objects | Value |
|------|----------|------|---------|-------|
| `0x0004` | no | `owner` | relay certificate | `LenUtf8 provider id` (`account:…`) |
| `0x0005` | — | `authority` | invite, offer, revoke, [provider receipt and its revoke](PROVIDER_RECEIPT.md#who-signs) (reserved) | reserved for an organisation's chain of authority; defined with organisation accounts |
| `0x0006` | no | `pay_to` | offer (new) | `LenUtf8 networkId ‖ u64 account number`: where a priced offer is paid ([PAYMENT.md](PAYMENT.md)) |

The operator set signs the certificate; the owner's account signs its card: a relay's operator key is never the
owner's account key.

## Invite

What admits an account to a node relay (NR008). JSON, carried in the registration (`invite` in `register/finish`'s
body) and to the invitee in a chat message:

```json
{ "invite_version": 1, "relay_id": "relay:…", "provider": "account:…", "invitee_account_id": "account:…",
  "issued_at": 1764201600000, "expires_at": 1771977600000, "ext_b64": "<optional>", "signature": "<typed, base64>" }
```

```
signed = "pp-browser:relay-invite" 00 ‖ u8 1 ‖ 32 bytes relay id ‖ LenUtf8 provider ‖ LenUtf8 invitee_account_id
         ‖ i64 issued_at ‖ i64 expires_at ‖ ext area
```

- `provider` and `invitee_account_id` are each 1 to 256 bytes with no control character (no byte below `0x20`, nor
  `0x7F`), as every provider record's ids.
- `0 < expires_at − issued_at ≤ 90 days`. Nothing renews an invite: it bounds admission, not membership
  ([§ Membership](#membership)).
- The relay accepts a registration with an invite whose relay id is its own, whose provider is its `owner`, for the
  registering account, signed by the provider's key, with `issued_at` at most 5 minutes ahead of the relay's clock
  (the clock skew allowed, as for [provider receipts](PROVIDER_RECEIPT.md#how-a-service-verifies-a-receipt)), not
  expired (`now < expires_at`) and not revoked (`issued_at` after the revoke's time, [§ Revoke](#revoke)). The owner's
  own account needs no invite,
  nor does an account whose registration is held ([§ Membership](#membership)).
- A newer `invite_version`, an unknown signature algorithm or an unknown critical extension entry →
  `relay_upgrade_required` (the receiver's order, SIGNED_FORMATS § 1.1). pp-node answers `invite_required` for these
  today, and moves to `relay_upgrade_required` when it adopts pp-cpp-core's record codec.
- A relay answers a registration without a usable invite (any other refusal of it) `invite_required` (403, new).

## Revoke

The owner's signed call to its own relay, ending an invite at once (NR008). A signed call of
[PROTOCOL.md](PROTOCOL.md):

| Domain | Fields after the audience |
|--------|---------------------------|
| `pp-browser:relay-invite-revoke` | account_id (the owner), invitee_account_id, u8 delete_mail (0 or 1), i64 timestamp |

Over Amp `op: "invite-revoke"`. The HTTPS form, `POST /v1/invites/revoke`, has no client yet: node relays are
reached over Amp. After it the relay takes no new mail for the
invitee; with `delete_mail` 0, mail already waiting stays fetchable until it expires (collect-only); with 1, it is
deleted at once ("remove and delete their mail now"). Revoking the owner's own account is refused.

**The revoke's time** is the call's signed `timestamp`: the owner's own, as an invite's `issued_at` is, and compared
only with those ([outside-time](../../programs/outside-time/README.md#2-the-rule) rule 2c). The relay's clock judges
the call fresh, as it does every signed call, and plays no other part:

- An invite for the invitee whose `issued_at` is at or before the revoke's time no longer admits; one issued after
  it admits. A device that runs ahead of the relay, or behind it, gets the same answers.
- The relay keeps the latest time it recorded for an invitee. A revoke signed earlier than one it holds leaves that
  one in place.
- A revoke ends the registration the relay holds when what admitted it (its invite, or a provider receipt) was
  issued at or before the revoke's time. A registration admitted by a later one is not ended: its mail stays, also
  when the call asked to delete it, and no receipt revoke is issued for it. The call is still answered as taken.
- On a relay that signs receipts, a revoke that ends a registration also issues the relay's own
  [receipt revoke](PROVIDER_RECEIPT.md#revoke), at the relay's clock. At receipt checks it does what every receipt
  revoke does: the account's receipts issued until then are refused. At the relay's registrations it meets only the
  relay's own times: it does not reach an account the relay admitted again after it, and it does not decide which
  invites admit, whoever sends it back to the relay.
- **A limit:** an owner with two devices whose clocks differ. An invite signed on one and a revoke signed on the
  other are compared each at its own device's time, so a revoke can leave standing a registration admitted by an
  invite the other device dated after it. [`owner-members`](OWNER_STATUS.md#owner-members) shows the owner whether
  the account still stands as a member.
- **A limit:** an account a provider receipt admitted. The receipt's `issued_at` is what the revoke's time is compared
  with, and for a receipt a relay signed that is the relay's clock, not the owner's. No app registers with a receipt
  yet ([PROVIDER_RECEIPT.md § Calls](PROVIDER_RECEIPT.md#calls)).

**New with the store** ([STORE.md](STORE.md)): on a relay with a store, `delete_mail` 1 also ends the invitee's holds at
once, and with 0 the invitee has the store's grace period
([STORE.md § When it ends](STORE.md#when-it-ends)). The call's bytes do not change: "delete now" covers what the
relay keeps for the account, mail and blobs alike.

## Membership

**Accepted (Hongwei, 2026-12-21; [first-loop FL015](../../programs/first-loop/DECISIONS.md#fl015--the-relay-holds-membership-an-invite-only-admits)); not built.**
Who may use a node relay is the relay's to know. An invite admits an account; from then on the relay keeps it, and
apps exchange nothing more about it.

- **An invite admits.** The relay checks an invite ([§ Invite](#invite)) when an account that holds no registration
  registers, or asks for a quote ([PAYMENT.md](PAYMENT.md)).
- **A held registration needs none.** While an account's registration is held and the account is not revoked,
  `register` and the receipt's renewal ([PROVIDER_RECEIPT.md](PROVIDER_RECEIPT.md)) ask for no invite. Each extends
  the registration to at most 90 days ahead and, on a priced relay, no further than the paid time, whatever the
  `expires_at` of the invite that admitted the account. An `invite` sent with such a call is ignored, so an app that
  still sends an old one is not refused for it. Where the paid time is the bound, a renewal can leave the end where
  it was. An app that sees its end unmoved asks again no sooner than six hours later, not at once; it asks at once
  after it has paid, or when the account's providers change.
- **A lapse ends it.** A registration that ran out unrenewed, or that the account ended itself (`revoke`), is gone:
  the account registers again as a newcomer does, with a usable invite. The invite that admitted it serves again
  while it is still usable; past its `expires_at` only a new invite from the owner admits. An account that stops
  using a relay therefore leaves it without anyone acting.
- **The owner ends it** by [§ Revoke](#revoke), and the relay says so to the account itself. From the revoke on, for
  as long as the account's registration is held, the answers to that account's `poll_inbox` and `pay-quote` carry
  `"membership": "revoked"` beside their own fields. The key is its own, not the store's `standing`
  ([STORE.md § Gates](STORE.md#gates)), in which a removed account is in grace. No other answer changes: mail still waiting is served, `receipt`
  answers `receipt_revoked`, and a `register` needs an invite issued after the revoke. An app that reads the field
  stops using the relay at once, as for `receipt_revoked`; an app from before the field ignores it and learns at its
  next renewal. The field speaks of the registration the relay holds, not of an invite. An invite the app holds and
  has not registered with stays open, and `register` decides it: admitted when issued after the revoke, else
  `invite_required`. Both times are the owner's ([§ Revoke](#revoke)), so on one device the order it signed them in
  decides.
- **A new owner keeps no member it did not admit.** When the relay's certificate comes to name another owner
  ([CLAIM.md](CLAIM.md)), every account the relay admitted before the change stands as one revoked with `delete_mail`
  0 does: it collects what waits for it, its answers carry `"membership": "revoked"`, its receipt's renewal answers
  `receipt_revoked`, and a `register` needs the new owner's invite (`invite_required` without one). The relay goes
  by its own clock for when it admitted an account, not by the invite's `issued_at`.
- **The owner's app reads who joined** with `account_card` for an account it invited: `not_registered` until the
  account has registered. `owner-members` ([OWNER_STATUS.md](OWNER_STATUS.md)) replaces that reading
  when it is built: one call, the same on every device of the owner, and it shows a revoke, which `account_card`
  cannot.
- **The operator has the same two powers at the node**, without the owner's account: to list the relay's members,
  and to remove one. A removal does at the relay what the revoke with `delete_mail` 0 does. Its time is the relay's
  own: its clock at the removal plus the five minutes an invite may run ahead ([§ Invite](#invite)), so it ends every
  invite the relay could have taken until then
  ([outside-time](../../programs/outside-time/README.md#2-the-rule) rule 2b). An invite the owner issues in about
  the five minutes after a removal is refused; a later one admits. The node issues no
  receipt revoke for it ([PROVIDER_RECEIPT.md § Revoke](PROVIDER_RECEIPT.md#revoke)), so a receipt the account
  already has runs to its end; to delete an account's mail and files at once, the owner's revoke is the way. An
  owner who lost its account is not left with members it cannot end.

## Offer

What the owner offers on a relay (NR011). JSON, served by the relay (`op: "offers"` over Amp, `GET /v1/offers` over
HTTPS, unsigned) and shown on the owner's contact page:

```json
{ "offer_version": 1, "provider": "account:…", "relay_id": "relay:…", "who": "friends",
  "limits": { "retention_days": 7, "max_records": 1000, "max_bytes": 16777216 },
  "price": { "amount_minor": 0, "currency": "pp_credit", "period": "month" },
  "issued_at": 1764201600000, "ext_b64": "<optional>", "signature": "<typed, base64>" }
```

```
signed = "pp-browser:relay-offer" 00 ‖ u8 1 ‖ LenUtf8 provider ‖ 32 bytes relay id ‖ u8 who (1 friends, 2 anyone)
         ‖ u32 retention_days ‖ u64 max_records ‖ u64 max_bytes
         ‖ u64 price_minor ‖ LenUtf8 currency ‖ u8 period (0 none, 1 month) ‖ i64 issued_at ‖ ext area
```

- JSON names of the coded fields: `who` `"friends"` (1) or `"anyone"` (2); `period` `"none"` (0) or `"month"` (1).
  Any other name is refused.
- `who` is `friends` for now; `anyone` is defined but not offered until offers to strangers are designed.
- `currency` (`price.currency` in JSON) is 1 to 256 bytes with no control character (no byte below `0x20`, nor
  `0x7F`), as the provider id; `pp_credit` is the only one offered for now, but a reader takes any within those bounds.
- The integers: `retention_days` 0 to 2³² − 1; `max_records`, `max_bytes` and `price.amount_minor` (`price_minor`) are
  u64 in the signed bytes and JSON integers in the record, so 0 to 2⁶³ − 1 (the JSON form's integers are i64: a larger
  value is not written, and is refused when read). They are plain JSON numbers, never strings, fractions or exponents,
  and are exact at every size: a reader parses values above 2⁵³ as 64-bit integers, not as doubles.
- **The order of a mailbox.** A mailbox hands an account its records in the order it stored them: the answer to
  `poll_inbox` lists them oldest first, and a cursor names a place in that order. A record stored later is never handed
  over before one stored earlier that the mailbox still holds. So a sender whose second record can only be read after
  its first leaves the first at a relay, and the second at the same relay once that one is taken. `stream_history`
  has its own order, by the stream's index key, as its call says.
- **What the limits count, and how a full mailbox makes room.** `max_records` and `max_bytes` count the records a
  mailbox holds for one account, read or not. A record leaves at the end of its retention, by `clear_inbox`, or as
  this entry says.
  - Every device of an account polls the same mailbox, so `ack_inbox` deletes nothing: it marks as read, for the
    account, the records the mailbox holds up to that cursor. A cursor past what the mailbox holds marks no record
    that arrives later, and a later, lower cursor changes nothing.
  - When a `send` would pass a limit, the relay first makes room from the recipient's read records, oldest first, and
    only as much as the new record needs; then it stores the record. If the read records cannot make that room, none
    is removed and the answer is `busy`: unread records are never removed to make room.
  - The same holds when the relay's own room for all mailboxes is full: room is made from the recipient's read
    records only, never from another account's.
  - Nothing tells a reader that a record was made room for: a poll, a watch or a stream's history goes on to the next
    record there is. A device that was away while another one read can therefore miss a record, and only in a mailbox
    that filled within its retention. A record sent again after it was made room for is stored again; taking a message
    once stays the client's.
- `price_minor` is 0 on every relay today. **New** (first-loop FL011): an offer to friends with a price
  above 0 is paid by a plain ledger transfer, as [PAYMENT.md](PAYMENT.md) says. It has `period` `month` (30 days) and
  carries a `pay_to` entry (`0x0006`) in its extension area: the ledger's `networkId` (1 to 256 bytes, no control
  character) and the provider's account number on it. The entry is not critical: a reader from before it sees the
  price and nowhere to pay. A relay refuses a priced offer without the entry, or with `period` `none`.
- Later, an offer to anyone is settled by the pricing project's payment promise, whose `service_ref` names the offer
  (`offer:<relay id>:<issued_at>`); settling it gets the payer an invite.
- The limits are what the owner promises. The relay is their source: it reports what it enforces in `offers`'
  answer, the owner's app builds the offer from that, and a relay refuses an offer that promises more
  ([§ Giving a relay its offer](#giving-a-relay-its-offer)).

### Giving a relay its offer

**New** (first-loop FL011). The owner's app signs the offer and sends it to the relay in an unsigned
call: over Amp `op: "offer-set"`, the body the offer's JSON. The offer signs itself, as a
[receipt revoke](PROVIDER_RECEIPT.md#revoke) does.

- The relay takes an offer for its own relay id, whose provider is its `owner`, signed by the provider's key, with
  `issued_at` at most 5 minutes ahead of its clock and later than the `issued_at` of the offer it holds for the same
  `who`. It then serves the new one in `offers`, and the old one is gone.
- The offer it already holds, sent again, is answered as taken: the same record byte for byte, its signature
  included. The same terms signed again are a new record, because a signature differs each time it is made, and a
  new record needs a later `issued_at`. So an app that retries sends the record it kept, and an app that signs again
  uses the present time. An older one, or any it would not take, is refused (`invalid_request`), so nobody can put an
  earlier price back.
- A relay holds one offer per `who`. With none, it is free and `offers` answers an empty list.
- **A priced offer** is taken only if it can be paid ([PAYMENT.md § The price](PAYMENT.md#the-price)): currency
  `pp_credit`, period `month`, a well-formed `pay_to`, and a price within the bound. Any other is refused
  (`invalid_request`).
- **An offer that promises more than the relay enforces** (**new with the store**, [STORE.md](STORE.md)) is refused
  (`invalid_request`): `retention_days`, `max_records` or `max_bytes` above the relay's own. The refusal's `body`
  holds `limits`, the relay's, so the app builds the offer again from them. Promising less is allowed.
- **A priced offer for a ledger network the relay cannot read** is refused with `payment_unavailable` (reason
  `no_network`): the relay has no network card and no setting for the `pay_to` network. This keeps an owner from
  putting a price on a relay that could never see a payment.
- **A priced offer is taken only once the relay has read that its `pay_to` account exists** (**new with the store**) on
  that ledger. An account that does not exist is refused `payment_unavailable` (reason `no_account`). So is an offer
  the relay could not check because no ledger node answered (reason `ledger_unreachable`); the owner's app tries
  again. A relay never takes a price unchecked: friends would get quotes that can never be credited.
- **Three more refusals.** An offer of a newer version, with a signature algorithm the relay does not know, or with a
  critical extension entry it does not know, is refused with `relay_upgrade_required`, as a signed call would be. An
  offer to `anyone` is refused (`invalid_request`): such offers are not taken until they are designed. A relay that
  holds no key of its owner (never claimed, and its owner never registered with it) cannot check an offer and refuses
  it (`invalid_request`).
- **The order of the checks,** so every relay gives the same answer to the same offer: the relay holds its owner's
  key; the record's version and signature algorithm (`relay_upgrade_required`); the record and its signature; its
  critical entries (`relay_upgrade_required`), read only once the signature holds, as every signed record is; the
  relay's own id and its owner as provider; `who` is `friends`; `issued_at` at most 5 minutes ahead; a priced offer
  that cannot be paid (`invalid_request`); the offer already held (taken); one not newer than the held offer for its
  `who` (`invalid_request`); limits above the relay's (`invalid_request`, with `body.limits`); a priced offer on a
  network the relay cannot read (`payment_unavailable`); a priced offer whose `pay_to` account the ledger does not
  confirm (`payment_unavailable`); then taken. The checks the relay makes alone come first and the ledger last. So
  an older priced offer for an unknown network reads `invalid_request`. A check that names no code refuses with
  `invalid_request`.
- **The answers.** `offer-set` answers `{}` when the offer is taken or was already held. `offers` answers
  `{ "schema_version": 1, "offers": [ …offer JSON… ] }`, at most one per `who`. A client takes the first offer for each
  `who` it knows and checks it (the relay's id, its owner as provider, the signature); one that fails is ignored: that
  `who` reads as no offer, not as an error, whatever follows it in the list. An offer whose `who` is not a known name,
  and a further offer for a `who` already seen, are dropped before any signature is checked. So a client makes at most
  one signature check per known `who`, two today, however long the list is. The vectors' `offers.answers` hold an
  answer with one offer per `who`, a further offer for a `who` already seen, a first offer that fails, an unknown
  `who`, and a failing offer beside another `who`, each with the positions a client takes.
- **No offer older than one seen.** An app keeps, for each relay and `who`, the newest `issued_at` of the offers it
  has taken: ones that verified and were dated at most 5 minutes ahead of its own clock, as a relay takes one. An
  offer served later with an older `issued_at` is not the owner's present terms. The app takes it neither as a price
  nor as no offer: it shows that the relay serves terms that are not current, asks for no quote and pays nothing on
  it. An owner's own offer counts as seen once the relay took it. An app that never saw the newer offer has nothing
  to go by, and a relay that serves no offer at all reads as free: both are the relay's word
  ([what a contract requires of a provider](../README.md#what-a-contract-requires-of-a-provider)).

### What the relay says of itself

**New with the store** ([STORE.md](STORE.md)). Beside `offers`, the same answer carries two keys of the relay's own,
and its provider's end notice when there is one ([§ The end notice](#the-end-notice)). The two keys are the relay's
word, unsigned, and open to anyone before registering, as the answer is. A reader from before them ignores them.

```json
{ "schema_version": 1, "offers": [ … ],
  "payment_networks": [ "…" ],
  "limits": { "grace_s": 2592000,
              "mailbox": { "retention_days": 7, "max_records": 1000, "max_bytes": 16777216 },
              "store":   { "quota_bytes": 268435456, "max_blob_bytes": 268435456, "max_hold_s": 0,
                           "max_pending": 4, "pending_s": 86400, "read_bytes_per_day": 4294967296,
                           "anyone_by": "nobody" } },
  "end": { …the end notice… } }
```

- **`payment_networks`**: the `networkId` of each ledger network the relay can read, the ones a priced offer's
  `pay_to` may name. Empty when it reads none. The owner's app offers these instead of asking the owner to type one.
- **`limits`**: what the relay enforces now. `grace_s` is the relay's grace period, whether or not it has a store:
  how long an account that stopped can still take out what the relay keeps for it, and the shortest notice its
  provider may give of an end. `mailbox` has the three an offer promises. `store` is there only while
  the relay's store is on, with the names and units of `store-list`'s `usage`
  ([STORE.md § Limits](STORE.md#limits)); `anyone_by` is `nobody`, `owner` or `accounts`. What bounds the whole
  relay is the operator's and is not reported.
- An offer signed earlier keeps its limits when the relay's settings change. An owner who lowers the relay's limits
  signs a new offer; a friend's app shows the relay's own `limits` where they are lower than the offer's.

## The end notice

**New with the store** ([STORE.md](STORE.md); node-services NS017). A provider that stops a relay says when, ahead of
time, so that the people on it can move what it keeps for them. It covers the whole relay, the mailbox too.

```json
{ "end_version": 1, "provider": "account:…", "relay_id": "relay:…", "issued_at": 1764201600000,
  "ends_at": 1766793600000, "ext_b64": "<optional>", "signature": "<typed, base64>" }
```

```
signed = "pp-browser:relay-end" 00 ‖ u8 1 ‖ LenUtf8 provider ‖ 32 bytes relay id ‖ i64 issued_at ‖ i64 ends_at
         ‖ ext area
```

- **`ends_at`** is when the relay stops, in Unix milliseconds. `0` withdraws an earlier notice.
- **Giving it to the relay** is an unsigned call that carries the record, as an offer is given: over Amp
  `op: "end-set"`, the body the record's JSON, answered `{}`. The relay takes it under the checks of
  [§ Giving a relay its offer](#giving-a-relay-its-offer) that apply to it: it holds its owner's key; the record's
  version and algorithm (`relay_upgrade_required`); the record and its signature; its critical entries; its own id
  and its owner as provider; `issued_at` at most 5 minutes ahead; the notice already held (taken); one not newer
  than the notice held (`invalid_request`).
- **At least a grace period ahead.** A notice whose `ends_at` is not 0 and is earlier than `issued_at` plus the
  relay's `grace_s` (`limits.grace_s`, one number for the relay whether or not its store is on) is refused
  (`invalid_request`), so every account has at least that long to move.
- **Served to anyone** as `end` in `offers`' answer, and to accounts as `usage.ends_at` in `store-list`. A client
  checks the record as it checks an offer and ignores one that fails.
- **The relay cuts nothing early.** Holds keep their ends, and reads and releases go on until `ends_at`.
- An app that sees a notice tells its person, and moves what it holds there to another provider.

