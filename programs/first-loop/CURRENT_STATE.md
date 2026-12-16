# The first loop — current state

**As of:** 2026-12-16

The design is accepted (FL001–FL011). The designs of the first three phases are written and accepted (2026-12-15):
pp-node's home-node, pp-cpp-mesh's home-reach, and pp-dude's screens. Nothing is built yet.

The rows below are what each repository's maintainers reported on 2026-12-15, corrected by what the phase designs
found; each phase checks its row against the code when it starts.

| Step | Works today | Missing |
|------|-------------|---------|
| The owner runs a node | One binary in two builds; the relay role with invites, receipts and a mailbox; a Linux amd64 package and a container image; the node's link and its certificate made from a shell | The arm64 container image; the first-run page; the claim from the app; reachability behind a home router and its verdict; a status the owner can read |
| They talk through it | The app's engine: a node added by its link, the owner registered without an invite, friends by an invite, messages through the node | Every screen: claiming or adding the node, its status, inviting and joining; the record of which relay carried a message, and its sign. Calls do not use the shared node and are outside this loop (FL009) |
| The friend pays the owner | The ledger's plain transfer with a free reference field and a guard against duplicates; finality that a service can read; a wallet app | A price at the node; the payment reference; the node's watcher, credit and admission; "what to pay" in the app; scan and pay in the wallet app. No payment is checked anywhere today |

## Next

1. fl1 and fl2 are built; fl3 follows in the mesh's next two releases.
2. The three contracts are written and accepted (2026-12-16): the
   [claim](../../contracts/relay/CLAIM.md) (fl2), the [link](../../contracts/relay/LINK.md) with relay names (fl3),
   and [paying a relay](../../contracts/relay/PAYMENT.md) (fl4). None is built yet.
