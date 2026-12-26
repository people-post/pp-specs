# The provider receipt

**Status:** Version 1, frozen by its vector file, published here 2026-11-30 (pp-dude [profile-model PM014](https://github.com/people-post/pp-dude/blob/main/projects/profile-model/DECISIONS.md#pm014--providers-run-services-an-account-registers-once-per-provider);
[node-services](../../programs/node-services/README.md) NS016).
Its first implementation is pp-cpp-core, which wrote the vector file ([§ Vector cases](#vector-cases)). Its bytes
change only by a version 2 (pp-dude [SIGNED_FORMATS § 1.1](https://github.com/people-post/pp-dude/blob/main/projects/release-compatibility/SIGNED_FORMATS.md#11-version-outside-and-inside-the-receivers-order),
[README § Rules](../../README.md#rules) rule 4).

## Purpose

An account registers **once per provider**, and every service of that provider accepts the registration (PM014,
option A). Registering returns a **receipt**: a short record, signed with the provider's authority, saying that this
account is admitted to these services of this provider until a time. Each service checks it in-process against the
provider's keys; no service asks another at runtime.

- **Account-level:** the receipt names the account, never a device. The account's devices use it through the
  account's card ([§ The account and its devices](#the-account-and-its-devices)), as multi-device-account
  [M006](https://github.com/people-post/pp-dude/blob/main/projects/multi-device-account/DECISIONS.md#m006--brief-register-binding-one-relay-id-per-account-id-per-server)
  binds one registration per Account ID, now per provider.
- **Not a bearer credential:** a receipt grants nothing alone. A request is the account's (or a listed device's)
  signed call, and the receipt says the provider admits that account.
- **Short-lived, renewed by the app, revoked at once** by a signed record every service of the provider honours, as
  node-relay [NR008](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr008--admission-by-invite)'s
  invites.
- **Admission stays the provider's rules** (PM014): the owner's own account, an invite
  ([NODE_RELAY_RECORDS.md § Invite](NODE_RELAY_RECORDS.md#invite)), later a settled payment or an org's delegate. The
  receipt is what admission returns; the **registrar** is the provider's endpoint that issues it.

## The receipt

JSON, returned by the registrar and kept by the app (one per provider):

```json
{ "receipt_version": 1, "provider": "account:…", "signer": "relay:…", "account_id": "account:…",
  "services": "all", "receipt_id": "<32 hex>", "issued_at": 1796169600000, "expires_at": 1796774400000,
  "ext_b64": "<optional>", "signature": "<typed, base64>" }
```

| Field | Value |
|-------|-------|
| `receipt_version` | `1`. The outside version; the inside one is the byte after the domain (SIGNED_FORMATS § 1.1) |
| `provider` | The provider's id: an Account ID (`account:…`) now; an organisation's id later (node-relay [NR011](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DECISIONS.md#nr011--ownership-and-offers-ready-for-org-accounts) rule 1) |
| `signer` | Which of the provider's keys signed: `"provider"`, the provider's own key; or a relay id (`relay:…`), the certified signing key of a relay the provider owns ([§ Who signs](#who-signs)) |
| `account_id` | The admitted account (`account:…`) |
| `services` | `"all"`, or a list of service names ([§ Service names](#service-names)): the services that accept it |
| `receipt_id` | 16 random bytes, lowercase hex (32 digits of `[0-9a-f]`; uppercase is refused, so a receipt has one text form): names this receipt in logs and in a service's later metering receipts (SV004); two receipts never share one |
| `issued_at`, `expires_at` | Milliseconds since the Unix epoch, JSON integers (i64). `0 < expires_at − issued_at ≤ 30 days`; `issued_at` at most 5 minutes ahead of the verifier's clock. Nothing else bounds `issued_at` (not from below either), deliberately: a receipt counts only while `now < expires_at`, at most 30 days after `issued_at`, so an old `issued_at` makes only an expired receipt |
| `ext_b64` | The signed extension area's entries, standard base64; absent when empty |
| `signature` | The typed signature (algorithm id, then the signature), standard base64 |

Unknown JSON keys are ignored. A receipt is kept and passed on as received.

### Signed bytes

The repository's signed-record shape (SIGNED_FORMATS [§ 1.4](https://github.com/people-post/pp-dude/blob/main/projects/release-compatibility/SIGNED_FORMATS.md#14-signed-bytes)),
with the primitives of the invite and the offer: `LenUtf8` is `u64 BE length ‖ UTF-8`, integers big-endian, a relay
id its 32 raw bytes, the extension area last ([`ext_area_vectors.json`](../../vectors/ext_area_vectors.json)).

```
signed = "pp-browser:provider-receipt" 00 ‖ u8 1
         ‖ LenUtf8 provider
         ‖ u8 signer                          1 = the provider's key, 2 = a relay of the provider
         ‖ [signer 2: 32 bytes relay id]
         ‖ LenUtf8 account_id
         ‖ u8 n ‖ n × LenUtf8 service         n = 0: all services; else 1 ≤ n ≤ 16
         ‖ 16 bytes receipt_id
         ‖ i64 issued_at
         ‖ i64 expires_at
         ‖ ext area
```

- `services`: `"all"` is `n = 0`. A list has 1 to 16 names, each 1 to 32 bytes of `[a-z0-9-]`, in strictly ascending
  byte order (so no name twice, and one list has one encoding).
- `provider` and `account_id` are each 1 to 256 bytes with no control character (no byte below `0x20`, nor `0x7F`),
  as every provider record's ids ([NODE_RELAY_RECORDS.md](NODE_RELAY_RECORDS.md)). A receipt naming the provider as its
  own account is valid (the owner's devices use the owner's services by it).
- The signature is ML-DSA-65 today (algorithm registry, SIGNED_FORMATS [§ 1.3](https://github.com/people-post/pp-dude/blob/main/projects/release-compatibility/SIGNED_FORMATS.md#13-algorithm-names-one-registry-typed-blobs)).

### Who signs

Every record names its provider and is checked as signed with the provider's authority (NR011 rule 2). For a receipt
the authority is one of two keys, named in the signed bytes so a verifier tries exactly one:

1. **`provider`: the provider's own key.** For an account provider, its account signing key: the key whose BLAKE2b-256
   hash is the provider's Account ID (multi-device-account M002). The verifier holds it from its provider (its owner's
   card, or its configuration) and checks the hash.
2. **`relay:…`: the signing key of a relay the provider owns.** The relay's certificate already certifies a hot
   signing key, "so that items the relay issues later need no certificate change" (SIGNED_FORMATS
   [§ 3.2](https://github.com/people-post/pp-dude/blob/main/projects/release-compatibility/SIGNED_FORMATS.md#32-who-signs-and-the-rules)).
   It signs for the provider when ownership is proven both ways ([NODE_RELAY_RECORDS.md § Ownership](NODE_RELAY_RECORDS.md#ownership)):
   the provider's card lists the relay id in `owned_relays`, and the relay's newest certificate (version 1 or
   [2](CERTIFICATE_V2.md)) names the provider in its `owner` entry. The key is that certificate's signing key.
   **Newest certificate:** of the relay's certificates the verifier holds and has accepted, the one with the highest
   `sequence`, as a relay's reader keeps it (SIGNED_FORMATS § 3.2: the highest seen, never a lower one). Only it
   counts: if it has expired (`expires_at` not 0 and not after now), the relay signs nothing, and an older certificate
   never takes its place, even unexpired. With no certificate held, or the newest expired, the signer does not resolve.

The second is how a registrar that never holds the provider's key issues receipts: a pp-node-plus relay does not hold
its owner's account key (NR008), and renewing every few days cannot wait for the owner's app. A stolen relay signing
key is ended by the operator set's next certificate (a new signing key at a higher sequence): receipts signed by the
old key then fail and apps renew. It stays ended when that certificate expires: the relay then signs nothing until a
newer one comes, so an expiry never brings back a key that was rotated out.

**Later, an organisation's key set and its delegates** (NR011 rule 2) come in the reserved `authority` entry
([NODE_RELAY_RECORDS.md § Ownership](NODE_RELAY_RECORDS.md#ownership), type `0x0005`), defined with organisation
accounts; this format needs no change for them. A verifier that does not know the entry cannot resolve such a signer,
so it never accepts what it cannot check.

### Lifetime and renewal

- **Default:** 7 days (Hongwei, 2026-11-30), renewed by the app when 2 days are left, by the sweep that renews relay grants
  (on messaging ready, on a change of the account's providers, every six hours). A registrar may issue shorter.
- **Bound:** at most 30 days; a verifier refuses a longer one. The bound also bounds how long a service keeps a revoke
  ([§ Revoke](#revoke)).
- Short, unlike an invite's 90 days, because a registrar is online whenever its services are (it is one of them), and
  because a revoke that misses a service is cut off by expiry within days. A renewal is a fresh receipt
  (a new `receipt_id`); the app keeps the newest, and a service replaces a held one by a newer `issued_at`.

## Service names

A service that accepts receipts has one name, used in `services` and in the service's own checks. A verifier reads
only its own name; unknown names in a list are kept and ignored.

| Name | The service | Status |
|------|-------------|--------|
| `relay` | The relay protocol at every relay of the provider: the mailbox, the account's card and locker, files, the push binding (PM014's "relay") | proposed |
| `llm` | The provider's LLM gateway (today the Brief LLM token's service) | proposed |
| `egress` | A pp-node-plus egress, for a VPN on Amp ([node-services](../../programs/node-services/README.md) NS015) | later |

A new name is a row here; a service named nowhere takes only `"all"` receipts.

## How a service verifies a receipt

In this order (SIGNED_FORMATS § 1.1's, then the receipt's own rules); the first failure answers:

1. **Version:** `receipt_version` missing or below 1 → `client_upgrade_required`; above 1 → `relay_upgrade_required`.
2. **Parse:** every field present and in bounds (`receipt_id` 32 lowercase hex digits); `signer` `"provider"` or a
   relay id; the services list and the extension area well formed → else `invalid_receipt`.
3. **Algorithm:** the signature's algorithm id is known → else `relay_upgrade_required`.
4. **Provider:** `provider` is this service's provider (a pp-node-plus: its relay certificate's `owner`) → else
   `invalid_receipt`.
5. **Signer:** resolve the key ([§ Who signs](#who-signs)): the provider's key, or the signing key of a relay this
   provider owns both ways, from its newest certificate (the highest `sequence` held), which must not have expired;
   never from an older one → else `invalid_receipt`.
6. **Signature** over the rebuilt signed bytes, extension area included → else `invalid_receipt`.
7. **Extensions:** an unknown critical entry → `relay_upgrade_required`; unknown non-critical entries are ignored and
   kept.
8. **Time:** `0 < expires_at − issued_at ≤ 30 days` and `issued_at ≤ now + 5 min` → else `invalid_receipt`;
   `now < expires_at` → else `receipt_expired`. Five minutes is the clock skew allowed, as for invites.
9. **Service:** `services` is `"all"` or holds this service's name → else `receipt_required`.
10. **Revoked:** the newest revoke this service holds for (provider, account) has `revoked_at ≥ issued_at` →
    `receipt_revoked`.
11. **Account:** `account_id` is the account the request is signed for ([below](#the-account-and-its-devices)) → else
    `invalid_receipt`.

A service may keep a verified receipt until its `expires_at` and skip steps 1–8 for it while it does; `now <
expires_at` and steps 9–11 are checked on every request. A request without a receipt, at a service that holds none
usable for the account, is answered `receipt_required`.

### The account and its devices

The receipt is the account's; the request proves who sends it. The request is one of the service's own signed calls
(sign version 4, [PROTOCOL.md § Signed calls](PROTOCOL.md#signed-calls): domain, audience, timestamp, ext area), whose
`account_id` must equal the receipt's, signed by either:

- **The account key.** Its BLAKE2b-256 hash is the receipt's `account_id` (M002). Every device holds it today
  (multi-device-account [M021](https://github.com/people-post/pp-dude/blob/main/projects/multi-device-account/DECISIONS.md#m021--per-device-sessions-a-master-device-keeps-the-device-list-stated-limits)
  limit 4, [M026](https://github.com/people-post/pp-dude/blob/main/projects/multi-device-account/DECISIONS.md#m026--the-main-device-keeps-the-list-keeping-the-card-signed-is-every-listed-devices)
  § 4), so this is how every request is signed now, as every relay call is.
- **A device key on the account's card.** For when only the main device holds the account key
  ([M022](https://github.com/people-post/pp-dude/blob/main/projects/multi-device-account/DECISIONS.md#m022--one-relay-record-per-account-carries-every-devices-copy-an-account-writes-to-itself)'s
  "later"): the service holds the account's card (account card v5, signed by the account key, its account the
  receipt's), the newest by `issued_at` it has seen, taken from the request (`account_card`, as register/finish
  carries it) or kept from before. The signing key must be a device entry's signing key on that card, and over Amp
  the session's authenticated PeerId must be that entry's `peer_id`. Checked in this order, the first failure
  answering:
  1. no card of the account held (none in the request, none kept) → `account_card_mismatch`;
  2. the card does not verify → `invalid_account_card` (verified first: a card that fails to verify *and* is another
     account's answers `invalid_account_card`);
  3. the card is another account's → `account_card_mismatch`;
  4. the signing key is not a device entry's on the card → `account_card_mismatch`;
  5. over Amp, the session's PeerId is not that entry's `peer_id` → `account_card_mismatch`.

So a device removed from the card loses every service of every provider once the provider's services see the newer
card, without a new receipt. That is so for requests signed with a device key. While every device holds the account
key (the first case, as today), taking a device off the card ends none of its requests by itself.

## Revoke

A provider ends an account's receipts at once with a signed record that every service of the provider accepts:

```json
{ "revoke_version": 1, "provider": "account:…", "signer": "relay:…", "account_id": "account:…",
  "revoked_at": 1796256000000, "ext_b64": "<optional>", "signature": "<typed, base64>" }
```

```
signed = "pp-browser:provider-receipt-revoke" 00 ‖ u8 1
         ‖ LenUtf8 provider ‖ u8 signer ‖ [signer 2: 32 bytes relay id]
         ‖ LenUtf8 account_id ‖ i64 revoked_at ‖ ext area
```

- **Effect:** every receipt of that account from that provider with `issued_at ≤ revoked_at` is refused
  (`receipt_revoked`), whatever its services; the registrar issues no new one until the account is admitted again.
  A receipt issued after the revoke is accepted (a friend invited again).
- **Checked** as a receipt is (steps 1–7, the same signers), then `revoked_at` at most 5 minutes ahead of the
  service's clock, then the account is not the provider's own. The upgrade codes are the receipt's: `revoke_version`
  missing or below 1 → `client_upgrade_required`; above 1, an unknown signature algorithm or an unknown critical entry
  → `relay_upgrade_required`. Every other failure → `invalid_revoke`. Nothing bounds `revoked_at` from below: an old
  one refuses only receipts issued before it, and is dropped when kept (below).
- **Kept** per (provider, account), the highest `revoked_at` only, until `revoked_at + 30 days`, when every receipt it
  could refuse has expired. Applying one twice changes nothing.
- **Carried** to each service of the provider by the provider (in-process on one node; to each of an organisation's
  servers), and to anyone: it signs itself, so a service takes it from any sender (`receipt-revoke`, an unsigned call:
  [§ Calls](#calls)). Revoking the provider's own account is refused.

**Why not NR008's revoke:** `relay-invite-revoke` is a signed call to one relay (it names that relay as its audience)
and is signed by the owner's account key. A receipt revoke must be one record every service of the provider accepts,
and a registrar that holds only its relay's signing key must be able to issue it. The two meet at the relay: a relay
that takes its owner's `relay-invite-revoke` also issues the receipt revoke for that account (signer: itself) to the
provider's other services.

## Calls

New calls of the relay protocol, at a relay that is its provider's registrar (both bindings):

| Call | Kind | HTTPS | Amp `op` | Answers |
|------|------|-------|----------|---------|
| register/finish | signed (`relay-register`), unchanged | `POST /v1/register/finish` | `register` | as today, and `receipt` (the account's receipt) |
| `relay-receipt` | signed: account_id, timestamp | `POST /v1/receipts/renew` | `receipt` | `{ receipt }`: a fresh receipt, or `receipt_revoked`, `not_registered`, `registrar_unavailable` |
| `receipt-revoke` | unsigned (the record signs itself; the body is the record, as in [§ Revoke](#revoke)) | `POST /v1/receipts/revoke` | `receipt-revoke` | `{}`, or `invalid_revoke`, `client_upgrade_required`, `relay_upgrade_required` |

A renewal also extends the registration the receipt admitted (Hongwei, 2026-12-01): the app does not register again
after each renewal, and a registration admitted by a receipt ends when its last receipt expires unrenewed. A revoke
still ends it at once.

A service presents the receipt where its own calls say: the relay protocol takes `receipt` in register/finish's body,
in place of `invite` when the account is already admitted by its provider (pp-node's relay takes it; no app sends it
yet: an app registers with its invite and keeps the receipt the answer carries); another service (the LLM gateway, an
egress) takes `receipt` beside the fields of its first signed call, and keeps it.

## Refusals

Beside [PROTOCOL.md § Refusals](PROTOCOL.md#refusals) (`client_upgrade_required`, `relay_upgrade_required`,
`invalid_account_card`, `account_card_mismatch`, `rate_limited`):

| Code | Status | Meaning; what the client does |
|------|--------|-------------------------------|
| `receipt_required` | 403 | No usable receipt from this provider covering this service: get one at the registrar (renew), then retry |
| `receipt_expired` | 401 | The receipt ran out: renew, then retry |
| `invalid_receipt` | 401 | Another provider's, another account's, an unknown signer, a bad signature or bounds: renew and retry once. The renewal replaces the held receipt; when the renewal fails the held one is kept, since the provider's other services may still take it |
| `receipt_revoked` | 403 | The provider revoked this account: stop renewing; the app drops the provider's services (as an ended invite) |
| `invalid_revoke` | 400 | (receipt-revoke) The record does not parse or verify, is more than 5 minutes ahead, or revokes the provider's own account (an unknown version, algorithm or critical entry answers the upgrade codes instead) |
| `registrar_unavailable` | 503 | (renew) The registrar cannot sign a receipt now: it holds no key its newest certificate certifies, or that certificate has expired. Keep the current receipt while it lasts and retry later; the answer may carry `retry_after_s` |
| `invalid_account_card` | 400 | (PROTOCOL.md's code) A request signed by a device key, with an account card that does not verify: send the account's newest card, or sign with the account key |
| `account_card_mismatch` | 400 | (PROTOCOL.md's code) A request signed by a device key the service cannot place: no card of the account held, a card of another account, the key not a device on the account's newest card, or over Amp from another PeerId than that device's. Send the account's newest card (`account_card`), or sign with the account key |

## The transition: option C

Until a registrar issues receipts, PM014's option C stands: the relay is the registrar and each service takes its
answer from the relay.

| Today (option C) | With receipts (option A) |
|------------------|--------------------------|
| A relay's registration (`relay-register`) is the admission, per relay | register/finish also answers a receipt; every relay and service of the provider accepts it |
| An invite admits an account at one relay (NR008) | The invite admits the account to the provider; the receipt carries that to every service |
| The Brief LLM token is minted by the relay on `relay-llm-token` | The LLM gateway checks the renew call's receipt (`llm` or `all`) in place of the relay's registration; its token, if it keeps one, is its own |
| The owner's `relay-invite-revoke` ends the invite at that relay | The relay also issues the receipt revoke to the provider's other services |
| `relay-revoke` (the account leaves a relay) | Unchanged; the account's receipt lapses at its expiry |

An app reads the registrar's answer: a `receipt` in register/finish means the provider issues receipts; none means
option C for that provider. A provider moves to receipts with no change to the app's other calls.

**An app keeps a receipt only from its provider's registrar.** The receipt a relay answers is kept when it names the
provider whose registrar that relay is. For a node relay that is the owner its certificate named when it was added,
being the app's own account or the provider of the invite it holds. For a relay added by its address it is the
owner its certificate names, when that owner's card lists the relay
([NODE_RELAY_RECORDS.md § Ownership](NODE_RELAY_RECORDS.md#ownership)). One that names another provider is not kept,
and a renewal that answers one leaves the held receipt as it is. Where the app knows no such owner it keeps no
receipt from that relay, and the relay stays the registrar as under option C. The app need not check the signature:
every service does ([§ How a service verifies a receipt](#how-a-service-verifies-a-receipt)).

## Vector cases

Vectors are written by the implementation's tests and brought here (see [`vectors/README.md`](../../vectors/README.md)):
pp-cpp-core wrote [`vectors/provider_receipt_vectors.json`](../../vectors/provider_receipt_vectors.json) with its first
implementation (its test `PP_WRITE_PROVIDER_RECEIPT_VECTORS=<path>` writes a fresh one). ML-DSA signing is hedged, so
the **signed bytes** are frozen (hex) and each signed object (receipt, revoke, card, certificate) is frozen whole and
must read as its case says. The file holds 4 signed-bytes cases (`sign_bytes`) and 27 fixtures (`cases`) for the 23 rows
below: row 10 is 2 fixtures and row 16 is 4, one per alternative; each fixture names its `contract_row`.

**Keys** (ML-DSA-65 from a 32-byte seed, every byte the one given; the ML-KEM keys on cards from 64 bytes of the same
byte): provider account `0x21`; the admitted account `0x22`; one of its devices `0x23`; another account `0x24`; the
provider's relay: operator `0x25` (1-of-1), transport `0x26`, signing `0x27`, its certificate version 2 (the Amp
binding, `sequence` 1, issued `now_ms − 2 days`, no expiry) with `owner` = the provider. `now_ms` 1796169600000.

**Cards** (account card v5, each issued `now_ms − 1 day` unless said): the provider's lists its own key as its one
device and the relay in `owned_relays` (and, for row 10, a copy without `owned_relays`); the other account's (`0x24`)
lists its own key as its one device; the admitted account's lists the device `0x23` only; its newer card (issued
`now_ms`, row 21's "newest card") lists only the account key `0x22` as a device.

**Fixture receipts:** the admitted account's, from the provider, signer `provider`, services `"all"`, issued at
`now_ms` for 7 days, unless a case says otherwise. Each has its own `receipt_id`: `000102…0e` followed by one byte, the
fixture's number, 1 to 25 for the 25 receipt fixtures in file order (so from row 10's second fixture on, the number
runs ahead of the row). Rows 22 and 23 are revokes and hold no receipt.

**Signed bytes** (hex of each, from a fixed input: provider `0x21`, account `0x22`, `receipt_id` `000102…0f`, issued
at `now_ms` for 7 days): signer `provider`, services `"all"`, empty area; signer the relay, services `["llm",
"relay"]`; signer `provider`, `"all"`, one unknown non-critical entry (type `0x0042`, value `ca fe`); the revoke record
(signer the relay, account `0x22`, `revoked_at` `now_ms`).

**Fixtures and verdicts** (the service is a `relay` service of the provider, holding the provider's card and the
relay's certificate, unless a case says otherwise):

| Row | Case | Verdict |
|-----|------|---------|
| 1 | signer `provider`, `"all"`, request signed by the account key | accepted |
| 2 | signer the relay, `["llm", "relay"]` | accepted |
| 3 | one unknown non-critical entry (type `0x0042`) | accepted, the entry kept |
| 4 | request signed by the device key, the card listing the device, over Amp from its PeerId | accepted |
| 5 | `now = expires_at` | `receipt_expired` |
| 6 | `issued_at = now + 6 min` | `invalid_receipt` |
| 7 | lifetime 30 days + 1 ms | `invalid_receipt` |
| 8 | the service's provider is account `0x24`, holding its card and no certificate (wrong provider) | `invalid_receipt` |
| 9 | signed by key `0x24` as signer `provider` (wrong provider key) | `invalid_receipt` |
| 10 | signer the relay, whose certificate names another owner (`0x24`); or which the provider's card does not list in `owned_relays` | `invalid_receipt` |
| 11 | request signed for account `0x24`, by its key (wrong account) | `invalid_receipt` |
| 12 | the signature's last byte flipped (bad signature) | `invalid_receipt` |
| 13 | a held revoke (signer the relay) with `revoked_at = issued_at` (revoked) | `receipt_revoked` |
| 14 | a held revoke (signer the relay) with `revoked_at = issued_at − 1` (revoked before; a new receipt) | accepted |
| 15 | `["llm"]` at a `relay` service | `receipt_required` |
| 16 | services, signed: unsorted; a name twice; an empty name; a name with `_` | `invalid_receipt` |
| 17 | `receipt_version` 2 | `relay_upgrade_required` |
| 18 | `receipt_version` missing | `client_upgrade_required` |
| 19 | an unknown critical entry (type `0x8042`; signature valid) | `relay_upgrade_required` |
| 20 | an unknown signature algorithm id (`0x7f`) | `relay_upgrade_required` |
| 21 | request signed by the device key, the device not on the newest card | `account_card_mismatch` |
| 22 | revoke as signer `provider`, signed by key `0x24` | `invalid_revoke` |
| 23 | revoke naming the provider's own account (signer the relay) | `invalid_revoke` |
