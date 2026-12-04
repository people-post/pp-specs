# Cards

**Status:** Design, in review; nothing here is built yet ([CURRENT_STATE.md](CURRENT_STATE.md)).  
**Owner:** Hongwei + agents  
**Home:** here, as a program that spans repositories (pp-browser
[capability-repos CR025](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md#cr025--documentation-lives-with-what-it-describes-pp-specs-public-holds-shared-contracts-vectors-and-cross-repo-programs)).  
**Parts:** the app (pp-dude: sharing a contact), the ledger's apps (pp-ledger-apps: key cards, operations,
certificates), pp-ledger (`pp-client`), pp-node (operator files).

## One-line goal

One way to hand someone who you are, and one set of files for what people sign and certify together, the same in every
app: a `.ppcard` that is easy to share and safe to open, keys signed by themselves, certificates that verify
themselves.

## Files

| File | What's in it |
|---|---|
| [DECISIONS.md](DECISIONS.md) | SC001–SC009: accepted, proposed and open |
| [CURRENT_STATE.md](CURRENT_STATE.md) | What's settled, what's open, the steps |
| [contracts/sharing](../../contracts/sharing/README.md) | The contract: the card and the shared files |
