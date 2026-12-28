# C++ source layout — decisions

Rationale for [README.md](README.md). An entry is **Accepted** when Hongwei agreed it, **Proposed** while it waits for
him. Decisions in other projects are cited with their project, since ids repeat.

PB = pp-dude (formerly pp-browser) `projects/` and `docs/` (links are absolute, on `main`).

## CS001 — Organize by module under one include prefix per repository

**Date:** 2026-12-02  
**Status:** Accepted (Hongwei, 2026-12-02); amended (Hongwei, 2026-12-05)  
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
**Amendment (accepted, Hongwei, 2026-12-05):** a prefix belongs to a module, not to a repository. A library repository
holds one or more modules: one, under its own prefix, as today (`core/`, `node/`, `mesh/`), or a bundle of modules
that leave pp-dude together, each keeping its own prefix and namespace (`delivery/` and `pp::delivery`, `live/` and
`pp::live`). What stays from the rule: every prefix has exactly one owning repository, and a prefix is never split
across two. A module therefore takes its final prefix and namespace once, when it moves into pp-dude's `modules/`
(CS006), and keeps them whichever repository it lands in and however that repository later splits (pp-dude
capability-repos CR027: a repository is born when a second app needs it and splits where its users stop overlapping,
so a module's repository is the fact most likely to change). The repositories' prefixes are listed in the README's
§ 2 rule 1, and a module's joins that list when it moves into `modules/`; a new module takes one not on it, never a
repository's (`common`, `crypto`, `amp`, `mesh`, `ui`, `ledger`, `core`, `node`) nor a top-level include folder of a
library we build with. Code that goes into an existing
umbrella repository (pp-cpp-core's `core/`) takes that repository's prefix and namespace in the same single move,
without passing through `modules/` first. Found while placing the capabilities in repositories: a bundle repository
under one umbrella prefix (`comms/`, `pp::comms`) would rename every module twice.  

## CS002 — Namespaces: `pp::<ns>` per repository or module; `pbr` retired

**Date:** 2026-12-02  
**Status:** Accepted (Hongwei, 2026-12-02)  
**Decision:** Each library and module uses `pp::<ns>` matching its include prefix (`pp::core`, `pp::node`,
`pp::crypto`, `pp::ledger`, `pp::<module>` in pp-dude's `modules/`, `pp::dude` for its `src/`). Two exceptions stay:
pp-cpp-common in `pp` (the base vocabulary every file uses) and pp-cpp-ui in `ui`. `pbr`, `PbrCompat.h` and
`MeshAlias.h` go as each repository moves; a repository renames on a major release.  
**Rationale:** Inside `pp::<ns>`, pp-cpp-common's names resolve unqualified and a sibling takes one short qualifier, so
no bridge header is needed; pp-ledger and pp-cpp-crypto stop colliding with pp-cpp-common when embedded.  
**Alternatives rejected:** `pp::common` for pp-cpp-common (a qualifier in nearly every line); keeping `pbr` (the bridges
stay forever).  
**Note (2026-12-05):** with CS001's amendment, `pp::<module>` is the module's namespace in any repository that holds
it, a bundle of modules included; `pp::<ns>` per repository applies to the umbrella repositories (`pp::core`,
`pp::node`, ...).

## CS003 — Inside a module, `hub/` holds the lifecycle owners; `types/` stays pure

**Date:** 2026-12-02  
**Status:** Accepted (Hongwei, 2026-12-02)  
**Decision:** Dropping the tiers keeps the two rules they carried inside a capability:
- What owns a runtime, thread, timer, hub or session (today's `feature/`) lives in `<module>/hub/`. Nothing else in the
  module, and no lower module, includes it. Engines, stores, clients and workflows (today's `lib/` and `domain/`) own no
  lifecycle.
- `<module>/types/` includes only `types/` headers (its own and lower modules') and the libraries' vocabulary
  (pp-cpp-common, pp-cpp-crypto, `mesh/types/`), as `common/` may today.

`check_module_deps.py` checks both with the module DAG, and replaces `check_base_includes.sh`,
`check_domain_includes.sh` and `check_feature_includes.sh`.  
**Rationale:** Those rules are what the tiers were for: who may own lifetimes and threads
([§ 12](README.md#12-ownership-and-lifetime); pp-dude's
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
**Status:** Accepted (Hongwei, 2026-12-02)  
**Decision:** A library leaving the capabilities layout (pp-cpp-core, pp-node) first moves every file to its final
`<ns>/<module>/` path with its headers beside its sources under one include root, and adopts its namespace. It then
moves public headers to `include/<ns>/<module>/` module by module.  
**Rationale:** Consumers include `"core/<module>/Foo.h"` either way, so the later split changes nothing for them, and
the major release stays a mechanical move instead of a public-or-private judgment on every header at once.  
**Alternatives rejected:** splitting `include/` and `src/` in the same release (hundreds of judgments inside a rename,
in one review).

## CS006 — pp-dude moves one module at a time, storage behind ports first

**Date:** 2026-12-02  
**Status:** Accepted (Hongwei, 2026-12-02); amended (Hongwei, 2026-12-16)  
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

**Amended 2026-12-16 (Hongwei):** most capabilities left pp-dude for the library repositories before this layout
reached it, so what remains is smaller and is decided for pp-dude as follows
([§ 5.10](README.md#510-pp-dude-application-repo)):
- `broadcast` and `social` stay separate modules under `modules/`, ready to leave. The app's own code is
  `pp::dude::<module>` under `src/`.
- The GUI is a view library that includes no pp product code, and a wiring layer, `present/`, which alone includes the
  libraries. `src/ui/` and `src/gui/` are not kept as names.
- The scripted moves land as commits of one pull request; the GUI split, the large part, follows on its own.
- The third bullet above is replaced: how the code is arranged is an engineering decision. The person who owns the
  user experience is told before the tree moves, so that open work is rebased once, and sees any change to what a
  person sees before it merges.

## CS007 — A repository loads its CMake helpers once, at its entry point

**Date:** 2026-12-03  
**Status:** Accepted (Hongwei, 2026-12-03)  
**Decision:** A repository's entry module (pp-cpp-core's `PpCore.cmake` / its root `CMakeLists.txt`, pp-node's and
pp-dude's root) includes every module that defines its `pp_<repo>_*` functions, unconditionally and before any folder.
A folder's `CMakeLists.txt` may include a module for readability, never to make a helper exist.  
**Rationale:** pp-cpp-core v1.0.0 defined `pp_core_add_foundation_library` only when a test folder had included
`PpCoreBase` first, so a configure with the tests off failed (pp-node's packaging; fixed in v1.0.1). pp-dude's
standalone capability build hit the same with `pp_browser_add_gtest` (pp-dude #928). Correctness depended on the order
folders happen to be added in.  
**Alternatives rejected:** an `include()` in every folder that calls a helper (each new call site can forget it,
which is how both failures happened).

## CS008 — Test folders come in through one function that asks whether tests are on

**Date:** 2026-12-03  
**Status:** Accepted (Hongwei, 2026-12-03)  
**Decision:** `pp_add_test_subdirectory(<dir>)` adds a test folder only with the tests on (`PP_BUILD_TESTS`, CS011); it
is the only way a repository adds one. A lint check refuses `add_subdirectory(…tests…)` anywhere else.  
**Rationale:** pp-cpp-core v1.0.1 added `people/peers/tests` for every non-headless configure, tests on or off; the
apps' iOS and Android builds, which turn the tests off, failed (fixed in v1.0.2). Before v1.0 the guard was there,
written by hand, and the move lost it.  
**Alternatives rejected:** a guard written by hand around each test folder (the one the move lost).

## CS009 — The test helper makes a capability's test target

**Date:** 2026-12-03  
**Status:** Accepted (Hongwei, 2026-12-03)  
**Decision:** The first `pp_<repo>_add_gtest` in a capability creates `pp_capability_<name>_tests`, and each later one
adds its executable to it. No root module makes these targets from a list collected so far.  
**Rationale:** pp-cpp-core's root made `pp_capability_<name>_tests` for every capability before pp-dude added its own,
so `pp_capability_calls_tests` built nothing and the capabilities CI job would have passed running no test (found on
pp-dude #928; fixed there by joining the tests afterwards). A target owned by the helper cannot miss a test added
later.  
**Alternatives rejected:** a "finalize" call the app must make after its capabilities (one more step to forget).

## CS010 — CI configures every supported mode before a tag

**Date:** 2026-12-03  
**Status:** Accepted (Hongwei, 2026-12-03)  
**Decision:** Each C++ repository's CI has a configure-only job (no build) per mode it supports: the full build,
headless, tests off, a single capability alone (`-DPP_CAPABILITIES=<one>`), and for pp-cpp-core also non-headless.
Building stays where it is today.  
**Rationale:** All four failures of 2026-12-03 were configure errors in a mode the repository's own CI never ran, found
by a consumer's CI after a tag (pp-node's packaging, pp-dude's phones and its capabilities job). A configure takes a
minute or two; none of the four needed a build to show.  
**Alternatives rejected:** building every mode (the cost of a full matrix to find configure errors); relying on the
consumers' CI (each failure then costs a tag and a release).

## CS011 — Neutral option names, the old ones read for one release

**Date:** 2026-12-03  
**Status:** Accepted (Hongwei, 2026-12-03)  
**Decision:** The build options the repositories share get names without the old product name: `PP_BUILD_TESTS`,
`PP_HEADLESS`, `PP_VERSION`, `PP_RELEASE_VERSION`, `PP_COMPILER_CACHE`, `PP_WARNINGS_AS_ERRORS`, … in place of
`PP_BROWSER_*`. For one release each repository also reads the old name, warns when it is set, and copies it to the new
one; pp-cpp-core first, then pp-node, then pp-dude (their pin order).  
**Rationale:** `PP_BROWSER_*` is pp-dude's old name in every repository's build, and an option is an interface between
repositories: renaming it in one breaks the next one's configure. A release of overlap lets each move in its own PR.  
**Alternatives rejected:** renaming everywhere at once (three repositories' PRs that must land together); keeping the
old names (CS002 retired the product name everywhere else).

## CS012 — The shared CMake modules have one source

**Date:** 2026-12-03  
**Status:** Accepted (Hongwei, 2026-12-03); amended (Hongwei, 2026-12-04)  
**Decision:** For the repositories built on pp-cpp-core (pp-node, pp-dude, pp-ledger-apps), the CMake modules they
share (`PpFetchPin`, `CompilerCache`, `HostCores`, the warning flags) live in pp-cpp-core's `cmake/`, which they already
add to their module path, and their copies go. The libraries below pp-cpp-core keep their own small build. Until a
module moves, a CI check in each repository fails when its copy differs from pp-cpp-core's at the pin.  
**Rationale:** Each repository carries its own copy today, and a fix in one does not reach the others.  
**Alternatives rejected:** a repository for CMake modules alone (a repository is born only when a second user needs it,
pp-dude capability-repos CR027, and pp-cpp-core already is the shared base); keeping the copies unchecked.  
**Amendment (accepted, Hongwei, 2026-12-04):** `PpFetchPin`, `CompilerCache` and `HostCores` cannot come from pp-cpp-core: a
root loads them before it fetches pp-cpp-core (`PpFetchPin` does the fetch, `CompilerCache` must run before
`project()`, and CI runs `HostCores` on its own with `cmake -P`). They stay copies in pp-node and pp-dude, byte for byte
pp-cpp-core's at the pin, which each repository's lint checks (`scripts/check/check_core_cmake_copies.sh`); a fix goes
to pp-cpp-core first. Only modules loaded after the fetch (the warning flags) move. Found while doing it (pp-cpp-core
#27).

## CS013 — Every repository's root can be added by another project

**Date:** 2026-12-11  
**Status:** Accepted (Hongwei, 2026-12-11)  
**Decision:** Another project may add any pp C++ repository's root with `add_subdirectory`, `FetchContent` or
`pp_pin_make_available`. When the repository is not the top-level project (`PROJECT_IS_TOP_LEVEL` false), its root
builds only what the consumer asked for (`PP_CAPABILITIES`, its modules, with what they need), and none of what only its
own CI uses: the compiler cache, the global Windows settings, tests, labs and tools. pp's apps may keep including the
app modules (`PpCore.cmake`, `PpComms.cmake`), which build the same targets. An app repository (pp-dude,
pp-ledger-apps) is only ever a root, so this decision does not apply to it, and its root may set what a root sets
(CS018 binds what other projects add or include).  
**Rationale:** Adding a dependency's root is how a CMake project expects to consume a source dependency, and it is what
a product outside pp did. Today pp-cpp-core's, pp-cpp-comms' and pp-node's roots are written only for their own CI.  
**Alternatives rejected:** documenting the app modules as the only way in (each consumer would then copy a pp app's
root: its pin list, its module path order, pp-cpp-core's root module); a separate "consumer" CMake entry per repository
(two entry points to keep equal).

## CS014 — Tests, labs and tools default to the top-level project

**Date:** 2026-12-11  
**Status:** Accepted (Hongwei, 2026-12-11)  
**Decision:** Every option that adds tests, labs, tools, demos or apps is the declaring repository's own
(`PP_<REPO>_BUILD_TESTS`, `PP_<REPO>_BUILD_LAB`, `PP_NODE_BUILD_APPS`, …; CS018) and defaults to its
`PROJECT_IS_TOP_LEVEL`; a pp app's root turns on the ones it runs, a dependency's tests included. The shared
`PP_BUILD_TESTS` (CS011) becomes the root's own switch: a nested repository reads its own name, so a consumer turning on
its tests does not build every dependency's. An app or tool that writes to a fixed place in the build folder (pp-node's
binaries, which its scripts look for) does so only at the top level. An app that runs a dependency's tests in its own
tree turns that dependency's option on explicitly; nothing runs there by default. Warnings as errors
(`PP_<REPO>_WARNINGS_AS_ERRORS`) also default to the top level, unless the root sets the shared `PP_WARNINGS_AS_ERRORS`:
a consumer's newer compiler should not fail on a dependency's warnings. A lab or tool that needs more than the
repository's default build (tests on, a non-headless build) stays off by default even at the top level and is turned on
by the CI job that runs it, so a top-level configure of any supported mode still succeeds. googletest is added only when
some tests are on, only if `GTest::gtest` does not exist, and in the adding directory's binary folder (CS015). pp uses
one googletest version, 1.14.0, until every repository moves together.  
**Rationale:** A dependency's tests are its own CI's business. With them on by default, a consumer builds them and their
googletest meets its own. pp-ledger's `PP_LEDGER_BUILD_APPS` already works this way.  
**Alternatives rejected:** asking consumers to turn tests off (each finds out by a configure error, as this one did).

## CS015 — A vendored library is added once, under its standard name

**Date:** 2026-12-11  
**Status:** Accepted (Hongwei, 2026-12-11)  
**Decision:** A repository adds a vendored or fetched third-party library only if neither its standard imported target
(the name its own CMake package or CMake's `Find` module gives it: `ZLIB::ZLIB`, `PNG::PNG`, `Freetype::Freetype`,
`CURL::libcurl`, `SQLite::SQLite3`, `GTest::gtest`, `Opus::opus`, …) nor its plain target exists. When it adds it, it
also defines the standard name as an alias, and its binary folder is under the adding directory's
(`${CMAKE_CURRENT_BINARY_DIR}`), never a fixed `${CMAKE_BINARY_DIR}/…` path another project may use too. A library with
no standard name (qrcodegen, quirc) is guarded on its plain target, and no alias is invented. pp code links only the
standard name. The first one added wins, a consumer's own included. A repository never vendors a library that a
repository it depends on always provides; a library a dependency adds only in some configurations (pp-node adds sqlite
only with its capabilities) stays the repository's own, guarded.

This covers unpatched upstream libraries only. A library pp patches or needs in one specific build (pp-cpp-crypto's
BoringSSL, whose AEAD interface OpenSSL lacks; the SDL3 fork, with its input-method and camera fixes, in pp-cpp-sdl
since CS022) is never replaced: it keeps its own targets, defines no standard name for others (pp-cpp-core points curl
at BoringSSL without claiming `OpenSSL::Crypto`), and stops the configure with a message when its targets already exist
from another copy. Targets built from its own source tree (their `SOURCE_DIR` inside the owning repository) are not
another copy, and the owner reuses them.

A vendored library that looks for its own dependencies with `find_package` (FreeType and libpng finding zlib, curl
finding its TLS library) must find the chosen target, not a second copy: the adding directory writes a
`<pkg>-config.cmake` into `CMAKE_FIND_PACKAGE_REDIRECTS_DIR` (CMake 3.24) that points at it, in place of forced
`ZLIB_*`-style cache values and hand-written config files. Cache values a vendored library reads are set as normal
variables in the adding directory, with `CMAKE_POLICY_DEFAULT_CMP0077` and `CMAKE_POLICY_DEFAULT_CMP0126` set to `NEW`
there, so that a library declaring an old minimum version still honours them; they are not forced into the cache. The
owner's settings for a vendored library are defaults (`if(NOT DEFINED …)`), so a consumer that needs the library
built differently (SDL's renderer on, say) sets the option before adding the repository and does not reach into its
`third_party/`. A setting the owner itself depends on is checked, with a message naming it, not forced. Amended
2026-12-11 (Hongwei), from a consumer that needed the SDL3 fork with its renderer on.  
**Rationale:** zlib, googletest, sqlite and the SDL aliases each come from two or more repositories, guarded on
different names or not at all, so a build worked only in the order pp's own builds happened to use. A standard name is
also what a consumer's own copy (a vendored one or `find_package`) defines.  
**Alternatives rejected:** a pp namespace per library (`pp::zlib`): a consumer's own zlib would still be a second copy;
one repository owning every third-party library (an edge from repositories that don't otherwise depend on it); letting
a consumer's copy replace a patched library (pp's fixes would be dropped silently).

## CS016 — The root's pins win; a nested list fills gaps and warns

**Date:** 2026-12-11  
**Status:** Accepted (Hongwei, 2026-12-11)  
**Decision:** In one configure, the first `pp_pin` of a library is the one used; a later `pp_pin` of it changes nothing.
A `-D<PREFIX>_GIT_TAG` on the command line wins over every list, on the first configure too. When a later tag is newer
than the one used (the build may lack something that repository needs), it prints a warning naming both tags and who
asked for each; an older one (the usual case: an app ahead of a library's own list) gets one summary status line. The
warning is expected on main and is not a CI failure (a release branch's pins are checked separately). A local source
(`PP_<X>_SOURCE_DIR`, `PP_SIBLINGS_DIR`) is the root's choice, made on its command line or cache, and applies whichever
list pinned the library; a nested list cannot set one. Every repository keeps its dependencies' tags in its own
`cmake/PpPins.cmake`, read through `PpFetchPin`: the libraries below pp-cpp-core too, in place of their hard-coded
`*_GIT_TAG` defaults and implicit sibling paths, and pp-specs as a `FILES_ONLY` pin wherever tests read its vectors. The
cache names stay as they are (`PP_CPP_<LIB>_GIT_TAG`, `PP_CPP_<LIB>_SOURCE_DIR`): CI jobs and labs pass them.
`PpFetchPin`'s canonical home moves from pp-cpp-core to pp-cpp-common, the lowest repository that has a pin (pp-specs),
so that every copy, pp-cpp-core's included, is checked against a repository it already depends on (this amends CS012; a
lower repository names no higher one). The first-wins `PpFetchPin` is released before any library adopts a pin list:
with today's, a nested list would win.  
**Rationale:** The root owns the version set (CR012), but `pp_pin` follows a pin that "moved", so a nested repository's
list, read later, replaces the root's tags. Without a pin list, a library's own defaults (pp-ledger's pp-cpp-core
v2.3.0) were nobody's choice. A warning is how a consumer learns that its pin and a dependency's disagree.  
**Alternatives rejected:** failing on any disagreement (a consumer could not take a fix one library ahead of the set);
the last pin wins (today's behaviour: the root loses); a warning for every difference (an app configure would print
one per lagging library).

## CS017 — A consumer may pin one repository and take its set

**Date:** 2026-12-11  
**Status:** Accepted (Hongwei, 2026-12-11)  
**Decision:** `pp_pins_from(<repo>)` reads that pinned repository's `cmake/PpPins.cmake` as the consumer's defaults for
everything below it. A consumer pins the one pp repository it uses (for example `pp-cpp-comms`) and gets the set that
repository's CI tested together; its own `pp_pin`s, read first, still win (CS016). Such an override makes a build that
repository's CI never ran, which CS016's warning says; `pp_pins_from` alone is the tested way. pp's apps keep their
explicit lists.  
**Rationale:** A consumer outside pp should not have to know eight library tags that work together. The tag of the top
repository already names a tested set.  
**Alternatives rejected:** a separate release-set repository or tag (one more thing to move on every release); installed
packages (see the README, § 8).

## CS018 — A repository changes nothing outside its own targets

**Date:** 2026-12-11  
**Status:** Accepted (Hongwei, 2026-12-11)  
**Decision:** A repository's own settings are named `PP_<REPO>_*`: its version (`PP_NODE_VERSION`), its tests, labs and
tools, its options. A name without a repository (`PP_HEADLESS`, `PP_CAPABILITIES`, `PP_WARNINGS_AS_ERRORS`,
`PP_SIBLINGS_DIR`) is reserved for a setting the whole build shares on purpose; `PP_VERSION`, `PP_RELEASE_VERSION` and
`PP_BUILD_TESTS` (CS011) move to the repository names, the old ones read for one release as CS011 did. A repository,
whether added as a project or through a module included into another project's scope, sets no cache value outside those,
never another repository's `PP_<OTHER>_*`, and forces none: a forced `PP_HEADLESS` or a dependency's
`PP_<OTHER>_BUILD_TESTS` overrides what the consumer chose. These rules bind a repository added to or included by
another project; the top-level project, an app's root above all, sets what it needs for its own build (pp-ledger-apps'
directory-wide `-ffile-prefix-map`, which keeps build paths out of its dependencies' code, stays). It forces no build
type and adds no directory-wide definitions, options or include directories to a scope it does not own: definitions go
on its targets (`INTERFACE` where a consumer needs them; compile options such as MSVC's `/utf-8` likewise). A setting a
consumer must share with it (the MSVC runtime library, `NOMINMAX`, `_WIN32_WINNT`) is documented (CS019), not imposed.  
**Rationale:** Forced `BUILD_SHARED_LIBS`, `BUILD_TESTING` and `ZLIB_*` values, a forced Release build type and a
directory-wide `PP_HEADLESS=1` all reach the consumer's own targets today. A shared name hides a second problem: pp-node
reads `PP_VERSION` from the cache, so nested in a build that already has one it takes the consumer's version, silently.  
**Alternatives rejected:** documenting the leaks (a consumer cannot undo a forced cache value without forcing it back).

## CS019 — The consumer contract is written down and configured in CI

**Date:** 2026-12-11  
**Status:** Accepted (Hongwei, 2026-12-11)  
**Decision:** Each repository's `docs/BUILD.md` has a section on adding it to another project: the CMake version, the
languages `project()` must enable (C and C++; on Windows the assembler languages BoringSSL needs), the C++ standard, the
Windows settings to share, the options it reads, and that a consumer's own copies of shared libraries must be visible
where the repository is added (defined at the root or as `IMPORTED GLOBAL`), or the repository cannot see them and adds
its own. Its CI configures a minimal consumer (`cmake/consumers/<name>/`,
like pp-cpp-core's card consumer) that defines its own googletest and zlib first and then adds the repository the
documented way, next to CS010's modes.  
**Rationale:** Each problem in § 8 was found by a consumer, after a tag. A consumer job finds the next one in the
repository's own PR, as CS010 does for its own modes.  
**Alternatives rejected:** building the consumer fully (a configure finds every problem listed; the card consumer builds
because it is small).

## CS020 — Every third-party library has one home, chosen by what it is

**Date:** 2026-12-11  
**Status:** Accepted (Hongwei, 2026-12-11); its examples amended with DG013 (Hongwei, 2026-12-28): Opus, which 1
named as pp-cpp-comms', is leaf plumbing in `pp-cpp-third-party` from that repository's v1.3.0, since media and
messaging's voice messages come to sit in two repositories and neither patches it  
**Decision:** pp keeps its own copy of what its products depend on, one copy per library, in one home:

1. A library that is part of a module's job lives in that module's repository, which patches and upgrades it; others
   reach it only through that repository's targets (pp-cpp-crypto's BoringSSL, the SDL3 fork in pp-cpp-sdl (CS022),
   …).
2. A building block several repositories need is one pp capability: JSON is pp-cpp-common's, and no other JSON library
   enters pp; HTTP (server, client, websockets) is one library in a narrow standalone target of pp-cpp-core's net, made
   from pp-ledger's copy of cpp-httplib, which pp-ledger and pp-node's status server then use.
3. Leaf plumbing no module owns (zlib, sqlite, googletest, Opus) lives in `pp-cpp-third-party`, which depends on
   nothing: each library its own target under its standard name (CS015), its provenance and local patches in
   `UPSTREAM.json`.

A library moves to a module's repository when pp has to patch it for that module. A repository never carries a second
copy of a library that has a home (pp-node's and pp-dude's sqlite both come from `pp-cpp-third-party`, in place of
CS015's example of pp-dude keeping its own).  
**Rationale:** "Near the lowest first user" is clear on one dependency path, not across two: zlib, sqlite and googletest
each have two copies, and HTTP is done three ways. A home by kind gives each copy an owner who upgrades and patches it,
one version, and one place a security fix goes.  
**Alternatives rejected:** fetching leaf libraries from upstream at a listed version (pp keeps its own copies of what
its products depend on); one repository for every third-party library (a bump to any library would wait on one release,
a large fetch, and SDL3's patches belong with the UI's owner); leaf libraries in pp-cpp-common (every fetch of it would
carry them, and pp-cpp-ui does not depend on it).

## CS021 — A machine fetches a pinned repository once

**Date:** 2026-12-11  
**Status:** Accepted (Hongwei, 2026-12-11)  
**Decision:** `PpFetchPin` keeps a mirror of each repository it fetches in one cache directory per machine
(`PP_FETCH_CACHE`, by default the user's cache directory; empty turns it off), clones each pin from the mirror, and
fetches from the network only a tag the mirror does not have. A packaged build may use the cache: a pin is a tag, and
the mirror holds the same commits. CI keeps the cache directory between runs, keyed by the pin list.  
**Rationale:** each new build directory (a worktree per branch, every CI job) clones every pinned repository again; with
googletest and the third-party sources in pinned repositories (CS020), one cache covers all of it.  
**Alternatives rejected:** a shared `FETCHCONTENT_BASE_DIR` (build directories of different pins would overwrite each
other's sources); a download cache for googletest alone (the pinned pp repositories are most of the traffic).

## CS022 — SDL is pp's own code, in pp-cpp-sdl, owned by concern

**Date:** 2026-12-11  
**Status:** Accepted (Hongwei, 2026-12-11)  
**Decision:** The SDL3 fork (with SDL3_image) moves from pp-cpp-ui to a repository of its own, `pp-cpp-sdl`, owned by
the bottom layer's owner, with a CI that compiles every platform. pp treats it as its own code, owned by concern within
one library: window, video, input and GL for the UI; camera and audio for media; the core and platform layer for the
repository's owner, reviewed by both. Each concern keeps its patches, tests and device checks. Subsystems pp does not
use are off by default, each concern turning on its own. SDL is included only at each repository's platform edge:
pp-cpp-ui's platform backend, pp-cpp-comms' media device backend (which also provides the rest of comms what it needs of
the platform, such as Android's JNI environment), and an app's own platform layer (an app is a root, with platform needs
of its own); everything else uses pp interfaces, and a repository that includes SDL pins `pp-cpp-sdl` itself. Patches
only an app needs (Android activity glue, IOStream, logging) belong to the core and platform concern, reviewed by that
app's owner. Each repository moves its includes to its edge at its step: today SDL is included more widely (14 files in
pp-cpp-comms, 88 in pp-dude). Patches are small documented commits; pp does not offer them upstream until this policy
changes (amended 2026-12-12, Hongwei), and keeps them documented so that it can. This extends CS020: a library patched
for more than one module gets a repository of its own.  
**Rationale:** pp-cpp-comms' media took pp-cpp-ui only to reach SDL's camera and audio, and the camera's patches sat in
a repository whose CI never compiled them. SDL's subsystems share an initialization, an event queue and a platform
layer, so splitting its source would leave both halves needing the same core and cost every upstream update.  
**Alternatives rejected:** SDL staying in pp-cpp-ui (the UI engine would own media's devices); in `pp-cpp-third-party`
(a patched fork with two owners, not leaf plumbing); splitting SDL's source by concern (a deep fork of a shared core,
upstream updates lost).

## CS023 — Third-party code is credited where it lives, and a product ships the sum

**Date:** 2026-12-16  
**Status:** Accepted (Hongwei, 2026-12-16: "Let's honor the third party's work"; code pp has changed a great deal is
covered at his request)  
**Decision:** Every C++ repository carries `THIRD_PARTY_NOTICES.md` at its root: a section for each third-party
component whose code or assets can end up in a consumer's binary or package, with its version, origin, SPDX licence id,
the licence chosen where there is a choice, and the full licence and notice texts, unchanged. A repository that carries
none says so. Its lint keeps the file in step with what is vendored and fetched. A vendored copy keeps upstream's
licence files. Code pp has changed stays its authors' work, however much was rewritten or renamed: its section names
what it derives from and at which version, says that pp changed it and what, the authors' copyright headers stay or
are put back, and it is never presented as pp's original work. A product (an app, a node) joins the files of the repositories it pins to its own at build time, ships
the result in every package and shows it to the person using it; its lint fails when a pinned repository has no file
([README § 11](README.md#11-third-party-licences-credited-where-the-code-lives-shipped-by-the-product)).  
**Rationale:** The apps shipped no notices. The repository that vendors a library knows what it is, which version,
and which licence was chosen, so it is the one place that can keep the list true (CS020: one home, one owner). A
product that wrote the list itself would write it a second time for every product, and would not notice when a
dependency added a library. A file in every repository, even an empty one, makes a missing file a defect a check can
see. pp builds on other people's work and has reshaped some of it deeply (a UI engine, SDL); the more pp changes, the
easier it is to lose sight of whose work it was, so the rule says most about exactly that code.  
**Alternatives rejected:** one list in each product (written once per product, stale when a dependency changes); a
list generated by scanning the build (finds libraries, not the licence chosen or the notices a licence requires); a
list for each platform (more to keep true, for no obligation: crediting a component a build leaves out is harmless).

## CS024 — Ownership rules are one convention, written once

**Date:** 2026-12-16  
**Status:** Accepted (Hongwei, 2026-12-16)  
**Decision:** The rules for who may destroy what are one convention for every C++ repository, written in
[§ 12](README.md#12-ownership-and-lifetime): only the parent destroys a child; one durable owner, with short pins;
destroy on the owner's thread; no use after erase; observers do not own; stop and join before destroy; queued work that
captures raw self goes through pp-cpp-common's `pp::Lifetime`. A repository keeps what is its own beside its code (its
owners' threads, where the rules show up, its list of owners that capture raw self) and links to § 12 for the rules.  
**Rationale:** The rules were written in the app's repository, and the repositories below it follow them: one cites
them from its server code, which a lower repository may not do, and another restates the first rule as a decision
of its own. A rule every repository follows belongs where every repository may link. The type the last rule names is already in the lowest
repository.  
**Alternatives rejected:** a copy in each repository (they drift, and a reader cannot tell which one binds); the rules
in pp-cpp-common beside `Lifetime` (six of the seven are about design, not about that type, and the convention's other
rules for C++ are here); moving the threading document too (it describes one app's threads; only the stop order is
general, and rule 6 carries it).

## CS025 — Inherit to be substituted, not to share code

**Date:** 2026-12-17  
**Status:** Accepted (Hongwei, 2026-12-17)  
**Decision:** Inheritance is the right tool when callers hold the base and do not care which derived class they were
given, and [§ 13](README.md#13-inheritance) says so in those words: interfaces, ports, and a base with code whose data
is private are welcome. One level is the default, a second is explained in a sentence, and more needs a decision.
Capability bases (`pp::Module`, `std::enable_shared_from_this`, a no-copy marker) are a known few. Inheritance is not
used to borrow code, to hold variants that differ only in values, or to mirror products. The section also names what
avoiding inheritance looks like (a struct of callbacks set together, a repeated `switch` on a kind, copied code), as
smells of the same weight. It is checked by review questions, not by a script, and existing code is held to it only
when it is next changed.  
**Rationale:** Nothing general was written. Two decisions about one design say "composition, not inheritance", and
agents read them as a rule for all C++; the usual wording, "prefer composition", is read as "never inherit" and
produces callback structs and repeated switches. The code already inherits where it should: most derived classes
implement an interface that has several implementations, protected sections are rare, and classes derived from
concrete classes are few. A test that names both the right use and both ways of getting it wrong keeps that, and lets
an agent choose inheritance without arguing for it.  
**Alternatives rejected:** leaving it unwritten (the pressure stays, and its strength depends on which decision an
agent read last); "prefer composition" as a suggestion (too vague to review against, and it pushes one way only); a
lint on depth or on `protected` (it would count the allowed cases too, and the question is what a caller holds, which
a script cannot see); a sweep of existing code (churn with no use behind it).

## CS026 — A library hands over data; the app words it

**Date:** 2026-12-21  
**Status:** Accepted (Hongwei, 2026-12-21)  
**Decision:** Only an app decides what a person reads. A library gives typed data: what happened as a kind with its
fields, a time as UTC Unix milliseconds, an amount as base units with its network. It builds no sentence, formats no
value for display, and picks no text key. Stored rows keep the data, not the sentence. Text on the wire, log text and
an error's detail for developers are not display and stay where they are. [§ 14](README.md#14-text-a-person-reads)
has the rules. Existing code is moved step by step: the data beside the text, the app switches, the text goes; a
repository is done when it no longer calls `Localized()`, checked by a lint line.  
**Rationale:** Libraries worded lines themselves through the app's catalog, with dates and amounts already made
into text, and kept the values behind them private. An app then could not say "ends in 3 days", show an amount in
its own form, or word a line differently on a small screen, without reading the library's text back or reaching
into its private headers. Wording, language and formats change with the product and the person; what happened does
not. Keeping the two apart lets a library be tested on data, lets a second app use it with other words, and lets
kept history follow a change of language.  
**Alternatives rejected:** the library picks a text key and passes typed values for the app to format (it still
chooses the sentence, and has to know names in the app's catalog); applying the rule to new code only (two ways to
do one thing, for as long as the old code lives); one sweep across every repository (it breaks every pin at once and
is too large to review); a wider data read beside the text, kept for good (the text would stay the easy path).

## CS027 — Every decoder of outside bytes has a fuzz target

**Date:** 2026-12-21  
**Status:** Accepted (Hongwei, 2026-12-21)  
**Decision:** A function that turns bytes someone else wrote into a value has a fuzz target in its own repository,
run under the sanitizers on every pull request with a fixed seed and a fixed number of runs, seeded from the
repository's tests and the pp-specs vectors. New seeds are for a scheduled job. An input that found a fault is kept
as a test. The helper that builds a target is written once. Existing decoders get targets step by step, those a
stranger can reach first. [§ 15](README.md#15-bytes-from-outside) has the rules.  
**Rationale:** Every pp program takes bytes from parties it does not trust: any peer can open a transport, any
account can send a message, any node can answer. Tests and vectors show that right bytes decode and that known
wrong ones are refused; they do not look for the input nobody thought of. No repository had a fuzz target, while
most already build with the sanitizers that make one useful. A target is a few lines a decoder, and what it finds
is found before a stranger does.  
**Alternatives rejected:** more hand-written cases of bad input (they cover what the author imagined); one fuzzing
job in a product for all libraries (each repository answers for its own quality, and a library's decoder is reached
best from its own repository); long runs only, on a schedule (a pull request that breaks a decoder would merge
first); a timed run with a new seed on every pull request (a fault that was there before would stop a change that
did not make it, and the check would soon be switched off); a rule for new decoders only (the old ones are the
ones strangers can reach today).

## CS028 — A component is handed its time

**Date:** 2026-12-21  
**Status:** Accepted (Hongwei, 2026-12-21)  
**Decision:** Wall time is for what is stored, sent or shown; steady time is for how long. A component takes the
clocks it needs from its owner, and only a root reads the system clock. A test moves the clock it handed in and does
not sleep. Real pacing loops and tests of real time are outside the rule and say so. Existing code moves when it is
next changed, and at once when its test fails by timing. [§ 16](README.md#16-time) has the rules.  
**Rationale:** Both forms were in use side by side: some components took a clock, many more read the global one, and
their tests waited in real time, with sleeps by the hundred in one repository. Such tests are slow, and they fail on
a loaded machine, where the repair so far has been to pace the test. Some timeouts were measured on the wall clock,
which moves when a phone's time is set or a small computer first hears the network time. Time handed in makes a test
of ninety days run in a moment, and makes the two times a choice the code states.  
**Alternatives rejected:** one global clock that tests can replace (hidden state shared by every test in a
process, and by threads that outlive a test); longer sleeps and retries for tests that fail by timing (it hides the
fault and slows every run); a clock class of its own in each repository (a function that returns milliseconds is
already the common form, and needs nothing shared).

## CS029 — A log is written to be sent

**Date:** 2026-12-21  
**Status:** Accepted (Hongwei, 2026-12-21)  
**Decision:** No log line, at any level, carries a secret or content. An account, device or peer id is written
through one helper that keeps its first 8 characters, and a lint line refuses an id written without it. Kinds,
codes, counts, sizes, public ids of services and public ledger data are free. A node's log follows the same rules.
Addresses of other people's devices wait for a decision of their own
(CS031). [§ 17](README.md#17-logs) has the rules.  
**Rationale:** A person who asks for help sends a log, and a log is kept, copied and read by people the person never
chose. No secret was found in a log line, but nothing said what a line may carry, and lines at the ordinary level
named the accounts a person exchanges cards and messages with: a log was a list of contacts. A short id still lets
one party be followed through a log, which is what the lines are for.  
**Alternatives rejected:** ids only at the debug level (the lines that explain a fault are the ordinary ones, and
levels are changed in the field); scrubbing a log when it is exported (it must know every form an id takes, and it
fails silently when a new one appears); hashing ids for each log (two logs of one fault could no longer be read
together); no rule, and care in review (that is what there was).

## CS030 — A new interface takes an id as its type

**Date:** 2026-12-21  
**Status:** Accepted (Hongwei, 2026-12-21)  
**Decision:** A function, field or callback added to a module's interface takes each id as a small type of its
kind, defined in the lowest repository that defines the id and added when first needed. Text stays inside a module
and at the edges where an id meets JSON or a store. A function takes all its ids as types or none. Existing
interfaces are moved only when changed for another reason. [§ 18](README.md#18-ids-have-types) has the rules.  
**Rationale:** Account, device and peer ids travel as plain strings through hundreds of parameters, often two or
three in one call, so one passed for another compiles and is found late, if a test happens to cross it. A type for
each kind costs a few lines once and lets the compiler check every call after. `RelayId` in pp-cpp-core shows the
form works.  
**Alternatives rejected:** a sweep of existing interfaces (every signature in several repositories and their
consumers at once, for a fault that has not been shown to bite yet); one generic id type with a tag checked at run
time (the compiler would check nothing); naming conventions for parameters (they are what there is).

## CS031 — A log writes an address by its kind

**Date:** 2026-12-21  
**Status:** Accepted (Hongwei, 2026-12-21)  
**Decision:** A log writes a network address through one helper, by what the address is. An address its holder
published for anyone, and a local one, are written whole. Every other address, the writer's own included, keeps its
network part (three octets of IPv4, 48 bits of IPv6) and its port. An address learnt from a contact, a card, an
invite or a routing record in the DHT is not published, even a node's. A host name that is not published is never written. An error's detail
follows the log rules, and a screen is not a log. [§ 17](README.md#17-logs) rules 6 to 8 have the rules. It
completes CS029.  
**Rationale:** Whole addresses make a log a history of where a person and their contacts were. No addresses would
take away what faults in reaching a peer are found by: which side dialed, on which network, and whether a port was
kept. The network part still shows "the same network" and "it moved"; the port is what faults behind a router turn
on. Shortening the writer's own address by the same rule means what one device writes for another is what the other
writes for itself, so two logs of one fault read together. The limit is stated, not hidden: a network part places a
device at about a city and a provider, and with the port a host that listens can be found by probing.  
**Alternatives rejected:** dropping the port as well (the diagnosis of faults behind a router rests on it); a hash
of each address for each log (two logs could not be read together, CS029); whole addresses at the debug level only
(levels are changed in the field, CS029); two octets or 64 bits (too coarse to see a network change, and 64 bits of
IPv6 is often one household); a special case for a local IPv6 address that holds a hardware address (it names a
device only to a reader who has more than the log).
