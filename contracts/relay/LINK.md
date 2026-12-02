# The node relay link

**Status:** Draft (pp-browser node-relay NR4; Hongwei, 2026-12-02). Its first writer is `pp-node operator link`, its
first reader the app's "Add a relay" (My relays).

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
| `addrs` | no | 0 to 4 address hints, each a multiaddr of at most 256 bytes |

- An `addrs` entry ends in `/p2p/<peer_id>`, or is read as if it did; one naming another PeerId is dropped, as are
  entries past the fourth. With none, the reader reaches the relay by what its mesh already knows of the PeerId.
- Unknown keys are ignored: later versions of the app add to the JSON (a friend's invite, NR008) without a new prefix.
  A new prefix (`pp-relay-v2:`) is only for a change an older reader must not misread.
- The encoded JSON is at most 1536 bytes, so the link fits a QR code a phone reads easily.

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

## Example

```json
{"peer_id":"QmZK5zMMKetdC61VXRmdnRxnVhbfjerPgCbyo1aZioyuU7","relay_id":"relay:HtO2CqJvy6ZVqV-o3AqlfaXw--XK-dFS4ZqQdgzM-ak","addrs":["/ip4/192.168.1.20/udp/4001/quic-v1/p2p/QmZK5zMMKetdC61VXRmdnRxnVhbfjerPgCbyo1aZioyuU7"]}
```

```
pp-relay-v1:eyJwZWVyX2lkIjoiUW1aSzV6TU1LZXRkQzYxVlhSbWRuUnhuVmhiZmplclBnQ2J5bzFhWmlveXVVNyIsInJlbGF5X2lkIjoicmVsYXk6SHRPMkNxSnZ5NlpWcVYtbzNBcWxmYVh3LS1YSy1kRlM0WnFRZGd6TS1hayIsImFkZHJzIjpbIi9pcDQvMTkyLjE2OC4xLjIwL3VkcC80MDAxL3F1aWMtdjEvcDJwL1FtWks1ek1NS2V0ZEM2MVZYUm1kblJ4blZoYmZqZXJQZ0NieW8xYVppb3l1VTciXX0
```
