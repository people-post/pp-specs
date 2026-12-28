# C++ source layout convention

**Status:** Accepted: sections 1–6 (Hongwei, 2026-12-02; [DECISIONS.md](DECISIONS.md) CS001–CS006), section 7, the build (2026-12-03; CS007–CS012), section 8, building pp inside another project (2026-12-11; CS013–CS019), section 9, where third-party code lives (2026-12-11; CS020–CS021), section 10, SDL (2026-12-11; CS022), section 11, third-party licences (2026-12-16; CS023), section 12, ownership and lifetime (2026-12-16; CS024), section 13, inheritance (2026-12-17; CS025), section 14, text a person reads (2026-12-21; CS026), sections 15–18, bytes from outside, time, logs and typed ids (2026-12-21; CS027–CS030), and addresses in logs (2026-12-21; CS031, in section 17)  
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

1. **Every include prefix has one owning repository (`include/<ns>/`).** A library repository installs and exposes its public headers under `include/<ns>/` with no extra `pp/` path layer, and owns `<ns>/` exclusively. Never split an include prefix (`common/`, `foundation/`, etc.) across two repositories. A prefix belongs to a module: most library repositories are one umbrella prefix (`"common/..."`, `"crypto/..."`, `"amp/..."`, `"mesh/..."`, `"ui/..."`, `"ledger/..."`, `"core/..."`, `"node/..."`), while a repository that takes a bundle of pp-dude's modules owns one prefix per module (`"delivery/..."`, `"live/..."`), each kept with its namespace whichever repository holds it ([CS001](DECISIONS.md#cs001--organize-by-module-under-one-include-prefix-per-repository), amended). A new module's prefix is none of the repository prefixes above, none already taken by a module (listed here as each moves into `modules/`; none yet), and no top-level include folder of a library we build with.
2. **Organize by module, not by abstract horizontal tier.** Drop `common/`, `foundation/`, `lib/`, `domain/` and `feature/` as folder layers. Folder names describe what the code is (`people/`, `net/`, `delivery/`, `live/`, `calls/`, `storage/`).
3. **Enforce dependency order with a checked module DAG.** Acyclic layering is enforced mechanically by a repo-local dependency check (modeled on [pp-cpp-ui `scripts/check_module_deps.py`](https://github.com/people-post/pp-cpp-ui/blob/main/scripts/check_module_deps.py)) and CMake target link edges, rather than by folder prefixes. Allowlists may only shrink; target state is an empty allowlist.
4. **Expose shared seams via `<module>/types/` (not a separate `common/` layer).** When lower or peer modules need a module's DTOs, IDs or virtual ports without linking its implementation, put those headers in `<module>/types/` and export a lightweight `<target>_types` library (modeled on [pp-cpp-mesh](https://github.com/people-post/pp-cpp-mesh) `mesh/types/`).
5. **Subdivide large modules by concrete role.** Inside a module, prefer role-named subfolders when needed:
   - `types/` — public value types, enums, IDs, ports
   - `wire/` or `codec/` — wire / on-disk serialization and validation
   - `serve/` and `client/` — answering side vs dialing/calling side of a protocol
   - `testing/` — reusable in-memory stores, fakes and test harnesses exported for consumers
   - `tests/` — module unit tests
   - `hub/` — the module's lifecycle owners (below)
6. **Lifecycle owners stay apart inside a module.** What owns a runtime, thread, timer, hub or session (today's
   `feature/` layer: `ConversationsHub`, `CallStack`, `BroadcastHub`) lives in `<module>/hub/`. Nothing else in the module,
   and nothing in a lower module, includes `hub/`; engines, stores, clients and workflows (today's `lib/` and `domain/`)
   are the rest of the module and own no lifecycle. `<module>/types/` includes only `types/` headers (its own and lower
   modules') and the libraries' vocabulary (`pp-cpp-common`, `pp-cpp-crypto`, `mesh/types/`), as `common/` does today.
   The repo-local `check_module_deps.py` checks all three with the module DAG, and replaces `check_base_includes.sh`,
   `check_domain_includes.sh` and `check_feature_includes.sh` ([CS003](DECISIONS.md#cs003--inside-a-module-hub-holds-the-lifecycle-owners-types-stays-pure)).
7. **Libraries split `include/` and `src/`; applications use `src/` (plus `modules/` for future repos).**
   - A **library** repository exposes a clean public API under `include/<ns>/<module>/` and keeps private headers, `.cpp` files and unit tests under `src/<module>/`.
   - A **hybrid library + app** repository (`pp-ledger`, `pp-node`) uses the library layout (`include/<ns>/<module>/` + `src/<module>/`) for everything consumers link, and places its executables under `src/app/` gated by `PP_<REPO>_BUILD_APPS`.
   - A pure **application** repository keeps its app-specific subsystems directly under `src/<module>/` (headers beside `.cpp` files, tests in `src/<module>/tests/`). When an application incubates reusable, headless modules intended to move into new library repositories later, those live in a sibling `modules/<module>/` root; they reach storage only through ports (`IThreadStore`, `IObjectIndex`), and the SQLite implementations stay in the app's `src/storage/`.
   - A library **migrating** from the capabilities layout may first keep its headers beside their sources under one include root, already at their final paths (`"core/<module>/Foo.h"`), and move public headers to `include/<ns>/` module by module afterwards: consumers include the same paths either way ([CS005](DECISIONS.md#cs005--a-migrating-library-moves-paths-and-namespace-first-the-public-header-split-after)).
8. **Target and helper naming follows the repository.** CMake targets follow `pp_<ns>_<module>` with `pp::<ns>_<module>` aliases (e.g. `pp::core_net`, `pp::core_net_cert`); a module with its own prefix is its own `<ns>` (`pp_delivery`, `pp_delivery_wire`), so its targets keep their names when it moves too. CMake helper functions use the repository's own prefix (`pp_core_*`, `pp_node_*`, `pp_dude_*`), never another repository's.
9. **Cross-module integration tests live in top-level `tests/`.** Pure unit tests live beside the code they test in `<module>/tests/`; multi-module harnesses, fixtures, visual tests, benchmarks and smokes live in top-level `tests/`.

---

## 3. C++ namespaces

Every `people-post` library and module uses a dedicated namespace under `pp::` matching its include/module name (`pp::<ns>`), with two pragmatic exceptions already established across the codebase:

- **`pp-cpp-common` stays in `pp`.** It is the universal base vocabulary (`pp::Value`, `pp::Logger`, `pp::Roe`, `pp::AppRuntime`) used in almost every translation unit. Keeping it in `pp` avoids repeating `pp::common::` everywhere.
- **`pp-cpp-ui` stays in `ui`.** It is a standalone UI engine already widely used as `ui::*` across `pp-dude` and `pp-ledger-apps`.

Putting every other repository under `pp::<ns>` gives two immediate wins:

1. **Zero bridge headers:** inside `namespace pp::core`, `namespace pp::node`, `namespace pp::dude`, or `namespace pp::<module>`, normal C++ enclosing-namespace lookup resolves `pp-cpp-common` types unqualified (`Value`, `Logger`, `AppRuntime`) and sibling libraries with a single short qualifier (`crypto::`, `amp::`, `mesh::`, `core::`, `ledger::`, `delivery::`). Compatibility shims (`PbrCompat.h`, `MeshAlias.h`) and the retired `pbr` namespace disappear completely.
2. **Zero namespace churn on extraction:** once `pp-dude`'s capabilities move to `modules/<mod>/` in `pp::<mod>` (`pp::media`, `pp::live`, `pp::delivery`; today they are all `pbr`), graduating a module into another repository later needs no namespace or include rewrite, whether that repository holds the module alone or a bundle of modules that leave together. Only code that goes into an umbrella repository (`pp-cpp-core`) takes that repository's `pp::<ns>`, in its one move.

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
| `pp-dude` (`modules/`) | `pbr` | `pp::<module>` | Kept in whichever repository the module moves to, alone or in a bundle. Most have moved (`pp::media`, `pp::live`, `pp::delivery`, ...); `pp::broadcast` and `pp::social` remain |
| `pp-dude` (`src/`) | `pbr` | `pp::dude::<module>` | One namespace per app module (`pp::dude::view`, `pp::dude::storage`). Retires `pbr` |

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
                      # a bundle of modules instead has one folder per module under include/
                      # (include/delivery/, include/live/): #include "delivery/Foo.h"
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

**Current state:** Already native (`include/mesh/{host,connectivity,dht,discovery,l4,reach,reachability,shared,testing}/`, `src/<mod>/` with `serve/` + `client/` and colocated `tests/`). Its `types/` seam is `include/mesh/types/` in pp-cpp-mesh-types. Since v15.0.0 it has no `live/` or `media_plane/`: a live session's paths and the relay attach client are pp-cpp-comms' ([dependency-graph DG007](../dependency-graph/DECISIONS.md)).  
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

Utilities currently in `pp-cpp-core` (`BoundedRead`, `ByteRateLimiter`, `Iso8601`, `LengthPrefixedCodec`, `PathUtf8`, `Secret`, `HybridKem`, `FileCipher`, `Bip39`, etc.) **stay in `pp-cpp-core`**, under `core/base/` and `core/crypto/`. `core/types/` keeps rule 4's meaning: shared vocabulary and ports only, never helpers ([CS004](DECISIONS.md#cs004--pp-cpp-core-base-for-helpers-types-for-vocabulary-product-beside-people)).

**Target layout:**

```text
pp-cpp-core/
  include/core/
    types/          # vocabulary and ports: ProtocolIds, SchemaVersion, ServiceEndpoints, MeshConfig,
                    # NetworkChange, MultiaddrPeerId, Localized, SecureBlobStore, IPushDeviceRegistrar, limits
    base/           # helpers: BoundedRead, ByteRateLimiter, Iso8601, LengthPrefixedCodec, PathUtf8, Secret,
                    # Diag and Metrics log channels, ArgsText, DeviceName, ImageMetadata, ShareableLine
    error/          # AppError, CurlNetworkError
    runtime/        # AppLifecycle, AppRuntimeMeshExecutors, BackgroundSyncScheduler, BackgroundActivity
    diagnostics/    # CrashDump, CrashBreadcrumbs, LogFile, RunLogBundle, OsMemory
    sockets/        # TcpSockets
    tls/            # CurlSsl, OsTls*, ContentSha256Policy, RelayClientHeader
    crypto/         # DataKeyVault, EncryptedPayload, FileCipher, HybridKem, Bip39,
                    # AttachmentContentHash, BiometricUnlock, GraceUnlock
    product/        # what a running app is: AppPaths, BackendTable, DeploymentProfile, ProfileRegistry,
                    # ProfileManifest, BuildInfo, AppVersion, MeshRole, Platform (apps link it; people does not)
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
| `capabilities/base/src/common/*` | vocabulary and ports to `core/types/`, helpers to `core/base/` (`PbrCompat.h` and `MeshAlias.h` retired with `pp::core`) |
| `capabilities/base/src/foundation/{error,runtime,diagnostics,sockets,tls,crypto}/*` | `include/core/{error,runtime,diagnostics,sockets,tls,crypto}/` + `src/.../` |
| `capabilities/base/src/foundation/identity/` | retired (consumers link `pp::crypto` directly; `MultiaddrPeerId` in `core/types/`) |
| `capabilities/product/src/foundation/{data,platform,product}/*` | `include/core/product/` + `src/product/` |
| `capabilities/people/src/{common/directory,lib/people,domain/peers}/*` | `include/core/people/` (`types/` for shared directory/peer DTOs) + `src/people/` |
| `capabilities/net/src/{lib/net,domain/registration}/*` | `include/core/net/` (`certificate/` subtarget) + `src/net/` |
| `capabilities/node/src/domain/node/*` | `include/core/node/` + `src/node/` |

**Module DAG:**

```text
types → base → {error, runtime, diagnostics, sockets, tls, crypto} ─┬─► people → net → node
                                                                    └─► product
```

`product` sits beside `people`, not below it, as the `product` capability does today: people, net and node never
depend on it, so `pp-ledger-apps`' operator app links people and net without the app's product base (pp-dude CR027).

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

### 5.10 `pp-dude` (application repo)

**Current state:** Most capabilities have left for the library repositories. What remains is two trees still in tiers: `capabilities/{broadcast,social}/src/{lib,feature}/` and `src/{common,foundation,lib,domain,feature,gui,app}/`, in `namespace pbr`, with a `compat/` folder of bridge headers.

**Target layout (`modules/` + `src/`):** pp-dude's own [SRC_LAYOUT](https://github.com/people-post/pp-dude/blob/main/docs/architecture/SRC_LAYOUT.md) holds the detail and the steps; this is the shape the convention asks for.

```text
pp-dude/
  modules/                 # headless, own namespace and prefix, never include src/; ready to leave the repository
    broadcast/             # tickets, the announce feed, relay media; hub/ holds BroadcastHub and the workflows
    social/                # posts, heads, IPostStore, PostAuthor

  src/                     # the app's own code: pp::dude::<module>, #include "<module>/Foo.h", target pp_dude_<module>
    view/                  # the pure UI library: documents, their data models and listeners, view models, ports
    platform/              # OS adapters, paths, assets, notifications, branding, the window host
    i18n/                  # the text catalogs
    config/                # config, preferences, profiles, session, secrets
    storage/               # SQLite, filling the libraries' store ports
    scan/                  # QR
    ai/                    # the AI client and tools; hub/ holds its sessions and turn pool
    product/               # the headless product stack
    present/               # presenters, settings commands, the wiring between product and view
    app/                   # the composition root

  tests/                   # cross-module / integration tests
  android/  ios/  assets/  packaging/  cmake/  scripts/  docs/
```

**Dependency rows,** lowest first; a module includes only rows above its own, and the modules of `modules/` never include `src/`:

```text
view
platform
i18n, config
storage, scan, ai
modules/ (broadcast, social)
product
present
app
```

`check_module_deps.py` checks the rows and replaces the tier checks. It also fails when a `src/` or `modules/` prefix
equals an include prefix a pinned repository exposes (§ 2 rule 1).

**The GUI is two parts.** The name `ui` is not used: that prefix is pp-cpp-ui's.

- **`view/` is a library that knows no pp product code.** A file under `src/view/` includes only `view/` itself,
  pp-cpp-ui (`"ui/…"`, `<RmlUi/…>`), pp-cpp-common (`"common/…"`) and the C++ standard library; its target links only
  those two repositories' targets. A check run as lint and as a test keeps it so. The check may name third-party
  libraries of pure computation (no I/O, no threads, no system access) that the view also includes, each with its
  reason; the QR code generator is the only one. Adding a name is a decision, not a lint fix. Text, haptics, assets,
  the clock, the system theme and the window chrome reach it through functions it declares in one header and does not
  define. A small target on the `present/` side defines them from `i18n/` and `platform/`, and the app links it; the
  view's own tests link a fake. Text goes through by catalog key; the view keeps no second list of keys.
- **View models are plain structs in `view/<screen>/`,** filled by `present/` and handed over on the UI thread. Each
  screen declares one actions interface in `view/`, which `present/` implements. The view calls nothing else.
- **`present/` is the only GUI code that includes the libraries** (pp-cpp-comms, pp-cpp-core, pp-node). Only `present/`
  and `app/` include `view/`; only `app/` includes `present/`.

**What keeps its old name:** bytes on the wire and data on disk. The signed and domain strings that begin
`pp-browser`, the `ppbrowser://` link scheme, file and folder names on disk, the `PP_BROWSER_*` environment variables
(CS011) and the bundle and package ids stay as they are. `namespace pbr`, `compat/` and the `pp_browser_*` CMake helper
and test names go.

---

## 6. Migration order

Migrate bottom-up, never as a single cross-repo rewrite:

1. **Agree on this convention:** done (Hongwei, 2026-12-02; pp-specs #17).
2. **`pp-cpp-common` and `pp-cpp-crypto`:** minor polish (`src/metrics/` in `pp-cpp-common`; `namespace pp::crypto` on `pp-cpp-crypto`'s next major version).
3. **`pp-cpp-core` (major release, e.g. `v1.0.0`):** move `capabilities/*/src/{common,foundation,lib,domain}/*` to their `core/<mod>/` paths (headers beside their sources at first, CS005; the public `include/core/` split module by module after), adopt `namespace pp::core`, replace `pp_browser_*` with `pp_core_*`, add `scripts/check/check_module_deps.py`. Only three consumers (`pp-node`, `pp-dude`, `pp-ledger-apps`) need an include/namespace update when bumping the pin.
4. **`pp-node`:** bump to `pp-cpp-core` `v1.0.0`, adopt `namespace pp::node`, and move `capabilities/{ledger,mailbox,relay}/src/domain/*/` into `include/node/<service>/` + `src/<service>/` and `apps/node/src/app/node/` into `src/app/` in one PR.
5. **`pp-ledger` (when convenient):** drop the `lib/` wrapper (`common/`, `cli/`, `http/`) and adopt `namespace pp::ledger` on a major release.
6. **`pp-dude`:** in steps, each a scripted commit: the two modules into `modules/`; then `platform`, `config` and `i18n`; then `storage`, `scan` and `ai`; then `product`; then `view` and `present` as folders, with the old UI library's platform and text calls behind view ports. Those land together. Then the GUI is split screen by screen until no file under `view/` includes a library, with a list of files not yet split that only shrinks and ends empty. Last, `pbr`, `compat/` and the `pp_browser_*` names go.

**How each move lands** ([CS006](DECISIONS.md#cs006--pp-dude-moves-one-module-at-a-time-storage-behind-ports-first)): a move is made by a script (`git mv` plus an include and namespace rewrite) that is committed with it, with no hand edits mixed in; its commit goes into `.git-blame-ignore-revs`; it lands at an announced time, after the open PRs that touch the code are merged or rebased, so nobody resolves a rename by hand.

---

## 7. Build (CMake)

**Status:** accepted, 2026-12-03 ([CS007–CS012](DECISIONS.md#cs007--a-repository-loads-its-cmake-helpers-once-at-its-entry-point)).

Four configure failures on 2026-12-03 had one cause: a repository's build was correct only in the configuration its
own CI ran. pp-cpp-core v1.0.0 defined a helper only when a test folder had loaded its module, so a build with tests
off failed. v1.0.1 added a test folder without asking whether tests were on, which broke the phones. pp-dude's
standalone capability build called a test helper nothing had loaded. And a capability's test target was made before
the app added that capability, so its CI job would have run no test at all and passed. Each was found by a
consumer's CI, after a tag. The rules:

1. **Helpers are loaded once, at the entry point** ([CS007](DECISIONS.md#cs007--a-repository-loads-its-cmake-helpers-once-at-its-entry-point)).
   A repository's entry module (`PpCore.cmake`, pp-node's and pp-dude's root) includes every module that defines its
   `pp_<repo>_*` functions, unconditionally. A folder never depends on another folder having loaded a module.
2. **Test folders come in through one function** ([CS008](DECISIONS.md#cs008--test-folders-come-in-through-one-function-that-asks-whether-tests-are-on)):
   `pp_add_test_subdirectory(<dir>)`, a no-op with the tests off. A lint check refuses a bare
   `add_subdirectory(… tests)`.
3. **A capability's test target belongs to its test helper** ([CS009](DECISIONS.md#cs009--the-test-helper-makes-a-capabilitys-test-target)):
   the first `…_add_gtest` in a capability makes `pp_capability_<name>_tests`, the next ones join it. The order in which
   a repository and its app add capabilities no longer matters.
4. **Each repository configures every mode it supports, in CI** ([CS010](DECISIONS.md#cs010--ci-configures-every-supported-mode-before-a-tag)):
   a configure-only job (no build) for the full build, headless, tests off, one capability alone, and for pp-cpp-core
   non-headless, so a broken mode fails the PR, not a consumer's pin bump.
5. **Options have neutral names** ([CS011](DECISIONS.md#cs011--neutral-option-names-the-old-ones-read-for-one-release)):
   `PP_BUILD_TESTS`, `PP_HEADLESS`, `PP_VERSION`, … replace `PP_BROWSER_*`. For one release each repository reads the
   old name too, with a warning, so pp-cpp-core, pp-node and pp-dude move one at a time, in their pin order.
6. **The shared CMake modules have one source** ([CS012](DECISIONS.md#cs012--the-shared-cmake-modules-have-one-source)):
   for the repositories built on pp-cpp-core (pp-node, pp-dude, pp-ledger-apps), `PpFetchPin`, `CompilerCache`,
   `HostCores` and the warning flags live in pp-cpp-core's `cmake/`, which they already add to their module path. The
   libraries below it keep their own small build. A module a root loads before it fetches pp-cpp-core (`PpFetchPin`,
   `CompilerCache`, `HostCores`) stays a copy, and a CI check keeps each copy identical to pp-cpp-core's at the pin
   (amended 2026-12-04); the others move.

**Order:** 1, 2 and 4 together in pp-cpp-core (mechanical, and 4 would have caught all four failures before a tag),
then in pp-node and pp-dude; then 3 and 5, across the three in pin order; 6 when convenient.

## 8. Building pp inside another project

**Status:** accepted, 2026-12-11
([CS013–CS019](DECISIONS.md#cs013--every-repositorys-root-can-be-added-by-another-project)).

A product outside pp that added pp-cpp-comms with `add_subdirectory`, beside its own googletest, SDL3 and pp-cpp-ui,
hit five problems, each fixed only for its own case so far:

- **Vendored libraries collide, depending on order.** Two repositories each vendor zlib, googletest, sqlite or the SDL
  aliases, and guard them on different names or not at all. pp-cpp-core added zlib with no guard, so it had to come
  before pp-cpp-ui; pp's own builds happened to add them in that order. curl, qrcodegen and quirc have no guard.
- **Tests come on inside someone else's build.** `PP_BUILD_TESTS` defaults on wherever pp-cpp-core's root module
  runs, and googletest goes into a fixed folder (`${CMAKE_BINARY_DIR}/third_party/googletest`) that a consumer's own
  googletest also uses. Only one option in twelve repositories asks whether its repository is the top-level project.
- **The nested repository's pins win.** `pp_pin` follows a pin that "moved", so a second `pp_pin` of the same library
  in one configure (a nested repository's list) replaces the root's. The libraries below pp-cpp-core have no pin list
  at all: each hard-codes its dependencies' tags (pp-cpp-crypto pins pp-cpp-common v1.4.0, pp-ledger pins pp-cpp-amp
  v8.0.0 and pp-cpp-core v2.3.0). Nothing says when two pins of one library disagree.
- **Settings leak into the consumer.** Forced cache values (`BUILD_SHARED_LIBS`, `BUILD_TESTING`, `ZLIB_*`), a build
  type forced to Release, and directory-wide definitions (`PP_HEADLESS=1`) from a module included into the consumer's
  own scope.
- **What a consumer needs is written nowhere.** For example, its `project()` must enable C (and the assembler
  languages on Windows, for BoringSSL).

The rules, so that any project, inside pp or not, adds a pp repository the same way and gets the same build:

1. **Every repository's root can be added by another project**
   ([CS013](DECISIONS.md#cs013--every-repositorys-root-can-be-added-by-another-project)): with `add_subdirectory`,
   `FetchContent` or `pp_pin_make_available`. When it is not the top-level project it builds only what the consumer
   asked for (`PP_CAPABILITIES`, its modules), and nothing for its own CI. pp's apps may keep including the app modules
   (`PpCore.cmake`, `PpComms.cmake`): both ways build the same targets.
2. **Tests, labs and tools are on only at the top level**
   ([CS014](DECISIONS.md#cs014--tests-labs-and-tools-default-to-the-top-level-project)): each such option defaults to
   `PROJECT_IS_TOP_LEVEL`; a lab or tool that needs more than the default build stays off and its CI job turns it on.
   googletest comes in only when some tests are on, guarded on `GTest::gtest`.
3. **A vendored library is added once, under its standard name**
   ([CS015](DECISIONS.md#cs015--a-vendored-library-is-added-once-under-its-standard-name)): each repository adds it only
   if neither its standard imported target (`ZLIB::ZLIB`, `PNG::PNG`, `CURL::libcurl`, `SQLite::SQLite3`,
   `GTest::gtest`, `Opus::opus`, …) nor its plain target exists. pp code links only the standard name, and each library
   goes into the adding directory's binary folder, never a fixed path. The first one added wins, a consumer's own
   included. A library with no standard name is guarded on its plain target. A repository
   never vendors a library that a repository it depends on always provides (pp-dude takes the SDL aliases from
   pp-cpp-ui; sqlite comes from pp-cpp-third-party, § 9). A library pp patches
   (BoringSSL, the SDL3 fork) is never replaced by another copy: it keeps its own targets, reuses them if built from its
   own source, and stops the configure otherwise. A vendored library's own `find_package` is redirected to the chosen
   target (`CMAKE_FIND_PACKAGE_REDIRECTS_DIR`), and its settings are defaults a consumer may override (plain variables,
   CMP0077 and CMP0126 `NEW`); a setting the owner depends on is checked, not forced.
4. **The root's pins win; a nested list fills the gaps and warns**
   ([CS016](DECISIONS.md#cs016--the-roots-pins-win-a-nested-list-fills-gaps-and-warns)): the first `pp_pin` of a
   library in a configure is the one used, and a `-D` tag wins over all. A later, newer one prints a warning naming
   both; older ones get one summary line. Local sources (`PP_SIBLINGS_DIR`, `*_SOURCE_DIR`) stay the root's choice.
   Every repository keeps its dependencies' tags, pp-specs included, in a `cmake/PpPins.cmake` read through
   `PpFetchPin`, the libraries below pp-cpp-core included, under the cache names CI already passes. `PpFetchPin`'s
   canonical copy moves to pp-cpp-common (amending CS012).
5. **A consumer may pin just the top**
   ([CS017](DECISIONS.md#cs017--a-consumer-may-pin-one-repository-and-take-its-set)): `pp_pins_from(pp-cpp-comms)`
   adopts that repository's pin list for everything below it, so one tag names a set its CI tested together. The
   consumer's own `pp_pin`s, read first, still win, with a warning: the result is a set nobody tested.
6. **A repository changes nothing outside its own targets**
   ([CS018](DECISIONS.md#cs018--a-repository-changes-nothing-outside-its-own-targets)): its own settings are
   `PP_<REPO>_*` (version, tests, options; `PP_*` alone is for what the whole build shares, such as `PP_HEADLESS`, so
   CS011's `PP_VERSION` and `PP_BUILD_TESTS` become per repository), and it forces no cache value, no build type, and no
   directory-wide definitions or options in a module included into another project's scope. A setting a consumer must
   share (the MSVC runtime, `NOMINMAX`) is documented, not imposed.
7. **What a consumer needs is written down and built in CI**
   ([CS019](DECISIONS.md#cs019--the-consumer-contract-is-written-down-and-configured-in-ci)): each repository's
   `docs/BUILD.md` says how another project adds it (CMake version, languages, C++ standard, Windows settings, the
   options it reads). Its CI configures a minimal consumer (`cmake/consumers/<name>/`, as pp-cpp-core's card consumer
   does) that defines its own googletest and zlib first and adds the repository the documented way.

**Order:** each owner in pin order, one release each and no wire change:
1. `PpFetchPin` with first-wins and `pp_pins_from` (4, 5), its canonical copy in pp-cpp-common and pp-cpp-core's copy
   checked against it; the other copies follow at their next pins.
2. pp-cpp-common and pp-cpp-crypto; then pp-cpp-core (2, 3, 6 and its consumer job; pp-node and pp-dude set their own
   build type before core stops forcing Release); then pp-cpp-ui, after its CI configures iOS and Android and its
   consumer job is in place, since most of its forced values are SDL options that matter on the phones.
3. pp-cpp-mesh-types, pp-cpp-amp, pp-cpp-mesh.
4. pp-cpp-comms (1, with a "live alone" consumer), and pp-ledger's library.
5. pp-node, then pp-dude and pp-ledger-apps (pp-dude dropping its second copy of the SDL aliases).

These rules bind a repository that another project adds or includes. Apps (pp-dude, pp-ledger-apps) are only ever roots:
their root sets what it needs, and an app that runs a dependency's tests turns that dependency's option on. Rule 1 and
the consumer jobs are what make the others stay true.

**Not proposed:** installed CMake packages (`find_package` of a pre-built pp). They would need install and export rules
in every repository, and pins and sibling builds are source builds. Revisit when a consumer needs pre-built libraries.
A smaller build for one module (live alone is about 750 steps today) is a separate question: narrower targets, as the
card has.

## 9. Where third-party code lives, and fetching it once

**Status:** accepted, 2026-12-11
([CS020](DECISIONS.md#cs020--every-third-party-library-has-one-home-chosen-by-what-it-is),
[CS021](DECISIONS.md#cs021--a-machine-fetches-a-pinned-repository-once)).

A library has so far lived near the lowest repository that first used it. That is clear on one dependency path but not
across two: pp-cpp-core and pp-cpp-ui each carry zlib, pp-node and pp-dude each carry sqlite, pp-cpp-core and pp-ledger
each carry googletest. HTTP is done three ways: pp-ledger's modified copy of cpp-httplib, pp-node's own status server,
and pp-cpp-core's curl client. pp keeps its own copy of what its products depend on; the question is where each copy
lives.

**Every third-party library has one home, chosen by what it is**
([CS020](DECISIONS.md#cs020--every-third-party-library-has-one-home-chosen-by-what-it-is)):

1. **Part of a module's job: that module's repository.** It patches and upgrades the library, and others reach it only
   through its targets. pp-cpp-crypto: BoringSSL, libsodium, ML-KEM, ML-DSA. pp-cpp-ui: FreeType, HarfBuzz, libpng,
   lunasvg. pp-cpp-sdl: SDL3, SDL3_image (§ 10). pp-cpp-mesh: miniupnpc. pp-ledger: CLI11. pp-dude:
   qrcodegen, quirc. pp-cpp-core: curl.
2. **A building block several repositories need: one pp capability.** JSON is pp-cpp-common's (`common/io/Json.h`); no
   other JSON library enters pp. HTTP becomes one library, server, client and websockets: pp-ledger's copy of
   cpp-httplib moves to a narrow standalone target in pp-cpp-core's net (as the card is, SC010), so pp-ledger uses it
   without the rest of pp-cpp-core, and pp-node's status server moves onto it. Whether its client replaces curl is a
   later question.
3. **Leaf plumbing no module owns: `pp-cpp-third-party`.** zlib, sqlite, googletest and, from its v1.3.0, Opus (two
   repositories use it and neither patches it,
   [DG013](../dependency-graph/DECISIONS.md#dg013--media-gets-a-repository-of-its-own-pp-cpp-media)), each pp's own
   copy with its provenance (version, upstream commit, license, local patches) in `UPSTREAM.json`, each its own target
   under its standard name (CS015), the repository depending on nothing. A repository that needs one pins it; the copies in
   pp-cpp-core, pp-cpp-ui, pp-node, pp-dude and pp-ledger go. Not pp-cpp-common: every fetch of it would carry sqlite
   and googletest, and pp-cpp-ui does not depend on it.

A library moves to its module's repository the day pp has to patch it for that module.

**A machine fetches a pinned repository once**
([CS021](DECISIONS.md#cs021--a-machine-fetches-a-pinned-repository-once)): `PpFetchPin` keeps a mirror of each
repository it fetches in one cache directory per machine (`PP_FETCH_CACHE`, by default the user's cache directory),
clones each pin from it, and goes to the network only for a tag the mirror lacks. CI keeps the cache between runs. Today
each new build directory (a worktree, a CI job) clones every pinned repository again.

**Order:** with § 8's, by owner: `pp-cpp-third-party` created and filled (Base), then each repository drops its copies
at its § 8 step. The HTTP move: pp-ledger's owner first says which of its changes to cpp-httplib are general and which
belong to the ledger; then pp-cpp-core takes the general library, pp-ledger moves onto it, and pp-node's status server
follows. The fetch cache goes into `PpFetchPin` in pp-cpp-common and reaches the copies with § 8.

## 10. SDL: one repository, owned by concern

**Status:** accepted, 2026-12-11 ([CS022](DECISIONS.md#cs022--sdl-is-pps-own-code-in-pp-cpp-sdl-owned-by-concern)).

pp-cpp-ui carries the SDL3 fork, but SDL serves two modules with different needs: the UI engine uses its window, input
and GL, and pp-cpp-comms' media uses its camera and audio, taking pp-cpp-ui only to reach SDL. The fork's patches mix
the two (the input-method fixes for the UI, the camera's frame rate, zoom and close fixes for media), and the camera
paths were never compiled by the repository that held them.

1. **SDL is pp's own code, in its own repository, `pp-cpp-sdl`:** SDL3 and SDL3_image, their patches and provenance, and
   a CI that compiles every platform, iOS and Android included. pp-cpp-ui and pp-cpp-comms' media each pin it; media no
   longer depends on the UI engine. One home keeps one SDL per process; a consumer that needs other options sets them
   (CS015's overridable defaults).
2. **Owned by concern, not split:** SDL's subsystems share one initialization, event queue, threads and platform layer
   (Android's activity, the iOS and macOS application lifecycle), so the code stays one library. Window, video, input
   and GL are the UI concern; camera and audio the media concern; the core and platform layer the repository owner's,
   reviewed by both. Each concern keeps its patch list, its tests and its device checks.
3. **Built for what pp uses:** every subsystem pp does not use (joystick, haptic, sensor, HID, power, GPU, …) is off by
   default; each concern turns on its own.
4. **Called only at each repository's platform edge:** in pp-cpp-ui its platform backend, in pp-cpp-comms media's device
   backend (which also hands other modules what they need of the platform, such as Android's JNI environment), and in an
   app its own platform layer (an app is a root and has platform needs of its own: clipboard, sharing, files, logging).
   Everything else uses pp interfaces. A repository that includes SDL pins `pp-cpp-sdl` itself; first-wins (CS016) keeps
   one version. Each concern can replace SDL behind its edge (native cameras, say) and turn its subsystem off, without
   the others. This is the target: today SDL is included more widely, and each repository moves its includes to its
   edge at its step.
5. **The fork stays thin:** each patch a small, documented commit. pp does not offer its patches upstream until this
   policy changes (Hongwei, 2026-12-12); they are kept documented so that they can be.

**Order:** pp-cpp-ui's camera fix and mobile compile job land first. Then `pp-cpp-sdl` is created from pp-cpp-ui's
`third_party/sdl3` and `sdl3_image` with their history, notes and that job, and tagged; pp-cpp-ui pins it and drops its
copy (its § 8 step); pp-cpp-comms' media pins it and drops its pp-cpp-ui pin; the apps' pins follow.

## 11. Third-party licences: credited where the code lives, shipped by the product

**Status:** accepted, 2026-12-16
([CS023](DECISIONS.md#cs023--third-party-code-is-credited-where-it-lives-and-a-product-ships-the-sum)).

A product that ships third-party code owes its authors their notices. Most of that code reaches a product through
the repositories it pins, so each repository says what it carries and the product adds them up.

1. **Every C++ repository has `THIRD_PARTY_NOTICES.md` at its root.** One section for each third-party component
   whose code can end up in a consumer's binary or package, vendored or fetched: fonts, icons and other assets too. A
   repository that carries none says so in one line. Components used only to build or test (a test framework, a code
   generator) are listed apart, under a heading of their own, and are not shipped.
2. **A component's section holds:** its name and the version or commit carried; where it came from; its SPDX licence
   id, and the licence chosen where the authors offer a choice; where it sits in the repository; then the full text of
   its licence and of any notice its licence says must travel with it (an Apache `NOTICE`, a required credit line, a
   font's reserved names). The text is the authors', unchanged: their names and years are never edited, and pp's own
   changes are credited on a line of their own.
3. **The copy keeps its licence.** A vendored directory keeps upstream's licence files as they came. The public
   repository is itself a distribution of that source.
4. **Code pp has changed stays its authors' work,** however much of it pp has rewritten, renamed or moved:
   - Its section names the project it comes from and the version it was taken at, says plainly that pp changed it,
     and says in a few lines what changed, or points to where the repository documents its patches.
   - A library pp renamed or folded into its own module is still presented as derived from its source, in the notices
     and in the repository's README. It is never presented as pp's original work, nor as the authors' unchanged
     release.
   - The authors' copyright headers in source files stay. Where pp removed them, they are put back in the files that
     still derive from the authors' code.
   - A file pp changed says so in its header where its licence asks for that (Apache-2.0, the zlib licence). For the
     others the section's statement is enough.
5. **The repository's lint keeps the file true:** every vendored directory and every fetched third-party pin has a
   section with the same version, and no section names something that is gone. A component enters or changes version
   in the same pull request as its section.
6. **A product ships the sum.** An app or a node joins the file of every repository it pins, at the pinned version,
   to its own, at build time. It ships the result with every package and shows it: an app on a screen a person can
   find (About, "Open-source licences"), a command-line product by a flag and a file in its package. The product's
   lint fails when a pinned repository has no file. The sum may credit a component one platform's build leaves out;
   that is harmless, and simpler than a list for each platform.
7. **What this does not cover:** the licence of pp's own code (each repository's `LICENSE`); the operating system
   packages inside a container image, which carry their own notices; and patents, such as those on a media codec the
   operating system provides. Those are decided apart.

**Order:** what is wrong today is put right first: an authors' notice that was edited or dropped. Then the
repositories that carry the most (`pp-cpp-ui`, `pp-cpp-sdl`, `pp-cpp-crypto`, `pp-cpp-third-party`), then the others;
each tags a patch release. The products pin those releases and assemble.

---

## 12. Ownership and lifetime

Who may destroy what is one convention across the C++ repositories
([CS024](DECISIONS.md#cs024--ownership-rules-are-one-convention-written-once)). The layout carries half of it: a
module's lifecycle owners sit in `hub/` (§ 2 rule 6). These rules say how an owner holds and ends what it owns. A
repository keeps its own notes beside its code (which owner runs on which thread, where the rules show up, its list
under rule 7) and links here for the rules themselves.

1. **Only the parent destroys a child.** A child or a callback may ask to stop: close, return false from a handler,
   notify "closed", post "teardown needed" to the owner's thread. It never drops the durable owner while its own code is
   still on the stack: no reset of the owning pointer, no erase of the owning container entry, no unbinding of what the
   parent registered. A child freeing its own resources in its destructor is fine.
2. **One durable owner; a pin is short.** The durable owner is the one slot that defines the lifetime: a member, a map
   entry, a test fixture's member. A shared pointer held for the length of one callback keeps the object alive through
   that callback and no longer. It is not a co-owner, and it is not what makes "erase from inside the callback" right.
   The parent drops the child after the dispatch returns, or on the owner thread's next turn.
3. **Destroy on the owner's thread.** Teardown is posted to the thread that owns the object. It is never run from a
   worker or from a callback on another thread.
4. **No use after erase.** Copy what is needed out of a container element, then erase by key. Nothing touches the
   object, or a reference into it, after its container destroyed it.
5. **Observers do not own.** A callback or listener holds a weak pointer, a raw pointer under a parent lifetime that is
   written down, or an id it looks up. No strong cycle from child to parent.
6. **Stop and join before destroy.** What owns a thread ends in order: request stop, drain, join, destroy. When a join
   times out, the object is leaked until the process exits. It is never destroyed under a thread that may still run.
7. **Queued work that captures raw self goes through a lifetime ticket.** When an owner must post work that captures
   its own raw pointer onto another queue, and teardown can race that queue, it posts and binds through `pp::Lifetime`
   (pp-cpp-common [`common/Lifetime.h`](https://github.com/people-post/pp-cpp-common/blob/main/include/common/Lifetime.h)):
   - `Invalidate()` on stop, clear or abort. Queued callbacks whose ticket no longer matches do nothing. No task is
     pulled out of a queue.
   - Posts made after an `Invalidate()` work until the next one. Destroying the `Lifetime` invalidates too.
     `InvalidateAndWait()` also waits for a bound call running on another thread, for an owner stopped from a thread
     other than the one its bound work runs on.
   - An owner that aborts mid-life while it keeps running holds two tickets: one for deferred work, which an abort
     cancels, and one for its ticks and handlers, which only stop cancels.
   - Each repository lists the owners that capture raw self this way. A new one enters the list in the pull request
     that adds the capture. Everything else uses rules 1–5, a weak pointer, or a finish callback that does not capture
     the owner.

**Review questions:** Who is the durable owner, and is destroy only on its path? Can a callback drop the last owner
before it returns? Is teardown posted to the right thread? Does any code use an object after an erase or reset?

## 13. Inheritance

Inheritance has one job here ([CS025](DECISIONS.md#cs025--inherit-to-be-substituted-not-to-share-code)): **inherit
to be substituted, not to share code.** Used for that job it is the right tool, and nobody needs to apologise for it.

**The test: what does the caller hold?** If callers hold the base and do not care which derived class they were
given, inherit. If no caller holds the base, and the gain is code that two classes share, use a member or a function.

1. **An interface is welcome** wherever there is more than one implementation, or one and a test fake: a platform
   backend, a codec, a transport, a store, a kind in a family that one dispatcher calls (a handler per record type, an
   element per tag). An interface has pure virtual functions and no data.
2. **A port is an interface with a reason of its own.** A lower module declares what it needs and a higher one
   provides it (§ 2 rule 4). A port is right with a single implementation.
3. **A base with code is allowed** when callers hold it and every derived class needs what it does. Its data is
   private. Derived classes reach its state through its functions, never through protected data.
4. **One level by default:** every concrete class derives directly from the class its callers hold, and is `final`.
   A second level (a class between the two) carries one sentence in its header: what every class below it shares, and
   why a member would not do. A design that needs more than two levels gets a decision in its repository first.
5. **A capability base is one of a known few.** Some bases give a class one capability and are held by no caller:
   `pp::Module` (the class's logger), `std::enable_shared_from_this`, a marker that forbids copying. They are fine, and
   they do not count as a level. A new one is a decision of the repository that would own it, never a choice made in
   a pull request that only wants the code.
6. **A class implements as many interfaces as it has callers of different kinds.** It derives from at most one base
   with code, apart from the capability bases of rule 5.

**Not inheritance's job:**

- **Borrowing helper code.** Hold the helper as a member, or call a function.
- **Variants that differ only in values.** One class and data.
- **A tree that mirrors products or features.** Products are siblings on shared parts.
- **An interface "for later".** One implementation, no fake and no port: add the interface when the second
  implementation arrives.
- **A base that was never written as one:** a standard container, another module's concrete class. A test may derive
  from a production class that has virtual functions to make it fail; a fake of the interface is better when there is
  one.

**Avoiding inheritance has its own smells.** Each of these is an interface someone did not write:

- A struct of `std::function` fields that are always set together. A callback is right for one operation or one
  notification; three that travel together are an interface.
- The same `switch` on a kind in more than one place. One `switch`, or a `std::variant` handled in one place, is fine
  for a closed set; the second copy asks for a virtual function.
- The same code copied into sibling classes.

**The other tools, and when they fit:** a member, for behaviour a class uses; a function or one callback, for a single
operation; `std::variant`, for a closed set handled in one place; a template, for a choice made at compile time that
never changes at run time.

**Existing code** is not swept. A class is held to these rules when it is next changed for another reason. A
repository's own decision may be stricter for one design, and binds that design only: pp-cpp-comms'
[L001](https://github.com/people-post/pp-cpp-comms/blob/main/projects/media-client-layers/DECISIONS.md#l001--broadcast-is-a-sibling-feature-of-calls-not-part-of-the-call-path)
and
[LS001](https://github.com/people-post/pp-cpp-comms/blob/main/projects/live-sessions/DECISIONS.md#ls001--one-live-session-engine-in-live-by-composition-policy-stays-per-product)
say "not a class hierarchy" about calls and broadcast, not about C++.

**Review questions:** What does the caller hold? Is there a second implementation, a fake, or a port? Is any data
protected? How many levels are there, and is the second explained? Would the code without inheritance show one of the
three smells?

## 14. Text a person reads

Display has one home ([CS026](DECISIONS.md#cs026--a-library-hands-over-data-the-app-words-it)): **a library hands over
data, and the app turns it into what a person reads.**

1. **A library never formats for display.** No time, duration, amount, size, count or name becomes a sentence or a
   formatted string below the app. A time leaves a library as UTC Unix milliseconds, an amount as base units with
   its network, a size as bytes, a party as its id.
2. **What happened is a kind and its fields.** A status, a notice, a line in a timeline, an error a person must act
   on: each is a typed kind (an enumerator, an error code) with the few fields that vary. Kinds that would differ only
   in wording are one kind. A library does not pick a text key either: a key is a name in the app's catalog.
3. **The app words it.** The sentence, the language, how a date or an amount looks, "in 3 days" or a date: all are
   the app's, with its catalog. A formatter several apps share may live in a library they call; it formats what it is
   handed and chooses no wording.
4. **What is kept is data.** A stored row holds the kind and its fields, not the sentence, so it reads right in
   another language later.
5. **Not display, so not moved:** text that travels on the wire (a fallback line carried for an app that does not know
   a kind is part of the contract's bytes), log text, and an error's detail for developers.

**Existing code** is moved step by step, one mechanism at a time, in the order an app needs them. The typed data is
added beside the text, the app switches, then the text goes. A repository is done when it no longer calls the
localisation function (`Localized()`), and a lint line keeps it so. A step that adds more types than the wording it
removes is a sign the kinds are cut too fine.

**Review questions:** Does this value leave the library as data? Could an app say it in another language, or
relative to now, without reading text back? Is any string built here read by a person?

## 15. Bytes from outside

Anyone can send bytes to a peer ([CS027](DECISIONS.md#cs027--every-decoder-of-outside-bytes-has-a-fuzz-target)):
**every decoder of bytes that someone else wrote has a fuzz target.**

1. **What counts.** A function that turns bytes from outside the program into a value: a transport frame, a wire
   message, a signed record, a card, the text of a link, a server's answer, a file another party made. What the
   program wrote to its own store does not count.
2. **Where it lives.** In the repository that owns the decoder, beside its tests, calling the decoder as its caller
   does.
3. **What it checks.** No crash, no sanitizer report, no hang, and memory bounded by the input: a length field cannot
   make the decoder allocate more than a bound it states. Where the format has an encoder, what decodes encodes back
   to the same value.
4. **Seeds.** The repository's own test inputs and the pp-specs vectors of that format.
5. **When it runs.** Under the sanitizers on every pull request, as one of the repository's tests: a fixed number of
   runs from a fixed seed, so the same code gives the same result and a failure belongs to the change that made it.
   Searching with new seeds is a scheduled job, where a repository has one; what it finds is reported, and the
   input is kept. A kept input is replayed as an ordinary test from then on, on every platform.
6. **One helper.** The build function that makes a target is written once, in pp-cpp-common, and every repository
   uses it. The engine is libFuzzer under clang on Linux unless a repository's decision says otherwise.

**Existing code** gets its targets step by step, by who can reach the decoder: bytes any stranger can send first
(transport frames, mesh messages, a node's calls), then bytes from a contact, then files and links. A repository
lists its decoders with their targets, and is done when none is without one.

**Review questions:** Who can send these bytes? Is there a target, and does it call what the caller calls? What
bounds the memory one input can ask for?

## 16. Time

Time is an input ([CS028](DECISIONS.md#cs028--a-component-is-handed-its-time)): **a component is handed its time; it
does not read it.**

1. **Two times.** Wall time (UTC Unix milliseconds) is for what is stored, sent or shown: a timestamp, an end a
   contract gives. Steady time is for how long: a timeout, a pause before a retry, a rate. How long something took
   is never the difference of two wall readings made by the running program; comparing a stored timestamp with now
   is wall time and is right.
2. **Handed in.** A component that needs time takes its clock from its owner when it is made, in the form already in
   use: a function that returns milliseconds, one for each of the two times it needs. Only a root reads the system
   clock: a product's start, or a library's default where an owner gives none.
3. **Tests step time.** A test that needs time to pass moves a clock it handed in. It does not sleep. A test that
   waits for another thread waits on a condition with a deadline, not for a guessed length of time.
4. **Not covered:** a loop whose job is real pacing (audio in and out, a media sender), and a test whose subject is
   real time (a soak, a lab run, a benchmark). Each says so where it sleeps.

**Existing code** moves step by step: a component when it is next changed, and at once when its test fails by
timing. The repair for such a test is a handed clock, never a longer sleep. A repository is done when it reads the
system clock only at its roots, kept so by a lint line.

**Review questions:** Is this a timestamp or a length of time? Who gave this component its clock? Could this test
run a thousand times faster and still pass?

## 17. Logs

A log leaves the device when a person asks for help ([CS029](DECISIONS.md#cs029--a-log-is-written-to-be-sent)): **a
log is written as if it will be sent to someone else.**

1. **Never, at any level:** a secret (a private key, a seed, a passphrase, a token, a link's secret), and content (a
   message's text, a file's name or bytes, a name a person typed: a nickname, a group's name, a card's fields).
2. **A person's id is shortened.** An account, device or peer id, and a call's id, is written through one helper that
   keeps 8 characters: enough to follow one party through one log, not enough to name it. They are the first 8 after
   any prefix that every id of its kind shares (`account:`, a peer id's `12D3KooW`), which is written whole; counted
   from the start, such ids would all print the same.
3. **Free to write:** kinds, codes, counts, sizes, lengths of time, a relay's or a service's own public id, and what
   a ledger makes public (an address, a transaction's id).
4. **One helper,** in pp-cpp-common, which is also what the lint line looks for: an id written to a log without it
   fails.
5. **A node's log** follows the same rules: an operator reads its members by short id.

6. **An address is written by its kind**
   ([CS031](DECISIONS.md#cs031--a-log-writes-an-address-by-its-kind)), through one helper beside the id helper; the
   lint line refuses an address written without it.
   - **Published, whole:** an address its holder published for anyone to reach: a public directory row, a seed or a
     service's endpoint that ships in configuration, and such a service's host name. It is the address that is
     published, not its holder: a listed node reached at another address is shortened.
   - **Local, whole:** private IPv4 ranges, carrier NAT, link-local, loopback, IPv6 unique local, multicast. They
     name nothing outside a local network, and local faults turn on them.
   - **Every other address, its network part and its port:** IPv4 keeps three octets (`203.0.113.x:4711`), IPv6 its
     first 48 bits. This is a person's device, the writer's own included, and any address whose kind the code that
     writes the line does not know. One rule on both sides keeps two logs of one fault readable together.
   - **Learnt is not published.** An address learnt from a contact, a card or an invite is not published, even when
     it is a node's. Nor is one from a routing record in the DHT: any device puts one there, a person's phone
     included.
   - **A host name that is not published is never written.** The line carries the address it resolved to, by the
     rule above, or `unresolved`.
   - **An id inside an address** (the peer part of a multiaddr) is shortened as any id.
7. **An error's detail is log text.** It ends up in logs, so it follows these rules: no name, id or address goes into
   an error's text in a form a log line could not carry.
8. **A screen is not a log.** What a person or an operator reads on their own device (a status output, a diagnostic
   page) may be whole. What a product packs up to send to someone else for help follows these rules.

**What this does not give.** A network part places a device at about a city and a provider, and with the port a
reader who probes can find a host that listens there. The rules limit what a log says. They do not make a log safe
to post in public.

**Existing code** moves step by step in each repository: the helper, then the lines, then the lint line on.

**Review questions:** If this log were posted in public, what would it say about the person and about who they talk
to? Is any id written whole? Whose address is this, and did its holder publish it?

## 18. Ids have types

For new interfaces only ([CS030](DECISIONS.md#cs030--a-new-interface-takes-an-id-as-its-type)): **a new interface
takes an id as its type, not as a string.**

1. **One small type for each kind of id** (account, device, peer, relay, conversation, message, group, call). It
   holds the id, compares, hashes, and turns to and from text only by a named call. It lives in the lowest repository
   that defines that id; `RelayId` in pp-cpp-core is the model. A type is added when an interface first needs it,
   not ahead.
2. **Where it applies.** A function, a field or a callback added to a module's interface. Inside a module, and at
   the edge where an id meets JSON or a store, text is fine: convert at the edge.
3. **No half-typed signature.** A function that takes one id as a type takes all its ids as types.

**Existing interfaces** are not swept. One is moved when it is changed for another reason.

**Review questions:** Could two arguments of this call be swapped and still compile? Is the type defined where the
id is?
