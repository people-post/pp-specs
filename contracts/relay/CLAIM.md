# Claiming a node: the claim code and `claim`

**Status:** Accepted (Hongwei, 2026-12-16), not built yet (pp-node home-node
[HN005](https://github.com/people-post/pp-node/blob/main/projects/home-node/DECISIONS.md#hn005--the-owners-app-claims-the-node-and-is-its-operator);
first-loop fl2). New formats; the claim code's cases and `claim`'s signed bytes are in
[`relay_link_vectors.json`](../../vectors/relay_link_vectors.json) (written by pp-cpp-core's codec and client; the
node's side in pp-node reads them).

How a person's app becomes the operator and owner of a new `pp-node-plus` without a shell. The node, in its first run,
shows a **claim code**. The app reads it, gets the node's request card, makes an operator key the first time, signs a
certificate naming its account as owner, and sends it with the code's one-time secret in a **`claim`** call. A node is
claimed once. The app asks its person whether the node is their own before it sends `claim`, and sends nothing on a
no: the call makes the account the node's owner, and the card's `owned_relays` entry is the person's word
([CARD_ENTRIES.md](CARD_ENTRIES.md); accepted, Hongwei, 2026-12-31). It builds on
[OPERATOR_FILES.md](OPERATOR_FILES.md) (the request, the certificate, the operator key off the machine) and
[NODE_RELAY_RECORDS.md § Ownership](NODE_RELAY_RECORDS.md#ownership) (ownership proven both ways).

## The claim code

```
pp-node-claim-v1:<base64url, unpadded, of the JSON below>
```

| Field | Required | What |
| --- | --- | --- |
| `peer_id` | yes | The node's PeerId: what the app dials, and the audience of `claim` |
| `secret` | yes | The claim secret: 16 random bytes, base64url unpadded (22 characters) |
| `addrs` | no | Address hints, as [LINK.md](LINK.md)'s `addrs` |
| `relays` | no | Relay PeerIds, as [LINK.md](LINK.md)'s `relays` |

- An unclaimed node has no relay id yet (the founding operator set's hash, made by the claim), so a claim code is not a
  `pp-relay-v1:` link. Its own prefix keeps a reader that knows only links from reading it as one: a released app finds
  no link in it and says so.
- Read as a link is ([LINK.md § Reading it](LINK.md#reading-it)), with this prefix; refused when it does not decode, is
  not a JSON object, or `peer_id` or `secret` is missing or `secret` is not 16 bytes. Unknown keys are ignored.
- Its size, fitting and QR form are a link's: at most 1536 JSON bytes, written as [LINK.md § Writing it](LINK.md#writing-it)
  says.
- One field takes both: an app's add field reads a claim code by its prefix, and the owner's add is then the claim.

## The secret

- The node makes a secret when it shows a claim code and keeps it in memory only. It works **once**, for **30 minutes**,
  and only until the node stops. Then the node makes a new one and shows a new code.
- A wrong secret changes nothing: the secret is 128 random bits, so guessing it is no threat, and a node that dropped
  it after wrong tries would let anyone who reaches it spoil the code its owner is reading. A node may cap `claim`
  calls per minute and answer `busy` past the cap.
- It travels only inside the Amp session the app opened to `peer_id`, which proves the node is the one the code names.
- Who holds the code during its window may claim the node. That is the trust of the first run (home-node HN003): the
  code is shown on the home network only, the claim is shown afterwards, and a reset on the box undoes it.

## The calls

Both are relay calls ([PROTOCOL.md](PROTOCOL.md)) over the [Amp binding](AMP.md) only: a node being claimed has no
`https://` origin. A node answers them only while it is unclaimed: it has no certificate and serves the relay role.
Afterwards both answer `already_claimed`.

### `claim_request` (unsigned)

The node's request card, as the app's first step. Body: `{}`. Answer:

```json
{ "card_b64": "…" }
```

`card_b64` is the standard base64 of the node's request card: a `.ppcard` with one
[`relay-host`](../sharing/CARD.md#relay-host) entry, the card `pp-node operator request` writes. The app reads it as an
operator reads a request: the entry's signature, and `peer_id` matching the PeerId its Amp session proved.

### `claim` (signed, domain `pp-browser:relay-claim`)

```
"pp-browser:relay-claim" 00 ‖ u8 4 ‖ LenUtf8 audience ‖ LenUtf8 account_id ‖ LenBytes typed ML-DSA key
  ‖ LenUtf8 secret ‖ LenBytes certificate ‖ i64 timestamp ‖ ext area
```

Body: the signed call's usual fields (`sign_version`, `audience`, `timestamp`, `ext_b64`, `signature`) and:

| Field | What |
|-------|------|
| `account_id` | The claiming account, `account:…`: the owner the certificate names |
| `public_key_b64` | The account's typed ML-DSA public key, standard base64. Its hash is `account_id` (as for every signed record, [NODE_RELAY_RECORDS.md](NODE_RELAY_RECORDS.md)); it checks `signature` |
| `secret` | The claim code's secret, as written in the code |
| `certificate_b64` | The relay certificate the app signed, standard base64 |

The node checks, after [PROTOCOL.md § The order a relay checks a signed call](PROTOCOL.md#the-order-a-relay-checks-a-signed-call)
(the audience is the node's own PeerId; the signature by `public_key_b64`, whose hash must be `account_id`):

1. **Unclaimed**, else `already_claimed`.
2. **The secret:** a live one and equal (compared in constant time), else `invalid_claim_secret`.
3. **The certificate,** read as its clients will and as `pp-node operator install` reads it
   ([OPERATOR_FILES.md § The certificate](OPERATOR_FILES.md#the-certificate-public)): version 2 for the Amp binding,
   certifying this node's transport key and its own signing key; else `invalid_claim_certificate`.
4. **The owner:** the certificate's `owner` entry ([NODE_RELAY_RECORDS.md § Ownership](NODE_RELAY_RECORDS.md#ownership))
   is `account_id`, else `invalid_claim_certificate`.

Then it installs the certificate, spends the secret and keeps `account_id` as its owner, all before answering:

```json
{ "relay_id": "relay:…", "link": "pp-relay-v1:…" }
```

`link` is the node's [link](LINK.md) now that it has a relay id. The app keeps it as its own node relay. It adds the
relay id to the account card's `owned_relays` ([CARD_ENTRIES.md](CARD_ENTRIES.md)), which completes the account's half
of ownership. Then it registers as the owner, with no invite (NR008).

After a claim takes, the node starts serving as the claimed relay. Until it does (about a second), its other calls may
be refused `busy` with `retry_after_s`, and the app retries. `relay_identity` answers with the new certificate
throughout.

**A lost answer.** The node installs the certificate and spends the secret before it answers, so an app that sent
`claim` and got no answer may find, on retrying, `already_claimed`. It then calls `relay_identity`: when the
certificate there is the one it signed (its relay id, its account as `owner`), the claim took. The app builds the link
itself, from the claim code's `peer_id`, `addrs` and `relays` with that relay id, and carries on as above. Any other
certificate means another account claimed the node first. The retry asks the person again, as any reading of the code
does: on a no, a node an earlier claim of theirs took stays claimed and is listed nowhere, until the person says yes
when the code is read again or the node's link is added.

- **One operator key, one node.** A relay id is its founding operator set's hash, so a key that claimed a second node
  would found the same relay twice: two certificates at the same sequence for one relay id, which readers refuse. A
  node cannot see this, so it is the claimer's rule: it makes a new operator key for every node it claims.
- The operator key is apart from the account key: the operator set signs certificates, the account signs its card
  (NR011, NR012). How the app makes it and keeps it is the app's own. pp-dude derives it from the account's recovery
  seed and the PeerId the node has when it is claimed (HKDF info `relay-operator:` and the PeerId's text;
  [`recovery_seed_vectors.json`](../../vectors/recovery_seed_vectors.json); own-node-screens ON008, ON009).
- **After a restore** on a new device, the app derives a node's operator key again once it knows the node's PeerId:
  from the address hints of the account card's `amp_relays` entry when it has them
  ([CARD_ENTRIES.md](CARD_ENTRIES.md)), else from the node's link, which the owner adds again from the node's status
  page. The key proves itself: its operator set's hash must be a relay id in the card's `owned_relays`. An account
  without a recovery seed keeps a random key for each node, which has no backup.
- The extension area carries later additions to the claim (non-critical, ignored by a node that does not know them).
- Not claimed by this call: moving a node to another owner, or recovering one whose owner lost the app. Those are the
  operator's shell (`pp-node operator`) or a reset to first run (home-node HN003).

## Refusals

Added to [PROTOCOL.md § Refusals](PROTOCOL.md#refusals):

| Code | Status | Meaning; what the client does |
|------|--------|-------------------------------|
| `already_claimed` | 409 | The node has an owner. Check `relay_identity` first (§ A lost answer): the owner may be this account; else show it and ask the owner for the node's link |
| `invalid_claim_secret` | 403 | The code is old or wrong. Read the code the node shows now |
| `invalid_claim_certificate` | 400 | The certificate does not certify this node for this account. A client defect: say so |

## Example

```json
{"peer_id":"QmZK5zMMKetdC61VXRmdnRxnVhbfjerPgCbyo1aZioyuU7","secret":"q3Vb0xM2cYp8N4dKe7TgWA","addrs":["/ip4/192.168.1.20/udp/18517/adp/2/p2p/QmZK5zMMKetdC61VXRmdnRxnVhbfjerPgCbyo1aZioyuU7"]}
```
