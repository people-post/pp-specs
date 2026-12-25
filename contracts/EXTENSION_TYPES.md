# Extension types — the one registry

**Status:** Draft. The rows are what the contracts and the code hold on 2026-12-24; nothing here changes a byte.

Every signed object ends in an extension area
([SIGNED_EXTENSIONS § The extension area](https://github.com/people-post/pp-dude/blob/main/docs/contracts/SIGNED_EXTENSIONS.md)):
entries of `u16 type ‖ u32 length ‖ value`, bit 15 of the type the critical bit. The area's rules stay in that page
until it moves here. **The types are listed here and nowhere else.**

## Rules

1. **One registry for every signed object.** A type means one thing wherever it appears. An id is never given a
   second meaning in another object, and never reused.
2. **A type is listed for the objects that may carry it.** A known id in an object it is not listed for reads as
   unknown: ignored and kept when not critical, "update needed" when critical.
3. **Not critical unless an older reader must refuse the object.** A non-critical entry a reader does not know is
   ignored and kept with its bytes, so the signature still verifies.
4. **Adding a type:** the next free id in a row here, the objects that carry it, where its value's layout is written,
   and its vectors. The row is added when the entry's design is accepted, before any release signs it.
5. **A block of ids is one row** when its design gives every id in it one reading that every reader shares, whether
   or not it knows what the id is used for. Each id means that place of the block from then on. What an id is used
   for is added to the row when it is given out, and never changes after.

## The types

| Type | Critical | Name | Objects | Value defined in |
|------|----------|------|---------|------------------|
| `0x0001` | no | `amp_relays` | account card | [relay/CARD_ENTRIES.md](relay/CARD_ENTRIES.md) |
| `0x0002` | no | `delivery` | account card | [relay/CARD_ENTRIES.md](relay/CARD_ENTRIES.md) |
| `0x0003` | no | `owned_relays` | account card | [relay/CARD_ENTRIES.md](relay/CARD_ENTRIES.md) |
| `0x0004` | no | `owner` | relay certificate | [relay/NODE_RELAY_RECORDS.md § Ownership](relay/NODE_RELAY_RECORDS.md#ownership) |
| `0x0005` | — | `authority` (reserved) | invite, offer, revoke, provider receipt and its revoke | [relay/NODE_RELAY_RECORDS.md § Ownership](relay/NODE_RELAY_RECORDS.md#ownership); defined with organisation accounts |
| `0x0006` | no | `pay_to` | offer | [relay/NODE_RELAY_RECORDS.md § Ownership](relay/NODE_RELAY_RECORDS.md#ownership), [relay/PAYMENT.md](relay/PAYMENT.md) |
| `0x0007` | no | `device_features` | account card | [relay/CARD_ENTRIES.md](relay/CARD_ENTRIES.md) |
| `0x0008` | no | `group_picture` | group roster statement, group roster change | pp-cpp-comms [group-chat G024](https://github.com/people-post/pp-cpp-comms/blob/main/projects/group-chat/DECISIONS.md) and its conversation wire page; cases in [`group_roster_vectors.json`](../vectors/group_roster_vectors.json) (accepted 2026-12-24; not released) |
| `0x0009` | no | `relays` | DHT peer-routing record | pp-cpp-mesh [docs/DHT.md](https://github.com/people-post/pp-cpp-mesh/blob/main/docs/DHT.md): the relays a host is parked on (accepted 2026-12-24; from its next 15.x release) |
| `0x000a` | no | `removed_order` | group roster statement | pp-cpp-comms [group-chat G026](https://github.com/people-post/pp-cpp-comms/blob/main/projects/group-chat/DECISIONS.md) and its conversation wire page: for each account the statement lists as removed, the oldest first, the first two bytes of its removal's change id; a hint for the device that makes the next statement, and no reader refuses a statement for what it holds; cases in [`group_roster_vectors.json`](../vectors/group_roster_vectors.json) (proposed 2026-12-25; not released) |
| `0x0200`–`0x020b` | no | `group_slot` (twelve) | group roster statement, group roster change | pp-cpp-comms [group-chat G025](https://github.com/people-post/pp-cpp-comms/blob/main/projects/group-chat/DECISIONS.md): a value of at most 240 bytes: `u64` version, then the bytes of the slot's use (at most 232); who may change a slot depends on its id alone. None is given out yet (accepted 2026-12-24; not released) |

The next free id is `0x000b`. A single type never takes an id of a block.

## Ids the vectors use as "an entry nobody knows"

The published vectors show what a reader does with an unknown entry. They stay true only while these ids mean
nothing, so they are **never assigned**, in either form:

| Id | Critical form | Used by |
|----|---------------|---------|
| `0x0042` | `0x8042` | the group roster, the account locker, the broadcast join ticket, the node-relay records, the peer announce tip, the provider receipt, the relay grant, the relay link and the relay's signed calls |
| `0x0101` | `0x8101` | the account card, the envelope, the KEM binding and the peer request |
| `0x7fff` | `0xffff` | the bank's formats |

Two more hold by rule 2, not by an unused id:

- **`0x0001` and `0x0002` are never listed for a DHT record or a relay certificate.** `dht_record_vectors.json` and
  `relay_certificate_vectors.json` carry `0x0001` (and the DHT record's ordering case, `ext_unsorted`, `0x0002`) as
  entries nobody knows. Both ids are the account card's (`amp_relays`, `delivery`), so in those two objects they read
  as unknown, and must stay so.
- **`0x8001` is never assigned.** The same two files use it as the unknown critical entry.

**One id that was moved.** pp-cpp-mesh v14.2.0 to v15.0.x wrote the DHT record's relays under `0x0001`, the account
card's id, with another layout. The DHT was never switched on in a deployed node, so the entry moved to `0x0009`
before it was, and rule 1 holds without an exception. A reader of those versions takes the DHT file's `0x0001` cases
(value `01 02 03`) as a relays entry cut short, which names none; every other reader takes them as unknown. Either
way the record verifies and the entry is kept, so the published bytes and their outcomes stand. The file's `0x0042`
cases show an unknown entry to every reader.

`ext_area_vectors.json` uses ids only to show the area's encoding (order, lengths, the invalid `0x0000` and
`0x8000`); it says nothing about what a type means.

## Where this differs from the older page

pp-dude's SIGNED_EXTENSIONS § Extension types was the registry at release 1 and says the table is empty and that
`0x0001` is never assigned. Both lines are out of date: the account card's `amp_relays` took `0x0001`, and six more
rows followed in [relay/CARD_ENTRIES.md](relay/CARD_ENTRIES.md) and
[relay/NODE_RELAY_RECORDS.md](relay/NODE_RELAY_RECORDS.md). Where the two pages differ, this one holds; that
section is to point here. Its other reserved id, `0x7fff`, is kept above.
