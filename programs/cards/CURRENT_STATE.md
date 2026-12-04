# Cards — current state

**As of:** 2026-12-04

Design: discussed with Hongwei on 2026-12-04 and drafted in [contracts/sharing](../../contracts/sharing/README.md).
Nothing is built for it yet. What exists: the app's contact locator, QR code, scanner and share sheet (pp-browser
ACCOUNT_CARD § Locator), the ledger apps' key card, operation and certificate operation files, and the relay operator
files.

## Settled (Accepted)

SC001 one card, `.ppcard` · SC003 ledger keys signed by themselves · SC005 certificates are their own files · SC006
`.ppcard`, `.ppop`, `.ppcert`.

## Proposed or open

- **SC002** the two forms and the prefix `pp-card-v1:`; **SC004** the fingerprint; **SC007** never a secret; **SC008**
  places keep their links: proposed.
- **SC009** the relay host's request: open.
- **Where the codec lives:** the app links pp-cpp-core, the ledger's apps pp-ledger and pp-cpp-crypto. The card codec
  (JSON, the text form, signing bytes, the fingerprint) needs a library both link; checking a `messaging` entry's
  account card stays in pp-cpp-core.

## Steps

1. This draft, reviewed.
2. The codec and `card_vectors.json` (frozen here at a release tag).
3. pp-ledger-apps: `.ppcard` with self-signed keys in place of the key card; `.ppop` and `.ppcert` for its files.
4. pp-ledger: `pp-client keygen` writes a `.ppcard`; the fingerprint (SC004); `.ppop` and `.ppcert` read and written.
5. pp-dude: *Share my card* (QR code, link, file), adding from a `.ppcard`, the verified name and fingerprint shown;
   `pp-browser-contact-v1:` still read.
6. pp-node: its operator files under the envelope (SC006).
