# Repository docs — current state

**As of:** 2026-12-15

The convention is written ([README.md](README.md)). RD005, the common agent guide, and RD009, independent projects,
wait for acceptance. No
repository has started the rollout.

## Where each repository stands

Read from each repository's `main` on 2026-12-15, before any step. Private repositories are not listed here.

| Repository | `AGENTS.md` | `docs/` | Projects | Step 1 | Step 2 | Step 3 |
|------------|-------------|---------|----------|--------|--------|--------|
| pp-cpp-common | no | `BUILD.md` | none | | | |
| pp-cpp-crypto | no | `BUILD.md` | none | | | |
| pp-cpp-third-party | no | `BUILD.md` | none | | | |
| pp-cpp-sdl | no | flat, 3 files | none | | | |
| pp-cpp-mesh-types | yes | flat, 2 files | none | | | |
| pp-cpp-amp | no | flat, 13 files, with its design, decisions and status among them | none | | | |
| pp-cpp-mesh | no | flat, 6 files, and `contracts/` | under `docs/projects/` | | | |
| pp-cpp-core | yes | `BUILD.md` and `capabilities/` | none | | | |
| pp-cpp-ui | yes | flat, 8 files, and `plans/` | none | | | |
| pp-cpp-comms | no | 2 files and `architecture/` | under `docs/projects/` | | | |
| pp-ledger | yes | tiers | at the root | | | |
| pp-ledger-apps | no | flat | at the root | | | |
| pp-node | no | flat, 4 files, and `services/` | at the root | | | |
| pp-dude | yes | tiers | at the root | | | |
| pp-specs | yes | does not apply (contracts, vectors, programs) | `programs/` | | | |

The steps are in [README.md § 7](README.md#7-rollout): 1 the guide and the layout, 2 docs in the right repository,
3 doc against code. An existing `AGENTS.md` still takes the template's headings and the pointer to the common guide in
step 1.

## Next

1. Hongwei: accept or change RD005, the common guide's rules and suggestions, and RD009.
2. Step 1 in every repository.
