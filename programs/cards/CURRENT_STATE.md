# Cards — current state

**As of:** 2026-12-05

Steps 1 to 4 and 6 are done; the app (5) is next. Before the cards, what existed: the app's contact
locator, QR code, scanner and share sheet (pp-browser ACCOUNT_CARD § Locator), the ledger apps' key card, operation and
certificate operation files, and the relay operator files.

- **The contract and its vectors:** [contracts/sharing](../../contracts/sharing/README.md), with
  [`card_vectors.json`](../../vectors/card_vectors.json) frozen at v1.3.0 (#20, #21, #22).
- **The codec:** pp-cpp-core's `pp_core_people_card` (`core/people/card/`; pp-cpp-core#28, #30), and
  `ReadCardFileChecked` for apps that show contacts. Released in v2.2.1. From v2.3.0 (pp-cpp-core#32), a build with
  pp-cpp-common and pp-cpp-crypto only adds it through `cmake/PpCoreCard.cmake`, with no pp-cpp-amp, pp-cpp-mesh, curl
  or OpenSSL (SC010's note); pp-cpp-core's CI builds and tests it that way on every system.
- **The ledger's apps:** key cards are `.ppcard`, signed by the vault's key; operations `.ppop`; the relay certificate a
  `.ppcert`; a key card saved before is refused (pp-ledger-apps#39, pinning pp-cpp-core v2.2.1 and pp-ledger
  lib-v1.1.0).
- **pp-ledger:** the fingerprint is the card's (SC004, pp-ledger#194, in lib-v1.1.0); `pp-client keygen --card-name
  --role`, `card make`, `card show`, `beacon-cert-file` (a `.ppcert` that `submit-tx` takes) and `.ppop`'s checks
  (pp-ledger#195, pp-cpp-core v2.3.0). They ship with pp-ledger's next release.
- **pp-node:** `pp-node operator request` writes a `relay-host` card signed by the relay's signing key and says its
  fingerprint, to a new file or stdout; `operator install` also takes a `.ppcert` (`relay-certificate`; pp-node#44,
  pinning pp-cpp-core v2.3.0, pp-specs v1.3.0).

## Settled (Accepted)

SC001 one card, `.ppcard` · SC002 the text form points, the file carries (`pp-card-v1:`) · SC003 ledger keys signed by
themselves · SC004 one fingerprint · SC005 certificates are their own files · SC006 `.ppcard`, `.ppop`, `.ppcert` ·
SC007 never a secret · SC008 places keep their links · SC009 a relay host's request is a `relay-host`
entry · SC010 the code in a narrow pp-cpp-core target.

## Proposed or open

Nothing: every decision is accepted. The formats are frozen: `card_vectors.json` is at v1.3.0.

## Steps

1. ~~This draft, reviewed.~~ Done.
2. ~~The codec in pp-cpp-core (SC010) and `card_vectors.json`, frozen here at a release tag.~~ Done (v1.3.0; pp-cpp-core
   v2.2.1, v2.3.0).
3. ~~pp-ledger-apps: `.ppcard` with self-signed keys in place of the key card; `.ppop` and `.ppcert` for its files.~~
   Done (pp-ledger-apps#39).
4. ~~pp-ledger: `pp-client keygen` writes a `.ppcard`; the fingerprint (SC004); `.ppop` and `.ppcert` read and
   written.~~ Done (pp-ledger#194, #195).
5. pp-dude: *Share my card* (QR code, link, file), adding from a `.ppcard`, the verified name and fingerprint shown;
   `pp-browser-contact-v1:` still read.
6. ~~pp-node: `operator request` writes a `relay-host` card (SC009); its operator files under the envelope (SC006).~~
   Done (pp-node#44).
