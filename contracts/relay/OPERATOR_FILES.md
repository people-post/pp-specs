# Operator files: the key, the request, the certificate

**Status:** Draft (pp-node node-relay NR012). Implemented by pp-node's `pp-node operator` (request, install,
self-certify); the operator key file is pp-relay-apis' `relay-operator.mjs` format; the operator app (pp-ledger-apps)
reads and writes the same three.

How a relay gets its certificate ([CERTIFICATE_V2.md](CERTIFICATE_V2.md)) from its operator set, whatever signs: a
person running their own relay from the shell, a group of holders in the operator app. The host side never holds an
operator key; the operator side never holds a host key. All three are UTF-8 text.

## The operator key (secret)

One operator's ML-DSA-65 key, from a 32-byte seed. Kept by its holder, offline, mode 0600; never in a host's data
folder.

```json
{
  "kind": "pp-relay-operator-key",
  "version": 1,
  "note": "A relay operator key: keep this file offline and private. Its seed signs relay certificates.",
  "seed_b64": "…32 bytes, standard base64…",
  "public_key_b64": "…the typed public key (algorithm id, then the key), standard base64…"
}
```

- A reader derives the key from `seed_b64` and refuses a file whose `public_key_b64`, when present, is not the seed's.
- A `version` it does not know is refused. Unknown keys are ignored.

## The request (public)

A relay host's public keys, for its operators to certify. It carries no secret.

Now a card: the same fields, signed by the host's signing key, as a `.ppcard` `relay-host` entry
([sharing/CARD.md](../sharing/CARD.md#relay-host), cards SC009), which `pp-node operator request` writes (pp-node#44)
with the signing key's fingerprint for the operators to compare. Readers keep reading this file, as a request its host
did not sign.

```json
{
  "kind": "pp-relay-operator-request",
  "version": 1,
  "note": "…",
  "peer_id": "Qm…",
  "transport_public_key_b64": "…typed…",
  "signing_public_key_b64": "…typed…",
  "bindings": ["amp"]
}
```

- `transport_public_key_b64` is the key the relay's Amp sessions prove; `peer_id` is its PeerId, the audience of every
  signed call. A signer checks the two agree.
- `signing_public_key_b64` is the relay's signing key: a hot key of the host, never one of the operator set's.
- `bindings` lists what the relay serves: `"amp"`, `"https"` (with the origins the signer adds). A pp-node-plus at home
  asks `["amp"]`.

## The certificate (public)

A certificate as a file: lines starting with `#` say what it is and are not read; the rest, whitespace dropped, is the
certificate's standard base64. pp-browser's `config/relay-certs/*.cert` have the same shape.

```
# A pp-node-plus relay's certificate 2 (version 2, the Amp binding), for relay id
#   relay:…
# certifying the node Qm….
AQAA…
```

It may also travel as a `.ppcert` (kind `relay-certificate`, [sharing/FILES.md](../sharing/FILES.md#the-certificate-file-ppcert)),
the same bytes, which `pp-node operator install` takes too. A host installs one only after reading it as its clients will (version 2 for the Amp binding, its own transport key),
never below the sequence it holds nor another certificate at that sequence, and another relay id only when its
operator asks (clients that pinned the old id refuse the new one).
