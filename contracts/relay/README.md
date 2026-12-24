# The relay protocol

**Status:** Draft (pp-node [node-relay](https://github.com/people-post/pp-node/blob/main/projects/node-relay/DESIGN.md)
NR1). The calls and their bytes are today's; the Amp binding, certificate version 2 and the node-relay records are new
and get their vectors with their first implementation (node-relay NR3, NR4).

What a relay is to the app and to pp-node, written once and apart from how it travels (node-relay NR002):

| File | Says |
|------|------|
| [PROTOCOL.md](PROTOCOL.md) | The calls: their signed bytes, their fields, the order a relay checks them in, and the refusals every binding answers with |
| [HTTPS.md](HTTPS.md) | The HTTPS binding: each call's method and path, status codes (the org's relay; every app today) |
| [AMP.md](AMP.md) | The Amp binding: `/pp/rpc/relay/1.0.0`, its frames, `watch`, limits and timeouts (the message relay of `pp-node-plus`) |
| [CERTIFICATE_V2.md](CERTIFICATE_V2.md) | Relay certificate version 2: a relay with no `https://` origin (NR005) |
| [LINK.md](LINK.md) | The node relay link `pp-relay-v1:`: how a relay without an `https://` address is handed to someone (QR code, chat) |
| [CLAIM.md](CLAIM.md) | The claim code `pp-node-claim-v1:` and `claim`: how a person's app becomes a new node's operator and owner |
| [CARD_ENTRIES.md](CARD_ENTRIES.md) | The account card's `amp_relays` and `delivery` entries (NR004, NR009), and `device_features` (new, not built) |
| [NODE_RELAY_RECORDS.md](NODE_RELAY_RECORDS.md) | Invites, revokes, offers and ownership (NR008, NR011) |
| [OPERATOR_FILES.md](OPERATOR_FILES.md) | The operator key, the host's request and the certificate file: how a relay gets certified (NR012) |
| [PROVIDER_RECEIPT.md](PROVIDER_RECEIPT.md) | The provider receipt and its revoke: one registration that every service of a provider accepts (pp-dude profile-model PM014; version 1, frozen) |
| [OWNER_STATUS.md](OWNER_STATUS.md) | The owner's view of its relay: `owner-status` (version, reach, counts, the store) and `owner-members` (who is registered, standing, paid time), read-only and the owner's alone ([first-loop](../../programs/first-loop/README.md) FL016; accepted 2026-12-21, not built) |
| [PAYMENT.md](PAYMENT.md) | Paying a relay's provider for registration time: the price in the offer, the quote call, the reference a ledger transfer carries, the payment request (`pp-pay-v1:`) and what the relay counts ([first-loop](../../programs/first-loop/README.md) FL011; not built yet) |
| [STORE.md](STORE.md) | The store: opaque blobs whose id proves their bytes, holds with an end and a read rule, the calls and the bytes' own Amp protocol (`/pp/relay-store/1.0.0`), standing and the grace period, limits and refusals ([node-services](../../programs/node-services/DECISIONS.md) NS017, [first-loop](../../programs/first-loop/README.md) FL014; accepted 2026-12-18, not built) |

## Names

One word per thing (Hongwei, 2026-11-29). Wire names never change for this: they are fixed under the range rule, and
the words below are for docs and code.

| Say | Means | On the wire |
|-----|-------|-------------|
| **provider** | An operator's authority: a person's account, or an org's key set. It owns relays and signs their invites and offers. Users have no page for it | (named by id in the node relay records) |
| **relay** | A provider's serving endpoint that accounts register with: a `pp-node-plus` with its relay role on, or the org's HTTPS backend. It has a relay id and a certificate, speaks this protocol, and serves services. A core pp-node that only helps the mesh is not a relay. What the app's "My relays" lists | `relays`, `amp_relays`, `owned_relays`, relay ids, relay certificates, `relay_identity` |
| **relay protocol** | What a relay speaks: its calls over the HTTPS or the Amp binding | `/pp/rpc/relay/1.0.0`, `pp-browser:relay-*` domains |
| **service** | One thing a relay serves, switched on by its operator: the **mailbox** (store-and-forward: `send`, `poll_inbox`, `stream_history`, `ack_inbox`, `clear_inbox`, `watch`), later lockers, cards and files | (the calls' names) |
| **circuit relay**, **media relay** | A node carrying live traffic between two others: a 1:1 circuit, a call's media. Always named in full: bare "relay" never means them | `circuit_relay`, `media_relay` and their protocol ids |
| **ledger relay** | pp-ledger's full-chain gateway. Always in full outside pp-ledger | (pp-ledger's own) |

"Message relay" is retired: what it named is a relay's mailbox. A node's code follows the same words: pp-node's
`relay` capability is the relay role (the endpoint, its certificate, registration, invites, offers), and each service
is a capability of its own (`mailbox`: `MailboxStore`, `<profile dir>/mailbox/mailbox.db`).

## Where the rest still lives

Until capability-repos CR025 step 2 moves them here, the detailed bodies and answers of
each call are in pp-dude's [SERVICE_ENDPOINTS](https://github.com/people-post/pp-dude/blob/main/docs/contracts/SERVICE_ENDPOINTS.md),
the signed formats in its [release-compatibility SIGNED_FORMATS](https://github.com/people-post/pp-dude/blob/main/projects/release-compatibility/SIGNED_FORMATS.md),
and the extension area in its [SIGNED_EXTENSIONS](https://github.com/people-post/pp-dude/blob/main/docs/contracts/SIGNED_EXTENSIONS.md).
The extension types' registry is here: [EXTENSION_TYPES.md](../EXTENSION_TYPES.md).
This folder names them where it relies on them, and adds only what is new.

**Vectors:** today's calls are frozen in [`relay_sign_vectors.json`](../../vectors/relay_sign_vectors.json) and the
certificate in [`relay_certificate_vectors.json`](../../vectors/relay_certificate_vectors.json). The new formats here
get files of their own, written by their first implementation and brought here by pull request: the provider receipt's
is [`provider_receipt_vectors.json`](../../vectors/provider_receipt_vectors.json), and the node relay's records and
paying a relay share [`node_relay_vectors.json`](../../vectors/node_relay_vectors.json).
