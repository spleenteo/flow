---
kind: decision
status: active
superseded_by: null
work: continue-works
area: workflow
touches: [skills/quick/SKILL.md, shared/work.md]
description: "An open quick branch keeps its state in a committed file, removed at the close; rules out git config only, a kept record and one shared file."
---

# A quick branch keeps its state in one file only while it is open

**Date**: 2026-12-30

## The decision

A `/flow:quick` branch keeps its state in one file, `<root>/work/quick/<slug>.md` (dates, mother branch, requests, context, what is done and left), written in the commit of the first approved change, updated in the later ones and removed by one commit at the close, before the changelog entry and the Gate. The mother's files never hold it; the branch's history does.

## Context

In 0.7.0 `/flow:quick` left no state file, to stay light: mother and requests lived in the local git config. An open quick branch was then invisible from any other branch, had no date and no context, and could not be resumed on another computer.

## Alternatives discarded

- **Keep the state in the git config, with more keys**: nothing to commit, but it stays hidden and local to one computer.
- **Keep the file after the close, as a record**: one file per small change piles up in the mother, and the changelog and git history already say what was done.
- **One shared file for all quick branches**: two open branches would conflict on it at every merge.

## Consequences

One commit more per change. The file is committed and may reach a public repo, so its context holds nothing the user would not publish. A close interrupted after the removal reads the last version from history, and a pull request merged by squash loses that history. The git config stays as the fallback for branches without a file.

## Reopen when

Quick branches turn out to be closed almost always in the session that opened them, so the file is written and never read.

## References

- [shaping](../work/archive/2026-12-30-continue-works/shaping.md)

## Status log

- 2026-12-30 — recorded
