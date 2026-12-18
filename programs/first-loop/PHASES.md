# The first loop — phases

Ordering only; status lives in [CURRENT_STATE.md](CURRENT_STATE.md). Design: [README.md](README.md).

fl1 and fl2 are in different repositories and can run side by side. The design work of fl3 and the reference contract
of fl4 can start early; their building follows the order below (FL004). fl6 is designed while fl4 and fl5 finish;
it neither waits for fl5 nor holds it (FL013).

- [ ] **fl1 The app's screens** (pp-dude, and the engine's record in pp-cpp-comms). Claim a node or add one by its
  link, and see its status; invite a friend and join, built plain first and arranged by the app's design after; a sign
  that a message went through the node, with the record of which relay carried it. *Shows:* two people exchange
  messages through a node that an operator started from a shell.
- [ ] **fl2 Getting and starting a node** (pp-node, and the claim contract here). The container image for arm64 and
  amd64; the first-run page; the claim; the owner's status. *Shows:* a person who is not an expert starts a node from a
  home server's screens and claims it from the app, on a network where it can already be reached.
- [ ] **fl3 Reachability at home** (pp-cpp-mesh, pp-node, and the link contract here). The router's port protocols,
  reach through two reachable nodes, the verdict with its reason; the node's link carries the names of the nodes it is
  parked on. *Shows:* the same person starts a node behind an ordinary home router.
- [ ] **fl4 Payment** (this repository, pp-cpp-core, pp-node, pp-dude, pp-ledger-apps, pp-ledger). The contract here
  ([paying a relay](../../contracts/relay/PAYMENT.md), FL011); its codecs and client calls in pp-cpp-core; serving
  the owner's offer, the quote, the watcher, the paid time and admission in pp-node; the owner's price and the
  friend's "what to pay" in the app; taking the payment request in the wallet app; what the ledger must add for a
  transfer to carry and be found by its reference. *Shows:* a friend is admitted once the
  payment is in a block, the registration is extended once it is final, and it is refused without a payment.
- [ ] **fl5 The whole loop.** Two people who are not experts go round it without a shell. What was hard is written
  down, and the next loop is chosen from it.
- [ ] **fl6 Files through the node** (the contract here, pp-node, pp-cpp-core, pp-cpp-comms, pp-dude; FL013,
  FL014). The node's store ([the contract](../../contracts/relay/STORE.md)): blobs with an id that proves their
  bytes, held with a lifetime against a quota; the calls to hold, put, get and let go over the node's transport; the
  message's new file reference and the card entry that says a device understands it; the app's choice of where a
  file goes. *Shows:* a photo sent between the two is fetched from their node while the sender is offline, and still
  arrives when the node cannot serve it.
