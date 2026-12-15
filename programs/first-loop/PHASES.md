# The first loop — phases

Ordering only; status lives in [CURRENT_STATE.md](CURRENT_STATE.md). Design: [README.md](README.md).

fl1 and fl2 are in different repositories and can run side by side. The design work of fl3 and the reference contract
of fl4 can start early; their building follows the order below (FL004).

- [ ] **fl1 The app's screens** (pp-dude). Add a node by its link (paste or scan), invite a friend and join, a sign
  that a message or a call went through the node. *Shows:* two people talk through a node that an operator started
  from a shell.
- [ ] **fl2 Getting and starting a node** (pp-node). The Linux arm64 package; the guided first run; the link as a QR
  code; a status the owner can read. *Shows:* a person who is not an expert starts a node, on a network where it can
  already be reached.
- [ ] **fl3 Reachability at home** (the mesh, pp-node). The design and its decision first, then the build, and the
  plain "cannot be reached" check. *Shows:* the same person starts a node behind an ordinary home router.
- [ ] **fl4 Payment** (this repository, pp-node, pp-dude, pp-ledger-apps, pp-ledger). The reference contract here; the
  price, the watcher, the credit and admission in pp-node; "what to pay" in the app; scan and pay in the wallet app;
  what the ledger must add for a transfer to carry and be found by its reference. *Shows:* a friend's registration is
  extended once the payment is final, and refused without it.
- [ ] **fl5 The whole loop.** Two people who are not experts go round it without a shell. What was hard is written
  down, and the next loop is chosen from it.
