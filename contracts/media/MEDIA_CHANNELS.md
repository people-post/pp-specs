# Media channels

**Status:** Accepted (Hongwei, 2026-12-11). The data track (pp-specs traffic-classes TC009) is built in pp-cpp-mesh-
types v2.1.0 and pp-cpp-mesh v13.2.0.

What the channel byte of a [media frame](MEDIA_FRAMES.md) means, on every path (`channel_id`, `u16` in code, one byte
on the wire). Relays forward and filter on it; they never look inside the payload.

## Layout

One byte: **high nibble = track kind, low nibble = level** (for data: the channel).

| Kind | Value | Low nibble |
|------|-------|------------|
| Audio | `0` | always `0` → channel `0x00` |
| Video | `1` | the level, `1`–`15` → channels `0x11`–`0x1F` |
| Data | `2` | the application's data channel, `0`–`15` → channels `0x20`–`0x2F` |

Other kinds are reserved. On the relay's `u16` field the high byte is `0`. (Code: pp-cpp-mesh-types
`mesh/types/MediaChannel.h`.)

## Video levels

A level is an **opaque ordered integer**: higher = more bits. Only the order is shared — what a level means (size,
frame rate, bitrate) is the sending client's choice. In practice at most two levels are used; `1` is the default single
level (calls send only level `1`).

Guidance for clients (not a contract): level `1` ≈ 360p / ~400 kbps, level `2` ≈ 720p / ~1.2 Mbps.

A publisher offers the levels it can produce in the media relay's quote; the relay answers with the levels it will
carry and drops, at ingest, any other channel from that participant (video of another level, a data channel it did not
agree to carry, or a reserved kind).

## Data channels

The data track carries an application's small messages that must arrive within a bound — chat and reactions in a
call, captions, a whiteboard's strokes, remote input, shared state. Each data channel is a stream of messages, each
with a **lifetime** the sender chose; they are **bounded-reliable**: a lost message is asked for again until its
lifetime passes, then reported lost ([MEDIA_FRAMES § Data frames](MEDIA_FRAMES.md#data-frames)). What a channel
number means is the application's.

## Channel type (relay QoS)

Senders set the frame's `channel_type` from the kind: audio and data → `Forward` (`0`), video → `LatestLossy` (`1`).
It says only what a relay does with the frame: `Forward` — forwarded as it came; `LatestLossy` — a non-keyframe older
than one the subscriber already has is dropped. Other values are refused. Audio and video are never resent, on any
path; a data frame is resent byte for byte when its receiver asks (MEDIA_FRAMES § Data frames).

**Classes** (pp-specs traffic-classes TC001): audio goes as `Audio`, video as `LiveVideo`, data as `Interactive` (tier
1 with audio, its own queue so a burst of messages never crowds audio out).

**The audio rule** (pp-cpp-comms V065). Call audio keeps a delay budget: about 300 ms mouth to ear, never more than
400 ms. Inside it audio comes first, and a loss is recovered where it can be (Opus in-band FEC, the jitter buffer
waiting for a late packet). Past it a frame is concealed, never waited for. Where audio and video wait in one queue,
video is shed first and audio drops only its own frames. The receiver's jitter buffer holds at most 400 ms; its
adaptive target runs 60–300 ms.
