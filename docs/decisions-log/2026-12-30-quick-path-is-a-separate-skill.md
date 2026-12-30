---
kind: decision
status: active
superseded_by: null
work: quick-dev
area: workflow
touches: [skills/quick/SKILL.md, skills/dev/SKILL.md]
description: "Small changes get their own skill, /flow:quick, sharing /flow:dev's rules by citation; no quick mode inside /flow:dev."
---

# The path for small changes is its own skill, `/flow:quick`

**Date**: 2026-12-30

## The decision

The path for small changes is its own skill, `/flow:quick`, with its own short file and its own agent for the review. It shares the rules of `shared/work.md` and `agents/executor.md` by citing them, and hands a change that grows over to `/flow:dev`, which adopts the branch.

## Context

Small features and frontend changes need no shaping, no plan and few tests, but `/flow:dev` always opens a work with its folder, its state and its two stops per slice. A lighter path was needed, and the question was where it should live.

## Alternatives discarded

- **A quick mode inside `/flow:dev`**: one command to remember, but every small request would load the whole conductor, and each of its rules would need an exception for the quick case.
- **Keep using the one-slice short path of `/flow:dev`**: nothing to build, but it still writes a work folder, a plan and a ledger for a change of a few lines.

## Consequences

Two development commands, so the user has to choose; the README and the site say which one fits. The two skills share sections by citation, so a change to a shared section must be checked against both. `/flow:quick` has a size limit, since it is loaded for every small request.

## Reopen when

Users often start with the wrong command, or the hand-over from `/flow:quick` to `/flow:dev` becomes the common case.

## References

- docs/work/archive/2026-12-29-quick-dev/slices.md

## Status log

- 2026-12-30 — recorded
