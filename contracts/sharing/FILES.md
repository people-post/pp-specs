# Shared files: three types, one envelope

**Status:** Draft ([cards](../../programs/cards/README.md) SC005–SC007, SC009).

What people hand each other as files across the apps (the app, the ledger's apps, `pp-client`, `pp-node`): who someone
is, something waiting for signatures, a finished certificate. Each type has its own extension, so a tap or a shared
file opens the app that reads it, and every file says its format inside.

## The three types

| Extension | Holds | Formats | Check |
|-----------|-------|---------|-------|
| `.ppcard` | Who someone is | `pp-card` ([CARD.md](CARD.md)) | Each entry's own: a signature, and a fingerprint a person compares |
| `.ppop` | Something waiting for signatures | `pp-ledger-operation` (pp-ledger's operation file), `pp-service-certificate-operation` (pp-ledger-apps operator-app OP002) | Its format's: the signed bytes, who must sign, who has |
| `.ppcert` | A finished certificate | `pp-certificate` (below) | Against its root, by the reader: nobody compares anything |

The formats stay their owners' (pp-ledger-apps operator-app OP007): a type groups them for people and the platform, and
a reader dispatches on `format`.

### Platform type identifiers

So that a tap or a shared file opens an app that reads it, each type has one identifier on the platforms that name
file types (Apple's uniform type identifiers; other platforms go by the extension). One app declares it (exports it,
conforming to `public.json`); every other app that opens the type imports the same identifier, never one of its own,
so the platform sees one type with several apps that open it.

| Extension | Identifier | Declared by |
|-----------|------------|-------------|
| `.ppcard` | `org.ppdude.ppcard` | The app (pp-dude, `packaging/{macos,ios}/Info.plist`); pp-ledger-apps imports it |
| `.ppop` | To come, with the first app that registers it | |
| `.ppcert` | To come, with the first app that registers it | |

## The envelope

Every file of the three is a UTF-8 JSON object that starts with:

| Field | What |
|-------|------|
| `format` | Which format the file is. A reader refuses one it does not know, naming it |
| `version` | An integer. A reader refuses one above what it knows as "update needed" |

Unknown keys are ignored unless the format says otherwise. The relay operator files' `kind`
([OPERATOR_FILES.md](../relay/OPERATOR_FILES.md)) reads as their `format`; they keep their names. A file written before
these types, with `.json`, is still read by its format.

## Never a secret

None of the three ever holds a secret, so a `.ppcard`, `.ppop` or `.ppcert` is safe to send by any channel, and an
app that receives one never asks where it came from. Secret files (a key, a key backup `pp-ledger-key-backup`, an
operator key `pp-relay-operator-key`) keep their own names and extensions, are never registered to open with a tap,
and a reader refuses a shared type that holds a field a secret format has, at any depth: `seed_b64`, `seed_hex`,
`secret_key`, `secret_key_b64`, `secretKey`, `privateKey`, `private_key`, `private_key_b64`, `private_key_hex`, or a
`format` or `kind` naming a secret format.

## The certificate file (`.ppcert`)

```json
{
  "format": "pp-certificate",
  "version": 1,
  "kind": "relay-certificate",
  "note": "relay:… certifying the node Qm…, sequence 3",
  "certificate_b64": "…the certificate's bytes, standard base64…"
}
```

| `kind` | The bytes | Verified by |
|--------|-----------|-------------|
| `relay-certificate` | A relay certificate, version 1 or 2 ([CERTIFICATE_V2.md](../relay/CERTIFICATE_V2.md)) | Its relay id and operator set, as clients read it |
| `beacon-certificate` | pp-ledger's packed `T_BEACON_CERT` record (pp-ledger BEACON_AUTHORITY § Certificates out of band) | A node, against its genesis and admin set; `pp-client submit-tx` hands it to one |

- At most 128 KiB, as a card file. `note` is for people and is not read.
- A `kind` the reader does not know is refused as "a certificate this app does not know". New kinds (a node's, a
  ledger relay's: operator-app OP007) are added here when their owner defines the bytes and their vectors exist.
- A certificate is self-verifying, so it may arrive by any channel: the reader verifies it against its root before
  showing it as valid, and shows a failed one as refused, with why.
- The relay certificate's text form (`#` lines, then base64: OPERATOR_FILES.md) stays for hosts and app builds; it is
  the same bytes.
- File only: a certificate signed by several holders is several post-quantum signatures, kilobytes, too large for a QR
  code.

## Requests and grants

A permission travels in three steps, each a file of its own type:

1. **The request is a card.** Whoever needs a permission hands a `.ppcard` with the key, signed by that key, for its
   role. The person who grants compares its fingerprint once.
2. **The grant is an operation.** The holders of the authority sign a `.ppop` in the Signer.
3. **The result is a certificate or a transaction.** A `.ppcert` is shared and verified by anyone; a transaction is
   submitted and the chain verifies it.

| Permission | Request (`.ppcard`) | Grant (`.ppop`) | Result |
|------------|---------------------|-----------------|--------|
| Start a network | `admin`, `recovery`, `beacon`, `miner` and other keys | The genesis plan, signed by its keys | Block 0, written by the beacon |
| A beacon's new signing key | `beacon` key | A beacon certificate operation, signed by the admins | `.ppcert` `beacon-certificate`, also committed |
| A miner host's producer key | `producer` key | `T_MINER_PRODUCER_KEY`, signed by the miner's account | A transaction |
| A relay's certificate | `relay-host` (the host's keys, signed by its signing key) | A `pp-service-certificate-operation`, signed by the operator set | `.ppcert` `relay-certificate` |
| A new account | `owner` key | A registrar's operation | A transaction |

A host asks like a person does: a miner host hands over its `producer` key and a relay host its `relay-host` entry,
each in a `.ppcard` made on the host (cards SC009).
