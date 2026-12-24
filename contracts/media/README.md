# Media contracts

What every path a live session's tracks take agrees on: the channel byte (which track, which level), the media frame
(its clear header, its seal), and the data track's frames and repairs. Implemented by pp-cpp-mesh-types (the channel
byte), pp-cpp-mesh (the frame, the media relay and its control), pp-cpp-comms (the live session's tracks) and the apps
that build on them.

| Contract | What |
|----------|------|
| [MEDIA_CHANNELS](MEDIA_CHANNELS.md) | The channel byte: track kind and level; the channel type a relay acts on; video levels; the data track's channels |
| [MEDIA_FRAMES](MEDIA_FRAMES.md) | The media frame (v4): clear header, extensions, seal; the data track's frames and repair requests; the media relay's control, with a seat's relay-bound key (control v2) |

Moved here from pp-dude's `docs/contracts/` (MEDIA_CHANNELS, and WIRE_SCHEMAS § Media frames) when the data track was
added (pp-specs traffic-classes TC009, 2026-12-10), so the libraries that implement them can cite them.
