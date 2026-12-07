# Live data

**Status:** Proposed, waiting for Hongwei; nothing here is built yet.  
**Owner:** Hongwei + agents  
**Home:** here, as a program that spans repositories: pp-cpp-amp (the channel class), pp-cpp-mesh (the media relay
library: the channel kind and repair), pp-node (the relay as run: hosting the repair window, its budget in the node's
configuration, its metrics), pp-cpp-comms (the live session's data path), and the media-channel contract that pp-dude
holds today.

## One-line goal

Let a live session carry small application data beside its audio and video, delivered nearly as fast as media and
nearly as surely as control, without ever stalling either.

## Files

| File | What's in it |
|---|---|
| [DESIGN.md](DESIGN.md) | The gap between today's two lanes, the cases that need the middle, the bounded-reliable class, relay repair, the session API |
| [DECISIONS.md](DECISIONS.md) | LD001–LD005, all proposed |
