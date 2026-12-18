# Files on a node relay

**Status:** Proposed ([first-loop](../../programs/first-loop/README.md) FL013; pp-node
[relay-files](https://github.com/people-post/pp-node/blob/main/projects/relay-files/DECISIONS.md) RF001–RF010). New
and not built: two signed calls at sign version 4, one Amp protocol for the bytes, and a `sources` list in a message's
file reference. [§ Where a file goes](#where-a-file-goes) waits for a choice of its own.

How a file sent in a chat is kept on a node relay until the people it was sent to fetch it. The relay's **files**
service is a service of its own beside the mailbox ([README § Names](README.md#names)): a message carries a small
reference, and the file's bytes travel apart.

- **Sealed bytes only.** The sender seals the file before it leaves the device; the key travels in the sealed
  message. The relay cannot read a file.
- **Kept for delivery, then gone.** A file is kept a few days and fetched a few times. Nothing is promised to last:
  this is not a place to store things.
- **For the relay's own accounts.** The uploader and the fetcher are both registered on the relay.
- **Limits of its own**, which the relay reports. They are not the mailbox's.
- **Covered by the relay's price.** Nothing is metered ([PAYMENT.md](PAYMENT.md)).
- **Today's path stays.** A relay that cannot serve a file says so at once, and the app sends or fetches as it does
  without this service.

## The calls

Six calls over Amp. Four are relay protocol calls; two move the bytes on a protocol of their own.

### On the relay protocol

On `/pp/rpc/relay/1.0.0` ([AMP.md](AMP.md)), with the signed domains and bodies the HTTPS relay's file calls already
have ([PROTOCOL.md § Domains](PROTOCOL.md#domains)); the audience is the node's PeerId.

| `op` | Body, beside the signed envelope | Answer `body` |
|------|----------------------------------|---------------|
| `file-start` | `account_id`, `byte_length` | `{ "blob_id", "chunk_bytes", "pending_expires_at" }` |
| `file-complete` | `account_id`, `blob_id` | `{ "blob_id", "token", "expires_at" }`, once |
| `file-delete` | `account_id`, `blob_id` | `{ "success": true }` |
| `file-list` | `account_id`, `status` (`""`, `pending`, `complete`) | `{ "files": [ … ], "usage": { … } }` ([§ Limits](#limits)) |

- **`byte_length`** is the length of the sealed file, a JSON integer. The relay reserves it against the account's
  and its own limits when it answers `file-start`, so an upload that began can finish.
- **`blob_id`** names the file on this relay. It is not a secret.
- **`chunk_bytes`** is the largest chunk the relay takes and gives for this file: at most 1048576 (1 MiB). A relay
  may answer less. A client never sends or asks for more.
- **`token`** is a bearer secret for fetching, given once by `file-complete`. The uploader puts it in the sealed
  message; the relay keeps only its hash. Logs and metrics carry the `blob_id`, never the token.
- **`pending_expires_at`** and **`expires_at`** are Unix milliseconds: until when an upload may still be completed,
  and until when the file is kept.
- **`file-delete`** is the uploader's. The file stops being served at once. Deleting what is already gone succeeds.
- Over Amp there is no part plan, no upload URL and no `file-status`: those stay the HTTPS binding's
  ([HTTPS.md](HTTPS.md)).

### The bytes: `/pp/relay-file/1.0.0`

A protocol of Amp's Bulk class. One channel is held for one transfer. Amp delimits messages, and that is the only
framing: a message is either one UTF-8 JSON object, or raw bytes that follow the JSON message naming them. There is no
length prefix and no base64.

**The open** is the channel's first message, a signed call in the relay protocol's frame
([AMP.md § Frames](AMP.md#frames)):

```json
{ "op": "file-put", "body": { "account_id": "…", "blob_id": "…", "sign_version": 4, "audience": "…", "timestamp": 0, "signature": "…" } }
{ "op": "file-get", "body": { "account_id": "…", "blob_id": "…", "token": "…", "sign_version": 4, "audience": "…", "timestamp": 0, "signature": "…" } }
```

| Domain (prefixed `pp-browser:`) | Signed fields, after the audience |
|---------------------------------|-----------------------------------|
| **`relay-file-put`** (new) | account_id, blob_id, timestamp |
| **`relay-file-get`** (new) | account_id, blob_id, timestamp |

The `token` is beside the signed fields and is not signed, as an invite is beside `register/finish`. The relay checks
an open as any signed call
([PROTOCOL.md § The order a relay checks a signed call](PROTOCOL.md#the-order-a-relay-checks-a-signed-call)) and
answers it as the relay protocol answers: `{ "status", "code"?, "body" }`. The chunks that follow are not signed:
they ride the session the open was checked on.

**Putting a file** (`file-put`, by the account that started it):

1. The open is answered `{ "byte_length", "received_bytes" }`: the bytes the relay has written for this file, 0 for a
   new one.
2. The client sends chunks in order. A chunk is a JSON message `{ "offset": n }` followed by a message of at most
   `chunk_bytes` bytes. Its `offset` is the relay's `received_bytes`.
3. The relay writes the chunk, then answers `{ "received_bytes": n }`.
4. The client keeps at most 4 chunks unanswered, and sends the next as each answer arrives.
5. A chunk at any other offset is refused `bad_offset`, with `received_bytes` in the answer's `body`; a chunk that
   would pass `byte_length` is refused the same way. The relay holds no plan of parts, only how much it has written.
6. When `received_bytes` equals `byte_length`, the client calls `file-complete`. Before that, `file-complete` is
   refused (`UPLOAD_INCOMPLETE`).

**Fetching a file** (`file-get`, by an account that holds the token):

1. The open is answered `{ "byte_length", "expires_at" }`.
2. The client asks `{ "offset": n, "length": m }`, with `m` at most 1048576, and keeps at most 4 requests
   unanswered.
3. Each is answered by a JSON message `{ "offset": n }` followed by a message of the bytes: `m` of them, or fewer at
   the file's end. A request that starts at or past `byte_length` is refused `bad_offset`.
4. The client checks the whole file when it has all of it, against the hash and with the key from the message. A
   file that fails is discarded and fetched again from the start, or by another path.

**Resume.** A transfer survives a broken link, a phone in the background and an app restart. For an upload, a fresh
channel's open answers `received_bytes` and the client goes on from there. For a fetch, a fresh open is followed by
requests for the offsets still wanted. The client writes what it received before it counts it. A new `file-put` open
for a file replaces one still held: the relay closes the old channel, so two channels never write one file.

**Timeouts.** Each side waits 8 s for the next message, counted afresh from each message. A side that waits longer
closes the channel; the transfer resumes on a new one.

## Gates

- **Uploading** (`file-start`, `file-put`, `file-complete`) needs the account registered on the relay and, on a
  relay with a price, paid time or admission ([PAYMENT.md](PAYMENT.md)). The provider's own account pays nothing.
- **Fetching** (`file-get`) needs the fetching account registered on the relay, signed by any of its devices, and
  the file's token. A relay serves its own accounts, never whoever holds a reference.
- **A file lives inside its uploader's registration.** It is served while it is within its keep time and its
  uploader is registered. When the registration ends, by a revoke or by paid time or admission running out, the
  uploader's files go.
- **One answer for a file that cannot be had.** A wrong token, an unknown `blob_id`, a file not completed yet, one
  that expired or was deleted, or one fetched too often by this account: all are `BLOB_NOT_FOUND`. A token cannot be
  probed.
- **Every refusal of `file-get` means: use another path.** The app does not show it as an error of its own.

## Limits

Each relay sets its own, and reports them to its accounts in `file-list`'s `usage`:

| `usage` field | Meaning | A node relay's default |
|---------------|---------|------------------------|
| `bytes_used`, `quota_bytes` | What this account's files hold, and how much they may | 256 MiB |
| `max_file_bytes` | The largest sealed file | 64 MiB |
| `keep_s` | How long a completed file is kept, in seconds | 7 days |
| `max_downloads` | How often one account may fetch one file. A fetch counts when offset 0 is served | 10 |
| `max_pending` | Uploads one account may have started and not completed. A pending upload is dropped after a day | 4 |
| `serving` | Whether the relay would serve files on the link this call arrived on | |
| `why_not` | When `serving` is false: `relayed`, `full` or `off` | |

A relay also bounds all its files together, and keeps a reserve of free disk that files never use, so that a full
files store stops neither the mailbox nor the node. Those two are the operator's and are not reported.

## Only on a direct link

A file's bytes move only on a link that is direct or punched, never on one relayed through another node, whichever
end's network made it so. A relayed hop is another operator's bandwidth, which nothing counts.

- **The client** checks the kind of the link it would use when it opens the transfer. On a relayed link it does not
  open one.
- **The relay** checks the link `file-start`, `file-put` and `file-get` arrive on. On a relayed link they are
  refused `files_unavailable` with reason `relayed`, and `usage.serving` describes the asker's link. The other calls
  move no bytes and are taken on any link.
- A link can become direct after it was relayed. A call refused as `relayed` may be tried once more on a new link;
  after that the app uses another path.

## Refusals

The file calls answer with the HTTPS file calls' codes where the meaning is the same (`FILE_TOO_LARGE`,
`QUOTA_FILE_BYTES`, `QUOTA_PENDING_COUNT`, `BLOB_NOT_FOUND`, `BLOB_NOT_OWNED`, `BLOB_NOT_PENDING`,
`INVALID_BYTE_LENGTH`, `UPLOAD_INCOMPLETE`), each under the status that binding gives it, and with the relay
protocol's own ([PROTOCOL.md § Refusals](PROTOCOL.md#refusals): `not_registered`, `payment_required`, …). Two are new:

| Code | Status | Meaning; what the client does |
|------|--------|-------------------------------|
| **`files_unavailable`** (new) | 503 | The relay cannot take or serve files now. `body.reason` says why: `relayed` (this link runs through another node), `full` (the relay's files are at their bound), `disk` (a write failed; the upload is gone), `off` (the service is switched off). The app uses another path at once; only `relayed` is worth one more try on a new link |
| **`bad_offset`** (new) | 400 | A chunk or a request at an offset the relay does not expect. `body.received_bytes` says where an upload stands; the client goes on from there |

`BLOB_NOT_PENDING` on `file-put` or `file-complete` means the upload expired or was already completed: the client
starts again from `file-start`.

## The reference in a message

A message's file reference keeps its fields and gains an optional ordered list, `sources`. The message is sealed end
to end, so a relay never sees a reference.

```json
"sources": [ { "kind": "node", "relay_id": "relay:…", "blob_id": "…", "token": "…" } ]
```

- **`url`** keeps its meaning: the HTTPS link to the sender's relay, or empty. It never holds anything else.
- **`sources`** names other places the same sealed bytes can be fetched from, in the order to try them. `kind`
  `node` is a node relay's files service: the app dials the relay by its id, as for the mailbox, and calls
  `file-get`.
- A reader ignores a source whose `kind` it does not know, and a reference without `sources` reads as before.
  Released apps ignore `sources` altogether and use `url`.
- The file's key, hash and length are the reference's own fields and are the same for every source.

## Where a file goes

*Waits for a choice: whether the sender also keeps the copy on its HTTPS relay. What follows assumes it does.*

- **The sender uses a node relay** only where it and every recipient are registered on the same one. A group with a
  member elsewhere sends as today.
- **Both copies.** The file is uploaded to the node relay and to the sender's HTTPS relay side by side. The message
  carries `url` and the node source. A node relay that refuses or fails is left out, and the message goes with `url`
  alone, exactly as today.
- **The HTTPS copy is not skipped because it is slow or failing.** A send whose HTTPS upload fails for now stays
  waiting, as today. The node source goes alone only when the sender has no HTTPS relay that takes files at all.
- **The recipient** tries, in order: a copy already on the device, the listed sources, `url`, and the sender's
  device.
- **Cleanup** covers every copy: cancelling a send or deleting a message for everyone calls `file-delete` on the
  node relay as it deletes the HTTPS copy.

## Vector cases

To add to [`node_relay_vectors.json`](../../vectors/node_relay_vectors.json) by the first writer: the signed bytes of
`relay-file-put` and `relay-file-get`; a file reference with a node source and its JSON; one with a source of an
unknown kind, which a reader ignores.
