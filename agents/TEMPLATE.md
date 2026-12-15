# Template for a repository's `AGENTS.md`

Copy the block below into the repository's `AGENTS.md` and fill each heading. Keep every heading, in this order, so an
agent finds the same thing in the same place in every repository. Rules for the file
([repo-docs](../programs/repo-docs/README.md) § 5):

- It is short: what an agent must know before its first change, with links to `docs/` for the rest.
- It holds no status, no phase list and no "what's next". Those are in each project's `CURRENT_STATE.md`.
- It repeats nothing from the [common guide](COMMON.md). Where it replaces a common suggestion, it says so.
- A tool's own file (`CLAUDE.md`, an editor's rules file) holds one line pointing at `AGENTS.md`.

```markdown
# Agent guide for <repository>

Read the [common agent guide](https://github.com/people-post/pp-specs/blob/main/agents/COMMON.md) first. This file adds
what is specific to this repository.

## What this repository is

One paragraph: what it owns, and what it does not.

## What it builds on

Its dependencies, what it uses each for, and where their pins live. Nothing that depends on it.

## Docs

Where things are: `docs/` (what the repository is), `projects/` (what is changing; status in each
`CURRENT_STATE.md`). Name the few docs an agent should read first.

## Build, test and checks

The exact commands to build and test, and the checks to run before a pull request (the ones CI runs).

## Rules here

What bites in this repository: frozen formats, platforms, generated files, who must review what.

## Common tasks

| Task | Where to look |
|------|---------------|
| … | paths and stable docs only |
```
