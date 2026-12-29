---
kind: decision
status: active
superseded_by: null
work: cheaper-runner
area: engine
touches: [agents/slice-runner.md, shared/work.md, skills/dev/SKILL.md]
description: "flow:slice-runner runs on the mid tier (sonnet, medium effort); reviews and planning stay on the top tier. Rules out moving the loop back or cutting reviews."
---

# flow:slice-runner runs on the mid tier

**Date**: 2026-11-05

## The decision

flow:slice-runner runs on the mid tier (model: sonnet, effort: medium in its definition); planner, plan-reviewer, impact, the final review, a critical task's review and a third fix round stay on the top tier. The runner coordinates, dispatches and writes the ledger; its judgment calls are rulings on findings the top-tier reviews already shaped.

## Context

Usage of 2026-11-04/05 put flow:slice-runner at 22% of all Claude usage, the largest single agent, and flow:task-reviewer at 11%. The runner's share came from one top-tier context alive for the whole slice (9 to 48 minutes) that receives every executor report, every review verdict and every ruling, resending everything on each turn. The decision of 2026-10-29 (slice-execution-runs-in-a-runner-subagent) names "a measured work shows the runner costing more than the context it saves" as its reopen trigger; this measurement is of the runner's cost, but the runner still saves the main session's context, so that decision is not reopened: the runner stays, its tier changes.

## Alternatives discarded

- **Keep the runner on the top tier and cut elsewhere (fewer reviews, one impact agent)**: the runner's cost is volume times price, not judgment; the judgment that needs the top tier is done by other agents, so the price was the lever with no loss of checks.
- **Reopen the 2026-10-29 decision and move the loop back into the main session**: that trades the runner's cost for the main session's growth (167k average, +55k per slice measured then), which is what the runner was created to stop.
- **Add a ledger line recording the runner's own model so the tier is verifiable from the ledger**: the head is written by whoever runs the loop first (the conductor in the fallback, or at a resume), so the line would be missing or wrong on those paths; /tasks is the observation instead.

## Consequences

A user's model_mid preference now reaches the runner too (README § Tiers says so). The runner's rulings are made on the mid tier; the final review and critical reviews, on the top tier, are where a wrong ruling is caught. The first measured comparison is the cheaper-runner work itself: $18.45 through V1 with the 0.6.0 runner on opus (main session $11.41, opus agents $6.25, sonnet agents $0.79), to be compared with a slice run under the released change.

## Reopen when

A measured work shows the mid-tier runner making rulings the final review has to undo, or the price gap between the tiers closes.

## References

- docs/work/archive/2026-11-05-cheaper-runner/slices.md § V1
- [slice-execution-runs-in-a-runner-subagent](2026-10-29-slice-execution-runs-in-a-runner-subagent.md)

## Status log

- 2026-11-05 — recorded
