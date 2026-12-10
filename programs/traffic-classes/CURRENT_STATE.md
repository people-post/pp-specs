# Traffic classes — current state

**As of:** 2026-12-10

Design only, discussed with Hongwei on 2026-12-10. Nothing is built.

## Settled (Accepted)

TC001 seven classes in three tiers, each a preset of stream attributes; forwarded with its own budget · TC002 a
request carries its class · TC003 one scheduler per device, across peers and paths · TC004 ordering per stream · TC005 two delivery modes in Amp · TC006 congestion control and pacing: it budgets, it
doesn't judge · TC007 nothing per packet in the clear, a hop told only what it schedules with · TC008 relays schedule
with the device's model, forwarded budgets · TC009 the live session's data track owns bounded-reliable delivery (takes
over LD001–LD005) · TC010 HTTPS transfers budgeted · TC011 negotiated per link, a new major wire version · TC012 metrics
per class · TC013 phone policies, later · TC014 tier 1 first on the io lane.

All accepted by Hongwei on 2026-12-10, TC004–TC014 after the review amendments below. Amended 2026-12-10 after the review on PR #28 from pp-cpp-comms' live-session design (LS009): classes as presets, one
scheduling model for devices and relays; bounded-reliable delivery owned by the live session's data track, not Amp;
the congestion controller budgets but never decides that a link is lost, and the call's adaptation takes its budget
instead of estimating beside it.

## Next

1. Phase 1 (DESIGN § 14), with no wire change: metrics, classes on requests, the device scheduler over today's links,
   deadline drops, separate audio and video queues, tier 1 first on the io lane, HTTPS transfers budgeted. Each
   repository keeps its part's notes in its own project, linking here. (The live-data proposal, PR #27, is closed in
   favour of this program.)
