# The account card's relay entries

**Status:** Draft (pp-node node-relay NR004, NR009, NR011). The first rows of the extension-type registry, which is
[EXTENSION_TYPES.md](../EXTENSION_TYPES.md): every type's id and the objects that carry it are listed there.

All three are **non-critical**: an app or relay that does not know them skips them and keeps them, so the card's
signature still verifies and every release-1 reader accepts the card. Values are binary in the pp wire profile
(lengths `u64 BE`), never JSON. Each sits in the card's extension area, which holds at most 4 KiB.

| Type | Critical | Name | Objects | Value |
|------|----------|------|---------|-------|
| `0x0001` | no | `amp_relays` | account card | the relays the account receives on that have no `https://` address |
| `0x0002` | no | `delivery` | account card | how contacts deliver to the account: `first` or `all` |
| `0x0003` | no | `owned_relays` | account card | the relays the account owns (its half of ownership) |
| `0x0007` | no | `device_features` (new, not built) | account card | what each of the account's devices can do |

The certificate's half of ownership and the reserved authority entry are in
[NODE_RELAY_RECORDS.md](NODE_RELAY_RECORDS.md), with types `0x0004` to `0x0006`. The types are one registry for every
signed object ([EXTENSION_TYPES.md](../EXTENSION_TYPES.md)), so `device_features` took the next free one. It is not a
relay entry; its value is written here because the card's other entries are.

## `amp_relays` (0x0001)

```
value = u8 n ‖ n × ( 32 bytes relay id ‖ u8 h ‖ h × LenUtf8 address hint )
```

- `1 ≤ n ≤ 4`, preferred first; relay ids distinct, and none also in the card's `relays`.
- `0 ≤ h ≤ 4` address hints per relay, each a multiaddr of at most 256 bytes. Hints are for dialling; the relay id and
  its certificate, not a hint, say who the relay is.
- An app sends to these as pp-node node-relay NR006 and NR009 say, after fetching each relay's certificate over Amp
  ([AMP.md](AMP.md), `relay_identity`).

## `delivery` (0x0002)

```
value = u8 mode         0 = first (the default), 1 = all
```

- `first`: a contact's send goes to the first `https://` relay that takes it, and also to the first healthy relay of
  `amp_relays`.
- `all`: to every relay of `relays` and `amp_relays`; only the first copy accepted carries the push hints.
- A stranger's send always stops at the first relay. An unknown mode reads as `first`. No entry means `first`.

## `owned_relays` (0x0003)

```
value = u8 n ‖ n × 32 bytes relay id         1 ≤ n ≤ 8, distinct
```

The account's half of ownership: the relay's certificate names the account in its `owner` entry, and both must agree.

The entry is the account's own word, given by its person (accepted, Hongwei, 2026-12-31). An app lists a relay here
only after its person confirmed that the relay is their own, whichever way the relay came to the app: a
[link](LINK.md) or a [claim code](CLAIM.md). An invite is no such word and lists nothing here. A certificate that
names the account is the relay's half alone and puts nothing in the list. A person who answers no has the relay added
nowhere: not to this entry, and not as a relay the account registers with.

A relay an app listed before this rule stays listed until its person answers on the relay's own page. A yes keeps it.
A no takes it out of the entry and ends the account's registration there, after the person confirms the removal.

## `device_features` (0x0007)

**New** with [STORE.md](STORE.md) (accepted 2026-12-18); not built. What each device of the account can do, so a contact's app knows
before it sends whether every device will understand.

```
value = u8 n ‖ n × u32 BE features
```

- **`n`** is the number of devices on the same card, and the i-th `features` is the card's i-th device's. An entry
  whose `n` is not the card's device count reads as no entry.
- **Bits**, bit 0 the lowest:

  | Bit | The device |
  |-----|------------|
  | 0 | reads a message's file reference of version 2, and fetches a blob from a store by its id ([STORE.md](STORE.md)) |
  | 1 | speaks the file ask: asks for a file it cannot get, answers such an ask, and keeps the place it is told |

  The others are reserved: written as 0 and ignored when read. What bits 0 and 1 name between apps is pp-cpp-comms'
  ([file-delivery](https://github.com/people-post/pp-cpp-comms/blob/main/projects/file-delivery/DESIGN.md)).
- **An account has a feature** when its newest card has the entry and every device's bit is set. With no entry, or
  one device without the bit, it has not. A device from before the entry is such a device, so nothing is claimed for
  it.
- **The device that issues the card writes the entry**: its own bits, and each other device's as that device told
  it. A device tells it again when its bits change, after an update for one. How devices tell each other is theirs
  and not part of this contract.
- **This is how a new wire version arrives without breaking a released app:** a sender uses it only for an account
  that has the feature, and otherwise sends what it sent before.
