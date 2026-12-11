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

JSON frames, each with `"v": 1` and `"op"`; replies carry `"ok"` (and `"error"` when false). Codecs: pp-cpp-mesh
`l4/media_relay/`.

| `op` | Direction | Fields |
|------|-----------|--------|
| `quote` | client → relay | `call_id`, `participants`, `want_up_bps`, `want_down_bps`, `video_levels` (levels the publisher can produce), `video_parallel`, `data` (true: this participant uses data channels), `publishers` (true: tell this participant who publishes in its session) |
| `quote` reply | relay → client | `quote_id`, `A_up`, `A_down`, `B_up`, `B_down`, `mode`, `rate`, `ceiling_bytes`, `ceiling_amount`, `video_levels` (the levels the relay will carry), `data` (true: it carries this participant's data channels), `publishers` (true: this relay announces publishers to this participant) |
| `accept` | client → relay / reply | `quote_id` / `session_token`, `quote_id` |
| `attach` | client → relay | `session_token`, `call_id`, `auth` |
| `subscribe`, `unsubscribe`, `detach` | client → relay | `stream_id`, `channel_id` |
| `repair` | client → relay, relay → publisher | `stream_id`, `channel_id`, `seqs` (Data frames above) |
| `publishers` | relay → client | `joined` (stream ids), `left` (stream ids), `all` (true: the full set, replacing what the client held) |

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
