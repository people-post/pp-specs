# Cards — current state

**As of:** 2026-12-04

Design: discussed with Hongwei on 2026-12-04 and drafted in [contracts/sharing](../../contracts/sharing/README.md).
Nothing is built for it yet. What exists: the app's contact locator, QR code, scanner and share sheet (pp-browser
ACCOUNT_CARD § Locator), the ledger apps' key card, operation and certificate operation files, and the relay operator
files.

## Settled (Accepted)

SC001 one card, `.ppcard` · SC002 the text form points, the file carries (`pp-card-v1:`) · SC003 ledger keys signed by
themselves · SC004 one fingerprint · SC005 certificates are their own files · SC006 `.ppcard`, `.ppop`, `.ppcert` ·
SC007 never a secret · SC008 places keep their links.

## Proposed or open

- **SC009** the relay host's request: open.
- **Where the codec lives:** the app and the ledger's apps both link pp-cpp-core already (the ledger's apps for the
  relay certificate, pp-ledger-apps operator-app OP008); pp-ledger (`pp-client keygen`) links neither. Proposed: a
  narrow target in pp-cpp-core needing only pp-cpp-common and pp-cpp-crypto, which pp-ledger can link alone, as
  pp-ledger-apps links `pp_core_net_cert`.

## Steps

1. This draft, reviewed.
2. The codec and `card_vectors.json` (frozen here at a release tag).
3. pp-ledger-apps: `.ppcard` with self-signed keys in place of the key card; `.ppop` and `.ppcert` for its files.
4. pp-ledger: `pp-client keygen` writes a `.ppcard`; the fingerprint (SC004); `.ppop` and `.ppcert` read and written.
5. pp-dude: *Share my card* (QR code, link, file), adding from a `.ppcard`, the verified name and fingerprint shown;
   `pp-browser-contact-v1:` still read.
6. pp-node: its operator files under the envelope (SC006).
