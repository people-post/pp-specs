# The node relay link

**Status:** Draft (pp-node node-relay NR4; Hongwei, 2026-12-02); `relays` and § Writing it accepted (Hongwei, 2026-12-16;
first-loop fl3, pp-node home-node), not written by any build yet. Its first writer is `pp-node operator link`, its first reader the app's "Add a relay" (My
relays). A node's [claim code](CLAIM.md) carries the same address fields.

How a relay that has no `https://` address, a `pp-node-plus` reached over Amp ([AMP.md](AMP.md)), is handed to
someone: as text that fits in a QR code or a chat message. It is the same kind of locator as the contact locator
(`pp-browser-contact-v1:`): a versioned prefix and base64url JSON, found inside any text.

```
pp-relay-v1:<base64url, unpadded, of the JSON below>
```

## The JSON

| Field | Required | What |
| --- | --- | --- |
| `peer_id` | yes | The relay's PeerId: the one Amp dials, and the one its certificate's transport key must give |
| `relay_id` | yes | Its relay id, written `relay:…` (the founding operator set's hash) |
| `addrs` | no | 0 to 4 address hints, each a multiaddr of at most 256 bytes as dialled: with its `/p2p/<peer_id>` |
| `relays` | no | 0 to 4 PeerIds of relays holding the node's reservations, best first (pp-cpp-mesh home-reach HR005; first-loop fl3) |

- An `addrs` entry ends in `/p2p/<peer_id>`, or is read as if it did, and the 256 bytes are counted with it. One
  naming another PeerId, or too long, is dropped; of those kept, the first 4 are used, so a dropped entry takes no
  place. With none, the reader reaches the relay by what its mesh already knows of the PeerId.
- A `relays` entry that is not a PeerId, is `peer_id` itself or repeats an earlier one is dropped; of those kept, the
  first 4 are used. A reader that knows them dials, in order: the addresses, then the named relays by `peer_id` (then a
  punch through the relay), then a lookup of `peer_id` (HR005).
- Unknown keys are ignored: later versions of the app add to the JSON (a friend's invite, NR008) without a new prefix.
  A new prefix (`pp-relay-v2:`) is only for a change an older reader must not misread. A reader from before `relays`
  ignores it and dials as it did (HR007).
- The JSON is at most 1536 bytes before base64url, so the link fits a QR code a phone reads easily. Every link stays
  within it, `relays` or not: released readers refuse a longer one.

## Writing it

- **Within the caps,** always: at most 1536 JSON bytes, 4 addresses of at most 256 bytes, 4 relays. The bounds are set
  so that a link with every field at its maximum fits (§ The largest link), but a writer still fits the link in this
  order: `relays` first (a relayed node's only way in), then the addresses in their order, each only while the JSON
  stays within 1536 bytes.
- **Best first.** Verified public addresses (direct or mapped, home-reach HR001–HR002) before the others; the relays
  the node holds reservations on, best first. Today a node holds 2.
- **The QR form** carries at most 2 addresses (verified public ones first) and 2 relays; the text form (a chat, a
  copy) carries all.

## Reading it

- The first `pp-relay-v1:` in the text, then every base64url character that follows (`A–Z a–z 0–9 - _`); the link
  ends at the first other character, so a chat line may wrap it in words.
- Refused: it does not decode, is not a JSON object, or `peer_id` is empty or `relay_id` is not a relay id's written
  form.

## Trust

The link is unsigned and proves nothing: it says where to look. Before anything is signed for the relay or registered
there, the reader asks it `relay_identity` over Amp at `peer_id` and takes the answer only when its certificate is
the relay `relay_id` names, serves Amp, and certifies `peer_id` ([AMP.md](AMP.md) § The audience over Amp). A link
that names one relay and dials another is refused there.

## The largest link

Every field at its maximum: 4 relays and 4 addresses of 256 bytes. 1376 JSON bytes, within 1536. A reader takes it
whole, and a writer never has to drop an address for relays. Its vectors, with the other cases of reading and writing
a link: [`relay_link_vectors.json`](../../vectors/relay_link_vectors.json).

```json
{"peer_id":"QmZK5zMMKetdC61VXRmdnRxnVhbfjerPgCbyo1aZioyuU7","relay_id":"relay:HtO2CqJvy6ZVqV-o3AqlfaXw--XK-dFS4ZqQdgzM-ak","relays":["QmXsqpSGJBw3c6nzQT4oiftb7ucmEr93tfi3QsjRLPDzjR","QmUBEvo8jpbUmBmHoohRWos7oCbfjuvMiRUamViEsyBU57","QmShU9imVAwranYipSPry9aZBT6QXQ6pCw8A3fYg4uzeSX","QmQi7J6XJGvkhuqdsA1ZBWdKMhLVcq1iJkXANe1uao2Uuo"],"addrs":["/dns4/aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa.aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa.aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa.example/udp/443/adp/2/p2p/QmZK5zMMKetdC61VXRmdnRxnVhbfjerPgCbyo1aZioyuU7","/dns4/bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb.bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb.bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb.example/udp/443/adp/2/p2p/QmZK5zMMKetdC61VXRmdnRxnVhbfjerPgCbyo1aZioyuU7","/dns4/ccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc.ccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc.ccccccccccccccccccccccccccccccccccccccccccccccccc.example/udp/443/adp/2/p2p/QmZK5zMMKetdC61VXRmdnRxnVhbfjerPgCbyo1aZioyuU7","/dns4/ddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd.ddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd.ddddddddddddddddddddddddddddddddddddddddddddddddd.example/udp/443/adp/2/p2p/QmZK5zMMKetdC61VXRmdnRxnVhbfjerPgCbyo1aZioyuU7"]}
```

```
pp-relay-v1:eyJwZWVyX2lkIjoiUW1aSzV6TU1LZXRkQzYxVlhSbWRuUnhuVmhiZmplclBnQ2J5bzFhWmlveXVVNyIsInJlbGF5X2lkIjoicmVsYXk6SHRPMkNxSnZ5NlpWcVYtbzNBcWxmYVh3LS1YSy1kRlM0WnFRZGd6TS1hayIsInJlbGF5cyI6WyJRbVhzcXBTR0pCdzNjNm56UVQ0b2lmdGI3dWNtRXI5M3RmaTNRc2pSTFBEempSIiwiUW1VQkV2bzhqcGJVbUJtSG9vaFJXb3M3b0NiZmp1dk1pUlVhbVZpRXN5QlU1NyIsIlFtU2hVOWltVkF3cmFuWWlwU1ByeTlhWkJUNlFYUTZwQ3c4QTNmWWc0dXplU1giLCJRbVFpN0o2WEpHdmtodXFkc0ExWkJXZEtNaExWY3ExaUprWEFOZTF1YW8yVXVvIl0sImFkZHJzIjpbIi9kbnM0L2FhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYS5hYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWEuYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYS5leGFtcGxlL3VkcC80NDMvYWRwLzIvcDJwL1FtWks1ek1NS2V0ZEM2MVZYUm1kblJ4blZoYmZqZXJQZ0NieW8xYVppb3l1VTciLCIvZG5zNC9iYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmIuYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiLmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmIuZXhhbXBsZS91ZHAvNDQzL2FkcC8yL3AycC9RbVpLNXpNTUtldGRDNjFWWFJtZG5SeG5WaGJmamVyUGdDYnlvMWFaaW95dVU3IiwiL2RuczQvY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjLmNjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjYy5jY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2NjLmV4YW1wbGUvdWRwLzQ0My9hZHAvMi9wMnAvUW1aSzV6TU1LZXRkQzYxVlhSbWRuUnhuVmhiZmplclBnQ2J5bzFhWmlveXVVNyIsIi9kbnM0L2RkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZC5kZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGQuZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZGRkZC5leGFtcGxlL3VkcC80NDMvYWRwLzIvcDJwL1FtWks1ek1NS2V0ZEM2MVZYUm1kblJ4blZoYmZqZXJQZ0NieW8xYVppb3l1VTciXX0
```

## Example

```json
{"peer_id":"QmZK5zMMKetdC61VXRmdnRxnVhbfjerPgCbyo1aZioyuU7","relay_id":"relay:HtO2CqJvy6ZVqV-o3AqlfaXw--XK-dFS4ZqQdgzM-ak","addrs":["/ip4/192.168.1.20/udp/4001/quic-v1/p2p/QmZK5zMMKetdC61VXRmdnRxnVhbfjerPgCbyo1aZioyuU7"]}
```

```
pp-relay-v1:eyJwZWVyX2lkIjoiUW1aSzV6TU1LZXRkQzYxVlhSbWRuUnhuVmhiZmplclBnQ2J5bzFhWmlveXVVNyIsInJlbGF5X2lkIjoicmVsYXk6SHRPMkNxSnZ5NlpWcVYtbzNBcWxmYVh3LS1YSy1kRlM0WnFRZGd6TS1hayIsImFkZHJzIjpbIi9pcDQvMTkyLjE2OC4xLjIwL3VkcC80MDAxL3F1aWMtdjEvcDJwL1FtWks1ek1NS2V0ZEM2MVZYUm1kblJ4blZoYmZqZXJQZ0NieW8xYVppb3l1VTciXX0
```
