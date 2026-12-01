# Node services: decomposing products

The check that the grid in [DESIGN.md](DESIGN.md) is complete: break real products into its cells, and treat a feature
that won't fit as a missing primitive. Fourteen products cover the aim (communication and item exchange), plus a few
richer ones to stress the grid.

**Notation:** *Function·who·when*. Function is Move, Keep, Find, Compute or Attest; who is self, pair, group or public;
when is live, deferred or durable, left out when it doesn't matter. **Wake** is the delivery property of Move. ⚠ marks
a feature that didn't fit a cell cleanly.

## Product by product

| Product | Features → cells |
|---|---|
| **Chat** | contact lookup → Find·pair · online status → Find·pair·live · 1:1 message → Move·pair·deferred · group message → Move·group·deferred · my devices in sync → Move·self·live · history → Keep·self · attachments → Keep·pair·deferred · who's in the group → Attest·group · message order in groups → Attest·group (ordering) · new message → Wake · ⚠ a stranger's first message (spam) |
| **Calls and conferences** | is the contact online → Find·pair·live · ring → Wake · 1:1 call → Move·pair·live · conference → Move·group·live · who may join, the host → Attest·group·live · transcription → Compute·self · recording → Keep·group |
| **Email** | address to mailbox → Find·public · delivery → Move·pair·deferred · mailbox → Keep·self · search, spam filter → Compute·self · ⚠ sender cost against spam · ⚠ bridge to legacy email |
| **Drive and sharing** | vault → Keep·self·durable · device sync → Move·self · shared folder → Keep·group · access list → Attest·group · public link → Keep·public + Find·public · previews, search → Compute·self · two edits at once → Attest·group (ordering) |
| **Social feed** | find people → Find·public · follow → Find·public + Move·public (subscribe) · post to followers → Move·public · host posts → Keep·public · ranking → Compute·public · ⚠ like counts · mentions → Wake · ⚠ who removes abuse |
| **Forums and communities** | find a community → Find·group/public · threads → Keep·group · roles, membership → Attest·group · thread order → Attest·group (ordering) · ⚠ moderation authority · search → Compute·public |
| **Marketplace** | search listings by price or place → Find·public ⚠ (attribute and geo queries) · host listings → Keep·public · negotiate → Move·pair·deferred · agree a deal → Attest·pair · pay → Attest·pair (settlement) · ⚠ hold the money until delivery · trader reputation → Attest·public · ⚠ dispute · price alert → subscribe + Wake |
| **Payments and wallet** | find the payee → Find·pair · transfer → Attest·pair · no double spend → Attest·public (global ordering, the ledger) · keys and recovery → Attest·self · ⚠ fiat on-ramp |
| **Collaborative documents** | document store → Keep·group · live edits → Move·group·live · merging edits → Attest·group·live+durable (ordering) · access → Attest·group · version history → Keep·group · shared with me → Find·group |
| **Calendar** | calendars → Keep·self/group · invites → Move·group·deferred · free or busy → Find·pair·live · ⚠ accept or decline for me while I'm away · ⚠ a reminder when no device is on · picking a slot → Attest·group (ordering) |
| **Live streaming** | live fan-out → Move·public·live · discover streams → Find·public · replays → Keep·public · transcoding → Compute·public · ⚠ tickets and paid access · ⚠ viewer counts · ⚠ moderation |
| **Multiplayer game** | matchmaking → Find·public · game state → Move·group·live · referee, no cheating → Attest·group·live · saved games → Keep·group · trades → Attest·pair · ⚠ leaderboard |
| **Personal assistant (AI)** | inference → Compute·self · memory → Keep·self · search my data → Find·self + Compute·self · ⚠ acting for me (sending, accepting, buying) · ⚠ timers |
| **Signing in to third parties** | my keys → Attest·self · resolve me → Find·public · ⚠ others vouching for me (verified, over 18) · revocation list → Attest·public |

## Which cells come up most often

| Cell | Products using it | |
|---|---|---|
| **Attest·group: membership and ordering** | chat, calls, drive, forums, documents, calendar, game | **7, the most shared hard primitive** |
| Find·public: names, search | email, social, forums, marketplace, streaming, game, sign-in | 7 |
| Keep·group | drive, forums, documents, calendar, game, calls | 6 |
| Wake | chat, calls, social, marketplace, calendar | 5 |
| Keep·self | chat, email, drive, assistant, calendar | 5 |
| Move·pair/group·deferred | chat, email, marketplace, calendar | 4 |
| Move·group/public·live | calls, documents, streaming, game | 4 |
| Keep·public | drive, social, marketplace, streaming | 4 |
| Attest·public: ledger, reputation | marketplace, payments, social, sign-in | 4 |
| Compute·self | email, drive, calls, assistant | 4 |
| Compute·public: ranking, transcoding | social, forums, marketplace, streaming | 4 |
| Attest·pair: settlement | marketplace, payments, game | 3 |

## The ⚠ items become primitives

| Primitive | Where it came up |
|---|---|
| Admission cost | chat, email, social, marketplace |
| Custody of value | marketplace, payments, game |
| Delegation | assistant, calendar, chat auto-reply |
| Clock | calendar, assistant, scheduled send, expiring access |
| Tally | likes, viewer counts, leaderboards, reputation |
| Moderation authority | forums, social, streaming |
| Credentials | sign-in, tickets, paid access |
| Dispute | marketplace |
| Rich queries | marketplace by price and place, matchmaking |
| Bridges | email, fiat, SMS, a VPN's egress to the internet (NS015) |

## What this tells us

- **Group ordering and membership is the backbone.** Its design decides how groups, documents, calendars and forums
  all work, so it comes before any specific service ([NS012](DECISIONS.md#ns012--tiers-by-aim-group-ordering-and-admission-cost-first)).
- **Admission cost belongs in tier 1,** not as a pricing add-on: without it, every open Move cell attracts spam.
- **Item exchange needs custody and dispute,** not just payment. They are the two primitives with no counterpart in
  communication.
- **Delegation and clock are one design:** something holds limited rights and a deadline for the owner. They unlock
  the calendar, the assistant and scheduled send together.
- **Tally sits under reputation,** which marketplace and admission both depend on, so it's needed earlier than a like
  counter suggests.
