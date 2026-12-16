# The card (`.ppcard`, `pp-card-v1:`)

**Status:** Draft ([cards](../../programs/cards/README.md) SC001–SC004, SC009, SC010). Written by the app, the
ledger's apps and pp-node. Implemented by pp-cpp-core's card target (`pp_core_people_card`, SC010); its vectors are
[`card_vectors.json`](../../vectors/card_vectors.json) ([§ Vector cases](#vector-cases)).

Who someone is, in one format for every app: a person's or an organisation's name and a list of typed entries, one per
thing they hand out (where to message them, a key they hold, an account to pay, a relay host's keys). It replaces the
app's contact locator (`pp-browser-contact-v1:`) and the ledger apps' key card (`pp-ledger-apps-keycard`), which stay
readable ([§ Earlier formats](#earlier-formats)).

A card is a hint until each entry's own check passes: `name` is the holder's word, never an identity. What a reader
trusts is the entry: an account card's signature against its Account ID, a key's signature by itself and its
fingerprint compared with its holder, an account looked up on its network. A host is a holder too: a miner host
hands out its producer key, a relay host its keys, each in a card.

## Two forms

| Form | Carries | For |
|------|---------|-----|
| **Text**: `pp-card-v1:<base64url, unpadded, of the JSON>` | Pointers only: `messaging` without `account_card`, `ledger-account` | A QR code, a link, a chat line, paste |
| **File**: `<name>.ppcard`, the JSON as UTF-8 | Every entry, with keys and signed cards | Saving, AirDrop, a file in a chat, an offline signing machine |

The text form points: the reader fetches what it needs (an account card from the account's devices or relays). The
file form carries: an app that never goes online (the ledger's Signer) gets every key from the file, so a key travels
only in a file. A key and its signature are about 7 KB in base64, more than a QR code a phone reads easily.

### Text form

```
pp-card-v1:<base64url, unpadded, of the JSON below>
```

- The JSON is the card object below without `format` and `version` (the prefix says them), at most 1536 bytes, so it
  fits a QR code a phone reads easily (the same bound as the [node relay link](../relay/LINK.md)).
- Reading: the first `pp-card-v1:` in the text, then every base64url character that follows (`A–Z a–z 0–9 - _`); the
  card ends at the first other character, so a line of words may wrap it.
- A writer puts only `messaging` (without `account_card`) and `ledger-account` entries in it; a reader drops any other
  entry found there, an unknown type too (a text is never saved again, so nothing is kept).
- Refused: it is over the bound (its base64url over 2048 characters, refused before decoding), does not decode, or is
  not a JSON object.
- The prefix is also a URI scheme the apps register, so a tap or a phone camera opens the app with it. Opening a card
  never adds or uses anything unasked: the app shows what the card says and asks.

### File form

- Extension `.ppcard`; a UTF-8 JSON object, at most 128 KiB (a card file fits in a chat message).
- The apps register the extension, so a tap or a shared file opens the app that reads it
  ([FILES.md](FILES.md)).
- A `.ppcard` never holds a secret ([FILES.md § Never a secret](FILES.md#never-a-secret)).

## The card

```json
{
  "format": "pp-card",
  "version": 1,
  "name": "Alice Chen",
  "entries": [ { "type": "messaging", "account_id": "account:…" } ]
}
```

| Field | Required | What |
|-------|----------|------|
| `format` | file form | `pp-card` |
| `version` | file form | `1`. A higher one is refused as "update needed" |
| `name` | yes | What the holder calls themselves: 1 to 64 Unicode code points, no control characters. A hint |
| `entries` | yes | 1 to 8 entries, each an object with a `type` |

- Unknown keys are ignored. An app that saves a card again writes the entries it did not read back unchanged.
- **Each entry is checked on its own.** One that fails its check is dropped and the reader is told why; the others
  stay. A card with no entry left is refused.
- **An entry type the reader does not know, or cannot check, is skipped** (and kept on saving): an app without a
  ledger skips `ledger-key`; a reader without the account card's code (`pp-client`, pp-node) skips a `messaging` entry
  that carries an account card, and never shows it as checked.
- **A writer refuses a signed entry whose signature is not over the card's `name`**: a card renamed after its keys
  signed is written only once they sign again, never for every reader to drop them.

## Entries

### `messaging`

Where to reach the account in the app ([ACCOUNT_CARD](https://github.com/people-post/pp-dude/blob/main/docs/contracts/ACCOUNT_CARD.md)).

```json
{ "type": "messaging",
  "account_id": "account:…",
  "reach": [ { "relay": { "origin": "https://…", "relay_id": "relay:…" } },
             { "node_relay": { "peer_id": "Qm…", "relay_id": "relay:…", "addrs": ["/ip4/…/p2p/Qm…"] } },
             { "device": "Qm…" } ],
  "account_card": { } }
```

| Field | Required | What |
|-------|----------|------|
| `account_id` | yes | The Account ID, `account:` and the unpadded base64url (43 characters) of the 32-byte BLAKE2b-256 of the account's signing key |
| `reach` | no | 0 to 8 hints, each an object with one key: `relay` (at most 4), `node_relay` (at most 4), `device` (at most 5) |
| `account_card` | file form only | The account's card (account card v5), the JSON ACCOUNT_CARD defines |

- `relay`: an `https://` relay's address, `origin` and `relay_id`, within the card's bounds (pp-dude multi-relay
  MR004, MR008); one outside them is dropped.
- `node_relay`: a relay without an `https://` address, with the fields of the [node relay link](../relay/LINK.md) and
  at most 2 `addrs`.
- `device`: a PeerId of one of the account's devices; a hint that does not have a PeerId's form is dropped.
- **Check.** With `account_card`: it verifies as ACCOUNT_CARD says and its Account ID is `account_id`, else the entry
  is refused. Without it: the reader fetches the card for `account_id` (from the listed devices, then the relays, then
  the directory) and accepts only that account's. Hints are hints: the card decides.
- **Shown** under the verified card's nickname, with `name` only while no card is held, and the fingerprint of
  `account_id` ([§ Fingerprint](#fingerprint)) for comparing in person.

### `ledger-key`

A public key its holder signs for a role on a ledger network (pp-ledger; the ledger's apps). File form only.

```json
{ "type": "ledger-key",
  "role": "owner",
  "public_key_b64": "…typed public key (algorithm id, then the key), standard base64…",
  "issued_at": 1796342400000,
  "signature_b64": "…typed signature, standard base64…",
  "fingerprint": "1a2b-3c4d-5e6f-7a8b" }
```

| Field | Required | What |
|-------|----------|------|
| `role` | yes | What the key is for ([§ Roles](#roles)) |
| `public_key_b64` | yes | The key, typed (pp-dude SIGNED_FORMATS § 1.3). ML-DSA-65 |
| `issued_at` | yes | When the holder signed the entry: milliseconds since the Unix epoch |
| `signature_b64` | yes | The key's own signature over the signing bytes below, typed |
| `fingerprint` | no | Written for people reading the file; a reader recomputes it and refuses an entry where it differs |

Signing bytes, in the pp binary wire profile (pp-dude WIRE_SCHEMAS, D088):

```
"pp-card:ledger-key" 00 ‖ u8 1 ‖ LenUtf8 name ‖ LenUtf8 role ‖ LenBytes public key (typed) ‖ i64 issued_at
```

`name` is the card's. Renaming a card means signing its ledger keys again.

- **Check:** the signature verifies with `public_key_b64`; `issued_at` is above 0 and at most 5 minutes ahead of the
  reader's clock; the role is one the reader knows (else the entry is skipped as unknown).
- **What it proves:** the holder of the key made the entry, under this name and role, at `issued_at`. Nobody can hand
  in a key they do not hold, or put another name on someone's key without them.
- **What it does not prove:** that the holder is who the reader thinks. Before a key goes into a genesis plan, an
  operation or an address book, its fingerprint is compared with its holder, by phone or in person. And a card grants
  nothing: a role here is what the key is for, not a right. Rights come from the network (genesis, the admin set, an
  account's keys) and from certificates ([FILES.md § Requests and grants](FILES.md#requests-and-grants)).
- **Who makes it:** the app whose vault holds the key, or, for a key that never leaves its host (a miner's producer
  key, a beacon's signing key), `pp-client keygen` on that host, which writes the `.ppcard` beside the key.

#### Roles

| Role | The key |
|------|---------|
| `admin` | An admin of the network: mints, updates its config, certifies the beacon's keys |
| `recovery` | The recovery set: replaces the admin keys |
| `reserve` | The treasury |
| `registrar` | Creates issued accounts |
| `fee` | Collects fees |
| `recycle` | Takes ended accounts' balances |
| `beacon` | A beacon's signing key (the beacon holds it) |
| `miner` | A genesis miner's account key |
| `producer` | A miner host's producer key (pp-ledger WIRE_SCHEMA § Miner producer keys): signs blocks, certified by the miner's account |
| `owner` | An account owner's key |
| `operator` | A service operator's key: certifies a relay's keys ([OPERATOR_FILES.md](../relay/OPERATOR_FILES.md)) |

New roles are added here (a minor release); a reader skips an entry whose role it does not know.

### `relay-host`

A relay host's keys, for its operators to certify: the request of
[OPERATOR_FILES.md](../relay/OPERATOR_FILES.md#the-request-public), signed by the host's signing key (SC009). File form
only.

```json
{ "type": "relay-host",
  "peer_id": "Qm…",
  "transport_public_key_b64": "…typed…",
  "signing_public_key_b64": "…typed…",
  "bindings": ["amp"],
  "issued_at": 1796342400000,
  "signature_b64": "…typed signature by the signing key…",
  "fingerprint": "1a2b-3c4d-5e6f-7a8b" }
```

| Field | Required | What |
|-------|----------|------|
| `peer_id` | yes | The relay's PeerId: the audience of every signed call, and what Amp dials |
| `transport_public_key_b64` | yes | The key its Amp sessions prove, typed; `peer_id` is its PeerId |
| `signing_public_key_b64` | yes | The relay's signing key, typed: a hot key of the host, never one of the operator set's |
| `bindings` | yes | What it serves: 1 or 2 of `"amp"`, `"https"` (the operators add the `https://` origins) |
| `issued_at` | yes | When the host signed the entry: milliseconds since the Unix epoch |
| `signature_b64` | yes | The signing key's signature over the signing bytes below, typed |
| `fingerprint` | no | The signing key's ([§ Fingerprint](#fingerprint)), for people; a reader recomputes it and refuses an entry where it differs |

Signing bytes, in the pp binary wire profile:

```
"pp-card:relay-host" 00 ‖ u8 1 ‖ LenUtf8 name ‖ LenUtf8 peer_id ‖ LenBytes transport key (typed)
  ‖ LenBytes signing key (typed) ‖ u64 b ‖ b × LenUtf8 binding ‖ i64 issued_at
```

- **Check:** the signature verifies with the signing key; `peer_id` is the transport key's PeerId; the bindings are
  known and distinct; `issued_at` as for `ledger-key`.
- **What it proves:** the holder of the signing key asked for exactly these keys and bindings, under this name. An
  edited or mixed request (another transport key beside the host's signing key) is refused. It does not prove whose
  host it is: before signing a certificate, an operator compares the fingerprint with the host's operator, as for any
  key. The relay's place (how to dial it) stays its [link](../relay/LINK.md) (SC008).
- **Who makes it:** `pp-node operator request`, on the host, writing `<name>.ppcard`. The operator app reads it and
  makes the certificate operation (`.ppop`); the result is a `.ppcert` the host installs
  ([FILES.md § Requests and grants](FILES.md#requests-and-grants)).

### `ledger-account`

An account on a ledger network, to pay or to look up. Text and file form.

```json
{ "type": "ledger-account", "network_id": "pp-testnet-1", "account": "1048576" }
```

| Field | Required | What |
|-------|----------|------|
| `network_id` | yes | The network's id, 1 to 64 characters of `A–Z a–z 0–9 . _ -` |
| `account` | yes | The account number: a 64-bit unsigned integer, in decimal, one spelling (no sign, no leading zero) |

- **Check:** none from the card. Before sending, the wallet looks the account up on that network (it exists and has not
  ended) and shows what it found. When the same card has an `owner` key, it also shows whether that key is one of the
  account's keys.
- A wallet on another network does not offer to pay it.

## Fingerprint

What people compare, the same in every app:

```
fingerprint(key) = the first 8 bytes of BLAKE2b-256(the raw public key), lowercase hex, in four groups of four
                   1a2b-3c4d-5e6f-7a8b
```

The hash is the Account ID's, so a `messaging` entry's fingerprint is the first 8 bytes the Account ID encodes, and a
`ledger-key` entry's is its key's, a `relay-host` entry's its signing key's. It is display only, in no signed bytes; it replaces pp-ledger's SHA-256 fingerprint
(SC004).

## Earlier formats

- **`pp-browser-contact-v1:`** (ACCOUNT_CARD § Locator): read as a card with one `messaging` entry: `nickname` as
  `name`, `devices` as `device` hints, `relay` as a `relay` hint. Once an app writes `pp-card-v1:`, it no longer writes
  it.
- **`pp-relay-operator-request` v1** (OPERATOR_FILES.md): read as a card with one `relay-host` entry that its host
  did not sign, usable only after the fingerprint is compared; pp-node writes the card once it implements this.
- **`pp-ledger-apps-keycard` v1:** the ledger's apps had not shipped when this was written, so they may stop reading
  it. One read is shown as a key its holder did not sign, usable only after the fingerprint is compared.

A card read from an earlier format may have no name (a request file has none, a locator may have no nickname): the
reader shows the fingerprint, or the verified account card's nickname. An entry its holder did not sign is never
written into a `pp-card`.

## Vector cases

[`card_vectors.json`](../../vectors/card_vectors.json), written by pp-cpp-core's people tests
(`PP_WRITE_CARD_VECTORS`), frozen here. Each case has the verdict a reader reaches (`accepted`, `refused`,
`update_needed`), each entry's outcome (`accepted`, `skipped`, or `unsigned` for an earlier format's key) and the
entries dropped, by their index as written. The cases:

- Text form: encode and decode, the 1536-byte bound, a card inside a line of words, an entry type the text form does
  not carry, an unknown entry type (both dropped).
- File form: every entry type, an unknown entry type kept on saving, `version` 2 refused, `version` 0 refused, nine
  entries refused, a name empty, of 65 code points, or holding a control character refused.
- `ledger-key`: signing bytes and signature from a seeded key ([seeded_keygen_vectors.json](../../vectors/seeded_keygen_vectors.json)),
  and refused: a bad signature, a name changed after signing, a fingerprint that differs, `issued_at` ahead of the
  clock; a role the reader does not know skipped.
- `relay-host`: signing bytes and signature from seeded keys, and refused: a `peer_id` not the transport key's, a
  transport key swapped after signing, an unknown binding, a binding twice.
- `messaging`: an `account_card` for another account refused; hints out of bounds, and a device hint that is not a
  PeerId, dropped.
- `ledger-account`: an account with a leading zero, one of 2^64, and a network id with a space dropped; 2^64 − 1 holds.
- The earlier formats: `pp-browser-contact-v1:`, `pp-relay-operator-request` v1 and `pp-ledger-apps-keycard` v1 read
  as cards.
- Fingerprints of seeded keys and of Account IDs.
