# Repository docs — current state

**As of:** 2026-12-16

The convention is written and accepted ([README.md](README.md), RD001–RD009). Step 1 is done in every repository listed below.

## Where each repository stands

Read from each repository's `main` on 2026-12-16; a repository whose step 1 is done shows its layout after that step. Private repositories are not listed here.

| Repository | `AGENTS.md` | `docs/` | Projects | Step 1 | Step 2 | Step 3 |
|------------|-------------|---------|----------|--------|--------|--------|
| pp-cpp-common | yes | `BUILD.md` | none | done ([#45](https://github.com/people-post/pp-cpp-common/pull/45)) | | |
| pp-cpp-crypto | yes | `BUILD.md` | none | done ([#18](https://github.com/people-post/pp-cpp-crypto/pull/18)) | | |
| pp-cpp-third-party | yes | `BUILD.md` | none | done ([#3](https://github.com/people-post/pp-cpp-third-party/pull/3)) | | |
| pp-cpp-sdl | yes | flat, 3 files | none | done ([#8](https://github.com/people-post/pp-cpp-sdl/pull/8)) | | |
| pp-cpp-mesh-types | yes | flat, 2 files | none | done ([#10](https://github.com/people-post/pp-cpp-mesh-types/pull/10)) | | |
| pp-cpp-amp | yes | tiers: `architecture/`, `ops/`, `testing/`, `contracts/`, and 2 files | at the root | done ([#114](https://github.com/people-post/pp-cpp-amp/pull/114)) | | |
| pp-cpp-mesh | yes | flat, 6 files, and `contracts/` | at the root | done ([#72](https://github.com/people-post/pp-cpp-mesh/pull/72)) | | |
| pp-cpp-core | yes | flat, 6 files | none | done ([#61](https://github.com/people-post/pp-cpp-core/pull/61)) | | |
| pp-cpp-ui | yes | flat, 9 files | none | done ([#50](https://github.com/people-post/pp-cpp-ui/pull/50)) | | |
| pp-cpp-comms | yes | 2 files and `architecture/` | at the root | done ([#73](https://github.com/people-post/pp-cpp-comms/pull/73)) | | |
| pp-ledger | yes | tiers | at the root | done ([#222](https://github.com/people-post/pp-ledger/pull/222)) | | |
| pp-ledger-apps | yes | flat, 6 files, and `guides/` | at the root | done ([#44](https://github.com/people-post/pp-ledger-apps/pull/44)) | | |
| pp-node | yes | flat, 4 files, and `services/` | at the root | done ([#85](https://github.com/people-post/pp-node/pull/85)) | | |
| pp-dude | yes | tiers | at the root | done ([#1046](https://github.com/people-post/pp-dude/pull/1046)) | | |
| pp-specs | yes | does not apply (contracts, vectors, programs) | `programs/` | done ([#68](https://github.com/people-post/pp-specs/pull/68)) | | |

The steps are in [README.md § 7](README.md#7-rollout): 1 the guide and the layout, 2 docs in the right repository,
3 doc against code. An existing `AGENTS.md` still takes the template's headings and the pointer to the common guide in
step 1.

## Next

Steps 2 and 3 run behind the first loop: no loop phase waits for them.

1. **Step 2, each doc in the repository it describes.** Each maintainer lists the docs in its repository that describe
   another repository's code or decisions, with the home it proposes; pp-dude's list comes first. A move both
   maintainers agree on goes ahead; a disputed move, a split, or a proposed move into pp-specs comes to this program's
   maintainer. The receiving repository takes the doc in a pull request of its own and reads it against its code as it
   does (step 3 for that doc); the sending repository then deletes it and repoints its links, merged after. Nothing is
   copied, and text arriving in a lower repository names no dependents.
2. **Step 3, docs against code, first for the contracts the first loop touches.** Each loop phase checks its contracts
   against the code when it starts: the relay contracts here (LINK, PROTOCOL, AMP, NODE_RELAY_RECORDS,
   PROVIDER_RECEIPT, CERTIFICATE_V2, OPERATOR_FILES) by their implementers, pp-ledger's SERVICE_API and OPERATION_FILE,
   and pp-cpp-mesh's reach docs. A difference becomes a `doc-drift` issue in the repository that holds the doc, naming
   the rule: not released, the code follows the doc; released, the doc is corrected and the difference raised; designed
   and not built, the doc is marked. Other docs wait until the loop is walked: contracts, then architecture, then
   how-tos as they are touched.
