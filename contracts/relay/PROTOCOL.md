# The relay protocol: the calls

**Status:** Draft. Every byte here is today's relay calls (release 1, sign version 4), except what is marked **new**:
the `busy` and `invite_required` refusals and the node relay's `relay-invite-revoke` and `offers` calls
([NODE_RELAY_RECORDS.md](NODE_RELAY_RECORDS.md)), and the provider receipt's calls and refusals
([PROVIDER_RECEIPT.md](PROVIDER_RECEIPT.md)).

A relay call is a request a client (the app, pp-node) makes to a relay, and the relay's answer. A call is the same
whatever carries it: its signed bytes, its fields, the order the relay checks them in and its refusals are defined
here; a binding ([HTTPS](HTTPS.md), [Amp](AMP.md)) says only how a request and an answer travel.

## Signed calls

Every signed call's signature covers:

```
domain ‖ 00 ‖ u8 4 ‖ LenUtf8 audience ‖ …the call's fields… ‖ ext area
```

- **`audience`** is the relay's transport PeerId, the one its certificate certifies. A relay refuses a call signed for
  another (`wrong_audience`). Over Amp the audience must also be the PeerId the session authenticated (AMP.md).
- Strings are `u64 BE length ‖ UTF-8`, integers big-endian, typed keys and signatures as in the algorithm registry.
- The request body beside the call's own fields: `sign_version` (4), `audience`, `timestamp`, `ext_b64` (absent when
  empty), and the typed `signature`.
- `relay-api` puts `u8 op ‖ i64 timestamp` first, before the op's fields; every other domain puts `i64 timestamp` last,
  before the extension area.

### Domains

All prefixed `pp-browser:`. The fields after the audience, in signing order:

| Domain | Fields |
|--------|--------|
| `relay-register` | challenge, typed ML-DSA key (bytes), typed ML-KEM key (bytes), timestamp |
| `relay-revoke` | account_id, registration_id, timestamp |
| `relay-profile` | account_id, nickname, timestamp |
| `relay-profile-icon` | account_id, url, blob_id, kind, timestamp |
| `relay-heartbeat` | account_id, peer_id, state, timestamp |
| `relay-llm-token` | account_id, timestamp |
| `relay-locker-put` | account_id, locker_id, u64 version, timestamp |
| `relay-blob-presign` | account_id, content_type, u64 byte_length, purpose, timestamp |
| `relay-blob-retain`, `relay-blob-delete` | account_id, blob_id, timestamp |
| `relay-file-start` | account_id, u64 byte_length, timestamp |
| `relay-file-part` | account_id, blob_id, u64 part_number, timestamp |
| `relay-file-status`, `relay-file-complete`, `relay-file-delete` | account_id, blob_id, timestamp |
| `relay-file-list` | account_id, status_filter (`""`, `pending`, `complete`), timestamp |
| `relay-api` | u8 op, timestamp, the op's fields (below) |
| **`relay-invite-revoke`** (new, node relays) | account_id (the owner), invitee_account_id, u8 delete_mail, timestamp |
| **`relay-owner-status`**, **`relay-owner-members`** (new, node relays) | account_id (the owner), timestamp; and account_id (the owner), after, timestamp: [OWNER_STATUS.md](OWNER_STATUS.md) |
| **`relay-receipt`** (new, a provider's registrar) | account_id, timestamp: renews the account's [provider receipt](PROVIDER_RECEIPT.md) |
| **`relay-pay-quote`** (new) | typed ML-DSA key (bytes), u64 periods, timestamp: asks for a payment quote ([PAYMENT.md](PAYMENT.md)) |
| **`relay-claim`** (new, an unclaimed node) | account_id, typed ML-DSA key (bytes), secret, certificate (bytes), timestamp: [CLAIM.md](CLAIM.md) |
| **`relay-store-hold`**, **`relay-store-release`**, **`relay-store-list`**, **`relay-store-put`**, **`relay-store-get`** (new, a relay's store) | The store's five signed calls: [STORE.md § The calls](STORE.md#the-calls) |

### `relay-api` ops

| Op | Name | Fields after `u8 op ‖ i64 timestamp` |
|----|------|--------------------------------------|
| 0 | `send` | sender_account_id, recipient_account_id, stream_id, u64 index_key |
| 1 | `poll_inbox` | requester_account_id, cursor (`""` when none) |
| 2 | `stream_history` | requester_account_id, sender_account_id, stream_id, u8 flags (0x01 min, 0x02 max), [u64 min], [u64 max], u64 limit, u8 order (0 ascending, 1 descending) |
| 3 | `device_register` | account_id, platform, device_id, push_token |
| 4 | `device_unregister` | account_id, platform, device_id, binding_id |
| 5 | `ack_inbox` | requester_account_id, cursor |
| 6 | `clear_inbox` | requester_account_id, before_created_at (ISO-8601) |

`send`'s `blob_b64` (the sealed record) and its hints (`ttl_s`, `urgent`, `wake_hint`) are not signed: the record signs
itself, and the hints only say how to notify. A contact's send carries the recipient's `grant`.

## Unsigned calls

| Name | Answers |
|------|---------|
| `register_start` | a challenge for `relay-register` |
| `relay_identity` | `{ schema_version: 2, relay_id, certificate_b64 }` |
| `client_compat` | the relay's version, the client and node ranges and floors, its certificate |
| `account_card` (by Account ID) | the account's stored card, or not registered |
| `mesh_nodes` | the mesh directory's node list |
| `locker_get` (by locker id) | a stored locker record |
| **`offers`** (new, node relays) | `{ schema_version: 1, offers: […] }`: the owner's signed offers for this relay, at most one per `who`; and, new with the store, the relay's `payment_networks` and `limits` ([NODE_RELAY_RECORDS.md § What the relay says of itself](NODE_RELAY_RECORDS.md#what-the-relay-says-of-itself)) |
| **`offer-set`** (new, node relays) | takes the owner's signed offer, the body being the offer's JSON, and answers `{}` ([NODE_RELAY_RECORDS.md § Giving a relay its offer](NODE_RELAY_RECORDS.md#giving-a-relay-its-offer)) |
| **`end-set`** (new, node relays) | takes the provider's signed end notice and answers `{}` ([NODE_RELAY_RECORDS.md § The end notice](NODE_RELAY_RECORDS.md#the-end-notice)) |
| **`receipt-revoke`** (new) | takes a provider's signed receipt revoke ([PROVIDER_RECEIPT.md § Revoke](PROVIDER_RECEIPT.md#revoke)) |
| **`claim_request`** (new, an unclaimed node) | its request card ([CLAIM.md](CLAIM.md)) |

## The order a relay checks a signed call

1. **Sign version:** missing or older → `client_upgrade_required`; newer → `relay_upgrade_required`; malformed →
   `relay_upgrade_required`.
2. **Audience:** absent or not this relay's → `wrong_audience`.
3. The time window, the account, the signature.
4. The extension area: an unknown critical entry → `relay_upgrade_required`; unknown non-critical entries are ignored.
5. The call's own rules (registration, grants, quotas).

## Refusals

Every refusal is a **status** (the HTTP number, carried as a number by every binding) and a **code**. A client acts
on a code only under the status this table gives it: the same code under another status is that status's plain
refusal. Released clients match this way, so a relay sends each code with its status.

| Code | Status | Meaning; what the client does |
|------|--------|-------------------------------|
| `wrong_audience` | 401 | Signed for another relay: fetch its certificate again; a send moves to the next relay |
| `client_upgrade_required` | 426 | This client is too old for the relay |
| `relay_upgrade_required` | 400 | The relay is older than this client (or an unknown critical entry) |
| `unsupported_sign_version` | 400 | An older relay's form of `relay_upgrade_required`: handled the same |
| `invalid_account_card`, `account_card_mismatch`, `account_card_too_large`, `invalid_card_relays` | 400 | The card was refused |
| `not_registered`, `registration_expired` | 403 / 404 | Register again |
| **`invite_required`** (new) | 403 | (register, node relays) No usable invite from the relay's owner |
| **`owner_only`** (new) | 403 | (node relays) The call is the owner's and the caller is not: [OWNER_STATUS.md § Refusals](OWNER_STATUS.md#refusals) |
| `recipient_not_registered` | 404 | (send) Try the recipient's next relay |
| `sender_key_required` | 401 | (send) Send once more with the sender's key |
| `grant_expired`, `invalid_grant` | 401 | (send) One relay's word: the grant is the recipient's, signed. Keep it while it verifies and has not ended; try the recipient's next relay with it; ask the recipient for a new one. Only when none of the relays tried takes the send with the grant, send it once as a stranger. Pay no price asked for that send: hold it as one over the stranger quota (`stranger_quota_exceeded`), and send it when a new grant comes |
| `payment_required` | 402 | (send) The recipient's price (`initiation_floor` in the answer) |
| **`payment_required`** on register and receipt, **`payment_unavailable`** (new) | 402, 503 | Paying a relay: [PAYMENT.md § Refusals](PAYMENT.md#refusals) |
| `stranger_quota_exceeded` | 429 | (send) Wait and try again |
| `rate_limited` | 429 | Wait and try again |
| `registration_mismatch`, `binding_mismatch` | 409 | The scope does not match |
| `relay_identity_unavailable` | 503 | The relay cannot prove its identity now |
| **`receipt_required`**, **`receipt_expired`**, **`invalid_receipt`**, **`receipt_revoked`**, **`invalid_revoke`** (new) | 403, 401, 401, 403, 400 | The provider receipt's: [PROVIDER_RECEIPT.md § Refusals](PROVIDER_RECEIPT.md#refusals) |
| **`already_claimed`**, **`invalid_claim_secret`**, **`invalid_claim_certificate`** (new) | 409, 403, 400 | The claim's: [CLAIM.md § Refusals](CLAIM.md#refusals) |
| **`busy`** (new) | 503 | The relay is full (a node relay past its limits, pp-node node-relay NR007): take nothing new there for a while; an answer may carry `retry_after_s` |
| **`store_unavailable`**, **`blob_not_found`**, **`blob_too_large`**, **`quota_exceeded`**, **`pending_limit`**, **`read_only`**, **`not_offered`**, **`bad_chunk`**, **`blob_damaged`**, **`read_limit`**, **`blob_withheld`** (new) | | A relay's store: [STORE.md § Refusals](STORE.md#refusals) |

The blob and file calls answer with their own codes (`FILE_TOO_LARGE`, `QUOTA_FILE_BYTES`, …): pp-dude
SERVICE_ENDPOINTS § HTTP relay files. A relay's store has codes of its own
([STORE.md § Refusals](STORE.md#refusals)).
