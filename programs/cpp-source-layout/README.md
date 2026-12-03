# C++ source layout convention

**Status:** Proposed (in review)  
**Scope:** Every C++ repository in `people-post`, from `pp-cpp-common` up through `pp-dude`  
**Background:** Builds on pp-dude [capability-repos CR022, CR027, CR028](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md) (which extracted `pp-cpp-core` and `pp-node` without rewriting includes) and adopts the native layout already proven in `pp-cpp-common`, `pp-cpp-crypto`, `pp-cpp-amp`, `pp-cpp-mesh`, `pp-cpp-ui`, `pp-ledger` and `pp-ledger-apps`.

---

## 1. Why this convention exists

Today the C++ repositories follow two different layouts:

- **Native module layout** — `pp-cpp-common`, `pp-cpp-crypto`, `pp-cpp-amp`, `pp-cpp-mesh`, `pp-cpp-ui`, `pp-ledger` and `pp-ledger-apps`. Each organizes code by actual protocol or domain module, puts public headers under `include/<ns>/` (for libraries) and implementation + colocated unit tests under `src/`, and enforces acyclic dependencies with a module DAG.
- **Inherited `pp-dude` monolith layout** — `pp-cpp-core`, `pp-node` and `pp-dude`. These still nest code under `capabilities/<name>/src/{common,foundation,lib,domain,feature}/<name>/`.

That nested layout was a zero-include-churn staging step so capabilities could leave `pp-dude` cleanly. Now that those repositories stand on their own, keeping it creates real friction:

1. **Deep repeated paths:** `pp-node/apps/node/src/app/node/`, `pp-node/capabilities/relay/src/domain/relay/`, `pp-cpp-core/capabilities/net/src/lib/net/`.
2. **Split include namespaces across repositories:** both `pp-cpp-common` and `pp-cpp-core` claim `#include "common/..."`; both `pp-cpp-core` and `pp-dude` claim `#include "foundation/{data,platform,product}/..."`.
3. **One concept fractured across horizontal folders:** e.g. `delivery` is split across `common/chat/`, `lib/delivery/`, `domain/delivery/` and `feature/delivery/`, and `live` across `common/media/`, `lib/live/`, `domain/call_media/` and `feature/live/`, purely to preserve the old monolith's layer prefixes.
4. **Leaked origin names and namespace bridges:** `pp-cpp-core`, `pp-node` and `pp-dude` still use `namespace pbr` and `pp_browser_*` CMake helper names, requiring compatibility shims (`PbrCompat.h`, `MeshAlias.h`) to re-export `pp::` and `pp::mesh::` into `pbr::`.

This document defines one native, bottom-up layout and namespace convention for all `people-post` C++ repositories and an incremental migration order for the repositories that still carry the old layout.

---

## 2. Core rules

1. **One library repository, one include prefix (`include/<ns>/`).** A library repository installs and exposes its public headers under `include/<ns>/` (`"common/..."`, `"crypto/..."`, `"amp/..."`, `"mesh/..."`, `"ui/..."`, `"ledger/..."`, `"core/..."`, `"node/..."`) with no extra `pp/` path layer, and owns `<ns>/` exclusively. Never split an include prefix (`common/`, `foundation/`, etc.) across two repositories.
2. **Organize by module, not by abstract horizontal tier.** Drop `common/`, `foundation/`, `lib/`, `domain/` and `feature/` as folder layers. Folder names describe what the code is (`people/`, `net/`, `delivery/`, `live/`, `calls/`, `storage/`).
3. **Enforce dependency order with a checked module DAG.** Acyclic layering is enforced mechanically by a repo-local dependency check (modeled on [pp-cpp-ui `scripts/check_module_deps.py`](https://github.com/people-post/pp-cpp-ui/blob/main/scripts/check_module_deps.py)) and CMake target link edges, rather than by folder prefixes. Allowlists may only shrink; target state is an empty allowlist.
4. **Expose shared seams via `<module>/types/` (not a separate `common/` layer).** When lower or peer modules need a module's DTOs, IDs or virtual ports without linking its implementation, put those headers in `<module>/types/` and export a lightweight `<target>_types` library (modeled on [pp-cpp-mesh](https://github.com/people-post/pp-cpp-mesh) `mesh/types/`).
5. **Subdivide large modules by concrete role.** Inside a module, prefer role-named subfolders when needed:
   - `types/` — public value types, enums, IDs, ports
   - `wire/` or `codec/` — wire / on-disk serialization and validation
   - `serve/` and `client/` — answering side vs dialing/calling side of a protocol
   - `testing/` — reusable in-memory stores, fakes and test harnesses exported for consumers
   - `tests/` — module unit tests
6. **Libraries split `include/` and `src/`; applications use `src/` (plus `modules/` for future repos).**
   - A **library** repository exposes a clean public API under `include/<ns>/<module>/` and keeps private headers, `.cpp` files and unit tests under `src/<module>/`.
   - A **hybrid library + app** repository (`pp-ledger`, `pp-node`) uses the library layout (`include/<ns>/<module>/` + `src/<module>/`) for everything consumers link, and places its executables under `src/app/` gated by `PP_<REPO>_BUILD_APPS`.
   - A pure **application** repository keeps its app-specific subsystems directly under `src/<module>/` (headers beside `.cpp` files, tests in `src/<module>/tests/`). When an application incubates reusable, headless, database-agnostic modules intended to move into new library repositories later, those live in a sibling `modules/<module>/` root.
7. **Target and helper naming follows the repository.** CMake targets follow `pp_<ns>_<module>` with `pp::<ns>_<module>` aliases (e.g. `pp::core_net`, `pp::core_net_cert`). CMake helper functions use the repository's own prefix (`pp_core_*`, `pp_node_*`, `pp_dude_*`), never another repository's.
8. **Cross-module integration tests live in top-level `tests/`.** Pure unit tests live beside the code they test in `<module>/tests/`; multi-module harnesses, fixtures, visual tests, benchmarks and smokes live in top-level `tests/`.

---

## 3. C++ namespaces

Every `people-post` library and module uses a dedicated namespace under `pp::` matching its include/module name (`pp::<ns>`), with two pragmatic exceptions already established across the codebase:

- **`pp-cpp-common` stays in `pp`.** It is the universal base vocabulary (`pp::Value`, `pp::Logger`, `pp::Roe`, `pp::AppRuntime`) used in almost every translation unit. Keeping it in `pp` avoids repeating `pp::common::` everywhere.
- **`pp-cpp-ui` stays in `ui`.** It is a standalone UI engine already widely used as `ui::*` across `pp-dude` and `pp-ledger-apps`.

Putting every other repository under `pp::<ns>` gives two immediate wins:

1. **Zero bridge headers:** inside `namespace pp::core`, `namespace pp::node`, `namespace pp::dude`, or `namespace pp::<module>`, normal C++ enclosing-namespace lookup resolves `pp-cpp-common` types unqualified (`Value`, `Logger`, `AppRuntime`) and sibling libraries with a single short qualifier (`crypto::`, `amp::`, `mesh::`, `core::`, `ledger::`, `delivery::`). Compatibility shims (`PbrCompat.h`, `MeshAlias.h`) and the retired `pbr` namespace disappear completely.
2. **Zero namespace churn on extraction:** `pp-dude/modules/<mod>/` already lives in `pp::<mod>` (e.g. `pp::media`, `pp::live`, `pp::delivery`), so graduating a module into its own repository later requires no namespace rewrite.

| Repository | Current namespace(s) | Target namespace | Notes |
|------------|----------------------|------------------|-------|
| `pp-cpp-common` | `pp` (+ `pp::common`) | `pp` | Universal base vocabulary; sub-namespaces (`pp::io`, `pp::metrics`) optional |
| `pp-cpp-crypto` | `pp` | `pp::crypto` | Prevents collisions with `pp-ledger` and `pp-cpp-core` (`Types`, `Aead`, etc.) |
| `pp-cpp-amp` | `pp::amp` (+ `pp::adp`) | `pp::amp` (+ `pp::adp`) | Already adopted |
| `pp-cpp-mesh` | `pp::mesh` | `pp::mesh` | Already adopted |
| `pp-cpp-ui` | `ui` | `ui` | Already adopted (standalone engine) |
| `pp-ledger` | `pp` (+ `pp::chain_tx`, `CLI`, `httplib`) | `pp::ledger` | Prevents collisions when embedded in `pp-node` and `pp-ledger-apps` |
| `pp-cpp-core` | `pbr` | `pp::core` | Retires `pbr` and `PbrCompat.h` |
| `pp-node` | `pbr`, `pbr::{ledger,mailbox,relay}` | `pp::node`, `pp::node::{ledger,mailbox,relay}` | Retires `pbr` |
| `pp-ledger-apps` | `apps`, `apps::*`, `op` | `apps` (keep as-is) | App-private; nothing links `pp-ledger-apps` |
| `pp-dude` (`modules/`) | `pbr` | `pp::<module>` | Matches future standalone repos (`pp::media`, `pp::live`, `pp::delivery`, ...) |
| `pp-dude` (`src/`) | `pbr` | `pp::dude` | Retires `pbr` |

Namespace renames happen incrementally alongside each repository's layout migration (or on a repo's next major release) rather than all at once.

---

## 4. Canonical repository shapes

### Library repository (and hybrid library + app)

```text
<repo>/
  include/<ns>/
    types/            # optional: narrow shared vocabulary / ports
    <module_a>/       # public headers only: #include "<ns>/<module_a>/Foo.h"
    <module_b>/
  src/
    <module_a>/       # private headers + .cpp
      testing/        # optional: fakes / in-memory doubles for consumers
      tests/          # unit tests (*_test.cpp)
    <module_b>/
      serve/          # optional: protocol server end
      client/         # optional: protocol client end
      tests/
    app/              # hybrid repos only (pp-ledger, pp-node): binaries gated by PP_<REPO>_BUILD_APPS
  tests/              # cross-module integration tests, harnesses, fixtures
  cmake/
  scripts/
  docs/
  third_party/        # only when vendoring is explicitly required
```

### Application repository

```text
<repo>/
  modules/            # optional: reusable headless modules with a strict DAG (future repos)
    <module>/
      types/          # optional: DTOs & ports
      testing/        # optional: in-memory test doubles
      tests/
  src/
    <app_module>/     # app-specific subsystems (storage, ai, gui, services, ...)
      tests/
    app/              # composition root (main, bootstrap, probes)
  tests/              # cross-module / end-to-end tests
  assets/             # when applicable
  packaging/
  cmake/
  scripts/
  docs/
```

---

## 5. Bottom-up map by repository

Listed strictly from the bottom of the dependency graph upward.

### 5.1 `pp-cpp-common` (`include/common/`, `namespace pp`)

**Current state:** Already native.  
**Target convention:** Sole owner of the `common/` include prefix across the organization.

```text
pp-cpp-common/
  include/common/
    io/           # Json
    metrics/      # MetricsRegistry
    runtime/      # AppRuntime, CoordinatorThread, Owner*, RuntimeOwnerExecutor, ThreadRuntime, WorkerDispatch
    ...           # Value, ValueJson, Error, CodedFailure, ResultOrError, Logger, Module,
                  # AtomicFileWrite, BinaryPack, Serialize, ExtArea, CivilTime, Lifetime,
                  # Executors, WorkerPool, SettledWait, FiFoMap, Utilities
  src/            # exact mirror of include/common/ (move MetricsRegistry.cpp -> src/metrics/)
  tests/
```

### 5.2 `pp-cpp-crypto` (`include/crypto/`, `namespace pp::crypto`)

**Current state:** Already native (`include/crypto/`, `src/`, `tests/`).  
**Target convention:** Keep folder layout as-is; adopt `namespace pp::crypto` on the next major version.

### 5.3 `pp-cpp-amp` (`include/amp/`, `namespace pp::amp`)

**Current state:** Already native (`include/amp/{L1,L2,L3,link}/`, `src/{L1,L2,L3,link}/` with colocated `tests/`, plus `tests/{integration,perf,support}/`).  
**Target convention:** Keep as-is — reference example of protocol-layered library layout.

### 5.4 `pp-cpp-mesh` (`include/mesh/`, `namespace pp::mesh`)

**Current state:** Already native (`include/mesh/{types,host,connectivity,dht,discovery,l4,media_plane,reach,reachability,shared,testing}/`, `src/<mod>/` with `serve/` + `client/` and colocated `tests/`).  
**Target convention:** Keep as-is — reference example of `types/` seam and `serve/` vs `client/` split.

### 5.5 `pp-cpp-ui` (`include/ui/`, `namespace ui`)

**Current state:** Already native (`include/ui/<module>/`, `src/<module>/tests/`, `tests/`, strict DAG via `scripts/check_module_deps.py`).  
**Target convention:** Keep as-is — reference example of flat module layout and automated DAG enforcement.

### 5.6 `pp-ledger` (`include/ledger/`, `namespace pp::ledger` — hybrid library + app)

**Current state:** Mostly native (`include/ledger/{chain,consensus,ledger,network,operation,client,server}/`, `src/<mod>/`, `src/app/`). Both `cli` and `http` are **fully owned** by `pp-ledger` (not `third_party/`).  
**Target cleanup (when convenient):**
- Drop the redundant `lib/` wrapper:
  - `include/ledger/lib/common/` → `include/ledger/common/` and `src/lib/common/` → `src/common/`
  - `src/lib/cli/` → `src/cli/`
  - `src/lib/http/` → `src/http/` (remains isolated to `pp-http`; nodes never link HTTP)
- Adopt `namespace pp::ledger` on a major release so embedded ledger headers never collide with `pp-cpp-common` or `pp-cpp-crypto`.

### 5.7 `pp-cpp-core` (`include/core/`, `namespace pp::core`)

**Current state:** Carries `capabilities/{base,product,people,net,node}/src/{common,foundation,lib,domain}/*`, collides with `common/` and `foundation/`, uses `namespace pbr`, and retains `pp_browser_*` CMake helpers.

Utilities currently in `pp-cpp-core` (`BoundedRead`, `ByteRateLimiter`, `Iso8601`, `LengthPrefixedCodec`, `PathUtf8`, `Secret`, `HybridKem`, `FileCipher`, `Bip39`, etc.) **stay in `pp-cpp-core`** under `core/types/` and `core/crypto/`.

**Target layout:**

```text
pp-cpp-core/
  include/core/
    types/          # ProtocolIds, SchemaVersion, ServiceEndpoints, Localized, Diag, Metrics,
                    # SecureBlobStore, MeshConfig, NetworkChange, MultiaddrPeerId,
                    # BoundedRead, ByteRateLimiter, Iso8601, LengthPrefixedCodec, PathUtf8, Secret
    error/          # AppError, CurlNetworkError
    runtime/        # AppLifecycle, AppRuntimeMeshExecutors, BackgroundSyncScheduler, BackgroundActivity
    diagnostics/    # CrashDump, CrashBreadcrumbs, LogFile, RunLogBundle, OsMemory
    sockets/        # TcpSockets
    tls/            # CurlSsl, OsTls*, ContentSha256Policy, RelayClientHeader
    crypto/         # DataKeyVault, EncryptedPayload, FileCipher, HybridKem, Bip39,
                    # AttachmentContentHash, BiometricUnlock, GraceUnlock
    env/            # AppPaths, BackendTable, DeploymentProfile, ProfileRegistry,
                    # ProfileManifest, BuildInfo, AppVersion, MeshRole, Platform
    people/         # Identity, Contacts, AccountCard, AccountLocker, LinkDevice, PeerCards
      types/        # DirectoryTypes, peer key/card ports
    net/            # HTTP backend clients, registration, directory, blobs, push, client-compat
      certificate/  # network-free relay certificate target (pp::core_net_cert)
    node/           # NodeMeshServices, hosting config, self-row, org-seed admission
  src/
    <module>/       # exact mirror of include/core/<module>/, with testing/ and tests/
  cmake/            # pp_core_* helpers (replacing pp_browser_*)
  third_party/      # curl, zlib, googletest
```

**Mapping from today's `capabilities/` folders:**

| Current path | Target path |
|--------------|-------------|
| `capabilities/base/src/common/*` | `include/core/types/` + `src/types/` (`PbrCompat.h` and `MeshAlias.h` retired with `pp::core`) |
| `capabilities/base/src/foundation/{error,runtime,diagnostics,sockets,tls,crypto}/*` | `include/core/{error,runtime,diagnostics,sockets,tls,crypto}/` + `src/.../` |
| `capabilities/base/src/foundation/identity/` | retired (consumers link `pp::crypto` directly; `MultiaddrPeerId` in `core/types/`) |
| `capabilities/product/src/foundation/{data,platform,product}/*` | `include/core/env/` + `src/env/` |
| `capabilities/people/src/{common/directory,lib/people,domain/peers}/*` | `include/core/people/` (`types/` for shared directory/peer DTOs) + `src/people/` |
| `capabilities/net/src/{lib/net,domain/registration}/*` | `include/core/net/` (`certificate/` subtarget) + `src/net/` |
| `capabilities/node/src/domain/node/*` | `include/core/node/` + `src/node/` |

**Module DAG:**

```text
types → {error, runtime, diagnostics, sockets, tls, crypto} → env → people → net → node
```

Every module remains an independently linkable CMake target (`pp::core_net_cert`, `pp::core_people`, `pp::core_net`, `pp::core_node`, etc.), preserving narrow link closures for `pp-ledger-apps` and `pp-node`.

### 5.8 `pp-node` (`include/node/`, `namespace pp::node` — hybrid library + app)

**Current state:** `apps/node/src/app/node/` and `capabilities/{ledger,mailbox,relay}/src/domain/<name>/`. Because `pp-dude` links `pp-node`'s service libraries (and builds `pp-node` for desktop/labs) while `pp-node` also ships standalone node binaries, it follows the same **hybrid library + app** shape as `pp-ledger`.

**Target layout:**

```text
pp-node/
  include/node/
    ledger/           # public headers: #include "node/ledger/..."  (pp::node_ledger)
    mailbox/          # public headers: #include "node/mailbox/..." (pp::node_mailbox)
    relay/            # public headers: #include "node/relay/..."   (pp::node_relay)
  src/
    ledger/           # ledger role service implementation + tests/
    mailbox/          # mailbox service implementation + tests/
    relay/            # pp-node-plus add-on service implementation + tests/
    app/              # binaries gated by PP_NODE_BUILD_APPS: main.cpp, NodeBootstrap, NodeConfig,
                      # NodeHeartbeat, NodeMetrics, StatusHttpServer, tests/
      tools/          # pp-node-probe, pp-node-load
  config/
  packaging/
  cmake/              # pp_node_* helpers
  scripts/
  docs/
```

- Embedders (`pp-dude` or future node hosts) include public service headers via `#include "node/<service>/..."` and link selectable targets (`pp::node_ledger`, `pp::node_mailbox`, `pp::node_relay`) with `PP_NODE_BUILD_APPS=OFF` (or `ON` when also building node binaries for labs).
- `pp-node` and `pp-node-plus` share `src/app/` and differ only in which service targets are enabled at configure time.
- Keeping the include prefix `node/` cleanly separates `pp-node`'s concrete node services from `pp-cpp-core`'s shared mesh-node host layer (`core/node/`).

### 5.9 `pp-ledger-apps` (application repo, `namespace apps`)

**Current state:** Already native (`src/{core,net,online,operator,ui,apps/<name>}/`, `tests/`).  
**Target convention:** Keep as-is — reference example of a multi-binary application repository.

### 5.10 `pp-dude` (application repo, `pp::<module>` + `pp::dude`)

**Current state:** Two parallel trees — `capabilities/<cap>/src/{common,lib,domain,feature}/` and `src/{common,foundation,lib,domain,feature,gui,app}/` (`src/domain/` is already empty).

**Target layout (`modules/` + `src/`):**

`modules/` holds reusable, headless, database-agnostic modules that will move into new library repositories later; `src/` holds Dude-only application code.

```text
pp-dude/
  modules/                 # reusable, headless, DB-agnostic; strict DAG; moves to new repos later
    content/               # types/, CasStore, CasLibrary, PrivateContent, testing/, tests/
    social/                # PostEntry, PostAuthor, IPostStore, testing/, tests/
    media/                 # types/, MediaDeviceArbiter, codecs/, MediaEngine, tests/
    live/                  # types/, transport/ (call_media legs & relay attach),
                           # LiveSession, LiveEngineHandle, CallMediaSeat, SfuKeyRing,
                           # path/mobility/adaptation logic, testing/, tests/
    delivery/              # types/, wire/, transport/, outbox/, peer_access/, relay_access/, testing/, tests/
    pricing/               # codecs, promises, control families, tests/
    conversation/          # types/ (Thread, IThreadStore), groups/, keys/, admission/, testing/, tests/
    account/               # locator, OwnAccount, KnownPeople, locker/, PeopleSearch, tests/
    messaging/             # inbox/, attachments/, voice/, ConversationsHub, testing/, tests/
    calls/                 # audio/, CallSessionManager, CallStack, CallControlCodec, testing/, tests/
    broadcast/             # tickets/, announce/, BroadcastHub, viewer/broadcaster workflows, tests/

  src/                     # Dude-only application code (no redundant lib/ or feature/ wrapper)
    platform/              # Dude OS hooks, app config, i18n catalogs, SDL/Rml window host
    storage/               # SQLite schemas, migrations, SqliteThreadStore, CasIndex, at-rest binding
    ai/                    # LLM client, TurnPlanner, TurnExecutor, AgentSession, mcp/, tools/
    scan/                  # QrScanner, QrDecode
    ui/                    # theme, catalogs, ShellLayout, gestures, view models (replaces lib/ui + gui_view)
    presenters/            # headless presenters (ChatPresenter, CallPresenter, SettingsCommands)
    gui/                   # RmlUi controllers & screens (shell/, chat/, contacts/, onboarding/, scan/, avatar/)
    app/                   # main, Application, ProductStack, Bootstrap, probes/

  tests/                   # cross-module / integration tests
  android/  ios/  assets/  packaging/  cmake/  scripts/  docs/
```

**Module DAG** (matches `pp-dude`'s `PpBrowserCapabilities.cmake`, with flatter paths):

```text
pp-cpp-core (types, env, people, net, node)
  ├─► media ─► live (+ people, net)
  ├─► social (+ people)
  └─► content (+ people, net) ─► delivery ─┬─► account
                                           ├─► pricing ─► conversation ─┬─► messaging (+ account, media, social)
                                           │                            └─► calls (+ media, live)
                                           └─► broadcast (+ media, live)

src/* (Dude app) may depend on modules/*; modules/* never include src/*.
```

`cmake -S modules -DPP_MODULES=calls` continues to work for standalone headless sub-builds, replacing `cmake -S capabilities -DPP_CAPABILITIES=calls`.

---

## 6. Migration order

Migrate bottom-up, never as a single cross-repo rewrite:

1. **Agree on this convention** (this PR in `pp-specs`).
2. **`pp-cpp-common` and `pp-cpp-crypto`:** minor polish (`src/metrics/` in `pp-cpp-common`; `namespace pp::crypto` on `pp-cpp-crypto`'s next major version).
3. **`pp-cpp-core` (major release, e.g. `v1.0.0`):** collapse `capabilities/*/src/{common,foundation,lib,domain}/*` into `include/core/<mod>/` + `src/<mod>/`, adopt `namespace pp::core`, replace `pp_browser_*` with `pp_core_*`, add `scripts/check/check_module_deps.py`. Only three consumers (`pp-node`, `pp-dude`, `pp-ledger-apps`) need an include/namespace update when bumping the pin.
4. **`pp-node`:** bump to `pp-cpp-core` `v1.0.0`, adopt `namespace pp::node`, and move `capabilities/{ledger,mailbox,relay}/src/domain/*/` into `include/node/<service>/` + `src/<service>/` and `apps/node/src/app/node/` into `src/app/` in one PR.
5. **`pp-ledger` (when convenient):** drop the `lib/` wrapper (`common/`, `cli/`, `http/`) and adopt `namespace pp::ledger` on a major release.
6. **`pp-dude`:** bump to `pp-cpp-core` `v1.0.0`, then flatten one capability at a time into `modules/<name>/` with `namespace pp::<name>` (smallest first: `pricing`, `social`, `content`, `media`, `broadcast`, `account`, `live`, `conversation`, `delivery`, `calls`, `messaging`), and finally remove the `lib/` / `domain/` / `feature/` wrappers inside `src/` under `namespace pp::dude`.
