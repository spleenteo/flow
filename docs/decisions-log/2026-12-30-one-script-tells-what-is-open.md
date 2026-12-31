---
kind: decision
status: active
superseded_by: null
work: continue-works
area: engine
touches: [shared/scripts/open-work, shared/work.md, skills/continue/SKILL.md, skills/dev/SKILL.md, skills/quick/SKILL.md, skills/changelog/SKILL.md]
description: "One script, shared/scripts/open-work, computes what is open and merged; shared/work.md keeps the rules and never restates them as commands."
---

# One script, shared/scripts/open-work, computes what is open and what is merged

**Date**: 2026-12-30

## The decision

What is open (`work/*` and `quick/*` branches, here and on the remote, and project homes) and what is merged is computed by `shared/scripts/open-work`: `/flow:continue` lists from it, `/flow:dev`, `/flow:quick` and `/flow:changelog` read a branch's row from it, and `shared/work.md` keeps the rules and how a row reads, never restating them as commands.

## Context

`/flow:continue` needed a search over branches, remotes, pull requests and project folders, and `/flow:dev` and `/flow:quick` needed the same answer by name. The first plan of V2 wrote it as prose. Its review found that a branch name coming from the remote could run commands through `sed`, that an adopted and archived work was adopted a second time, and that a list of 100 old branches took 41 seconds.

## Alternatives discarded

- **Searches written as prose and shell blocks in `shared/work.md`, run by the model in each command**: unsafe with names written by others, slow (41 seconds against 2 to 3), and not testable on their own.
- **The script only for `/flow:continue`, with `/flow:dev` keeping its own search**: two searches to correct, and the second one missed a pushed hand-over.

## Consequences

- One place to correct, tested with cases of its own, hostile names included.
- A skill that calls the script needs the `allowed-tools` line in its frontmatter, or the call asks for permission.
- It needs bash 3.2, awk and git, and `gh` when present; it was not tried on Linux.

## Reopen when

Flow has to run where there is no bash, or Claude Code offers its own list of open work.

## References

- docs/work/archive/2026-12-30-continue-works/slices.md § V2
- docs/decisions-log/2026-12-30-closed-quick-branch-is-told-by-its-merge.md

## Status log

- 2026-12-30 — recorded
