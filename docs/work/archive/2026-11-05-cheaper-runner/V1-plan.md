---
work: cheaper-runner
slice: V1
updated: 2026-11-05
tags: [work, cheaper-runner, plan]
description: "Plan of V1: flow:slice-runner moves to the mid tier in its definition and in every document that names its tier"
---

# V1 — The slice runner runs on the mid tier — Plan

**Mandate**: [slices.md](slices.md) § V1 · **Guidelines**: [development-guidelines.md](../../../development-guidelines.md) · **Lessons**: none yet (first slice) · **Execution rules**: `executor.md` in the agents folder of the loaded plugin (Test policy, level `none`; commit rules; server rule)

**Summary**
1. T1 sets `model: sonnet` in `agents/slice-runner.md`; `effort: medium` stays.
2. T2 (critical) moves the runner to `mid` in `shared/work.md` § Agents (table row, **Tiers**) and links the Agent call's `effort` parameter in the promoted-role sentence.
3. T3 (critical) moves the runner to the mid tier in `skills/dev/SKILL.md` rule 5 and `step: execute` move 4.
4. T4 restates the tiers in `README.md` (§ How a work runs, settings table) and `docs/architecture.md`.
5. T5 writes `V1-check.md`: the throwaway-repo procedure and its expected observations, for the conductor to run with the user at the close.
6. All five tasks edit disjoint files and run side by side. The throwaway-repo Done item ends as `pending:`.

**Files**: agents/slice-runner.md, shared/work.md, skills/dev/SKILL.md, README.md, docs/architecture.md, docs/work/2026-11-05-cheaper-runner/V1-check.md

## The slice, decided here
- Text that holds backticks is quoted in a double-backtick span: what goes in the file is what lies between the opening ``` `` ``` plus one space and one space plus the closing ``` `` ```.
- Line numbers are at `7823bc6`. The slice's `:204`, `:87`, `:135` and `:245` hold; the Slice runner row is at `shared/work.md:191`.
- The sentence at `shared/work.md:204` stays true. The runner is now a mid-definition role, but no path dispatches it on the top tier: move 4 says mid, and an explicit in-session request is rule 1, which that sentence does not cover. The sentence only gains the link and says where `model` and `effort` go.
- README gets no new heading. The pointer in the settings table names the **Tiers** bullet and links its section, `#how-a-work-runs`.
- No edit to `agents/slice-runner.md` beyond its frontmatter. Its body names no tier, and line 18 ("`plan-reviewer.md` for a promoted tier") is already true for a mid runner.
- The ledger format, `plugin.json`, the decision of 2026-10-29 and the "a model ID" follow-up are left alone (Out and Gotchas).

## Tasks

### T1 — The runner's definition on sonnet
- **What**: in `agents/slice-runner.md` line 5, replace `model: opus` with `model: sonnet`. Leave line 6 `effort: medium` and everything else as it is.
- **Files**: agents/slice-runner.md
- **Verified**: `rg -n '^(model|effort):' agents/slice-runner.md` prints `5:model: sonnet` and `6:effort: medium`; `claude plugin validate .` passes with only the expected warnings.
- **Done**: one commit, `Run the slice runner on sonnet`.

### T2 — § Agents names the runner on the mid tier · critical
- **What**, in `shared/work.md`:
  1. Line 191: in the row `` | Slice runner | `flow:slice-runner` | top | A slice's execution and the close's drafts (/flow:dev) | ``, change the Tier cell `top` to `mid`. The rest of the row stays.
  2. Line 194, the whole paragraph becomes: `` **Tiers.** The conductors speak of the top tier (planner, plan-reviewer, impact, the fidelity check, a `critical` task's review, the final review, a third fix round) and the mid tier (slice runner, executor, other task reviews, the screen checker). Only the agent definitions name model aliases. ``
  3. Line 204, replace the first sentence `` A role whose definition is mid, dispatched on the top tier with no request and no preference, takes `model` and `effort` from the frontmatter of `plan-reviewer.md` in the agents folder (read it). `` with `` A role whose definition is mid, dispatched on the top tier with no request and no preference, takes `model` and `effort` from the frontmatter of `plan-reviewer.md` in the agents folder (read it) and passes them as the Agent call's `model` and `effort` ([choose an effort level](https://code.claude.com/docs/en/sub-agents#choose-an-effort-level)). `` The second sentence (`With a preference for the top tier, …`) stays.
  The **Model per dispatch** list and the **Ledger** bullets are not touched.
- **Files**: shared/work.md
- **Verified**: `` rg -n -F '| Slice runner | `flow:slice-runner` | mid |' shared/work.md `` prints line 191; `rg -n -F 'mid tier (slice runner, executor,' shared/work.md` prints line 194; `rg -c -F 'sub-agents#choose-an-effort-level' shared/work.md` prints `1`; `rg -n -i 'slice.runner' shared/work.md | rg -i 'top.tier'` prints only line 194, with the runner after `mid tier (`.
- **Done**: one commit, `Put the slice runner on the mid tier in the work reference`.

### T3 — The conductor dispatches the runner on the mid tier · critical
- **What**, in `skills/dev/SKILL.md`:
  1. Line 91, rule 5 becomes: `` 5. **Model and effort by role.** Top tier for the planner, the plan review, impact and the fidelity check; mid tier for the slice runner, the executors and the task reviews, except a `critical` task's review. Tasks without dependencies dispatched in parallel. Tiers and precedence: the work reference, § Agents. ``
  2. Line 326, move 4: replace `on the top tier by § Agents` (one occurrence in the file) with `on the mid tier by § Agents`. The field list on that line, `Models:` included, stays.
- **Files**: skills/dev/SKILL.md
- **Verified**: `rg -c -F 'on the top tier by § Agents' skills/dev/SKILL.md` prints nothing (exit 1); `rg -n -F 'on the mid tier by § Agents' skills/dev/SKILL.md` prints line 326; `rg -n -F 'mid tier for the slice runner' skills/dev/SKILL.md` prints line 91; `claude plugin validate .` passes with only the expected warnings.
- **Done**: one commit, `Dispatch the slice runner on the mid tier in /flow:dev`.

### T4 — README and architecture restate the tiers
- **What**:
  1. `README.md` line 87 becomes: `` - **Tiers.** Planner, plan reviewer and impact run on the top tier; `flow:slice-runner`, executors and task reviews on the mid tier. A `critical` task's review, the final review and a third fix round go to the top tier. Plans mark which tasks depend on which and which are `critical`; independent tasks run in parallel. ``
  2. `README.md` line 245 becomes: `` | `model_mid` | Model for the mid tier, which runs `flow:slice-runner` too (see **Tiers** under [How a work runs](#how-a-work-runs)). Empty: Flow's default | ``
  3. `docs/architecture.md` line 135: replace `Tiers: planner, plan reviewer, impact and the slice runner on the top tier; executors and task reviews on the mid tier, with` with `Tiers: planner, plan reviewer and impact on the top tier; the slice runner, executors and task reviews on the mid tier, with`. The rest of the line stays.
- **Files**: README.md, docs/architecture.md
- **Verified**: `` rg -n -F 'impact run on the top tier; `flow:slice-runner`, executors' README.md `` prints line 87; `` rg -n -F 'which runs `flow:slice-runner` too' README.md `` prints line 245; `rg -n -F 'impact on the top tier; the slice runner, executors' docs/architecture.md` prints line 135; `rg -n '^## How a work runs' README.md` prints one line.
- **Done**: one commit, `Name the slice runner on the mid tier in README and architecture`.

### T5 — The throwaway-repo check, written for the close
- **What**: create `docs/work/2026-11-05-cheaper-runner/V1-check.md`. Front matter `work: cheaper-runner`, `slice: V1`, `tags: [work, cheaper-runner, check]`, `description: "Procedure and expected observations of V1's throwaway-repo check, run by the conductor with the user at the close"`. Title `# V1 — Throwaway-repo check`. No relative links (the gate's link check reads this folder). It says it needs an interactive session and is run at the close, then lists:
  - **Before.** `printenv CLAUDE_CODE_SUBAGENT_MODEL_FORCE CLAUDE_CODE_SUBAGENT_MODEL` prints nothing; the `flow` options `model_top` and `model_mid` are empty (`/plugin`, the plugin's configuration).
  - **Setup.** `d=$(mktemp -d /tmp/flow-v1-check.XXXX) && cd "$d" && git init -q && printf '# Greetings\n' > README.md && git add README.md && git commit -qm 'Start'`, then `echo "$d"` and note the printed path, then `claude --plugin-dir <absolute path of this clone>` in `$d`.
  - **Run.** `/flow:dev`, a technical one-slice work: "Add `greetings/en.md`, `it.md`, `fr.md`, `de.md`, `es.md`, one line each, and `greetings/index.md` listing them". Profile answers by default, test level `none`, impact skipped. At the first stop: `rg -c '^### T' <plan>` prints 5 or more and `rg -n '^### T.*critical' <plan>` prints at least one line. If fewer than 5, ask the conductor to split the plan into one task per file (six tasks) in place; if none is `critical`, ask it to mark the `index.md` task `critical` in place. Then approve, and check that the runner's instruction says `Final review: run`.
  - **Expected.** (1) The Agent call that dispatches `flow:slice-runner` carries no `model` (expand the call in the transcript), and its instruction says `Models: none`. (2) While the runner runs, its row in `/tasks` names a Sonnet model (Claude Code v2.1.242 or later: https://code.claude.com/docs/en/sub-agents#choose-a-model). (3) In `docs/work/<dir>/V1-ledger.md`: the head's second line is empty or says the variables are unset; every `flow:executor` line has `definition: sonnet`, except a third-round or BLOCKED-escalation executor, which has `opus`; the `critical` task's `flow:task-reviewer` line and the final review's line have `opus` (the value taken from `plan-reviewer.md`); the runner's `Final review:` is `done`.
  - **Record.** The conductor writes pass or the observed difference in V1's close; the user exits the throwaway session and runs `rm -rf <the noted path>` in the same terminal.
- **Files**: docs/work/2026-11-05-cheaper-runner/V1-check.md
- **Verified**: `rg -c '^- \*\*(Before|Setup|Run|Expected|Record)\.\*\*' docs/work/2026-11-05-cheaper-runner/V1-check.md` prints `5`; `rg -n '\]\((?!http)' -P docs/work/2026-11-05-cheaper-runner/V1-check.md` prints nothing.
- **Done**: one commit, `Write the throwaway-repo check of V1`.

## Order
- T1, T2, T3, T4 and T5 edit disjoint files and depend on none: all run side by side. No task consumes another's output, so none has Interfaces.
- After them, the runner checks the slice's Done: `claude plugin validate .`; `rg -n -i 'slice.runner' README.md docs/architecture.md shared/work.md skills/dev/SKILL.md agents/slice-runner.md | rg -i 'top.tier'` prints exactly `shared/work.md:194`, `README.md:87`, `skills/dev/SKILL.md:91` and `docs/architecture.md:135`, each with the runner in its mid-tier part; and a read-through of `agents/slice-runner.md` against `skills/dev/SKILL.md` § step: execute and `shared/work.md` § Agents.
- The throwaway-repo item goes in `Pending:` as `pending: throwaway-repo check, procedure in V1-check.md`.
- The close draft's `Decision candidate:` is the tier change, referencing the decision of 2026-10-29 (`slice-execution-runs-in-a-runner-subagent`): the 22% measurement led to a tier change, not a reopening; the runner coordinates and writes the ledger, and its rulings are on findings the top-tier reviews already shaped.

## Deviations from the mandate
- The throwaway-repo Done item is not run in the slice. T5 writes its procedure to `V1-check.md`, and the item ends as `pending:` for the conductor and the user at the close, because it needs an interactive session.
