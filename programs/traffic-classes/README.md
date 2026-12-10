# Traffic classes

**Status:** Design. The classes, per-request priority and the device-wide scheduler are accepted; the mechanisms are
proposed ([CURRENT_STATE.md](CURRENT_STATE.md)). Nothing is built yet.  
**Owner:** Hongwei + agents  
**Home:** here, as a program that spans repositories: pp-cpp-amp (delivery, scheduling, the wire), pp-cpp-mesh (relays,
circuits, the media relay), pp-cpp-comms (what asks for which class: delivery, messaging, content, live sessions),
pp-node (relays' budgets and metrics) and the apps.  
**Takes over:** the live-data proposal (LD001–LD005, pp-specs PR #27, never merged): its bounded-reliable class is one
of the delivery modes here (TC005) and its data track the interactive class in live sessions (TC009).

## One-line goal

Every byte a device sends belongs to a class that says how urgent it is and how it must arrive; one scheduler per
device decides what goes next across all peers and paths, so a file never delays a voice, and a chat never waits for a
lost file fragment.

## Files

| File | What's in it |
|---|---|
| [DESIGN.md](DESIGN.md) | Today's flows and their contention, the classes and tiers, delivery modes, the scheduler, congestion control, relays, privacy, the wire, metrics, phases |
| [DECISIONS.md](DECISIONS.md) | TC001–TC014: accepted and proposed |
| [CURRENT_STATE.md](CURRENT_STATE.md) | What's settled, what waits, what comes next |
