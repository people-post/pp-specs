# Cards — current state

**As of:** 2026-12-04

Design: discussed with Hongwei on 2026-12-04 and drafted in [contracts/sharing](../../contracts/sharing/README.md).
Step 2 is done except pp-cpp-core's release: [`card_vectors.json`](../../vectors/card_vectors.json) is frozen at
v1.3.0; the codec (`pp_core_people_card`, `core/people/card/`) is on pp-cpp-core's main, and its release v2.2.0, which
pins v1.3.0, is in review (pp-cpp-core#29). Step 4's fingerprint (SC004) is in review (pp-ledger#194). Before it, what existed: the app's contact locator, QR code, scanner and share sheet (pp-browser
ACCOUNT_CARD § Locator), the ledger apps' key card, operation and certificate operation files, and the relay operator
files.

## Settled (Accepted)

SC001 one card, `.ppcard` · SC002 the text form points, the file carries (`pp-card-v1:`) · SC003 ledger keys signed by
themselves · SC004 one fingerprint · SC005 certificates are their own files · SC006 `.ppcard`, `.ppop`, `.ppcert` ·
SC007 never a secret · SC008 places keep their links · SC009 a relay host's request is a `relay-host`
entry · SC010 the code in a narrow pp-cpp-core target.

## Proposed or open

Nothing: every decision is accepted. The formats are frozen: `card_vectors.json` is at v1.3.0.

## Steps

1. This draft, reviewed.
2. The codec in pp-cpp-core (SC010) and `card_vectors.json`, frozen here at a release tag.
3. pp-ledger-apps: `.ppcard` with self-signed keys in place of the key card; `.ppop` and `.ppcert` for its files.
4. pp-ledger: `pp-client keygen` writes a `.ppcard`; the fingerprint (SC004); `.ppop` and `.ppcert` read and written.
5. pp-dude: *Share my card* (QR code, link, file), adding from a `.ppcard`, the verified name and fingerprint shown;
   `pp-browser-contact-v1:` still read.
6. pp-node: `operator request` writes a `relay-host` card (SC009); its operator files under the envelope (SC006).
