---
kind: decision
status: active
superseded_by: null
work: continue-works
area: workflow
touches: [shared/work.md, skills/quick/SKILL.md]
description: "A closed quick branch is told from git alone, by the merge that brought in its quick file; no record of closed branches is kept."
---

# A closed quick branch is told by its merge, from git alone

**Date**: 2026-12-30

## The decision

A closed `/flow:quick` branch is recognised from git alone: its tip was taken in by a merge commit on the default branch, on its mother or on the mother's remote side, and that merge brought in the branch's quick file. Every copy of the branch, local and remote, is tested. No record of closed branches is kept.

## Context

A quick branch can be resumed by name and from another computer, so Flow must tell an open branch from a closed one whose local or remote copy is still there. The quick file is removed at the close, so its absence says nothing, and a branch can have two copies of different age.

## Alternatives discarded

- Keep a record of closed branches, a committed list or a kept quick file: simple to read, but it leaves in the mother a trace for every small change, which the quick file's decision rules out, and it needs a commit after the merge.
- Use `git merge-base --is-ancestor` alone: one command, but a branch with no commit of its own looks merged, and so does a slug used again.

## Consequences

A pull request merged by squash or rebase leaves no such merge commit, so Flow asks the host when it can, or the user. A branch opened with 0.7.0, or in a repo that ignores the work folder, has no quick file in its history: Flow does not say it is closed, it shows the requests and asks. `/flow:continue` uses the same rule.

## Reopen when

Most projects that use Flow merge by squash, so the question comes up at almost every resume.

## References

- docs/work/archive/2026-12-30-continue-works/slices.md
- docs/decisions-log/2026-12-30-quick-branch-keeps-a-file-only-while-open.md

## Status log

- 2026-12-30 — recorded
