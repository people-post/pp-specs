# Traffic classes — current state

**As of:** 2026-12-10

Design only, discussed with Hongwei on 2026-12-10. Nothing is built.

## Settled (Accepted)

TC001 seven classes in three tiers, forwarded with its own budget · TC002 a request carries its class · TC003 one
scheduler per device, across peers and paths.

## Proposed

TC004 ordering per stream · TC005 three delivery modes (takes over LD001, LD004) · TC006 congestion control and pacing,
budgets upward · TC007 no class in the clear, a coarse lane per stream at relays · TC008 relays schedule by lane,
forwarded budgets · TC009 the live sessions' interactive track and relay repair (takes over LD002, LD003, LD005) · TC010
HTTPS transfers budgeted · TC011 negotiated per link, a new major wire version · TC012 metrics per class · TC013 phone
policies, later · TC014 tier 1 first on the io lane.

## Next

1. Hongwei accepts or changes the proposed decisions; the live-data proposal (pp-specs PR #27) closes in favour of
   this program.
2. Phase 1 (DESIGN § 14), with no wire change: metrics, classes on requests, the device scheduler over today's links,
   deadline drops, separate audio and video queues, tier 1 first on the io lane, HTTPS transfers budgeted. Each
   repository keeps its part's notes in its own project, linking here.
