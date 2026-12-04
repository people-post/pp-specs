# Sharing: cards and shared files

**Status:** Draft ([cards](../../programs/cards/README.md)). Implemented by pp-cpp-core's card target; its vectors are
[`card_vectors.json`](../../vectors/card_vectors.json).

What people hand each other, the same in every app: who someone is (a card) and the files that carry operations and
certificates between them.

| File | Says |
|------|------|
| [CARD.md](CARD.md) | The card: `.ppcard` and `pp-card-v1:`, its entries (`messaging`, `ledger-key`, `relay-host`, `ledger-account`), the self-signed keys, the fingerprint |
| [FILES.md](FILES.md) | The three shared file types (`.ppcard`, `.ppop`, `.ppcert`), their envelope, the certificate file, requests and grants |

Places are not cards: a relay keeps its link ([`pp-relay-v1:`](../relay/LINK.md)) and a ledger node its multiaddr
(cards SC008).
