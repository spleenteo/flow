---
kind: decision
status: active
superseded_by: null
work: quick-dev
area: workflow
touches: [shared/work.md, skills/dev/SKILL.md, skills/quick/SKILL.md]
description: "An adopted quick work merges into its mother branch (`base:`), as the PR base with merge: pr; other works still target the default branch."
---

# An adopted quick work merges into its mother branch

**Date**: 2026-12-29

## The decision

A work that /flow:dev adopts from a /flow:quick branch (`adopted: quick/<slug>` in STATUS.md) merges, at its close, into its mother: the branch the quick branch was cut from, recorded in `base:`. With `merge: pr`, that branch is the pull request's base. Every other work keeps the existing rule, which prefers the default branch over `base:`.

## Context

/flow:quick cuts `quick/<slug>` from whatever branch the user is on (often a staging branch) and merges back there. When the request turns out too big, its way out renames the branch to `work/<slug>` and /flow:dev adopts it. The close of a /flow:dev work targets the default branch first, so an adopted work would have landed on `main`, carrying along the mother's own unreleased commits.

## Alternatives discarded

- **Send adopted works to the default branch, like every other work**: simpler, one rule, but it would publish the mother's unreleased commits and break the promise made when the quick branch was cut.
- **Make every work merge into its `base:`**: one rule again, but it changes the behaviour of all existing works, which nobody asked for.

## Consequences

Two merge rules coexist, told apart only by `adopted:` in STATUS.md. The archive moves that file, so the close reads `adopted:` and `base:` before archiving, on every path that can run the archive alone. A request typed directly as `/flow:dev <request>` from a staging branch opens an ordinary work and still targets the default branch.

## Reopen when

Works are often opened from a branch other than the default one and users expect them to return there.

## References

- [slices](../work/archive/2026-12-29-quick-dev/slices.md)

## Status log

- 2026-12-29 — recorded
