---
kind: decision
status: active
superseded_by: null
work: quick-dev
area: workflow
touches: [skills/quick/SKILL.md, shared/work.md]
description: "Quick commits changelog entry and version before the one Gate; the merge takes only the sha it passed, so a changed branch drops and rewrites the entry."
---

# /flow:quick writes the changelog entry before the one Gate and merges only the sha that Gate passed

**Date**: 2026-12-30

## The decision

In `/flow:quick`'s close the changelog entry and the version are committed before the one Gate, and the merge guard accepts only the sha that Gate passed on; whenever the branch changes after the entry (a red Gate, a mother that moved, one more request, the way out), the entry is taken out first and written again: `git reset --keep` while it is the unpushed tip, otherwise `git revert` followed by a merge of the mother.

## Context

The full suite must run once, on exactly the code that gets merged, while the entry is a commit of its own and its version number depends on the mother, which can move until the last moment. Two branches with the same bump merge the version file cleanly, so a number left in place can silently collide.

## Alternatives discarded

- **Write the entry after the Gate**: the guard would then refuse the merge, or the whole suite would have to run a second time on every merge that writes an entry.
- **Write the entry after the Gate and loosen the guard for changelog commits**: the merged sha would no longer be the one the Gate passed on.
- **Always drop the entry and rebase, even when it was pushed**: simpler, but it rewrites shared history and needs a forced push.

## Consequences

Flow must recognise its own commit, by the sha kept in `branch.quick/<slug>.flow-entry`; a commit that also holds other files is never thrown away, the user is asked. A mother that moves after the entry costs a new entry and a new Gate.

## Reopen when

Versions are assigned after the merge, for example by a release tool, so the branch no longer carries the number.

## References

- [slices](../work/archive/2026-12-29-quick-dev/slices.md)

## Status log

- 2026-12-30 — recorded
