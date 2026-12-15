# Repository docs — decisions

Rationale for [README.md](README.md). An entry is **Accepted** when Hongwei agreed it, **Proposed** while it waits for
him. Decisions in other projects are cited with their project, since ids repeat.

## RD001 — A doc lives with what it describes, in both directions

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** A repository's docs describe the repository and how it uses what it builds on. They name nothing that
depends on it. What more than one repository shares lives in pp-specs. A repository holds no doc about a repository
above it, and none whose subject now lives in a repository below it.  
**Builds on:** pp-dude capability-repos
[CR025](https://github.com/people-post/pp-dude/blob/main/projects/capability-repos/DECISIONS.md#cr025--documentation-lives-with-what-it-describes-pp-specs-public-holds-shared-contracts-vectors-and-cross-repo-programs),
whose steps 2 and 3 this finishes.  
**Rationale:** A doc beside its subject is found by whoever changes the subject, and changes with it. A doc elsewhere
is found late or not at all. pp-dude was the first repository, so it still holds docs about code that has since moved
into libraries.  
**Alternatives rejected:** one docs repository for everything (a change and its doc land in two pull requests, and the
doc falls behind); leaving history where it was written (a reader of a library must know to look in an app).

## RD002 — One layout: `docs/`, `projects/` at the root, `AGENTS.md`

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** Every repository uses pp-dude's shape: `docs/` for what the repository is, `projects/` at the root for
what is changing, `AGENTS.md` for how to work here, `README.md` for a person arriving. The repositories that keep
projects under `docs/` move them to the root. A small repository keeps its docs flat and has no `projects/` until it
has one.  
**Rationale:** An agent or a person who knows one repository knows where to look in all of them. The split by "is" and
"is changing" keeps status out of the stable docs.  
**Alternatives rejected:** `docs/projects/` everywhere (fewer moves, but it puts changing notes inside the stable
tree, which is the mix-up the split exists to prevent); letting each repository choose (today's state).

## RD003 — A difference between doc and code is a defect

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** A doc and the code never disagree in silence. Which side changes depends on the case: before release
the code follows the accepted doc; after release what shipped is the fact, so the doc is corrected and the difference
is raised with the maintainers; a design that is not built yet is allowed and is marked as such, in the doc and in the
project's `CURRENT_STATE.md`. A small difference is fixed where it is found; a larger one becomes an issue labelled
`doc-drift`, ahead of new feature work in that area.  
**Supersedes:** "Code wins if docs disagree" in pp-dude's `AGENTS.md`.  
**Rationale:** The doc is where a design is read, reviewed and accepted, so it carries the intent. "Code wins" let a
change skip that review by simply being written. But a released format is on people's devices and cannot follow a doc,
so there the doc gives way and a person hears about it. The third case comes from a design doc that was edited in
place ahead of its code: a reader could not tell the plan from what was built.  
**Alternatives rejected:** the doc always wins (it would ask for a breaking change to a released format); the code
always wins (above).

## RD004 — Every repository has an `AGENTS.md` with the same headings

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** Each repository has one agent guide, `AGENTS.md`, with the headings of
[`agents/TEMPLATE.md`](../../agents/TEMPLATE.md) in the same order: what the repository is, what it builds on, its
docs, build and checks, the rules that bite here, common tasks. It is short and holds no status.  
**Rationale:** A new agent should be able to start with little difficulty, and the same headings mean it learns the
file once. Status in a guide goes stale; it has one home, `CURRENT_STATE.md`.

## RD005 — One common agent guide in pp-specs; rules bind, suggestions are defaults

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** [`agents/COMMON.md`](../../agents/COMMON.md) holds what is the same in every repository, in two parts.
**Rules** hold everywhere: a repository may be stricter and never relaxes one. **Suggestions** are defaults: a
repository may replace one by saying so in its `AGENTS.md`. Each `AGENTS.md` opens by pointing at the common guide and
adds only what is specific. The common guide is read on `main`; no repository keeps a copy. A new rule is a decision
in this file; suggestions change by pull request. A tool's own file (`CLAUDE.md`, an editor's rules file) holds one
line pointing at `AGENTS.md`.  
**Rationale:** The same rules written into every guide would be one copy per repository to keep equal. Read on `main`,
because a working rule should apply at once; contracts and vectors are pinned because code is built against them, and
nothing is built against a guide. Two parts, because some things must hold everywhere (compatibility, what a public
repository may say) and others are only good defaults that a repository may have reason to change.  
**Alternatives rejected:** a checked copy in each repository (the copies need a check and a pull request in every
repository for each change); pinning a tag (a new rule would reach each repository only when it next moved its pin).  
**Cost:** an agent without network access cannot read the common guide; a sibling checkout of pp-specs covers that.

## RD006 — What an agent needs is written in the repository

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** What it takes to work in a repository (how to build, which checks to run, what a compiler or a platform
refuses, how releases are tagged) is written in that repository's `AGENTS.md` and `docs/`, or in the common guide when
it holds everywhere. It is not left in a tool's private notes or in one person's memory.  
**Rationale:** Such knowledge was being learned once and kept where only one worker could read it. Written down, it
serves every agent and every person.

## RD007 — Few docs

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** One canonical file per concern. A small repository keeps a README, an agent guide and a build doc, and
adds more only when it has more to say. A stale doc is deleted, not kept beside its replacement.  
**Rationale:** Holding docs above code does not mean more docs. Every doc is one more thing that can fall behind
(RD003), so each must earn its place.

## RD008 — Rollout in three steps, cheapest first

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** Each repository's maintainers apply the convention in their own repository: first the guide and the
layout; then docs moved to the repository they describe; then the docs read against the code, contracts first,
architecture next, how-tos as they are touched.  
**Rationale:** The first step is cheap and helps every agent at once. The last is the expensive one, so it starts
where a difference costs most.

## RD009 — Projects are independent of each other in their documents

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** A project is one change with an end, not an area. Each decision has one home; other projects cite it by
id and never restate it. A project that changes an older decision writes its own entry naming the one it supersedes,
and the older entry gets one line pointing at it. Dependence between projects is stated at the top of `DESIGN.md` and
runs one way. A fact two projects need is promoted into `docs/` (or pp-specs), and both cite it there. Existing
projects are not rewritten; the rule holds for new ones, and for an old one when it is promoted or archived.  
**Rationale:** Projects cannot be fully independent in the code, since two of them may change the same module. They
can be in their documents, and that is where independence pays: a design can be read, reviewed and accepted alone, and
a project can be paused or dropped without leaving another's documents wrong. It is the rule the modules already
follow, applied to documents: one owner for each fact, dependence in one direction, and what is shared pushed down to
a place both can cite. A project named after an area breaks this first, because it never ends and every later change
to the area lands in it.  
**Alternatives rejected:** asking for projects that never touch the same code (not possible, and it would push work
into fewer, larger projects); no rule (a decision restated in two projects is two copies to keep equal, RD003).

## RD010 — Out of draft means ready to merge; merge order is written on the pull request

**Date:** 2026-12-15  
**Status:** Accepted (Hongwei, 2026-12-15)  
**Decision:** A pull request stays a draft until nothing more is coming and its CI is green. Taking it out of draft
says "ready to merge" and needs no other message. A pull request that must merge after another says so at the top of
its description: `Merge after <repository>#N`. Both are in the common guide's rule 11.  
**Rationale:** The maintainer who merges works from one list: open, not draft, green. Asking in other places whether
something is ready, or in which order, spends the scarcest attention on what the pull request can say itself.
