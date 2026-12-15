# Repository docs convention

**Status:** RD001–RD004 and RD006–RD008 accepted (Hongwei, 2026-12-15); RD005, the common agent guide, and RD009,
independent projects, proposed
([DECISIONS.md](DECISIONS.md)). Rollout state: [CURRENT_STATE.md](CURRENT_STATE.md)  
**Scope:** Every `people-post` repository. A private repository follows the same rules; its state is kept with it, not
here  
**Background:** pp-dude's doc system (its `AGENTS.md`, `docs/README.md` and `projects/README.md`) and pp-dude
[capability-repos CR025](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md#cr025--documentation-lives-with-what-it-describes-pp-specs-public-holds-shared-contracts-vectors-and-cross-repo-programs)
(a doc lives with what it describes)

---

## 1. Why

The doc system started in pp-dude: `docs/` says what the system is, `projects/` says what is changing, and `AGENTS.md`
orients an agent. The repositories that left pp-dude took parts of it, each in its own way. Today two repositories
follow the whole shape, two keep their projects under `docs/`, one keeps thirteen files flat, and nine have no agent
guide. An agent arriving in a repository cannot count on finding anything in a known place, and nothing says what to
do when a doc and the code disagree.

This convention makes the docs the first thing kept right. A design is written and accepted before its code; a doc
that no longer matches the code is a defect with a known way out; and every repository can be entered through one
short guide.

## 2. Rules

1. **A doc lives with what it describes** (RD001). A repository's docs describe the repository and how it uses what it
   builds on. They name nothing that depends on it. What more than one repository shares lives in pp-specs, and
   everything else links there. The rule runs both ways: a repository holds no doc about a repository above it, and
   none whose subject now lives in a repository below it.
2. **Three places, one job each** (RD002). `docs/` is what the repository is. `projects/` is what is changing.
   `AGENTS.md` is how to work here. `README.md` tells a person arriving what the repository is for.
3. **Doc and code agree** (RD003). A difference is a defect and is never left standing. § 6 says which side changes.
4. **Few docs** (RD007). One canonical file per concern. A small repository keeps a small set. A stale doc is deleted;
   git keeps the history.
5. **What an agent needs is in the repository** (RD006), not in a tool's private notes or in someone's memory.

## 3. Layout

Every repository has the first three. The rest appear when the repository has something to put there.

| Path | Holds |
|------|-------|
| `README.md` | What the repository is for, for a person arriving |
| `AGENTS.md` | How to work here (§ 5) |
| `docs/BUILD.md` | How to build and test, and the checks CI runs |
| `docs/architecture/` | How the repository is shaped: modules, threads, ownership. Changes rarely |
| `docs/contracts/` | Formats and protocols only this repository implements: wire, disk, signed bytes, HTTP. Versioned |
| `docs/ops/` | Release, configuration and operating how-tos |
| `projects/README.md` | Index of projects: active, done |
| `projects/<name>/` | One project: `DESIGN.md`, `DECISIONS.md`, `PHASES.md`, `CURRENT_STATE.md` (§ 4) |
| `projects/_archive/` | Finished projects, kept for their decisions |

- **`projects/` is at the repository's root,** not under `docs/`.
- **A small repository stays flat.** With fewer than about ten docs, the files sit directly in `docs/`; the folders
  come when a kind has more than a few files. A library with nothing in flight has no `projects/`.
- **A product repository may add a tier** for what only it has (pp-dude's `docs/ui/`).
- **A move inside a repository leaves no stub.** Its links are fixed in the same pull request, and the links into it
  from other repositories in the same round. Decision ids keep their names, so code is untouched.

## 4. A project's files and their life

| File | Holds | Rule |
|------|-------|------|
| `DESIGN.md` | The design as it stands | Edited in place. A part that is designed but not built is marked (§ 6) |
| `DECISIONS.md` | What was decided, when and why | History. Each entry has an id, a date and a status; a later entry amends or supersedes an earlier one |
| `PHASES.md` | The order of the work | Ordering only |
| `CURRENT_STATE.md` | What is built today | The only place status lives |

A project moves through three stages, as in pp-dude:

1. **Promote.** When a phase ships, what it made true goes into `docs/` (a contract, the architecture) in the same
   release.
2. **Freeze.** The project's decisions are marked "superseded by" the doc in `docs/`. There is never a second copy to
   edit.
3. **Archive.** When delivery ends, the folder moves to `projects/_archive/`. Its ids stay valid.

### Projects are independent of each other (RD009)

Full independence is not possible in the code: two projects can change the same module, and that work has to be put in
an order. Their documents can be independent, and that is what this rule asks.

- **A project is one change, with an end.** It is not an area. An area ("the mesh", "storage") never ends and collects
  everything said about it; areas are described in `docs/`.
- **Each decision has one home.** Another project cites it by id and never restates it. A project that changes an
  older decision writes its own entry naming the one it supersedes, and the older entry gets one line pointing at it.
  That line is the only edit one project makes in another.
- **Dependence is stated and runs one way.** A project's `DESIGN.md` opens with what it builds on. Two projects that
  need each other are one project, or they share a piece that belongs in `docs/`.
- **Shared ground is promoted.** A fact two projects need (a format, an invariant) goes into `docs/`, or into pp-specs
  when repositories share it, and both cite it there.
- **The test.** A reader can review one project's design by reading only what it says it builds on. And a project can
  stop without making another project's documents wrong.

Existing projects are not rewritten for this. It holds for new projects, and for an old one when it is promoted or
archived.

## 5. `AGENTS.md` and the common guide

- **One guide per repository** (RD004): `AGENTS.md`, with the headings of the [template](../../agents/TEMPLATE.md) in
  the same order everywhere. It is short, holds no status, and links to `docs/` for depth.
- **One common guide for all** (RD005): [`agents/COMMON.md`](../../agents/COMMON.md) in this repository. Each
  `AGENTS.md` opens by pointing at it and adds only what is specific to its repository.
  - **Rules** in the common guide hold everywhere. A repository may be stricter; it never relaxes one.
  - **Suggestions** are defaults. A repository may replace one by saying so.
  - The common guide is read on `main`. No repository copies it, so it cannot drift. A new rule is a decision here;
    suggestions change by pull request.
- **A tool's own file** (`CLAUDE.md`, an editor's rules file) holds one line pointing at `AGENTS.md`.

## 6. When doc and code differ

| Case | Which side changes |
|------|--------------------|
| Not released yet | The code follows the accepted doc |
| Released: a format on the wire or on disk, a published API | What shipped is the fact. The doc is corrected, and the difference is raised with the maintainers |
| Designed, not built yet | Neither. The doc says so |

- **Marking "designed, not built".** A note at the top of the section names what is built and where its description
  is, and the project's `CURRENT_STATE.md` lists the differences. Without the note, a reader cannot tell a plan from
  a fact.
- **Finding a difference.** Fix a small one in the pull request where it is found. Open an issue labelled `doc-drift`
  for anything larger; it goes ahead of new feature work in that area.
- **Not making one.** Behaviour and its doc change in one pull request. A change to a format, to an API another
  repository calls, or to how modules depend gets its decision accepted before the code merges.

This replaces "code wins if docs disagree" in pp-dude's `AGENTS.md`.

## 7. Rollout

Each repository's maintainers apply the convention in their repository. Three steps, cheapest first:

1. **Guide and layout.** `AGENTS.md` from the template; `projects/` at the root; `docs/` in tiers where the repository
   is large enough; tool files reduced to a pointer. Every repository can do this at once.
2. **Docs in the right repository.** A doc about another repository moves to it, and a doc about several moves here.
   Most of this is in pp-dude, which was first: the projects listed in [programs/README.md](../README.md) as arriving,
   the projects whose subject now lives in a library, and its map of every repository's docs. The receiving
   repository's maintainers take each move.
3. **Doc against code.** Each repository reads its docs against its code and lists the differences as `doc-drift`
   issues. Contracts first, where a difference costs most; then architecture; how-tos as they are touched.
