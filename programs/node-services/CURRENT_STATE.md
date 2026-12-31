# Node services — current state

**As of:** 2026-12-19

Design only: discussed with Hongwei on 2026-11-29 and written down here, with each repository's part in its own
project (pp-ledger ledger-services, pp-node node-services). Nothing is built for it yet. The existing services it
places are the node relay (pp-node node-relay, the first mailbox), the circuit and media relays (pp-dude p2p-mesh) and the ledger
(pp-ledger).

## Settled (Accepted)

NS001 the grid · NS002 notifications on Move, mailbox and circuit/media relays · NS003 four layers · NS004 ledger first · NS005
stateful services on pp-node-plus (amends pp-dude multi-device-account M023 §6) · NS006 groups by kind · NS008 banks
custodial first, bank first and ledger final · NS009 one unit, `pp_credit`, 1:1 with the ledger token, the issuer on the payment · NS010 deadlines in layers · NS011 reputation local · NS013 simplest first · NS014 six user-facing types (Reach, Keep,
Find, Help, Value, Host) · NS015 egress, a Reach add-on for a later VPN on Amp (L4, owner first, its own
repository) · NS016 the provider receipt (as pp-dude PM014; signer and 7-day lifetime settled, format not frozen until vectors) ·
NS017 one store: opaque blobs, the id a hash of the bytes, holders, a lifetime and a read rule per hold (2026-12-18; its
contract accepted, nothing built) ·
NS018 a node contacts only who contacts it and the parties its operator named (helpers, listed), and a host asks a
node only for what it offers (2026-12-19, a direction; built in pp-cpp-mesh and pp-node) ·
NS019 the store over HTTPS ([contracts/relay/STORE.md § Over HTTPS](../../contracts/relay/STORE.md#over-https)): the
same store and the same signed bytes; a chunk put by one request with the open and the proof in headers, chunks fetched
from short-lived URLs the relay gives (2026-12-24; its contract accepted, nothing built) ·
NS020 the store asks of a relay only what a client can check
([contracts/relay/STORE.md § What a client counts on](../../contracts/relay/STORE.md#what-a-client-counts-on)): no
call, answer or signed byte changes (2026-12-25) ·
NS021 an amount reads in its token's units
([contracts/relay/PAYMENT.md § The price](../../contracts/relay/PAYMENT.md#the-price)): six decimals for every token
today, exact both ways, the wire unchanged, working names "PP token" and, for the smallest unit, "base unit", in
Simplified Chinese "PP 代币" and "基本单位" (2026-12-30, amended 2026-12-31; built in pp-ledger-apps and pp-node,
pp-dude's screens follow).

## Proposed or open

- **NS016**'s format ([contracts/relay/PROVIDER_RECEIPT.md](../../contracts/relay/PROVIDER_RECEIPT.md)): not frozen until
  pp-specs carries its vectors at a release tag.
- **NS015**'s open risks: exit operators' legal and abuse exposure, iOS and Android VPN rules, desktop TUN, circuit
  relays' bandwidth.
- **NS007** a community's encryption: open.
- **NS012** aim tiers, with group ordering and admission cost first: proposed.
- The ledger's new work (bonds and slashing, smart contracts, zero-knowledge proofs, randomness for value): listed in
  pp-ledger ledger-services, none designed yet.
- A group's limit stays group-chat G014's 50 (pp-cpp-comms) unless Kenneth changes it.

## Next

1. Design group membership and ordering for communities (the sequencer, its anchor, conversion from a private group),
   then NS007.
2. Admission cost on bank deposits (the rail multi-relay MR005 waits for).
3. Fill in the per-service form (pp-node node-services) for each tier-1 service.
4. The provider receipt: pp-cpp-core implements it; its vectors are in pp-specs; then the relay role issues it
   (pp-node), the app keeps and renews it (pp-dude), and the LLM gateway takes it (PM014's transition ends).
5. Later, with a second app: the egress's form (NS015), then the VPN client's repository.
