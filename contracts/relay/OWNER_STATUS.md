# The owner's view of its relay

**Status:** Accepted (Hongwei, 2026-12-21;
[first-loop FL016](../../programs/first-loop/DECISIONS.md#fl016--the-owner-reads-its-relay-over-amp-status-and-members));
not built. The owner runs the node from the app (pp-node
[home-node](https://github.com/people-post/pp-node/blob/main/projects/home-node/DECISIONS.md) HN005), and HN006
names the same status in the app as a later step.

Two read-only calls that a node relay answers to its owner and to nobody else: `owner-status`, a small snapshot of
the node, and `owner-members`, the list of who is registered. They carry what the node's own page and its operator
commands show, so an owner can see that the node works, and who uses it, without a shell.

## The calls

Signed calls of [PROTOCOL.md](PROTOCOL.md), over Amp only ([AMP.md](AMP.md)); they have no HTTPS path.

| Domain | Fields after the audience | Over Amp |
|--------|---------------------------|----------|
| `pp-browser:relay-owner-status` | account_id (the owner), i64 timestamp | `op: "owner-status"` |
| `pp-browser:relay-owner-members` | account_id (the owner), after, i64 timestamp | `op: "owner-members"` |

- **Only the owner.** The relay answers the account its certificate names as `owner`, checked as every signed call
  is. Any other account is refused `owner_only` (403, new). A relay that names no owner refuses everyone the same
  way.
- **They change nothing.** Neither call writes, renews or counts as use of the relay.
- **`after`** is a string: empty for the first page, else the `next_after` of the page before.
- **Data, not words.** Times are Unix milliseconds (UTC), sizes are bytes, and what a person reads is the app's to
  word (cpp-source-layout CS026). An answer carries no sentence.
- **A reader ignores a key it does not know,** and reads a value it does not know in a list below as "not known".
  A relay leaves out a key whose value it cannot read now; it never sends 0 or an empty string in its place.

## `owner-status`

```json
{ "schema_version": 1, "checked_at": 1796169600000,
  "version": "11.4.0", "started_at": 1796083200000, "update_due": false,
  "reach": { "answer": "direct", "path": "mapped", "basis": "probed", "mapping": "upnp",
             "evidence_at": 1796169540000 },
  "in_use": { "accounts": 4, "messages_held": 12, "calls_now": 0, "calls_today": 3,
              "relayed_bytes_today": 52428800 },
  "store": { "on": true, "full": false, "blobs": 31, "bytes": 734003200, "budget_bytes": 8589934592 } }
```

| Field | What |
|-------|------|
| `schema_version` | 1 |
| `checked_at` | When the relay built this answer |
| `version` | The node's version, as text |
| `started_at` | When the node's process started. The app works out how long it has been up |
| `update_due` | `true` while a service the node registers with has refused its version as too old (`client_upgrade_required`) and no such call has gone through since. The node knows no "latest version", so this is all it can say |
| `ends_at` | Optional. When the relay stops, when its provider has said so ([the end notice](NODE_RELAY_RECORDS.md#the-end-notice)) |
| `reach` | How the node can be reached from outside: below |
| `in_use` | Counts: `accounts` (registrations held, the owner's included), `messages_held`, `calls_now`, `calls_today` and `relayed_bytes_today` (both since 00:00 UTC) |
| `store` | Absent on a relay without a store ([STORE.md](STORE.md)). `on`, `full`, `blobs`, `bytes` (held now) and `budget_bytes` (what the store may hold) |

**`reach`:**

| Field | Values |
|-------|--------|
| `answer` | What the owner is told (pp-node home-node HN008): `direct`, `public_node` (through a public node), `not_reachable`, `checking` (no verdict yet), `not_known` |
| `path` | The mesh's verdict: `direct`, `mapped`, `relayed`, `unreachable`, `unknown` |
| `reason` | Optional, why the path is not better: `no_router_protocol`, `mapping_refused`, `double_nat`, `carrier_nat`, `no_public_node`, `probe_unanswered`, `forward_unverified`, `no_inbound_seen`, `blocked`, `outbound_only` |
| `basis` | What the verdict rests on: `probed`, `configured`, `seen`, `none` |
| `mapping` | Optional, how the router's port was opened: `upnp`, `nat_pmp`, `pcp` |
| `evidence_at` | Optional. The last proof from outside that the node is reached: a dial-back that passed, or an outsider's unasked link. Present only for `direct` and `mapped`. The mesh keeps no time for the verdict itself, so no other path has one |

This is not the store's `usage.reach` ([STORE.md](STORE.md)), which says the same verdict more coarsely to a friend's
app that decides how files move.

## `owner-members`

```json
{ "schema_version": 1, "checked_at": 1796169600000,
  "members": [
    { "account_id": "account:…", "standing": "owner", "registered_at": 1795000000000,
      "expires_at": 1803945600000 },
    { "account_id": "account:…", "standing": "member", "registered_at": 1795100000000,
      "expires_at": 1798761600000,
      "payment": { "state": "credited", "paid_until": 1798761600000, "…": "…" } },
    { "account_id": "account:…", "standing": "revoked", "revoked_why": "removed",
      "registered_at": 1795200000000, "expires_at": 1797000000000 } ],
  "next_after": "account:…" }
```

- **Every registration the relay holds** (its end not yet passed), in the order of `account_id`, at most 100 to a
  page. `next_after` is absent on the last page. A list that changes between pages is read again from the start.
- **`standing`:** `owner`; `member`; or `revoked`, the one state of
  [NODE_RELAY_RECORDS.md § Membership](NODE_RELAY_RECORDS.md#membership). `revoked_why` is then `removed` (the
  owner's revoke, or the operator's removal) or `previous_owner` (the relay admitted the account before this owner
  owned it); where both hold it is `removed`.
- **`registered_at`** is when the relay admitted the account, by its own clock; **`expires_at`** is when the
  registration ends unless it is renewed.
- **`payment`** is present on a relay with a price, for every account but the owner: what
  [`pay-quote`](PAYMENT.md#the-quote-call) with `periods` 0 would answer that account, without `schema_version`
  and `membership` (`standing` says it). So the owner sees a member's paid time, and its newest quote with what was
  received and what was seen; an account with no quote has `state` `none` and its `paid_until`.
- **This is how the owner's app reads who joined and who was revoked,** on every device of the owner. An account
  the app invited that is not in the list has not registered.

## What the owner is not told

- Nothing of a member's network addresses, and nothing of when or from where a member connected.
- Nothing of a member's traffic: no count of one account's messages, calls or stored bytes. `in_use` and `store` are
  totals.
- No name a member typed. The owner's app has its own names for its contacts and matches by `account_id`.
- Nothing of other nodes: the helpers, parties and listings a node's own page may show stay there.

An owner operates the node and could read its disk. These calls are not what stops that; they are what an app shows,
and an app shows membership and payment, not what members do.

## Refusals

| Code | Status | Meaning |
|------|--------|---------|
| `owner_only` | 403 | (new) The call is the owner's and the caller is another account, or the relay names no owner |

**The owner's other calls answer the same way,** once a relay has this code:

| Call | Case | Before | With this code |
|------|------|--------|----------------|
| `invite-revoke` | The caller is not the owner | 403 with no code | `owner_only` (403) |
| `offer-set`, `end-set` | The relay names no owner | `invalid_request` (400) | `owner_only` (403) |
| `offer-set`, `end-set` | The record's `provider` is not the owner | `invalid_request` (400) | `owner_only` (403) |

Unchanged: a relay that holds no key of its owner yet, and a record whose signature fails, still answer
`invalid_request`. Only the owner's app makes these calls, so no released app reads the answers that change.

**A relay from before these calls** answers `relay_upgrade_required` (400), as for any op it does not serve. A node
whose relay role is off has no relay endpoint, so the app's link is refused before any answer. In both cases the app
says that the node needs an update or is not serving, and shows nothing in the status' place.

## Vector cases

[`vectors/node_relay_vectors.json`](../../vectors/node_relay_vectors.json) has `owner_status` (one case, `status`)
and `owner_members` (`first_page` with `after` empty, and `later_page`): the fields and the signed bytes of each call.
Its `offers.offer_set` and `end_notices.end_set` cases `not_the_owners` answer `owner_only`; `signed_by_another_key`
(the owner as `provider`, another key's signature) still answers `invalid_request`.
