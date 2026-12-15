# The first loop — current state

**As of:** 2026-12-15

No phase has started. The rows below are what each repository's maintainers reported on 2026-12-15; each phase checks
its row against the code when it starts.

| Step | Works today | Missing |
|------|-------------|---------|
| The owner runs a node | One binary in two builds; the relay role with invites, receipts and a mailbox; relaying of calls; a Linux amd64 package and a container image; the node's link printed by a shell command | A Linux arm64 package; a guided first run; the link as a QR code; reachability behind a home router and a check for it; a status the owner can read |
| They talk through it | The app's engine: a node added by its link, the owner registered without an invite, friends by an invite, messages and calls through the node | Every screen: adding the node, inviting and joining, a sign that the node was used |
| The friend pays the owner | The ledger's plain transfer with a free reference field and a guard against duplicates; finality that a service can read; a wallet app | A price at the node; the payment reference; the node's watcher, credit and admission; "what to pay" in the app; scan and pay in the wallet app. No payment is checked anywhere today |

## Next

1. Hongwei: accept or change FL004–FL008.
2. fl1 and fl2 start; the fl3 design starts beside them.
