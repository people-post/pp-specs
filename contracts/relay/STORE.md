# The store

**Status:** Accepted (Hongwei, 2026-12-18; [node-services](../../programs/node-services/DECISIONS.md) NS017,
[first-loop](../../programs/first-loop/DECISIONS.md) FL014). Its bytes are frozen by
[`node_relay_vectors.json`](../../vectors/node_relay_vectors.json), published here 2026-12-18 (pp-specs v1.8.0). The
blob id and its chunk check, the card entry, the end notice and the client's calls (put and get included) are built
in pp-cpp-core; pp-node serves it on Amp. New: five signed calls at sign version 4, one Amp protocol for the
bytes, the blob id, and a provider's end notice. The HTTPS binding ([§ Over HTTPS](#over-https)) is accepted
(2026-12-24, node-services NS019); no relay serves it yet. It adds no signed bytes. Accepted (2026-12-25,
node-services NS020): the lines that say which of this a client counts on
([§ What a client counts on](#what-a-client-counts-on)); they change no call and no bytes.

How a relay keeps data for its accounts. The **store** is a service of its own beside the mailbox
([README § Names](README.md#names)). It does not know what the data is for.

- **Blobs only.** A blob is immutable, opaque bytes. The relay never knows or asks whether they are sealed. A file,
  with its name, its type and its key, is a record an app keeps; it points at a blob.
- **The id proves the bytes.** A blob's id is a hash of its bytes as stored. The relay checks it when it takes them,
  and a reader checks every chunk it gets. A relay is trusted to have a blob, never for what is in it.
- **Holders.** An account holds a blob for a lifetime, against its quota. A relay gives a blob while anyone holds
  it.
- **A lifetime per hold:** an expiry, or until the holder lets go.
- **A read rule per hold:** the relay's accounts, or anyone.
- **A plan is a quota.** Nothing is metered ([PAYMENT.md](PAYMENT.md)).
- **A reference names content, not a place.** The same id finds the same bytes on any relay that has them, so moving
  to another provider is putting the blob there again.

The calls are written apart from their transport, as the relay protocol's are. This file gives the Amp binding and
the HTTPS binding. A relay serves either or both; the store is the same store on each.

## What a client counts on

A relay is someone else's machine. This contract requires of a relay only what a client can check: the answers it
gives and the bytes it serves. What a relay does where no client sees it (whether it deletes, how many copies it
keeps, what it counts) is its operator's. Where this file describes such a thing, it says what a relay does or may
do, and no app depends on it. So an app:

- **seals whatever is not public.** Whoever was given a blob's bytes, or a URL for them, has them
  ([§ Holds](#holds));
- **takes letting go as the end of its hold and its charge,** not as the end of the bytes;
- **has the bytes for every hold it makes,** and puts them when the relay asks;
- **checks every chunk against the id,** from every relay.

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
  (`invalid_request`).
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
| `until` | When the hold ends, in Unix milliseconds; `0` for until the holder lets go |
| `read` | Who this holder lets read the blob: `accounts` (the relay's registered accounts) or `anyone` |

- **A blob is given while anyone holds it.** When its last hold ends, the relay gives it to no new asker
  ([§ Gates](#gates)): a client can check that. Whether and when the relay removes the bytes, no client can check,
  so no app counts on it. Over HTTPS, bytes behind a URL already given may stay readable
  ([§ Over HTTPS](#over-https)).
- **A hold may need the bytes.** For a blob it already has whole, a relay may let the hold stand at once, or ask
  this holder for the bytes as if it had none: a relay may keep each holder's bytes apart. Whoever makes a hold has
  the bytes to put.
- **Each holder is charged the blob's full length.** What an account holds costs it the same whether or not another
  account holds it too, so a charge never tells that someone does. How many copies the relay keeps is its own
  matter.
- **Holding again changes the hold:** another `until`, or another read rule.
- **A blob is read under the widest rule among its holds.** One hold that says `anyone` lets anyone read it.
- **The read rule says whom the relay gives the blob to,** not who can read its bytes after that. A blob that no
  hold marks `anyone` is given only to a signed get from an account with standing, never to the unsigned open
  ([§ Gates](#gates)): a client can check that. Whoever was given the bytes has them, and over HTTPS so does
  whoever has a URL the relay gave, for as long as the relay keeps it good.
- **Nothing lists a blob's holders.** An account sees its own holds only.
- **Knowing an id is what lets an account read.** So an app seals whatever is not public: the id of sealed bytes
  cannot be guessed, and it travels only inside sealed messages. A hold that stands at once on bytes the relay
  already has confirms they are there, but only to someone who knew the id; a relay that asks every new holder for
  the bytes tells not even that. Marking a blob one can read as `anyone` gives nothing one could not do by putting
  the bytes again oneself, so it needs no proof of having them.

## The calls

### On the relay protocol

On `/pp/rpc/relay/1.0.0` ([AMP.md](AMP.md)). Three are signed calls
([PROTOCOL.md § Signed calls](PROTOCOL.md#signed-calls)); the audience is the node's PeerId.

| `op` | Domain (prefixed `pp-browser:`), signed fields after the audience | Answer `body` |
|------|--------------------------------------------------------------------|---------------|
| `store-hold` | **`relay-store-hold`**: account_id, 33 bytes blob id, u64 byte_length, i64 until, u8 read (1 accounts, 2 anyone), timestamp | `{ "state", "until", "read", "chunk_count", "need"? }` |
| `store-release` | **`relay-store-release`**: account_id, 33 bytes blob id, timestamp | `{}` |
| `store-list` | **`relay-store-list`**: account_id, LenUtf8 after, u64 limit, timestamp | `{ "holds": [ … ], "next"?, "usage": { … } }` ([§ Limits](#limits)) |
| `store-report` | unsigned: `blob_id`, `reason` | `{}`, always ([§ Read by anyone](#read-by-anyone)) |

- **`store-hold` makes or changes a hold.** When the relay needs no bytes for it, the answer's `state` is
  `complete`: the hold stands and there is nothing to send. Otherwise the hold is `pending`, and `need` lists the
  chunks still missing as ranges `[[from, to), …]`, at most 64 of them; the account puts them
  ([§ The bytes](#the-bytes-pprelay-store100)). A relay that has the blob from another holder may answer either
  ([§ Holds](#holds)).
- **A hold is taken only if it fits.** A pending hold reserves the blob's length against the account's quota and,
  for a blob the relay has not got, against the relay's own bound and its disk. So an upload that began can finish,
  and a full relay says so before a byte moves.
- **A `byte_length` that is not the blob's** (the relay has the blob at another length) is refused
  (`invalid_request`): the id binds the length. So is a length of 0.
- **`store-release`** ends the account's hold, pending or not. Releasing what is not held succeeds.
- **`store-list`**'s rows are the account's holds: `{ "blob_id", "byte_length", "until", "read", "state",
  "need_count"? }`, at most `limit` of them (500 at most), after the id `after` (`""` for the start); `next` is the
  `after` of the following page. `state` is one of:

  | `state` | Meaning |
  |---------|---------|
  | `pending` | Not all chunks are there yet; `need_count` says how many are missing |
  | `complete` | The relay has the whole blob |
  | `damaged` | The relay found chunks that no longer match the id; `need_count` says how many. Any holder puts them again ([§ Keeping the bytes true](#keeping-the-bytes-true)) |
  | `withheld` | The operator stopped serving the blob ([§ Read by anyone](#read-by-anyone)) |

### The bytes: `/pp/relay-store/1.0.0`

A protocol of Amp's Bulk class. One channel is held for one transfer. Amp delimits messages, and that is the only
framing: a message is either one UTF-8 JSON object, or raw bytes that follow the JSON message naming them. There is no
length prefix and no base64 of a blob's bytes. A chunk is a leaf of the id's tree: 1048576 bytes, or fewer for the
last.

**The open** is the channel's first message, in the relay protocol's frame ([AMP.md § Frames](AMP.md#frames)):

```json
{ "op": "put", "body": { "account_id": "…", "blob_id": "blob:…", "sign_version": 4, "audience": "…", "timestamp": 0, "signature": "…" } }
{ "op": "get", "body": { "account_id": "…", "blob_id": "blob:…", "sign_version": 4, "audience": "…", "timestamp": 0, "signature": "…" } }
{ "op": "get", "body": { "blob_id": "blob:…" } }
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

**Messages on the channel.**

- **The relay's every JSON message** is a relay protocol answer, `{ "status", "code"?, "body" }`. The objects shown
  below are the `body` of a 200 answer.
- **A refusal that names a chunk** (`bad_chunk`, `blob_damaged`) has `chunk` in its `body`. It refuses that chunk
  only, and the channel stays open.
- **A refusal that names no chunk** ends the transfer: the relay closes the channel after it.
- **The client's messages after the open are bare:** `{ "chunk", "proof" }` followed by the chunk's bytes, and
  `{ "chunk" }`. They have no `op` and no frame.
- **Answers are matched by `chunk`,** not by order: with several chunks in flight, the relay may answer them in any
  order.
- **On a get, a bytes message follows only a 200 answer.** A refused chunk is not followed by bytes.

**Putting** (`put`, by an account that holds the blob):

1. The open is answered `{ "byte_length", "chunk_count", "need" }`, or `{ "state": "complete" }` when nothing is
   missing.
2. The client sends the chunks `need` lists. A chunk is a JSON message `{ "chunk": k, "proof": [ "…", … ] }` followed
   by a message of the chunk's bytes. `proof` is the chunk's audit path, each hash in base64url without padding.
3. The relay checks the chunk against the id ([§ The blob id](#the-blob-id)), writes it at its place and syncs it to
   disk, then answers `{ "chunk": k, "need_count": m }`. What it has answered is still there after a power cut.
4. The answer that brings `m` to 0 carries `"state": "complete"`: the blob is readable from then. There is no call
   to complete an upload; the last chunk completes it.
5. A chunk that does not check is refused `bad_chunk` and dropped; the channel stays open. A chunk the relay
   already has is answered as taken, without a write.
6. The client keeps at most 4 chunks unanswered.

- **Any order, any holder, any time.** Each chunk is checked alone, so chunks arrive in any order and from any
  holder's channel. Where a relay keeps one copy, two accounts putting the same blob only send some chunks twice.
  The relay never holds a byte it has not checked, and a wrong byte costs one chunk, not the upload.
- **A pending blob is dropped** when no chunk of it has arrived from any holder for the time the relay states
  (`pending_s`), not that long after it began: a large upload that keeps moving is not cut.

**Getting** (`get`):

1. The open is answered `{ "byte_length", "chunk_count" }`. The length is the relay's word until the first chunk
   checks against the id, so a client that would not take a blob of that length stops here, before it sets any space
   aside.
2. The client asks `{ "chunk": k }`, and keeps at most 4 requests unanswered. It may ask for any chunks, in any
   order.
3. Each is answered by a JSON message `{ "chunk": k, "proof": [ "…", … ] }` followed by a message of the chunk's
   bytes. A chunk number at or past `chunk_count` is refused `bad_chunk`.
4. The client checks each chunk against the id as it arrives. A chunk that fails ends the transfer: the client
   closes the channel and uses another source.

- **Checking that a relay still has a blob is a get** of one chunk the checker picks. There is no call of its own.

**Resume.** A transfer survives a broken link, a phone in the background and an app restart. For an upload, a fresh
channel's open answers what is still needed. For a fetch, a fresh open is followed by requests for the chunks still
wanted; those the client has are already checked.

**Timeouts.** Each side waits 8 s for the next message, counted afresh from each message. A side that waits longer
closes the channel; the transfer resumes on a new one.

### Over HTTPS

A relay that serves the store over HTTPS answers the same calls under its base URL ([HTTPS.md](HTTPS.md)). The
blob id, the holds, the gates, the limits and the refusals are the ones in this file; only the carriage differs.
The signed bytes are the same, at sign version 4, and the audience is the relay's PeerId. So a call signed for one
relay is never taken by another, on either transport.

| Call | Method and path | Request | Answer |
|------|-----------------|---------|--------|
| `store-hold` | `POST /v1/store/hold` | The call's `body`, as on the relay protocol | `{ "state", "until", "read", "chunk_count", "need"? }` |
| `store-release` | `POST /v1/store/release` | The call's `body` | `{}` |
| `store-list` | `POST /v1/store/list` | The call's `body` | `{ "holds": [ … ], "next"?, "usage": { … } }` |
| `store-report` | `POST /v1/store/report` | `{ "blob_id", "reason" }`, unsigned | `{}`, always |
| put a chunk | `PUT /v1/store/blobs/{blob_id}/chunks/{k}` | The chunk's bytes, and two headers | `{ "chunk": k, "need_count": m, "state"? }` |
| get chunks | `POST /v1/store/get` | A get open's `body`, and `chunks` | `{ "byte_length", "chunk_count", "url_ttl_s", "chunks": [ … ] }` |

`{blob_id}` is the id as text (`blob:…`), and `{k}` the chunk's number in decimal. Each path checks its own
domain: `/hold` takes `relay-store-hold`, `/release` `relay-store-release`, `/list` `relay-store-list`, a put's
header `relay-store-put`, and a signed `/get` `relay-store-get`. A body signed for another call does not check.

**An open is used again.** HTTP has no channel to ride, so a put and a signed get each carry an open, and one open
serves many requests:

- **A relay does not refuse an open because it has seen it.** It takes it for as long as it takes its `timestamp`
  as any signed call's ([PROTOCOL.md § The order a relay checks a signed call](PROTOCOL.md#the-order-a-relay-checks-a-signed-call)).
- **A client signs a fresh open once the one it has is 60 seconds old.** Relays take a timestamp for longer than
  that, so a client that keeps this rule is not refused for time while its clock is right.
- An open the relay no longer takes is refused `401`, as a signed call outside its time is. The client signs a
  fresh one and tries once more.

**Putting a chunk.** An upload starts from `store-hold`'s `need`. To learn again what is missing, the account
sends the same hold again, with the same `until` and `read`: it changes nothing and answers `need`. Past 64 ranges
it puts those and asks again.

- **`X-PP-Store-Open`** is the put open's `body` (the signed object of
  [§ The bytes](#the-bytes-pprelay-store100)): its UTF-8 JSON in base64url without padding. At sign version 4 that
  is about 6 KB. A relay takes request headers of at least 8 KiB in all, as the client sends them.
- **The open's blob id must be the one in the path.** A put whose open names another blob is refused
  `invalid_request`.
- **`X-PP-Store-Proof`** is the chunk's audit path: each hash in base64url without padding, joined by `.`. It is
  empty, or left out, for a blob of one chunk.
- **The request's body** is the chunk's bytes and nothing else, as `application/octet-stream`.
- **One open serves any chunk of its blob.** An open does not name a chunk, and need not: the relay takes only
  bytes that check against the id, and a chunk it already has is answered as taken, without a write. So a repeated
  request changes nothing.
- **The relay takes a put only from an account that holds the blob** and may add
  ([§ Gates](#gates)). It checks the chunk against the id, writes it so that it survives a power cut, and then
  answers `{ "chunk": k, "need_count": m }`. The answer that brings `m` to 0 carries `"state": "complete"`.
- A chunk that does not check is refused `bad_chunk`, with `need_count`. Nothing else is affected.
- The client keeps at most 4 puts unanswered.

**Getting chunks.** The request is a get open's `body`, signed or unsigned, with one more member: `chunks`, the
numbers of 0 to 16 chunks. A signed open's signature covers what it covers on Amp; `chunks` is not signed, and one
open serves any number of requests for its blob.

- **The answer** gives `byte_length` and `chunk_count`, and for each chunk asked
  `{ "chunk": k, "proof": [ "…", … ], "url": "https://…" }`. A chunk the relay has lost is listed as
  `{ "chunk": k, "code": "blob_damaged" }`, with no `url`; the others are served. A chunk number at or past
  `chunk_count` refuses the whole request, `bad_chunk`.
- **`url` is where the chunk's bytes are read:** a plain `GET` answers exactly that chunk. `url_ttl_s` is at least
  60 and at most 300. A read may begin for at least that many seconds from the answer, and a read begun in that
  time is served to its end. A relay may keep a URL good for longer, or for as long as it keeps the bytes; a reader
  does not count on it. The URL's host is the relay's choice and may differ from the relay's own.
- **The reader does not trust the URL.** It takes only `https`, and no URL that carries a user name or a
  password. The host of the relay's base URL it reads as it reads the relay. Any other host it reads only at a
  public address: it checks the address it connects to, not the name, so a name that has other addresses too is
  read only at its public ones. It connects to that host itself, never through a proxy it was set to use, or the
  address checked would be the proxy's. An IPv4 address written inside an IPv6 one (`::ffff:a.b.c.d`,
  `64:ff9b::/96`, `2002::/16`) is judged as the IPv4 address. It sends nothing that names it: no credentials, no cookies, and none of the app's
  own headers, the relay protocol's client header included. It follows no redirect. It reads no more than the
  chunk's length, which it knows from `byte_length` and `k`. It checks the bytes against the id with `proof`.
- **A URL whose time has passed is asked for again, once;** it says nothing against the relay. A reader asks
  only for chunks it will begin to read within `url_ttl_s`. It counts that time on its own clock from when the
  answer arrived, so a refusal in the last 5 seconds of it is read as the time having passed. A refusal is any
  answer but `200`, whatever it carries and however long it is; the reader need not read its body. A chunk whose
  URL runs out of time a second time ends the fetch from this relay.
- **A URL at fault is dropped, and the reader uses another source:** one the reader does not take, one that is
  refused earlier than that, one that answers `200` with more than the chunk's length, and one whose bytes do
  not check. It is not asked for again: the fault is the URL's, and the same relay would give the like again.
- **A relay that counts reads counts one when it gives the URL** ([§ Gates](#gates)), so a chunk asked for twice
  counts twice. A URL already given stays good at least until its time ends, even if the blob is withheld or its
  last hold ends meanwhile. How much longer is the relay's own matter.
- **A URL is as good as the bytes to whoever has it.** A reader keeps it to itself and for this read. An app never
  sends a URL on or keeps one in what it signs: a reference names content, not a place.
- **An empty `chunks` asks only for the length:** the answer has `byte_length`, `chunk_count` and `url_ttl_s`, and
  counts no read. As on Amp, the length is the relay's word until the first chunk checks, so a reader that would
  not take a blob of that length stops here.
- Checking that a relay still has a blob is a get of one chunk the checker picks, read and checked.
- The reader keeps at most 4 chunk reads unanswered.

**Resume** needs no channel. For an upload, the same `store-hold` again says which chunks are still needed
(`store-list` says only how many). For a fetch, the reader asks for the chunks it still wants.

**Whether a relay serves it.** A relay that does not serve the store over HTTPS answers these paths `404` with no
store code. An app then uses that relay's Amp binding, if it has one, or another source. A relay that does serve it
says what it offers in `store-list`'s `usage` ([§ Limits](#limits)).

**Refusals** are the HTTP status with `{ "error", "code" }`, as for every call over HTTPS. What a refusal's `body`
carries on Amp (`retry_at`, `usage`, `reason`, `need_count`, `chunk`) stands beside those two, in the same object:

```json
{ "error": "…", "code": "read_limit", "retry_at": 0 }
```

A relay that bounds how often an account calls answers `rate_limited`
([PROTOCOL.md § Refusals](PROTOCOL.md#refusals)), with `retry_at` when it can say.

## Gates

An account's **standing** at a relay is one of three:

| Standing | When | It may |
|----------|------|--------|
| **active** | Registered and, on a relay with a price, with paid time or admission ([PAYMENT.md](PAYMENT.md)). The provider's own account pays nothing | Hold, change a hold, put, get, release, list |
| **in grace** | It was active and stopped: its paid time ended, its receipts lapsed, or the owner removed it. For the relay's grace period (`grace_s`) from then | Get, release and list; shorten a hold. It adds nothing: a new hold, a later `until`, a wider read rule or a `put` is refused `read_only` |
| **gone** | Never registered; or the grace period ended; or removed with "delete now"; or registered under an admission whose payment never became final | Nothing an account may. It can still read what anyone may read |

- **Reading as an account** (signed `get`) needs standing, active or in grace, signed by any of the account's
  devices. It need not hold the blob: an id is given to those meant to read. The relay checks in this order: the
  signature; the standing (`not_registered`); the link ([§ Only on a direct link](#only-on-a-direct-link)); then the
  blob.
- **One answer for a blob that cannot be had:** an id the relay does not have, a blob still pending, one released or
  expired, and a blob only accounts may read asked for by the unsigned open are all `blob_not_found`. Nobody can
  probe for blobs that are not public. A reader often asks without knowing whether a blob is there, so this is an
  ordinary answer.
- **A relay may bound what an account reads in a day,** and what strangers read. `usage` says the account's bound,
  `0` for none. Past a bound a read is refused `read_limit` with `retry_at`, and a client takes that answer from
  any relay. This is what keeps a looping client off a home uplink; nothing counts fetches of one blob, so a group
  of any size can fetch.

## When it ends

- **A hold ends** at the first of: its `until`; its release; the end of its account's grace period, or a "delete
  now"; for a pending hold, the time without a chunk.
- **Standing ends** (paid time ended, receipts lapsed, or the owner removed the account): the grace period starts.
  The account's pending holds end at once. Its other holds go on as they were, each to its own `until`, and the
  account can read, list and release ([§ Gates](#gates)). At the grace period's end its holds end. An account that
  is active again within it loses nothing.
- **No grace for a payment that never became final.** An account admitted on a payment the ledger then dropped paid
  nothing; its holds end with the admission.
- **"Delete now"** is for abuse, as for mail: the owner's revoke with `delete_mail` 1
  ([NODE_RELAY_RECORDS.md § Revoke](NODE_RELAY_RECORDS.md#revoke)) ends the account's holds at once as it deletes
  its mail. With `delete_mail` 0 the account has its grace period.
- **A provider that stops** says when, in a signed notice the relay serves beside its offers
  ([NODE_RELAY_RECORDS.md § The end notice](NODE_RELAY_RECORDS.md#the-end-notice)), at least a grace period ahead.
  An app that sees it tells its person, and moves what it holds there. The relay cuts nothing before that time.
- **A relay lost without notice** loses what only it held. No call can undo that. An app that wants a blob safe
  holds it at more than one provider, and from time to time asks each for one chunk it picks; a relay that cannot
  give it no longer has the blob, and the app puts it there again from another.
- **A hold with no end** means the relay keeps the blob while the holder's time with it is paid. It is not a promise
  that a node lasts.

## Limits

Each relay sets its own. It reports them to anyone in `offers`' answer, so a person sees them before joining
([NODE_RELAY_RECORDS.md § What the relay says of itself](NODE_RELAY_RECORDS.md#what-the-relay-says-of-itself)), and
to its accounts, beside their own use, in `store-list`'s `usage`:

| `usage` field | Meaning |
|---------------|---------|
| `bytes_held`, `quota_bytes`, `holds` | What this account's holds count, pending ones included; how much they may; how many there are. One quota for every hold |
| `max_blob_bytes` | The largest blob |
| `max_hold_s` | The longest a hold may last from now; `0` for no limit, and only then may a hold have no end |
| `max_pending`, `pending_s` | Pending holds one account may have, and how long a pending blob may go without a chunk |
| `read_bytes_per_day`, `read_bytes_today` | What this account may read in a day (UTC), and has; `0` for no limit |
| `grace_s` | The relay's grace period, the same number as `limits.grace_s` in `offers`' answer |
| `standing`, `grace_until` | `active` or `grace`, and when the grace period ends |
| `anyone_allowed` | Whether this account may choose `anyone` ([§ Read by anyone](#read-by-anyone)) |
| `ends_at` | When the relay stops, when its provider has said so |
| `serving`, `why_not` | Whether the relay would move bytes on the link this call arrived on; when not: `relayed`, `full` or `off` |
| `reach`, `reach_checked_at` | How the relay can be reached from outside (`direct`, `punch_only` or `unknown`), and when it last checked, in Unix milliseconds |

- **`serving`** is about the asker's link; **`reach`** is about the relay, for every reader. A holder reads both:
  `serving` for "can I put on this link", `reach` for "can the readers get it here".
- **`direct`**: a public node verified, at `reach_checked_at`, that the relay answers on a public address or on a
  router mapping. A reader whose network lets UDP out can dial it. **`punch_only`**: the relay is reached through
  other nodes, and a reader gets a blob only on a punched link, which some networks never allow. **`unknown`**: not
  checked yet, or not reachable; it reads as `punch_only`.
- **`reach` is a hint.** It says nothing about a reader's own network, and a router can drop a mapping between two
  checks (a relay checks about every half hour). The link a transfer is opened on decides.

A relay may also bound all it keeps together, and keep a reserve of free disk that blobs never use, so that a
full store stops neither the mailbox nor the node. Those two, and the bounds on strangers, are the operator's and
are not reported.

- **`bytes_held` is the relay's count,** and may be rough. What a client counts on: a hold the relay took is not
  refused for quota while its upload goes on ([§ The calls](#the-calls)).

## Keeping the bytes true

A reader's own check of every chunk is what it counts on. This is what a relay does so that the check passes:

- **Checked in, checked out.** A relay checks every chunk it takes against the id. One that carries the bytes
  itself checks every chunk it serves too.
- **Read back.** A relay may read all it keeps against the ids from time to time, without being asked.
- **Damage is told, and any holder repairs it.** A chunk a relay finds no longer matches is marked missing. The
  blob's holders see `damaged` with `need_count`; a get of that chunk is refused `blob_damaged`, so the reader goes
  to another source, and the other chunks are still served. Any holder puts the missing chunks again as it would for
  a pending blob, and the blob is `complete` when the last one lands. Where a relay keeps each holder's bytes
  apart, a holder sees and repairs its own.

## Only on a direct link

A blob's bytes move only on a link that is direct or punched, never on one relayed through another node, whichever
end's network made it so. A relayed hop is another operator's bandwidth, which nothing counts.

- **The client** checks the kind of the link it would use when it opens a transfer. On a relayed link it does not
  open one.
- **The relay** checks the link `put` and `get` arrive on, and `store-hold` when its answer would be `pending`. On
  a relayed link they are refused `store_unavailable` with reason `relayed`, and `usage.serving` describes the
  asker's link. The other calls move no bytes and are taken on any link, and so is a `store-hold` on a blob the
  relay already has.
- A link can become direct after it was relayed. A call refused as `relayed` may be tried once more on a new link;
  after that the app uses another source.
- **Over HTTPS every link counts as direct.** `usage.serving` is true, `usage.reach` is `direct`, and nothing is
  refused as `relayed`.

## Read by anyone

Designed here so that the model is whole. An operator switches it on; by default nobody may publish.

- **A hold may say `anyone`** only when the relay lets its account: `anyone_allowed`. An operator's choice has three
  positions: nobody (the default), the relay's owner, or its accounts. Otherwise the hold is refused `not_offered`.
- **A blob anyone may read** is fetched by the unsigned open, with no account. The relay learns nothing of the
  reader but its link. What strangers read is bounded, per peer and all together (`read_limit`).
- **The operator answers for what its relay shows the world.** Anyone may report such a blob (`store-report`,
  bounded per peer; the answer is always `{}`, and a report of a blob that is not public reaches nobody; a relay
  where nobody may publish answers `{}` too, and need do nothing with it). The
  operator may **withhold** a reported blob: reads and new holds of it are refused `blob_withheld`, and its holders
  see `withheld` in `store-list`. The answer stays `blob_withheld` even after the operator deletes the bytes, so a
  holder knows it was the operator and not an expiry.
- **Withholding is for blobs anyone may read.** A relay does not look into the rest, and cannot: removing an
  account is what an operator has against abuse there.
- A blob that only accounts may read is never served to the unsigned open: it reads as `blob_not_found`.

## Refusals

The store answers with the relay protocol's own refusals
([PROTOCOL.md § Refusals](PROTOCOL.md#refusals): `not_registered`, `invalid_request`, `relay_upgrade_required` for
an id whose scheme the relay does not know, …) and with these, all new:

| Code | Status | Meaning; what the client does |
|------|--------|-------------------------------|
| **`store_unavailable`** | 503 | The relay cannot take or serve bytes now. `body.reason` says why: `relayed` (this link runs through another node), `full` (past the relay's bound, or too little disk above its reserve), `disk` (a write failed; that put ends), `off` (the store is switched off). The app uses another source at once; only `relayed` is worth one more try on a new link |
| **`blob_not_found`** | 404 | The relay has no such blob for this asker ([§ Gates](#gates)) |
| **`blob_too_large`** | 413 | (`store-hold`) Past `max_blob_bytes` |
| **`quota_exceeded`** | 413 | (`store-hold`) Past the account's quota. `body.usage` |
| **`pending_limit`** | 429 | (`store-hold`) Too many pending holds: finish or release one |
| **`read_only`** | 403 | The account is in its grace period and tried to add ([§ Gates](#gates)) |
| **`not_offered`** | 403 | (`store-hold`) An `until` later than `max_hold_s` allows, no end where a limit is set, or `anyone` where `anyone_allowed` is false. `usage` says what is offered |
| **`bad_chunk`** | 400 | A chunk that does not check against the id, or a chunk number past the end. On a put, `body.need_count`; the channel stays open |
| **`blob_damaged`** | 409 | (`get`) The relay lost this chunk; the others are served. The reader takes it from another source |
| **`read_limit`** | 429 | The reader is past what the relay lets it read for now. `body.retry_at` |
| **`blob_withheld`** | 451 | The operator does not serve this blob |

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

In [`node_relay_vectors.json`](../../vectors/node_relay_vectors.json): `store`, `end_notices` and
`device_features`, and the new rows of `offers.offer_set`. pp-cpp-core writes them (its
`PP_WRITE_NODE_RELAY_VECTORS` test):

- **The blob id** of 0 bytes, 1 byte, exactly 1 MiB, 1 MiB and 1 byte, 3 MiB and 5 MiB. A vector blob's bytes
  are given by a rule, not written out: byte `k` is `k mod 251`, so no chunk repeats another. The file carries each
  blob's `byte_length`, its leaf hashes, its root and its id.
- **A chunk's proof** for each index of the 5 MiB blob: the index, the path and the leaf.
- **Proofs refused:** a chunk of the wrong size, an index past the end, one changed hash in the path, a path of
  another length, an id with a scheme byte that is not known.
- **The signed bytes** of `relay-store-hold`, `relay-store-release`, `relay-store-list`, `relay-store-put` and
  `relay-store-get`, and of the end notice (`relay-end`). The HTTPS binding signs the same bytes, so these cases
  cover it.
- **A put's two headers over HTTPS** (`store.put_headers`): for a chunk in the middle and the last chunk of the
  5 MiB blob, and for the 1-byte blob, the path, the signed put open, `X-PP-Store-Open` made from it and
  `X-PP-Store-Proof`, which is empty for a blob of one chunk. The open's signature differs each time it is signed,
  so a reader checks these rows by reading them: the header decodes to the open, the open verifies as a
  `relay-store-put`, and the proof is the chunk's path.
- A card with a `device_features` entry, one whose count does not match the card's devices, and the features each
  gives the account.
- For `offer-set`: an offer whose limits pass the relay's, with the refusal and its `body.limits`; a priced offer
  whose `pay_to` account does not exist; the same offer when no ledger node answers.
