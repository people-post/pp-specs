# C++ source layout — decisions

Rationale for [README.md](README.md). An entry is **Accepted** when Hongwei agreed it, **Proposed** while the program
is in review. Decisions in other projects are cited with their project, since ids repeat.

PB = pp-dude (formerly pp-browser) `projects/` and `docs/` (links are absolute, on `main`).

## CS001 — Organize by module under one include prefix per repository

**Date:** 2026-12-02  
**Status:** Proposed  
**Decision:** Every C++ repository owns one include prefix (`common/`, `crypto/`, `amp/`, `mesh/`, `ui/`, `ledger/`,
`core/`, `node/`) and organizes its code by module (`people/`, `net/`, `delivery/`, `live/`), not by horizontal tier
(`common/`, `foundation/`, `lib/`, `domain/`, `feature/`). The order between modules is a checked DAG
(`check_module_deps.py`, CMake link edges), whose allowlist only shrinks.  
**Supersedes:** PB [SRC_LAYOUT](https://github.com/people-post/pp-dude/blob/main/docs/architecture/SRC_LAYOUT.md)'s
layer folders and dependency rule (`app → gui → feature → domain → lib → foundation → common`), once each repository
has moved; the staging step of PB capability-repos
[CR022](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md) and CR027/CR028
(capabilities extracted with their include paths unchanged). PB F008's direction stays: the app's `src/gui/` sits above
the modules and nothing below includes it.  
**Rationale:** The tier folders were a zero-churn way to leave pp-dude. Kept, they repeat paths
(`capabilities/net/src/lib/net/`), split one concept across four folders, and let two repositories claim one prefix
(`common/` is pp-cpp-common's and pp-cpp-core's; `foundation/` is pp-cpp-core's and pp-dude's).  
**Alternatives rejected:** keeping the tiers inside each repository (the collisions and the repeated paths stay); one
`pp/` prefix for every repository (an extra path level, and still no owner per prefix).

## CS002 — Namespaces: `pp::<ns>` per repository or module; `pbr` retired

**Date:** 2026-12-02  
**Status:** Proposed  
**Decision:** Each library and module uses `pp::<ns>` matching its include prefix (`pp::core`, `pp::node`,
`pp::crypto`, `pp::ledger`, `pp::<module>` in pp-dude's `modules/`, `pp::dude` for its `src/`). Two exceptions stay:
pp-cpp-common in `pp` (the base vocabulary every file uses) and pp-cpp-ui in `ui`. `pbr`, `PbrCompat.h` and
`MeshAlias.h` go as each repository moves; a repository renames on a major release.  
**Rationale:** Inside `pp::<ns>`, pp-cpp-common's names resolve unqualified and a sibling takes one short qualifier, so
no bridge header is needed; pp-ledger and pp-cpp-crypto stop colliding with pp-cpp-common when embedded.  
**Alternatives rejected:** `pp::common` for pp-cpp-common (a qualifier in nearly every line); keeping `pbr` (the bridges
stay forever).

## CS003 — Inside a module, `hub/` holds the lifecycle owners; `types/` stays pure

**Date:** 2026-12-02  
**Status:** Proposed (Hongwei chose this option, 2026-12-02)  
**Decision:** Dropping the tiers keeps the two rules they carried inside a capability:
- What owns a runtime, thread, timer, hub or session (today's `feature/`) lives in `<module>/hub/`. Nothing else in the
  module, and no lower module, includes it. Engines, stores, clients and workflows (today's `lib/` and `domain/`) own no
  lifecycle.
- `<module>/types/` includes only `types/` headers (its own and lower modules') and the libraries' vocabulary
  (pp-cpp-common, pp-cpp-crypto, `mesh/types/`), as `common/` may today.

`check_module_deps.py` checks both with the module DAG, and replaces `check_base_includes.sh`,
`check_domain_includes.sh` and `check_feature_includes.sh`.  
**Rationale:** Those rules are what the tiers were for: who may own lifetimes and threads (PB
[OWNERSHIP](https://github.com/people-post/pp-dude/blob/main/docs/architecture/OWNERSHIP.md),
[THREADING](https://github.com/people-post/pp-dude/blob/main/docs/architecture/THREADING.md)), and a vocabulary any
peer may include without linking an implementation. A module DAG alone checks neither.  
**Alternatives rejected:** dropping both rules with the folders (lifecycle code would spread through every module, and
the three checks would go with nothing in their place); keeping `lib/` / `domain/` / `feature/` as subfolders of each
module (three levels where two roles matter).

## CS004 — pp-cpp-core: `base/` for helpers, `types/` for vocabulary, `product/` beside people

**Date:** 2026-12-02  
**Status:** Accepted (Hongwei, 2026-12-02)  
**Decision:** In `include/core/`:
- `types/` holds vocabulary and ports only (`ProtocolIds`, `SchemaVersion`, `ServiceEndpoints`, `MeshConfig`,
  `SecureBlobStore`, `IPushDeviceRegistrar`), as rule 4 defines `types/` everywhere.
- `base/` holds the small helpers (`BoundedRead`, `ByteRateLimiter`, `Iso8601`, `LengthPrefixedCodec`, `PathUtf8`,
  `Secret`, the `Diag` and `Metrics` log channels), continuing today's `base` capability.
- `product/` keeps the name of today's `product` capability (PB CR028: the apps' shared product base): what a running
  app is (its paths, deployment and backends, profiles, version and build, mesh role, platform hooks). It sits beside
  `people`, not below it: people, net and node never depend on it.

**Rationale:** One meaning per folder name. `env` read as environment variables, and `app` would clash with
`src/app/`. A chain `… → product → people` would let people use the product base, pulling it into pp-ledger-apps'
operator app, which links people and net without it (PB CR027).  
**Alternatives rejected:** helpers in `types/` (two meanings for one name); `util/` (SRC_LAYOUT avoids grab-bag names);
`env/`, `app/`.

## CS005 — A migrating library moves paths and namespace first, the public header split after

**Date:** 2026-12-02  
**Status:** Proposed (Hongwei chose this option, 2026-12-02)  
**Decision:** A library leaving the capabilities layout (pp-cpp-core, pp-node) first moves every file to its final
`<ns>/<module>/` path with its headers beside its sources under one include root, and adopts its namespace. It then
moves public headers to `include/<ns>/<module>/` module by module.  
**Rationale:** Consumers include `"core/<module>/Foo.h"` either way, so the later split changes nothing for them, and
the major release stays a mechanical move instead of a public-or-private judgment on every header at once.  
**Alternatives rejected:** splitting `include/` and `src/` in the same release (hundreds of judgments inside a rename,
in one review).

## CS006 — pp-dude moves one module at a time, storage behind ports first

**Date:** 2026-12-02  
**Status:** Proposed (Hongwei chose this option, 2026-12-02)  
**Decision:**
- A capability moves into `modules/` only once it reaches storage through ports (`IThreadStore`, `IObjectIndex`). The
  SQLite implementations stay in the app's `src/storage/`. Delivery's sessions, envelopes and relay client, and parts of
  messaging and conversation, are the ones still to put behind ports.
- Each move is one PR made by a script committed with it (`git mv` plus the include and namespace rewrite), with no hand
  edits mixed in. Its commit goes into `.git-blame-ignore-revs`. It lands at an announced time, after the open PRs that
  touch the module are merged or rebased.
- The `src/gui/` and `src/ui/` part is agreed with their owner (Kenneth) before it starts.

**Rationale:** A module that will become its own repository cannot carry the app's database. A scripted rename is
reviewable by its script and repeatable on a rebase, and an announced time keeps others' PRs from resolving renames by
hand.  
**Alternatives rejected:** moving every capability in one PR (no review, and every open PR conflicts); hand-edited moves
(a rename and a behavior change mixed in one diff).
