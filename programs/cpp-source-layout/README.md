# C++ source layout convention

**Status:** Proposed (for review)  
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
3. **One concept fractured across horizontal folders:** e.g. `delivery` is split across `common/chat/`, `lib/delivery/`, `domain/delivery/` and `feature/delivery/` purely to preserve the old monolith's layer prefixes.
4. **Leaked origin names:** `pp-cpp-core` still carries `pp_browser_*` CMake helper names and `PbrCompat.h` shims.

This document defines one native, bottom-up layout convention for all `people-post` C++ repositories and a step-by-step migration order for the three repositories that still carry the old layout.

---

## 2. Core rules

1. **One library repository, one include prefix.** A library repository installs and exposes its public headers under `include/<ns>/` and owns `<ns>/` exclusively. Never split an include prefix (`common/`, `foundation/`, etc.) across two repositories.
2. **Organize by module, not by abstract horizontal tier.** Drop `common/`, `foundation/`, `lib/`, `domain/` and `feature/` as folder layers. Folder names describe what the code is (`people/`, `net/`, `delivery/`, `calls/`, `storage/`).
3. **Enforce dependency order with a checked module DAG.** Acyclic layering is enforced mechanically by a repo-local dependency check (modeled on [pp-cpp-ui `scripts/check_module_deps.py`](https://github.com/people-post/pp-cpp-ui/blob/main/scripts/check_module_deps.py)) and CMake target link edges, rather than by folder prefixes. Allowlists may only shrink; target state is an empty allowlist.
4. **Expose shared seams via `<module>/types/` (not a separate `common/` layer).** When lower or peer modules need a module's DTOs, IDs or virtual ports without linking its implementation, put those headers in `<module>/types/` and export a lightweight `<target>_types` library (modeled on [pp-cpp-mesh](https://github.com/people-post/pp-cpp-mesh) `mesh/types/`).
5. **Subdivide large modules by concrete role.** Inside a module, prefer role-named subfolders when needed:
   - `types/` — public value types, enums, IDs, ports
   - `wire/` or `codec/` — wire / on-disk serialization and validation
   - `serve/` and `client/` — answering side vs dialing/calling side of a protocol
   - `testing/` — reusable in-memory stores, fakes and test harnesses exported for consumers
   - `tests/` — module unit tests
6. **Libraries split `include/` and `src/`; applications do not need `include/`.**
   - A **library** repository exposes a clean public API under `include/<ns>/<module>/` and keeps private headers, `.cpp` files and unit tests under `src/<module>/`.
   - An **application** repository keeps its internal modules directly under `src/<module>/` (headers beside `.cpp` files, tests in `src/<module>/tests/`). If an application also incubates reusable, headless, database-agnostic modules that may later extract into a library, those may live in a sibling `modules/<module>/` root.
7. **Target and helper naming follows the repository.** CMake targets follow `pp_<ns>_<module>` with `pp::<ns>_<module>` aliases (e.g. `pp::core_net`, `pp::core_net_cert`). CMake helper functions use the repository's own prefix (`pp_core_*`, `pp_node_*`, `pp_dude_*`), never another repository's.
8. **Cross-module integration tests live in top-level `tests/`.** Pure unit tests live beside the code they test in `<module>/tests/`; multi-module harnesses, fixtures, visual tests, benchmarks and smokes live in top-level `tests/`.

---

## 3. Canonical repository shapes

### Library repository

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
  tests/              # cross-module integration tests, harnesses, fixtures
  cmake/
  scripts/
  docs/
  third_party/        # only when vendoring is explicitly required
```

### Application repository

```text
<repo>/
  modules/            # optional: reusable headless modules with a strict DAG (extractable later)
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

## 4. Bottom-up map by repository

Listed strictly from the bottom of the dependency graph upward.

### 4.1 `pp-cpp-common` (`include/common/`, namespace `pp`)

**Current state:** Already native.  
**Target convention:** Sole owner of the `common/` include prefix across the entire organization.

```text
pp-cpp-common/
  include/common/
    io/           # Json, AtomicFileWrite, BoundedRead*, PathUtf8*
    wire/         # BinaryPack, Serialize, ExtArea, LengthPrefixedCodec*
    metrics/      # MetricsRegistry
    runtime/      # Executors, WorkerPool, AppRuntime, CoordinatorThread, Owner*
    ...           # Value, Error, CodedFailure, ResultOrError, Logger, Module,
                  # CivilTime, Lifetime, Utilities, ByteRateLimiter*, Iso8601*, Secret*
  src/            # exact mirror of include/common/ (move MetricsRegistry.cpp -> src/metrics/)
  tests/
```

`*` Product-agnostic utilities currently in `pp-cpp-core/capabilities/base/src/common/` are candidates to move down here opportunistically so `pp-cpp-core` does not keep a second `common/` tree. `PbrCompat.h` retires once `pbr::` legacy aliases are no longer needed.

### 4.2 `pp-cpp-crypto` (`include/crypto/`, namespace `pp`)

**Current state:** Already native (`include/crypto/`, `src/`, `tests/`).  
**Target convention:** Keep as-is. Pure, product-agnostic cryptographic primitives currently in `pp-cpp-core` (e.g. `HybridKem`, `FileCipher`, `Bip39`) may move down here if a second non-core consumer (such as `pp-ledger`) needs them; vault and OS-unlock policy stay above.

### 4.3 `pp-cpp-amp` (`include/amp/`)

**Current state:** Already native (`include/amp/{L1,L2,L3,link}/`, `src/{L1,L2,L3,link}/` with colocated `tests/`, plus `tests/{integration,perf,support}/`).  
**Target convention:** Keep as-is — reference example of protocol-layered library layout.

### 4.4 `pp-cpp-mesh` (`include/mesh/`)

**Current state:** Already native (`include/mesh/{types,host,connectivity,dht,discovery,l4,media_plane,reach,reachability,shared,testing}/`, `src/<mod>/` with `serve/` + `client/` and colocated `tests/`).  
**Target convention:** Keep as-is — reference example of `types/` seam and `serve/` vs `client/` split.

### 4.5 `pp-cpp-ui` (`include/ui/`)

**Current state:** Already native (`include/ui/<module>/`, `src/<module>/tests/`, `tests/`, strict DAG via `scripts/check_module_deps.py`).  
**Target convention:** Keep as-is — reference example of flat module layout and automated DAG enforcement.

### 4.6 `pp-ledger` (`include/ledger/`)

**Current state:** Mostly native (`include/ledger/{chain,consensus,ledger,network,operation,client,server}/`, `src/<mod>/`, `src/app/`).  
**Minor cleanup (when convenient):**
- Flatten `include/ledger/lib/common/` → `include/ledger/common/` and `src/lib/common/` → `src/common/`.
- Move vendored `src/lib/{cli,http}` under `third_party/`.

### 4.7 `pp-cpp-core` (`include/core/`)

**Current state:** Carries `capabilities/{base,product,people,net,node}/src/{common,foundation,lib,domain}/*`, collides with `common/` and `foundation/`, and retains `pp_browser_*` CMake helpers.

**Target layout:**

```text
pp-cpp-core/
  include/core/
    types/          # ProtocolIds, SchemaVersion, ServiceEndpoints, Localized,
                    # Diag, Metrics, SecureBlobStore, MeshConfig, NetworkChange
    error/          # AppError, CurlNetworkError
    runtime/        # AppLifecycle, AppRuntimeMeshExecutors, BackgroundSyncScheduler, BackgroundActivity
    diagnostics/    # CrashDump, CrashBreadcrumbs, LogFile, RunLogBundle, OsMemory
    sockets/        # TcpSockets
    tls/            # CurlSsl, OsTls*, ContentSha256Policy, RelayClientHeader
    crypto/         # DataKeyVault, EncryptedPayload, FileCipher, HybridKem,
                    # AttachmentContentHash, BiometricUnlock, GraceUnlock
    env/            # AppPaths, BackendTable, DeploymentProfile, ProfileRegistry,
                    # ProfileManifest, BuildInfo, AppVersion, MeshRole, Platform
    people/         # Identity, Contacts, AccountCard, AccountLocker, LinkDevice,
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
| `capabilities/base/src/common/*` | `include/core/types/` + `src/types/` (product-agnostic utils move to `pp-cpp-common`) |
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

### 4.8 `pp-node` (application repo)

**Current state:** `apps/node/src/app/node/` and `capabilities/{ledger,mailbox,relay}/src/domain/<name>/`.

**Target layout:**

```text
pp-node/
  src/
    node/             # main.cpp, NodeBootstrap, NodeConfig, NodeHeartbeat,
                      # NodeMetrics, StatusHttpServer, tests/
    services/
      ledger/         # ledger role service + tests/
      mailbox/        # mailbox service + tests/
      relay/          # pp-node-plus add-on service + tests/
    tools/            # pp-node-probe, pp-node-load
  config/
  packaging/
  scripts/
  docs/
```

`pp-node` and `pp-node-plus` share `src/node/` and differ only in which `src/services/*` targets are enabled at configure time.

### 4.9 `pp-ledger-apps` (application repo)

**Current state:** Already native (`src/{core,net,online,operator,ui,apps/<name>}/`, `tests/`).  
**Target convention:** Keep as-is — reference example of a multi-binary application repository.

### 4.10 `pp-dude` (application repo)

**Current state:** Two parallel trees — `capabilities/<cap>/src/{common,lib,domain,feature}/` and `src/{common,foundation,lib,domain,feature,gui,app}/` (`src/domain/` is already empty).

**Target layout (recommended — `modules/` + `src/`):**

```text
pp-dude/
  modules/                 # reusable, headless, DB-agnostic; strict DAG; extractable later
    content/               # types/, CasStore, CasLibrary, PrivateContent, testing/, tests/
    social/                # PostEntry, PostAuthor, IPostStore, testing/, tests/
    media/                 # types/, MediaDeviceArbiter, codecs/, MediaEngine, tests/
    delivery/              # types/, wire/, transport/, outbox/, peer_access/, relay_access/, testing/, tests/
    pricing/               # codecs, promises, control families, tests/
    conversation/          # types/ (Thread, IThreadStore), groups/, keys/, admission/, testing/, tests/
    account/               # locator, OwnAccount, KnownPeople, locker/, PeopleSearch, tests/
    messaging/             # inbox/, attachments/, voice/, ConversationsHub, testing/, tests/
    calls/                 # types/, audio/, media_transport/, CallSessionManager, testing/, tests/
    broadcast/             # tickets/, announce/, BroadcastHub, tests/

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

**Module DAG (unchanged semantics from capability-repos, simpler paths):**

```text
pp-cpp-core ─► content, social, media
            ─► delivery ─► pricing ─► conversation ─┬─► account ─► messaging (+ content, social, media)
                                                    └─► calls ─► broadcast (+ media)
src/* (Dude app) may depend on modules/*; modules/* never include src/*.
```

`cmake -S modules -DPP_MODULES=calls` continues to work for standalone headless sub-builds, replacing `cmake -S capabilities -DPP_CAPABILITIES=calls`.

---

## 5. Migration order

Migrate bottom-up, never as a single cross-repo rewrite:

1. **Agree on this convention** (this PR in `pp-specs`).
2. **`pp-cpp-common` and `pp-cpp-crypto`:** minor polish only (`src/metrics/`, opportunistically adopt product-agnostic utilities from `pp-cpp-core`).
3. **`pp-cpp-core` (major release, e.g. `v1.0.0`):** collapse `capabilities/*/src/{common,foundation,lib,domain}/*` into `include/core/<mod>/` + `src/<mod>/`, replace `pp_browser_*` with `pp_core_*`, add `scripts/check/check_module_deps.py`. Only three consumers (`pp-node`, `pp-dude`, `pp-ledger-apps`) need an include-path update when bumping the pin.
4. **`pp-node`:** bump to `pp-cpp-core` `v1.0.0` and flatten `apps/node/src/app/node/` + `capabilities/*/src/domain/*/` into `src/{node,services,tools}/` in one PR.
5. **`pp-dude`:** bump to `pp-cpp-core` `v1.0.0`, then flatten one capability at a time into `modules/<name>/` (smallest first: `pricing`, `social`, `content`, `media`, `broadcast`, `account`, `conversation`, `delivery`, `calls`, `messaging`), and finally remove the `lib/` / `domain/` / `feature/` wrappers inside `src/`.

---

## 6. Open questions for review

1. **Include prefix for `pp-cpp-core`:** `"core/..."` (consistent with `"common/..."`, `"crypto/..."`, `"amp/..."`, `"mesh/..."`, `"ui/..."`, `"ledger/..."`) vs a vendor prefix like `"pp/core/..."`?
2. **`pp-dude` root split:** keep `modules/` + `src/` (clear visual line between extractable headless modules and Dude-only app code, plus standalone `cmake -S modules`), or merge everything under a single `src/` root governed purely by `check_module_deps.py`?
3. **Utilities moving down from `pp-cpp-core`:** confirm which files from `capabilities/base/src/common/` (`BoundedRead`, `ByteRateLimiter`, `Iso8601`, `LengthPrefixedCodec`, `PathUtf8`, `Secret`) and `foundation/crypto/` (`HybridKem`, `FileCipher`, `Bip39`) should move into `pp-cpp-common` / `pp-cpp-crypto` before `pp-cpp-core` `v1.0.0`, vs staying in `core/types/` and `core/crypto/`.
4. **Module name `core/env/`:** is `env/` the clearest name for what `capabilities/product` holds today (`AppPaths`, `BackendTable`, `DeploymentProfile`, `ProfileRegistry`, `BuildInfo`, `AppVersion`, `MeshRole`), or do we prefer `app_env/` or `runtime_env/` or keeping `product/`?
