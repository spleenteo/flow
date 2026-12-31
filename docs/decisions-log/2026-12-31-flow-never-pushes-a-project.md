---
kind: decision
status: active
superseded_by: null
work: continue-works
area: workflow
touches: [shared/scripts/home-git, shared/work.md, skills/project/SKILL.md]
description: "/flow:project commits a home kept in git but never pushes it or asks to; closing messages count unpushed commits, and a push is ordered by the user."
---

# /flow:project commits a home kept in git and never pushes it

**Date**: 2026-12-31

## The decision

`/flow:project` commits a home that lives in a git repo, on the current branch, and never pushes it nor asks to. The messages at a slice's close, the project's close and the archive say in one line how many commits aren't pushed, when git can tell without the network. A push is ordered by the user, in their own words, when it suits them.

## Context

The slice first offered a push at every close. A script was to publish exactly the commits shown to the user; the yes can arrive hours later, and in between the branch, the remote or its address can change. A project's `constraints.md` holds money and people, so a commit published by mistake costs more than in a code repo.

## Alternatives discarded

- **A push offered at every close and run by a script after an ok**: after three fix rounds it could still publish commits never shown, and the script had grown from 113 to 144 lines.
- **A push tied to the two ends of the list shown, with `--force-with-lease`**: it held in every case tried, but it needs the network at each close and keeps a question the owner prefers not to be asked.

## Consequences

Commits can stay on one computer until the user remembers them; the count in the closing messages is the only reminder, and it is missing when the branch follows nothing on a remote. `shared/scripts/home-git` only reads and can publish nothing.

## Reopen when

Users of `/flow:project` lose work because a push was forgotten, or ask for the push at the close.

## References

- [slices § V3](../work/archive/2026-12-30-continue-works/slices.md)

## Status log

- 2026-12-31 — recorded
