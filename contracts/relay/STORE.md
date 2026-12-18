# The store

**Status:** Proposed. The model is accepted ([node-services](../../programs/node-services/DECISIONS.md) NS017,
[first-loop](../../programs/first-loop/DECISIONS.md) FL014; Hongwei, 2026-12-18); the bytes here are not, and nothing
is built. New: five signed calls at sign version 4, one Amp protocol for the bytes, and the blob id.

How a relay keeps data for its accounts. The **store** is a service of its own beside the mailbox
([README § Names](README.md#names)). It does not know what the data is for.

- **Blobs only.** A blob is immutable, opaque bytes. The relay never knows or asks whether they are sealed. A file,
  with its name, its type and its key, is a record an app keeps; it points at a blob.
- **The id proves the bytes.** A blob's id is a hash of its bytes as stored. The relay checks it when it takes them,
  and a reader checks every chunk it gets. A relay is trusted to have a blob, never for what is in it.
- **Holders.** An account holds a blob for a lifetime, against its quota. A blob lives while anyone holds it.
- **A lifetime per hold:** an expiry, or until the holder lets go.
- **A read rule per hold:** the relay's accounts, or anyone.
- **A plan is a quota.** Nothing is metered ([PAYMENT.md](PAYMENT.md)).
- **A reference names content, not a place.** The same id finds the same bytes on any relay that has them, so moving
  to another provider is putting the blob there again.

The calls are written apart from their transport, as the relay protocol's are. This file gives the Amp binding; an
HTTPS binding is added when a relay serves the store over HTTPS.

## The blob id

```
chunk_i  = the blob's bytes [ i × 1048576, min((i + 1) × 1048576, byte_length) )
n        = max(1, ⌈ byte_length / 1048576 ⌉)
leaf_i   = SHA-256( 00 ‖ chunk_i )
node     = SHA-256( 01 ‖ left ‖ right )
root     = the Merkle tree hash of leaf_0 … leaf_{n−1}, in the shape of RFC 6962 § 2.1
blob id  = 01 ‖ SHA-256( 02 ‖ u64 BE byte_length ‖ root )            33 bytes
```

- **The first byte is the scheme.** `01` is this one: SHA-256, leaves of 1 MiB. Another hash or another leaf size
  is another scheme byte. `00` is never valid. A reader that meets a scheme it does not know treats the id as newer
  than itself, not as malformed.
- **The tree's shape** is RFC 6962's: a list of more than one leaf splits at the largest power of two below its
  length, and the two halves' hashes are joined by `node`. One leaf is its own root.
- **An empty blob** has one empty chunk, so its root is `SHA-256(00)`. The id is defined; a store refuses to hold it
  (`INVALID_BYTE_LENGTH`).
- **As text** the id is `blob:` and the 33 bytes in base64url without padding. In signed bytes it is the 33 bytes.
- **The length is bound in,** so an id says how long its blob is to anyone told the length, and the last chunk's
  size is checked.

**Checking one chunk.** A chunk comes with its index and its audit path: the sibling hashes from its leaf up to the
root, in RFC 6962's order. The checker:

1. takes `n` from `byte_length` (`byte_length / 1048576`, and one more when there is a remainder, so that nothing
   overflows), and refuses an index at or past `n` before hashing anything;
2. requires the chunk's exact size: 1048576, or for the last `byte_length − (n − 1) × 1048576`;
3. requires the path to have exactly the number of hashes that this index and `n` need: one more or one fewer is
   refused;
4. rebuilds the root along the path, and compares `01 ‖ SHA-256(02 ‖ byte_length ‖ root)` with the id.

So a reader checks a blob as it arrives and can stop at the first wrong chunk, and a holder checks that a relay
still has a blob by asking for one chunk it picks.

## Holds

A hold is an account's claim on a blob at a relay:

| Field | Meaning |
|-------|---------|
| `blob_id` | The blob |
| `byte_length` | Its length, which counts against the holder's quota while the hold lasts |
| `keep_s` | The lifetime: seconds from when the hold is taken or changed, or `0` for until the holder lets go |
| `read` | Who this holder lets read the blob: `accounts` (the relay's registered accounts) or `anyone` |

- **A blob lives while anyone holds it.** When its last hold ends, the relay removes it.
- **Holding what is there needs no upload.** A hold on a blob the relay already has takes effect at once. Knowing
  the id is enough: whoever knows it could read the blob anyway.
- **Each holder pays for it.** A blob five accounts hold counts in full against each one's quota. The relay stores
  it once.
- **Holding again changes the hold:** a new lifetime counted from now, or another read rule.
- **A blob is read under the widest rule among its holds.** One hold that says `anyone` lets anyone read it.
- **Nothing lists a blob's holders.** An account sees its own holds only.

## The calls

### On the relay protocol

On `/pp/rpc/relay/1.0.0` ([AMP.md](AMP.md)), as signed calls
([PROTOCOL.md § Signed calls](PROTOCOL.md#signed-calls)); the audience is the node's PeerId.

| `op` | Domain (prefixed `pp-browser:`), signed fields after the audience | Answer `body` |
|------|--------------------------------------------------------------------|---------------|
| `store-hold` | **`relay-store-hold`**: account_id, 33 bytes blob id, u64 byte_length, u64 keep_s, u8 read (1 accounts, 2 anyone), timestamp | `{ "held": true, "expires_at"? }`, or `{ "held": false, "received_chunks", "pending_expires_at" }` |
| `store-release` | **`relay-store-release`**: account_id, 33 bytes blob id, timestamp | `{}` |
| `store-list` | **`relay-store-list`**: account_id, timestamp | `{ "holds": [ … ], "usage": { … } }` ([§ Limits](#limits)) |

- **`store-hold`** is answered `held: true` when the relay has the blob: the hold stands, with its `expires_at`
  (Unix milliseconds; absent for a hold with no expiry). Otherwise the relay reserves `byte_length` against the
  account's and its own limits and answers `held: false`: the account now puts the bytes
  ([§ The bytes](#the-bytes-ppstore100)), and the hold stands when the blob is complete. `received_chunks` says
  where an upload this account began earlier stands; `pending_expires_at` until when it may be finished.
- **A `byte_length` that is not the blob's** (the relay has the blob at another length) is refused
  (`invalid_request`): no such blob can exist.
- **`store-release`** ends the account's hold, or its unfinished upload. Releasing what is not held succeeds.
- **`store-list`**'s rows are the account's holds: `{ "blob_id", "byte_length", "read", "expires_at"?, "pending"? }`.

### The bytes: `/pp/store/1.0.0`

A protocol of Amp's Bulk class. One channel is held for one transfer. Amp delimits messages, and that is the only
framing: a message is either one UTF-8 JSON object, or raw bytes that follow the JSON message naming them. There is no
length prefix and no base64 of a blob's bytes.

**The open** is the channel's first message, in the relay protocol's frame ([AMP.md § Frames](AMP.md#frames)):

```json
{ "op": "blob-put", "body": { "account_id": "…", "blob_id": "blob:…", "sign_version": 4, "audience": "…", "timestamp": 0, "signature": "…" } }
{ "op": "blob-get", "body": { "account_id": "…", "blob_id": "blob:…", "sign_version": 4, "audience": "…", "timestamp": 0, "signature": "…" } }
{ "op": "blob-get", "body": { "blob_id": "blob:…" } }
```

| Domain (prefixed `pp-browser:`) | Signed fields, after the audience |
|---------------------------------|-----------------------------------|
| **`relay-store-put`** (new) | account_id, 33 bytes blob id, timestamp |
| **`relay-store-get`** (new) | account_id, 33 bytes blob id, timestamp |

The third open is unsigned: it reads a blob that anyone may read ([§ Read by anyone](#read-by-anyone)). The relay
checks a signed open as any signed call
([PROTOCOL.md § The order a relay checks a signed call](PROTOCOL.md#the-order-a-relay-checks-a-signed-call)) and
answers it as the relay protocol answers: `{ "status", "code"?, "body" }`. The messages that follow are not signed:
they ride the session the open was checked on.

**Putting a blob** (`blob-put`, by an account whose `store-hold` was answered `held: false`):

1. The open is answered `{ "byte_length", "received_chunks" }`: how many chunks the relay has written for this
   account's upload, 0 for a new one.
2. The client sends chunks in order. A chunk is a JSON message `{ "index": i }` followed by a message of the chunk's
   bytes: 1048576 of them, or fewer for the last. Its `index` is the relay's `received_chunks`.
3. The relay writes the chunk, syncs it to disk and hashes it, then answers `{ "received_chunks": n }`. What it has
   answered is still there after a power cut.
4. The client keeps at most 4 chunks unanswered, and sends the next as each answer arrives.
5. A chunk at another index, or of another size than its place needs, is refused `bad_chunk`, with
   `received_chunks` in the answer's `body`.
6. With the last chunk written, the relay computes the id from the leaves it hashed. When it is the id asked for,
   the blob is complete, the hold stands, and the last answer is `{ "received_chunks": n, "held": true,
   "expires_at"? }`. When it is not, the upload is dropped and the answer is the refusal `hash_mismatch`.

There is no call to complete an upload: the bytes complete it.

- **An upload is its account's until it completes.** Two accounts may put the same blob at once. When one
  completes, the relay keeps one copy, and the other's next message is answered `held: true`.
- **A new `blob-put` open for an upload replaces one still held:** the relay closes the old channel, so two channels
  never write one upload.

**Getting a blob** (`blob-get`):

1. The open is answered `{ "byte_length" }`. The number is the relay's word until the first chunk checks against
   the id, so a client that would not take a blob of that length stops here, before it sets any space aside.
2. The client asks `{ "index": i }`, and keeps at most 4 requests unanswered. It may ask for any chunks, in any
   order.
3. Each is answered by a JSON message `{ "index": i, "path": [ "…", … ] }` followed by a message of the chunk's
   bytes. `path` is the chunk's audit path, each hash in base64url without padding. An index at or past the blob's
   chunks is refused `bad_chunk`.
4. The client checks each chunk against the id as it arrives ([§ The blob id](#the-blob-id)). A chunk that fails
   ends the transfer: the client closes the channel and uses another source.

**Resume.** A transfer survives a broken link, a phone in the background and an app restart. For an upload, a fresh
channel's open answers `received_chunks` and the client goes on from there. For a fetch, a fresh open is followed by
requests for the chunks still wanted; those it has are already checked.

**Timeouts.** Each side waits 8 s for the next message, counted afresh from each message. A side that waits longer
closes the channel; the transfer resumes on a new one.

## Gates

- **Holding and putting** (`store-hold`, `blob-put`) need the account registered on the relay and, on a relay with
  a price, paid time or admission ([PAYMENT.md](PAYMENT.md)). The provider's own account pays nothing.
- **Reading as an account** (signed `blob-get`) needs the account registered on the relay, signed by any of its
  devices. It need not hold the blob: an id is given to those meant to read. The relay checks in this order: the
  signature; the registration (`not_registered`); the link ([§ Only on a direct link](#only-on-a-direct-link));
  then the blob.
- **One answer for a blob that cannot be had:** an id the relay does not have, or an upload not complete, is
  `BLOB_NOT_FOUND`. A reader often asks without knowing whether a blob is there, so this is an ordinary answer.
- **Releasing and listing** (`store-release`, `store-list`) need only the registration, and are taken through the
  grace period ([§ When it ends](#when-it-ends)).
- **A relay may bound what an account reads** in a day, and what strangers read. Past the bound a read is refused
  `read_limit` with `retry_after_s`.

## When it ends

- **A hold ends** when its lifetime runs out, when its account lets go, or when its account's grace period ends.
- **Paid time ends** (and admission with it): the account adds nothing more. `store-hold` for a new blob, a longer
  lifetime or a wider read rule is refused `payment_required`. It can still read, list and release for the relay's
  grace period, `grace_s`, counted from the end of its paid time. Its holds go on through the grace period as they
  were, each to its own expiry. At the grace period's end the account's holds end. Paying again within it restores
  everything.
- **An account removed from the relay** (its invite revoked, or the registration revoked) has the same grace
  period, from the revoke. A relay's owner can also end an account's holds at once, for abuse; that is the owner's
  act on the node, not a call here.
- **A provider that stops** says when, in a signed notice the relay serves beside its offers
  ([NODE_RELAY_RECORDS.md § What the relay says of itself](NODE_RELAY_RECORDS.md#what-the-relay-says-of-itself)).
  An app that sees it tells its person, and moves what it holds there.
- **A relay lost without notice** loses what only it held. No call can undo that. An app that wants a blob safe
  holds it at more than one provider, and from time to time asks each for one chunk it picks; a relay that cannot
  give it no longer has the blob, and the app puts it there again from another.
- **A hold with no expiry** means the relay keeps the blob while the holder's time with it is paid. It is not a
  promise that a node lasts.

## Limits

Each relay sets its own. It reports them to anyone in `offers`' answer, so a person sees them before joining
([NODE_RELAY_RECORDS.md § What the relay says of itself](NODE_RELAY_RECORDS.md#what-the-relay-says-of-itself)), and
to its accounts, beside their own use, in `store-list`'s `usage`:

| `usage` field | Meaning |
|---------------|---------|
| `bytes_held`, `quota_bytes` | What this account's holds and unfinished uploads count, and how much they may. One quota for every hold |
| `max_blob_bytes` | The largest blob |
| `max_keep_s` | The longest lifetime a hold with an expiry may ask |
| `keeps_until_released` | Whether a hold may have no expiry |
| `grace_s` | The grace period ([§ When it ends](#when-it-ends)) |
| `max_pending` | Uploads one account may have begun and not finished. An unfinished upload is dropped after a day |
| `may_publish` | Whether this account may choose `anyone` ([§ Read by anyone](#read-by-anyone)) |
| `serving` | Whether the relay would move bytes on the link this call arrived on |
| `why_not` | When `serving` is false: `relayed`, `full` or `off` |
| `reach` | How the relay can be reached from outside: `direct`, `punch_only` or `unknown` |
| `reach_checked_at` | When the relay last checked that, in Unix milliseconds |

- **`serving`** is about the asker's link; **`reach`** is about the relay, for every reader. A holder reads both:
  `serving` for "can I put on this link", `reach` for "can the readers get it here".
- **`direct`**: a public node verified, at `reach_checked_at`, that the relay answers on a public address or on a
  router mapping. A reader whose network lets UDP out can dial it. **`punch_only`**: the relay is reached through
  other nodes, and a reader gets a blob only on a punched link, which some networks never allow. **`unknown`**: not
  checked yet, or not reachable; it reads as `punch_only`.
- **`reach` is a hint.** It says nothing about a reader's own network, and a router can drop a mapping between two
  checks (a relay checks about every half hour). The link a transfer is opened on decides.

A relay also bounds all its blobs together, and keeps a reserve of free disk that blobs never use, so that a full
store stops neither the mailbox nor the node. Those two are the operator's and are not reported. A relay checks the
blobs it keeps against their ids from time to time, and drops one its disk has damaged: it then reads as
`BLOB_NOT_FOUND`, and its holders see it gone from `store-list`.

## Only on a direct link

A blob's bytes move only on a link that is direct or punched, never on one relayed through another node, whichever
end's network made it so. A relayed hop is another operator's bandwidth, which nothing counts.

- **The client** checks the kind of the link it would use when it opens a transfer. On a relayed link it does not
  open one.
- **The relay** checks the link `blob-put` and `blob-get` arrive on, and `store-hold` when it would begin an upload.
  On a relayed link they are refused `store_unavailable` with reason `relayed`, and `usage.serving` describes the
  asker's link. The other calls move no bytes and are taken on any link, and so is a `store-hold` on a blob the
  relay already has.
- A link can become direct after it was relayed. A call refused as `relayed` may be tried once more on a new link;
  after that the app uses another source.

## Read by anyone

Designed here so that the model is whole; a relay need not serve it, and a node relay's first store does not.

- **A hold may say `anyone`** only when the relay lets its account: `may_publish`. An operator's choice has three
  positions: nobody (the default), the relay's owner, or its accounts. Otherwise `store-hold` with `anyone` is
  refused `not_offered`.
- **A blob anyone may read** is fetched by the unsigned open, with no account. The relay learns nothing of the
  reader but its link.
- **The operator answers for what its relay shows the world,** so for these blobs it may withhold one: reads are
  then refused `blob_withheld`, the blob is kept, and its holders see `withheld` on their rows in `store-list`.
  Withholding is not deleting; a hold on a withheld blob still counts and still ends by its own rules.
- **Reports and a check before a blob is first served** belong here too, and are specified with the first relay
  that serves blobs to anyone.
- A blob that only `accounts` may read is never served to the unsigned open: it reads as `BLOB_NOT_FOUND`.

## Refusals

The store answers with the relay protocol's own refusals
([PROTOCOL.md § Refusals](PROTOCOL.md#refusals): `not_registered`, `payment_required`, `invalid_request`, …), with
the HTTPS file calls' codes where the meaning is the same (`FILE_TOO_LARGE` for a blob past `max_blob_bytes`,
`QUOTA_FILE_BYTES`, `QUOTA_PENDING_COUNT`, `BLOB_NOT_FOUND`, `INVALID_BYTE_LENGTH`), each under the status that
binding gives it, and with these:

| Code | Status | Meaning; what the client does |
|------|--------|-------------------------------|
| **`store_unavailable`** (new) | 503 | The relay cannot take or serve bytes now. `body.reason` says why: `relayed` (this link runs through another node), `full` (the relay's blobs are at their bound), `disk` (a write failed; the upload is gone), `off` (the store is switched off). The app uses another source at once; only `relayed` is worth one more try on a new link |
| **`hash_mismatch`** (new) | 422 | (`blob-put`) The bytes put do not have the id asked for. The upload is dropped. The client's copy or its id is wrong; putting the same bytes again cannot help |
| **`bad_chunk`** (new) | 400 | A chunk at an index or of a size the relay does not expect. `body.received_chunks` says where an upload stands; the client goes on from there |
| **`read_limit`** (new) | 429 | The reader is past what the relay lets it read for now. `body.retry_after_s` |
| **`not_offered`** (new) | 403 | (`store-hold`) A lifetime longer than `max_keep_s`, no expiry where `keeps_until_released` is false, or `anyone` where `may_publish` is false. `store-list`'s `usage` says what is offered |
| **`blob_withheld`** (new) | 451 | The relay has the blob and its operator does not serve it |

## The first use: a file in a message

The store does not know this use; it is here so a reader of this contract sees one. The sending app seals a file,
holds the sealed bytes at a node relay it shares with the message's readers, with an expiry, and sends a file
reference that carries the blob's id. A reader asks a node relay it shares with the sender for that id. The
reference, the rule for when the organisation's relay keeps a copy as well, and what a reader does when no source
has the file are pp-cpp-comms'
([file-delivery](https://github.com/people-post/pp-cpp-comms/blob/main/projects/file-delivery/DESIGN.md)). The
card entry that says a device understands such a reference is
[CARD_ENTRIES.md § device_features](CARD_ENTRIES.md).

## Vector cases

To add to [`node_relay_vectors.json`](../../vectors/node_relay_vectors.json) by the first writer:

- **The blob id** of 0 bytes, 1 byte, exactly 1 MiB, 1 MiB and 1 byte, 3 MiB and 5 MiB. A vector blob's bytes
  are given by a rule, not written out: byte `k` is `k mod 251`, so no chunk repeats another. The file carries each
  blob's `byte_length`, its leaf hashes, its root and its id.
- **A chunk's proof** for each index of the 5 MiB blob: the index, the path and the leaf.
- **Proofs refused:** a chunk of the wrong size, an index past the end, one changed hash in the path, a path of
  another length, an id with a scheme byte that is not known.
- **The signed bytes** of `relay-store-hold`, `relay-store-release`, `relay-store-list`, `relay-store-put` and
  `relay-store-get`.
- A card with a `device_features` entry, one whose count does not match the card's devices, and the features each
  gives the account.
- For `offer-set`: an offer whose limits pass the relay's, with the refusal and its `body.limits`; a priced offer
  whose `pay_to` account does not exist; the same offer when no ledger node answers.
