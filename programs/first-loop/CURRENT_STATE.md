# The first loop — current state

**As of:** 2026-12-21

The design is accepted (FL001–FL012; FL015, the relay holding membership, accepted 2026-12-21 and not built: what
the rows below say of invites is as merged, before it). FL016, the owner's status and members over Amp, is accepted
and not built
([OWNER_STATUS.md](../../contracts/relay/OWNER_STATUS.md)). fl1 to fl4 are built: every step of the loop has its code merged on each
repository's main and tagged. What is left before the walk (fl5) is releases and a ledger network to pay on. The rows
below are what is merged as of this date.

| Step | Works today | Missing |
|------|-------------|---------|
| The owner runs a node | One binary in two builds; the relay role with invites, receipts and a mailbox; packages for amd64 and arm64 on Debian 12 with one container manifest (pp-node hn1); the first-run page with its PIN, reset and claim code, and the claim at the node (pp-node hn2); the claim from the app, with an operator key per node (pp-dude on5; pp-cpp-core v7.4.0); reach at home: the router mapping and its verdict, the relayed rung for a node no router maps, and the node's relays published in its directory row, its link and its claim code (pp-cpp-mesh v14.2.0, pp-cpp-core v7.7.0, pp-node hn5 in lib-v3.7.0). Released for operators: pp-node v11.0.0 | A product release with home reach and payment (pp-node 11.1.0, on main); a status the owner can read (pp-node hn3) |
| They talk through it | The app's engine: a node added by its link, the owner registered without an invite, friends by an invite, messages through the node, the record of which relays carried a message, and a home node dialled through the relays its claim code or link names (pp-cpp-comms v0.36.0); the screens to add, list and claim your own nodes, "Via your node", and inviting and joining, built plain (pp-dude on1–on5; in pp-dude 1.2.0-rc.3) | The arranged layouts (on6). Calls do not use the shared node and are outside this loop (FL009) |
| The friend pays the owner | The contract, [paying a relay](../../contracts/relay/PAYMENT.md) (FL011, FL012), with its vectors in pp-specs v1.7.0; its codecs, client calls and the `payment` registration state in pp-cpp-core v7.9.0; the owner's signed offer, the quote, the watcher, the credit at finality and admission once the payment is in a block in pp-node (lib-v3.7.1); the ledger's read of transfers to an account, final and not yet final, and a named code for a duplicate (pp-ledger lib-v4.5.0); the app's calls (pp-cpp-comms v0.37.0) and screens: the owner's price, the friend's "what to pay" as text to copy, "waiting for a payment" (pp-dude 1.2.0-rc.3); the wallet takes a pasted payment request (pp-ledger-apps main) | A ledger network on the lib-v4 format to pay on, with a one-hour finality bound; a wallet candidate built for it, with copy for its account number and network id; the product release above. Locally the whole payment has run end to end on a throwaway ledger (pp-node's relay-payment smoke): admitted about half a minute after paying, credited an hour later |

## Next

1. The walk (fl5) waits on: the ledger network's new genesis on lib-v4; the wallet candidate that pays on it; pp-node
   11.1.0 for operators; and the owner's status page (hn3). pp-dude's release candidate with the app's side is out
   (1.2.0-rc.3).
2. The walk's ledger accounts come from people the friend already knows, by the chain's own record for a new user
   account, with no faucet and no shell: the wallet gets "Open an account for someone" (pick the person's key card, a
   free number and an amount; sign from your own account), in the same candidate. The operator's wallet account is
   topped up once from the reserve with the Reserve app and opens the owner's account; the owner opens the friend's.
3. After the walk, one contract change folds three items found while building: the relay says which ledger network
   it takes payment on (the owner then types only the account number), `offer-set` refuses a `pay_to` account that
   does not exist, and the relay reports its limits, together with the limits of the next phase's files (today an
   app shows the held offer's limits or NR007's defaults).
