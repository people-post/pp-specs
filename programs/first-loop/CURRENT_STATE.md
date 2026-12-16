# The first loop — current state

**As of:** 2026-12-16

The design is accepted (FL001–FL011). The designs of the first three phases are written and accepted (2026-12-15):
pp-node's home-node, pp-cpp-mesh's home-reach, and pp-dude's screens. Building has started; the rows below are what is
merged on each repository's main as of this date. Each phase checks its row against the code when it starts.

| Step | Works today | Missing |
|------|-------------|---------|
| The owner runs a node | One binary in two builds; the relay role with invites, receipts and a mailbox; packages for amd64 and arm64 on Debian 12 with one container manifest (pp-node hn1); the node's link and its certificate made from a shell; the claim code, the `claim` client and the link's relays in pp-cpp-core v7.2.0; the router mapping and its reachability verdict in pp-cpp-mesh v14.1.0 (home-reach minor A) | The first-run page and the claim at the node (pp-node hn2, in progress); the claim from the app; the relayed rung for a node no router maps (pp-cpp-mesh minor B); a status the owner can read |
| They talk through it | The app's engine: a node added by its link, the owner registered without an invite, friends by an invite, messages through the node; the record of which relays carried a message (pp-cpp-comms) and its sign in the chat, "Via your node" (pp-dude on2, on3) | The screens for claiming or adding the node, its status, inviting and joining. Calls do not use the shared node and are outside this loop (FL009) |
| The friend pays the owner | The ledger's plain transfer with a free reference field and a guard against duplicates; finality that a service can read; a wallet app | A price at the node; the payment reference; the node's watcher, credit and admission; "what to pay" in the app; scan and pay in the wallet app. No payment is checked anywhere today |

## Next

1. fl1 and fl2 are built: pp-node's first run and claim, then pp-dude's remaining screens. fl3 follows in the mesh's
   second release (the relayed rung) and the node's pin to both.
2. The three contracts are written and accepted (2026-12-16): the
   [claim](../../contracts/relay/CLAIM.md) (fl2), the [link](../../contracts/relay/LINK.md) with relay names (fl3),
   and [paying a relay](../../contracts/relay/PAYMENT.md) (fl4). The claim and the link's relays are built in
   pp-cpp-core v7.2.0, with their vectors in [`relay_link_vectors.json`](../../vectors/relay_link_vectors.json);
   paying a relay is not built yet.
