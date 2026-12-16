# Agent guide for pp-specs

Read the [common agent guide](agents/COMMON.md) first. This file adds what is specific to this repository.

## What this repository is

People Post's shared specifications: the contracts more than one repository implements, their frozen test vectors,
the programs that span repositories, the [vision](VISION.md) and the common agent guide. It holds no code that ships.

It does not hold a repository's own design, architecture or operations (they stay with their code), plans and to-dos,
or anything about a private deployment.

## What it builds on

Nothing. Every implementation pins a tag of this repository; this repository pins none of them. A doc here may link to
a repository's own design, by an absolute URL on its `main`.

## Docs

| Path | Holds |
|------|-------|
| [`README.md`](README.md) | What lives here, the rules, and how an implementation pins a tag. Read it first |
| [`VISION.md`](VISION.md) | What all of the work is for |
| [`contracts/`](contracts/README.md) | Formats and protocols: bytes, fields, rules, refusal codes |
| [`vectors/`](vectors/README.md) | The frozen `*_vectors.json`, with `manifest.json` |
| [`programs/`](programs/README.md) | Cross-repository work: each program's design, decisions, phases and state |
| [`agents/`](agents/COMMON.md) | The common agent guide and the template for a repository's `AGENTS.md` |

This repository's `programs/` is what `projects/` is elsewhere, and its `contracts/` is what `docs/contracts/` is. A
program's status lives only in its `CURRENT_STATE.md`.

## Build, test and checks

Nothing is built. CI runs four checks; run them all before a pull request, with new files staged:

- `python3 scripts/check/check_json.py`: every JSON file parses.
- `python3 scripts/check/check_vectors.py`: a vector file changes only with its sha256 line in `vectors/manifest.json`.
- `python3 scripts/check/check_links.py`: links between files resolve.
- `bash scripts/check/check_private_infra.sh`: nothing names a private deployment's details.

## Rules here

- **Only shared things come here:** a contract implemented by more than one repository, its vectors, or a program that
  spans repositories.
- **Vectors are frozen.** Never change a published case's bytes or verdict. Add cases, or a new version of the format
  with its own file. A vector file is regenerated only by its documented generator, and the diff must add, not change.
- **Signed strings are bytes.** A domain string inside a signed format keeps its spelling for ever, whatever a
  repository is called today. Never "tidy" one.
- **This repository is public.** Write what an implementation does; never secret names, cloud permissions,
  infrastructure repositories, or who holds which key.
- **A change to a contract the relay implements** gets the relay's maintainer as a reviewer.
- **Releases** are tags `vX.Y.Z`: a patch for wording, a minor for new cases or contracts, a major only when a pinned
  implementation would read something differently ([README § Using it](README.md#using-it-from-an-implementation)).
- **A new rule in the common guide is a decision** in [programs/repo-docs](programs/repo-docs/DECISIONS.md); its
  suggestions change by pull request.

## Common tasks

| Task | Where to look |
|------|---------------|
| Add or change a contract | [`contracts/README.md`](contracts/README.md); its vectors in [`vectors/`](vectors/README.md) |
| Add test vectors | [`vectors/README.md`](vectors/README.md): the generator, then the sha256 line in `manifest.json` |
| Start a cross-repository program | [`programs/README.md`](programs/README.md); files and their life in [repo-docs § 4](programs/repo-docs/README.md#4-a-projects-files-and-their-life) |
| Move a file here from another repository | Copy it unchanged; make its links absolute URLs on `main` of the repository they point into, or relative within this one; leave a one-line stub in the old place (`Moved to pp-specs: <URL>`). Decision ids keep their names |
| Change the common agent guide | [`agents/COMMON.md`](agents/COMMON.md); a new rule needs its decision first |
