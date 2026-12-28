---
status: closed
phase: done
slice: null
step: null
work: cheaper-runner
stacks: [generic]
base: main
updated: 2026-12-28
archived: 2026-12-28
tags: [work, cheaper-runner]
description: "Move flow:slice-runner to the mid tier and make the rule that low findings are logged, never fixed, binding in the runner's loop, so a slice costs less at the same stops and checks"
---

# Status — Cheaper runner

> Update at the **end of every session**: done, remaining, blockers.

**Entry**: technical, decided on 2026-11-05 because the outcome is already one sentence: whoever runs Flow pays less per slice, with the same two stops and the same checks.

## Slices

- [x] V1 — The slice runner runs on the mid tier
- [x] V2 — Low findings are logged, never fixed; the ledger is written on time

## Pending proposals

<!-- date — kind:name — link, when an adapter returns proposed -->

## Log

<!-- date — step — done — remaining — wall-clock — cost -->
- 11-05 — opening — usage data read (slice-runner 22%, task-reviewer 11% of the last 24h); the four ledgers of guidelines-folder counted (22 tasks, 32 executor and 34 reviewer dispatches, two slices with lows raised to medium by ruling); home created on work/cheaper-runner — slicing next — — —
- 11-05 — slicing — 2 slices in slices.md (V1 runner on the mid tier, V2 lows logged only); fidelity check skipped (no frame) — impact next — 10 min — —
- 11-05 — impact — 2 agents (common and ad-hoc stack lenses): 2 high, 5 medium, 4 low after dedupe, all applied to slices.md; no split or reorder; the V2 evidence corrected (lows rode along with real mediums; the final reviews paid the extra dispatches) — plan V1 next — 12 min — —
- 11-05 — V1 close — 5 commits, 5 tasks each passed first review (lows logged only), final review done, gate green, 2 lessons, decision candidate (runner tier change referencing the 2026-10-29 decision); pending: throwaway-repo check (V1-check.md) with the user — V2 plan next — ~9 min runner — $18.45 session total through V1 (main session fable $11.41, opus agents $6.25, sonnet agents $0.79)
- 11-05 — V1 decision — recorded docs/decisions-log/2026-11-05-slice-runner-runs-on-the-mid-tier.md (545f970); session stopped here; still pending: the throwaway-repo check (V1-check.md), to run with the user before the work close — V2 plan next — — —
- 12-25 — V1 throwaway-repo check — run with the user: tiers pass (runner on sonnet, critical and final review on opus); two ledger differences, late first write and `definition: mid` for the alias, in slices.md § V1 — remaining: decide whether V2 takes the ledger fix, then V2 plan — — —
- 12-25 — V2 mandate — the ledger fix added on the user's yes: first write before the review, `definition:` with the alias; a second throwaway-repo run in its Done — V2 plan next — — —
- 12-28 — V2 close — 5 commits, 5 tasks; session closed by mistake during execute, resumed with a new runner: the five reviews and the final review redone, no high or medium, lows logged; gate green; throwaway-repo check passed (run 12-25); 2 lessons — remaining: work close (docs, archive, merge) — ~6 min resumed runner — cost not recorded
- 12-28 — work close — both slices done, both throwaway-repo checks run — remaining: changelog and version, archive, pull request — — — $18.45 through V1, V2 not recorded
