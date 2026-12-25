# Media frames

**Status:** Accepted (Hongwei, 2026-12-11). The data frames and repairs (pp-specs traffic-classes TC009) are built in
pp-cpp-mesh v13.2.0 and pp-cpp-comms v0.12.0.

One frame for every path a live session's tracks take: through a media relay's fan-out, straight to a 1:1 peer, and
from a broadcaster to its viewers (pp-cpp-mesh `mesh/l4/shared/MediaFrame.h`; frame v4 since pp-cpp-mesh v8.0.0).

## The frame (v4)

Big endian:

| Bytes | Field |
|-------|-------|
| 1 | version `4` (high nibble), `channel_type` << 2 ([MEDIA_CHANNELS § Channel type](MEDIA_CHANNELS.md#channel-type-relay-qos); values `2` and `3` refused), `mark` (bit 0: a keyframe) |
| 1 | `channel` ([MEDIA_CHANNELS](MEDIA_CHANNELS.md)) |
| 4 | `stream_id`: the sender's (`0` on a 1:1 call) |
| 4 | `seq`: per sender instance and channel, from 1, only increasing — order, losses and duplicates, never a clock |
| 4 | `capture_ts`: ms since the sender's `instance` started, of the frame's first sample (data: when the message was sent), wrapping at 2^32 |
| 8 | `instance`: random and nonzero, drawn where the sender's counters start |
| 1 | `ext_len`: bytes of extensions that follow, 0–64 |
| ext_len | extensions, each `type` (1) · `len` (1) · `value` (`len`) |
| n + 16 | the payload sealed with the media key (XChaCha20-Poly1305), then its tag |

The header — the 22 B core, `ext_len` and the extensions — is in the clear, so a hop routes without the key, and it is
the seal's associated data together with a context: `call-media-sfu|<call_id>` through a hop, `call-media|<call_id>`
on a 1:1 call, `broadcast-media|<program_id>|<join_handle>` for a broadcast. The 24 B nonce is derived, never sent:
`channel` (1), `stream_id` (4), `instance` (8), `seq` (4), the key epoch (4), three zero bytes. A sender refuses to seal
a `seq` that did not move forward on its channel under one instance and epoch, so a bug drops a frame instead of
repeating a nonce — a data frame's resend is the frame it sealed, byte for byte, never sealed again.

**Extensions:** a receiver skips a type it does not know; a type with the high bit (`0x80`) is must-understand (a
receiver that does not know it drops the frame). A hop forwards every frame whole. `ext_len` over 64, an extension
running past the block, type `0` or bytes left over: malformed, dropped by hops too. Registry: no type is defined yet.

The version changes only when the core, the seal or the nonce changes meaning.

## Data frames

A data channel's frame ([MEDIA_CHANNELS § Data channels](MEDIA_CHANNELS.md#data-channels)):

- `channel` `0x20 | n`, `channel_type` `Forward`, `mark` `0`.
- `seq` counts the channel's **messages**: one more for each, so a gap is a loss (and a frame whose `seq` the receiver
  already has is a duplicate).
- The sealed payload is `lifetime_ms` (u16, 1–60000) then the message (at most **4096 B**). The lifetime is the
  sender's promise: it keeps the frame for resend that long after sending it. Only the ends read it; a hop does not.

**The receiver** hands each new message to the application as it comes, with its `seq` — it never holds one for
another (order, where it matters, is the application's). It notices a gap when a later `seq` comes, asks for it (a
repair request), and asks again while it is missing; once the lifetime has passed since it noticed the gap, it stops
and reports the message lost. A new receiver starts from the first `seq` it gets.

**The sender** keeps each sealed frame for its lifetime (within a byte budget of its own), resends it when asked, and
resends its last frame once when nothing follows it soon (a lost last message has no later one to reveal it).

**Repair requests:**

| Path | Request | Answer |
|------|---------|--------|
| Direct (a 1:1 pair) | the live session's pair control (reliable): `{"type":"repair","channel":…,"seqs":[…]}` | the sender resends the frames it still holds |
| Through a media relay | the relay control channel: `{"v":1,"op":"repair","stream_id":…,"channel_id":…,"seqs":[…]}` | the relay resends, on the asker's data lane, the frames it still holds; the rest it asks of the publisher with the same op on the publisher's control channel, and the publisher resends them |

`seqs` holds at most 64 numbers. No acknowledgement flows when nothing is lost. A peer or relay that does not know the
type or op ignores it, and the receiver gives the message up at its lifetime.

**The media relay** keeps the recent data frames of each stream it carries, by stream, channel and `seq`, within an
age and a byte budget per seat that its operator sets, still sealed. Every frame that comes from the publisher goes to every subscriber, as
any frame (a resend it asked for, the sender's last frame sent again): a receiver drops a `seq` it already has. It
counts repairs answered, asked of the publisher, and missed.

## The media relay's control (`/pp-mesh/datagram-relay/1.0.0`)

JSON frames, each with `"v"` and `"op"`; replies carry `"ok"`, and when false a `"code"` (below) and `"error"`, a line
of text for a log, never read by code. Codecs: pp-cpp-mesh `l4/media_relay/`.

**Control v2 is accepted (Hongwei, 2026-12-24) and being built.** Until releases of pp-cpp-mesh (the relay) and
pp-cpp-comms (the client) implement it, relays and clients speak v1 only.

`"v"` is `2`. A relay answers a message whose `"v"` is newer than it reads with `bad_version` and
`supported_versions`, the list it reads. A relay that reads `2` reads `1` too
([§ Older seats](#older-seats-control-v1)). The table gives the v2 fields; where v1 differs, the row says so.

| `op` | Direction | Fields |
|------|-----------|--------|
| `quote` | client → relay | `name` ([§ Seats and keys](#seats-and-keys-control-v2); v1: `call_id` in its place), `participants`, `want_up_bps`, `want_down_bps`, `video_levels` (levels the publisher can produce), `video_parallel`, `data` (true: this participant uses data channels), `publishers` (true: tell this participant who publishes in its session) |
| `quote` reply | relay → client | `quote_id`, `A_up`, `A_down`, `B_up`, `B_down`, `mode`, `rate`, `ceiling_bytes`, `ceiling_amount`, `video_levels` (the levels the relay will carry), `data` (true: it carries this participant's data channels), `publishers` (true: this relay announces publishers to this participant) |
| `accept` | client → relay / reply | `quote_id` / `session_token`, `quote_id` |
| `attach` | client → relay | `session_token`, `name`, `seat_key` (v1: `session_token`, `call_id`, `auth`) |
| `key` | client → relay, on the channel its seat is on | `seat_key`: this seat's next key (v2 only) |
| `subscribe`, `unsubscribe`, `detach` | client → relay | `stream_id`, `channel_id` |
| `repair` | client → relay, relay → publisher | `stream_id`, `channel_id`, `seqs` (Data frames above) |
| `publishers` | relay → client | `joined` (stream ids), `left` (stream ids), `all` (true: the full set, replacing what the client held) |

| `code` | When |
|--------|------|
| `busy` | The relay, or the session's name, has no room |
| `key_full` | `attach`: the seat's key already seats as many peers as the relay takes ([§ Seats and keys](#seats-and-keys-control-v2)) |
| `refused` | The relay does not serve this peer, or does not take this request (a v1 `attach` where older seats are not admitted) |
| `not_ready` | The relay is not serving yet |
| `auth_failed` | The `session_token` is not one the relay gave this peer |
| `unknown_quote` | `accept` names no quote the relay holds |
| `bad_request` | A field is missing or does not read |
| `bad_version` | `"v"` is newer than the relay reads; the reply carries `supported_versions` |

A client acts on `code` only. A reply with no code, or one the client does not know, is a plain failure.

`quote`, `accept` and `attach` are read on any channel. Every other op needs the channel's seat: on a channel with
none the relay answers `bad_request` and closes the channel. `bad_version` on a channel with a seat leaves the seat as
it is; on a channel with none the relay closes the channel after the reply.

Data is priced by bitrate like any track (no fee of its own). A relay that does not answer `data: true` drops a
participant's data frames at ingest (`not_carried`).

**Publishers.** A relay that answered `publishers: true` tells that participant which streams the others in its session
publish. A stream joins when the relay forwards the first frame of a new `stream_id` from a participant, and leaves when
that participant leaves the session (detach, its channel lost, replaced), unless another participant still publishes
that id. Right after the `attach` reply the relay sends one `publishers` with `all: true`, the current set, which replaces
what the client held; after that only changes. A participant is not told its own streams. The relay announces at most 64
streams per participant; a further stream is not announced (joined or left), and its frames are forwarded as any other
to participants subscribed to it. Announcing never changes forwarding. A participant that did not offer `publishers`
gets no such frame; a relay that does not answer `publishers: true` sends none, and a client must not wait for one. A
client forgets the set when its session ends; the next attach's full set starts afresh. The frame that announced a
stream was forwarded to nobody (nobody had subscribed yet); a subscriber recovers a data channel's first frames with
`repair`.

**Frames** travel only on the participant's **data lane** (`/pp-mesh/media-relay-data/1.0.0`, best effort, on the
same link as the control channel, direct or nested through a circuit relay); media on the control channel is dropped.

## Seats and keys (control v2)

A seat is one participant's place in a session on one relay. With v2 a seat proves a session key bound to that relay:
the relay learns neither the session's id nor any media key, and, where it admits no older seats, it forwards
between two seats only while both hold the same key.

### Derivations

HKDF is HKDF-SHA256 (RFC 5869). Every string is its bytes as written, with no terminator. `lp(x)` is the length of
`x` as an unsigned 16-bit big-endian number, then `x`.

```
name      = HKDF(salt = "pp-mesh media-relay name v2", ikm = session_id,   info = lp(peer))          → 16 bytes
seat_key  = HKDF(salt = "pp-mesh media-relay key v2",  ikm = epoch_secret, info = lp(peer) || name)  → 32 bytes
key_id    = SHA-256("pp-mesh media-relay key id v2" || seat_key), its first 16 bytes
```

| Input | What |
|-------|------|
| `peer` | The relay's PeerId in its text form (base58btc, ASCII): the identity the link to the relay is authenticated to |
| `session_id` | The session's id as its product gives it to the mesh, in UTF-8 (a call's `call:<uuid>`, a show's join handle) |
| `epoch_secret` | 32 bytes from the live session, one per key epoch (below) |

On the wire `name` and `seat_key` are base64url without padding. A relay keeps a seat's `key_id`s and never a
`seat_key`. A `seat_key` is sent only to the relay it was made for.

**The epoch secret** comes from the live session's media key of that epoch, so the mesh never holds a media key:

```
epoch_secret = HKDF(salt = "pp-live relay seat secret v1", ikm = media_key (32 bytes), info = label) → 32 bytes
```

| Product | `label` |
|---------|---------|
| Calls | `call_relay_seat` |
| Shows | `broadcast_relay_seat` |

Another product states its label in its own contract. A label is bytes every version of a product must agree on, and
never changes.

### A session

All seats under one `name` on a relay are one session; it counts once against the relay's sessions, however many keys
its seats hold. Whether the relay admits older seats (its setting `legacy_attach`) is read when a name's first seat
attaches, and the session keeps that answer until it is empty.

- **Admitting older seats:** v1 and v2 seats share the session, and every seat is forwarded to every other, as with
  v1. The relay records the keys v2 seats send and answers `key` with `ok`.
- **Not admitting them:** a v1 `attach` is refused (`refused`), and the rules below hold. A v1 `quote` is refused
  the same way when its session does not admit older seats, or when the name has no session and the setting is off;
  the `attach` still decides, since a session can open or empty between the two.

### Keys and links

- **A seat's keys.** A seat's current key is the one it attached with, then the one its last `key` gave. A key is
  **live** for a seat while it is the seat's current key, and for the grace `G` after the seat moved past it. `G` is
  30 seconds; it is part of this contract, not a relay setting. A relay keeps at most 4 live keys per seat, dropping
  the oldest.
- **Links.** Two seats in a session are linked while some key is live for both. A link is between those two seats
  only, never through a third.
- **What follows links.** A relay forwards a seat's frames only to seats linked to it. `publishers` tells a seat only
  of streams published by seats linked to it, with `joined` and `left` as links come and go. A `repair` is answered
  only with frames of a publisher linked to the asker, and asked only of such a publisher. A seat's subscriptions are
  kept while it is unlinked from a publisher, and take effect again when the link returns.
- **`key`.** A seated participant sends its next `seat_key`. Only that seat's keys change: the new key becomes
  current, and the one before stays live for `G`.
  - Keys only go forward. A `key` naming a key the seat already moved past changes nothing and is answered `ok`; a
    relay remembers the keys a seat moved past for the seat's life (at least the last 64).
  - A `key` naming the current key changes nothing and is answered `ok`, so a client may send it again.
  - A `key` is never refused for room.
  - A client sends `key` only when its session's newest key epoch advances. One whose `key` got no `ok` sends it again
    well within `G`, then attaches afresh.
- **Room.** `P` is the relay's participants bound, 32.
  - A key that is current for seats of `P` different peers takes no further peer: `attach` answers `key_full`. The
    client attaches again at the same relay with a newer key as soon as it holds one, waits about 10 seconds for one,
    and only then reports the attach as failed.
  - A name holds at most `4 × P` seats, and at most `P` where its session admits older seats, as a v1 session did
    (every seat there is forwarded to every other); past that `attach` answers `busy`.
  - A peer holds at most 2 seats under a name. A third `attach` from that peer replaces its oldest seat.
  - A relay's own host, seated on its own relay, is never refused for room.

A session with one key for its whole life (a show) has every seat linked to every other, always.

### Older seats (control v1)

A v1 frame carries `"v": 1`; `quote` and `attach` carry `call_id` where v2 carries `name`, `attach` carries `auth`,
and there is no `key`. A relay that reads only v1 answers a v2 message with `bad_version` and `supported_versions`
`[1]`. A client then uses v1 on a fresh channel, and only where its product allows it for that session; otherwise the
attach fails.

A relay admits v1 seats while its `legacy_attach` setting is on. The setting is on by default until the oldest app
still served reads v2, and off by default from then; an operator may turn it off earlier.

### Vector cases

In [`media_relay_seat_vectors.json`](../../vectors/media_relay_seat_vectors.json), written by pp-cpp-comms, the client:

- **`epoch_secrets`:** a media key's epoch secret under each label: two keys of a call, and a show with the first of
  them (the label alone sets the two apart).
- **`names`:** a session's `name` at a relay: one session at two relays, two sessions at one, and an id beyond ASCII.
- **`seat_keys`:** a seat's `seat_key`: two epochs at one relay, one epoch at two, and a show's.

In [`media_relay_key_id_vectors.json`](../../vectors/media_relay_key_id_vectors.json), written by pp-cpp-mesh, the
relay:

- **`key_ids`:** the `key_id` a relay keeps for each `seat_key` of `seat_keys` above, row for row.
