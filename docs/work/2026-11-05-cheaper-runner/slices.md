---
tags: [work, cheaper-runner, slices]
description: "Two slices: the slice runner moves to the mid tier; low findings become logged-only in the runner's loop"
---

# Slices — cheaper runner

The high-level plan. Each slice is a mandate: what is in, what is out, how it is shown done, what to watch for.

## The evidence

Usage of the last 24 hours: the `flow` plugin at 60% of all usage; `flow:slice-runner` 22%, `flow:task-reviewer` 11%, `flow:impact` 6%, `flow:executor` 5%, `flow:plan-reviewer` 4%, `flow:planner` 1%.

The ledgers of `guidelines-folder` (4 slices, 22 tasks): 32 executor dispatches, 34 reviewer dispatches (22 task reviews, 8 fix-round reviews, 4 final reviews). In V1 (T1) and V2 (T2) the runner raised low findings to medium by ruling, paying one extra fix round and one extra review each.

The runner's share comes from one top-tier context that stays alive for the whole slice (9 to 48 minutes) and receives every executor report, every review verdict and every ruling; each of its turns resends everything accumulated. The judgment that needs the top tier (plan, plan review, final review, a `critical` task's review) is done by other agents.

## V1 — The slice runner runs on the mid tier

**In.** The runner's definition and every document that names its tier:

- `agents/slice-runner.md`: frontmatter `model: sonnet`, `effort` kept at `medium`.
- `shared/work.md` § Agents: the Slice runner row (`top` → `mid`); the **Tiers** paragraph (slice runner moves from the top list to the mid list); the sentence on a mid-definition role dispatched on the top tier, checked still true.
- `skills/dev/SKILL.md`: Cost discipline rule 5 (the slice runner leaves the top-tier list); `step: execute` move 4 ("on the top tier by § Agents" → "on the mid tier by § Agents").
- `README.md` § Tiers (line 87) and `docs/architecture.md` (line 135, "Tiers:"): the runner named on the mid tier.
- `shared/work.md` § Agents › Model per dispatch: the `Models:` field the runner receives stays as it is (`top=<x>, mid=<y>`); the runner still dispatches executors on mid and promoted reviews on top, with `plan-reviewer.md` as the top-tier source for a promoted mid role.

**Out.** Any other agent's tier. The runner's effort. The runner's tools and return format. `/flow:project` (it has no runner). The changelog entry (the close writes it).

**Done.**

- `claude plugin validate .` passes.
- `rg -n -i 'slice.runner' README.md docs/architecture.md shared/work.md skills/dev/SKILL.md agents/slice-runner.md | rg -i 'top'` prints nothing, apart from lines that say the runner is *not* on the top tier or that name the top tier for the reviews it promotes.
- A throwaway repo outside this one, with Flow loaded through `--plugin-dir`, runs one slice: the ledger's head and task lines show the runner dispatched with no `model` passed and its definition as `sonnet` (`definition: sonnet` for the executors is unchanged; the runner's own model is seen in the conductor's dispatch or the ledger head's `printenv` line), the executors on `sonnet`, the final review on the top tier.
- A read-through of `agents/slice-runner.md` against `skills/dev/SKILL.md` § step: execute and `shared/work.md` § Agents: no sentence still assumes the runner on the top tier.

**Gotchas.**

- The **Tiers** paragraph in `shared/work.md` is the one place that enumerates both tiers; README § Tiers and `docs/architecture.md` restate it and must stay byte-compatible in meaning.
- `${user_config.model_top}` and `model_mid` keep their semantics: a preference for the mid tier now reaches the runner too. The `plugin.json` descriptions need no change.
- `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` still beats everything; the ledger head records it.
- The decision of 2026-10-29 (`slice-execution-runs-in-a-runner-subagent`) is not reopened: the runner stays, its tier changes. A decision candidate at the close: "the runner coordinates and writes the ledger; its judgment calls are rulings on findings, which the top-tier reviews already shaped".

## V2 — Low findings are logged, never fixed

**In.** The rule in the loop becomes binding and reaches the runner's own definition:

- `skills/dev/SKILL.md` § step: execute › The loop › **Findings**: a fix round starts only from a `high` or `medium` finding of the reviewer; a `Ruling:` may log a low, group lows, or send a low to `lessons.md` through the close draft, never raise one to `medium`; a low that the runner believes is really a medium is written as a ruling ("low kept as low: <why it looks higher>") and goes to the final review's packet, which may rank it again. The final review's fix round follows the same rule.
- `agents/slice-runner.md` § What you never do: "Raise a low finding to medium, or dispatch a fix round for lows alone."
- `agents/task-reviewer.md`: checked that its severity scale defines `low` so the rule has an anchor; adjusted only if the scale is missing or ambiguous.

**Out.** The number of fix rounds (three, then a ruling) stays. The task reviewer's verdict format. The conductor's first and second stop. Anything in V1's files beyond the Findings bullet and the runner's never-do list.

**Done.**

- `claude plugin validate .` passes.
- A read-through of the new rule against the two rulings that paid the extra round in `guidelines-folder` (the V1 T1 ruling "lows 4 and 5 raised to medium and fixed in round 1" and the V2 T2 ruling "lows 4, 6 and 11 raised to medium and fixed in round 1", quoted in the plan from the archived ledgers): under the new rule each would have been a "low kept as low" ruling with no fix round, and the final review would have ranked them.
- `rg -n 'raise' skills/dev/SKILL.md agents/slice-runner.md` shows the prohibition in both files.

**Gotchas.**

- The final review already reads the whole slice: it is the place where a low that was really a medium gets caught, at one dispatch instead of a round per task. Say so in the rule, so the runner has somewhere to put its doubt.
- Lows fixed "alongside" a medium in the same lines (V1 T1 did this) are a grey area: allow them only when the fix instruction already touches those lines, and say so.
- `docs/work/archive/` is denied to `Read` and `Grep`: the planner and the executors cannot open the old ledgers. The two rulings go into the plan as quoted text, read by the conductor at planning time through `git show main:<path>`.
