# Cards — decisions

Rationale for [contracts/sharing](../../contracts/sharing/README.md). An entry is **Accepted** when Hongwei agreed it,
**Proposed** when it waits for him, **Open** when its answer is still to be designed. Decisions in other projects are
cited with their project, since ids repeat.

## SC001 — One card for people and keys, `.ppcard`

**Date:** 2026-12-04  
**Status:** Accepted (Hongwei, 2026-12-04)  
**Decision:** The app's contact sharing and the ledger apps' key cards become one format, `pp-card`, saved as
`.ppcard`: a name and typed entries (`messaging`, `ledger-key`, `ledger-account`), each checked on its own; a reader
skips an entry type it does not know or cannot check. It replaces `pp-browser-contact-v1:` and
`pp-ledger-apps-keycard`, which stay readable (the ledger's apps had not shipped, so theirs may simply change).  
**Rationale:** The two formats do the same thing for different apps, and one person may need both (a token issuer's
operator is a contact and a key holder). The locator was unsigned, named after the old product, and could point at one
`https://` relay only; the key card's fingerprint was a consistency check anyone editing the file could redo.  
**Alternatives rejected:** two card types, one per app (the same person handed out twice, two parsers); new fields in
the account card (it is about 13–33 KB, signed by the account only, and the ledger's offline Signer cannot fetch it).

## SC002 — Two forms: the text points, the file carries

**Date:** 2026-12-04  
**Status:** Accepted (Hongwei, 2026-12-04)  
**Decision:** The text form `pp-card-v1:<base64url JSON>` (at most 1536 bytes) carries pointers only (an Account ID
and reach hints, a ledger account), for QR codes, links and paste; the reader fetches the rest. The file form carries
everything, keys and signed account cards, at most 128 KiB.  
**Rationale:** Post-quantum keys and signatures (an ML-DSA-65 signature is 3309 bytes) do not fit a QR code a phone
reads easily, and a signed locator would not either. The app can fetch an account card for an Account ID it was shown;
the ledger's Signer never goes online, so it needs the key itself, in a file.  
**Alternatives rejected:** a signed compact locator (about 4.4 KB in base64, QR-hostile, and the Account ID already
proves the card fetched for it); a QR code split over several frames (clumsy, and still no use for paste).

## SC003 — A ledger key is signed by itself

**Date:** 2026-12-04  
**Status:** Accepted (Hongwei, 2026-12-04)  
**Decision:** A `ledger-key` entry carries the key's own signature over the card's name, the role, the key and
`issued_at` (domain `pp-card:ledger-key`). For a key that never leaves its host, `pp-client keygen` writes the
`.ppcard` there.  
**Rationale:** Nobody can hand in a key they do not hold, or put another name on someone's key. That matters most where
a threshold counts holders: an admin or recovery set of keys one person really holds two of is weaker than it looks.  
**Alternatives rejected:** unsigned, with the fingerprint check alone (it binds nothing to the name or role).

## SC004 — One fingerprint everywhere

**Date:** 2026-12-04  
**Status:** Accepted (Hongwei, 2026-12-04)  
**Decision:** People compare `fingerprint(key)`: the first 8 bytes of BLAKE2b-256 of the raw public key, lowercase hex
in four groups (`1a2b-3c4d-5e6f-7a8b`). It is the Account ID's hash, so a contact's fingerprint comes from its Account
ID. pp-ledger's SHA-256 fingerprint (`operation::fingerprint`, display only) moves to it before pp-ledger's first
release.  
**Rationale:** One person comparing keys by phone should read the same kind of string in every app, and the app and
the ledger should agree on the same key. 64 bits is enough for a check between people; it is in no signed bytes.  
**Alternatives rejected:** keep SHA-256 in the ledger and BLAKE2b in the app (two strings for one key).

## SC005 — Certificates are files of their own, not card entries

**Date:** 2026-12-04  
**Status:** Accepted (Hongwei, 2026-12-04)  
**Decision:** Certificates (a relay's, a beacon's, later a node's and a ledger relay's) travel as `.ppcert` files,
verified against their root by whoever reads them; a card never carries one. A permission goes request (a card),
grant (an operation), result (a certificate or a transaction).  
**Rationale:** A card says "this is me and my key", signed by the key, and needs a person to compare a fingerprint. A
certificate says "this authority allows this key", signed by someone else, and verifies with no person involved; their
lifetimes differ (`issued_at` against generations and sequences). A format belongs to the code that verifies it
(pp-ledger-apps operator-app OP007).  
**Alternatives rejected:** certificates as card entries (one file, two trust models; a card would need re-making at
each certificate).

## SC006 — Three shared file types, one envelope

**Date:** 2026-12-04  
**Status:** Accepted (Hongwei, 2026-12-04)  
**Decision:** `.ppcard` (who someone is), `.ppop` (waiting for signatures: pp-ledger operations, certificate
operations), `.ppcert` (finished certificates). Each is a JSON object with `format` and `version` first; a reader
dispatches on `format`. The apps register the three extensions.  
**Rationale:** A tap or a shared file should open the right app and say what it is; `.json` does neither. The formats
stay their owners'.  
**Alternatives rejected:** one extension for all (the platform cannot tell which app opens it); `.json` (opens in an
editor).

## SC007 — A shared file never holds a secret

**Date:** 2026-12-04  
**Status:** Accepted (Hongwei, 2026-12-04)  
**Decision:** `.ppcard`, `.ppop` and `.ppcert` never hold a secret, and a reader refuses one that holds a secret
format's field. Secret files (keys, key backups, operator keys) keep their own names and are never registered to open
with a tap.  
**Rationale:** Then any of the three is safe to send by any channel and to open without asking where it came from.

## SC008 — Places keep their own links

**Date:** 2026-12-04  
**Status:** Accepted (Hongwei, 2026-12-04)  
**Decision:** A card is about a party, never a place: a relay keeps its link (`pp-relay-v1:`), a ledger node its
multiaddr, the wallet its network card. They share the card's text rules: a versioned prefix, base64url JSON, unknown
keys ignored, a size bound.  
**Rationale:** A place has no fingerprint to compare and no holder to sign; its own check (a relay's certificate, a
node's peer id) is already in its link.

## SC009 — A relay host's request is a card entry, `relay-host`

**Date:** 2026-12-04  
**Status:** Accepted (Hongwei, 2026-12-04)  
**Decision:** The request a relay host hands its operators (pp-specs OPERATOR_FILES: its PeerId, transport key,
signing key and bindings) becomes a `.ppcard` entry `relay-host`, signed by the host's signing key over the card's
name, the keys, the bindings and `issued_at` (domain `pp-card:relay-host`). `pp-node operator request` writes it; the
operator app reads it and makes the certificate operation. The unsigned request file stays readable, as a request its
host did not sign.  
**Rationale:** Before a certificate there is always a request: the operators never hold the host's keys and the host
cannot certify itself. Unsigned, an edited or swapped request gets the wrong keys certified under the operators'
relay id. A miner host's producer key is already a self-signed card entry (SC003); a relay host is the same case, so
every request is a `.ppcard` and every grantor compares one fingerprint. The relay's place stays its link (SC008).  
**Alternatives rejected:** the request as its own unsigned file (a second kind of request, no binding of its parts).

## SC010 — The card code lives in pp-cpp-core, in a narrow target

**Date:** 2026-12-04  
**Status:** Accepted (Hongwei, 2026-12-04)  
**Decision:** The card codec (the JSON, the text form, the signing bytes of `ledger-key` and `relay-host`, the
fingerprint, the earlier formats) is a target of its own in pp-cpp-core's `people` module, beside the account card,
needing only pp-cpp-common and pp-cpp-crypto. The app and the ledger's apps link it as they link pp-cpp-core;
pp-ledger (`pp-client keygen`) and pp-node link that target alone, as the ledger's apps link `pp_core_net_cert`.
Checking a `messaging` entry's account card stays in pp-cpp-core's account card code. Its tests write
`card_vectors.json`, brought here.  
**Rationale:** pp-cpp-core is already the library the app and the ledger's apps share (pp-ledger-apps operator-app
OP008), and holds the account card. pp-specs holds contracts and vectors any implementation pins, the JavaScript relay
included; code here would tie the spec to one implementation and need its builds and releases. A new repository is
made only when no existing one fits (pp-browser capability-repos CR027).  
**Alternatives rejected:** code in pp-specs; a new `pp-cpp-cards` repository; a copy per repository kept equal by the
vectors.
**Note (2026-12-05, Hongwei):** the target's code needed only pp-cpp-common and pp-cpp-crypto, but its closure reached
pp-cpp-mesh (`pp_core_types`) and needed curl's target at configure, so linking it alone was not yet possible.
Rather than pp-ledger taking all of pp-cpp-core's dependencies, or a copy of the codec (the alternative rejected
above), pp-cpp-core v2.3.0 adds `cmake/PpCoreCard.cmake`: the card and the modules it links, without those parts.
pp-ledger's pp-client links it that way (pp-ledger#195).
