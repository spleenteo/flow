---
tags: [work, cheaper-runner, slices]
description: "Two slices: the slice runner moves to the mid tier; low findings become logged-only in the runner's loop, and the ledger's first write comes before the review"
---

# Slices — cheaper runner

The high-level plan. Each slice is a mandate: what is in, what is out, how it is shown done, what to watch for.

## The evidence

Usage of the last 24 hours: the `flow` plugin at 60% of all usage; `flow:slice-runner` 22%, `flow:task-reviewer` 11%, `flow:impact` 6%, `flow:executor` 5%, `flow:plan-reviewer` 4%, `flow:planner` 1%.

The ledgers of `guidelines-folder` (4 slices, 22 tasks): 32 executor dispatches, 34 reviewer dispatches (22 task reviews, 8 fix-round reviews, 4 final reviews). In V1 (T1) and V2 (T2) the runner raised low findings to medium by ruling; round 1 would have run anyway on the reviewer's own mediums, so the lows rode along and widened the fix. The dispatches paid for lows alone are in the final reviews: V1's final review sent three wording lows to a fresh executor and then a top-tier review while its only medium went to the user as a STOP; V2's final-review fix round was followed by one more fresh executor and one more review for a leftover medium plus two lows.

The runner's share comes from one top-tier context that stays alive for the whole slice (9 to 48 minutes) and receives every executor report, every review verdict and every ruling; each of its turns resends everything accumulated. The judgment that needs the top tier (plan, plan review, final review, a `critical` task's review) is done by other agents.

Impact (2026-11-05, two agents, 2 high, 5 medium, 4 low after dedupe, all applied here) checked that `model: sonnet` and `effort: medium` are valid subagent frontmatter, that a sonnet runner keeps `Agent`, `SendMessage`, `TaskStop` and `ToolSearch`, that nested subagents follow their own `model` line and never the runner's, that the in-session fallback and the `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` sentence stay true, and that no other document (`site/`, `skills/project/SKILL.md`, the changelog, the 2026-10-29 decision) states the runner's tier or the low-finding rule.

## V1 — The slice runner runs on the mid tier

**In.** The runner's definition and every document that names its tier:

- `agents/slice-runner.md`: frontmatter `model: sonnet`, `effort` kept at `medium`.
- `shared/work.md` § Agents: the Slice runner row (`top` → `mid`); the **Tiers** paragraph (slice runner moves from the top list to the mid list); the sentence on a mid-definition role dispatched on the top tier (`:204`), checked still true, and given the link to the official page for the Agent call's `effort` parameter (https://code.claude.com/docs/en/sub-agents#choose-an-effort-level), which the guidelines require for every Claude Code behaviour a document states.
- `skills/dev/SKILL.md`: Cost discipline rule 5 (the slice runner leaves the top-tier list); `step: execute` move 4 ("on the top tier by § Agents" → "on the mid tier by § Agents").
- `README.md` § Tiers (`:87`) and `docs/architecture.md` (`:135`, "Tiers:"): the runner named on the mid tier. `README.md` settings table (`:245`, "Model for the mid tier"): one pointer to § Tiers, so a user who set `model_mid` for cheap executors learns the runner now follows it too.
- `shared/work.md` § Agents › Model per dispatch: the `Models:` field the runner receives stays as it is (`top=<x>, mid=<y>`); the runner still dispatches executors on mid and promoted reviews on top, with `plan-reviewer.md` as the top-tier source for a promoted mid role.

**Out.** Any other agent's tier. The runner's effort. The runner's tools and return format. `/flow:project` (it has no runner). The changelog entry (the close writes it). The ledger format: no line records the runner's own model (see Done and Gotchas).

**Done.**

- `claude plugin validate .` passes.
- `rg -n -i 'slice.runner' README.md docs/architecture.md shared/work.md skills/dev/SKILL.md agents/slice-runner.md | rg -i 'top.tier'`: every line printed lists both tiers with the runner in the mid-tier part, or names the top tier only for the reviews the runner promotes (a `critical` task's, the final review, a third fix round). The expected lines are read one by one; none says the runner is on the top tier.
- A throwaway repo outside this one, with Flow loaded through `--plugin-dir`, runs one slice whose plan has at least five `### T` tasks and one marked `critical`, so the final review and a promoted task review both run. Evidence: the conductor's dispatch of the runner passes no `model`; the runner's row in `/tasks` shows `sonnet` (the docs say `/tasks` names the model on the subagent's row: https://code.claude.com/docs/en/sub-agents#choose-a-model); the ledger shows the executors on `definition: sonnet`, the `critical` review and the final review on the top tier. This item needs an interactive session of its own: the runner writes it as `pending:` and the conductor runs it with the user at the close.
- A read-through of `agents/slice-runner.md` against `skills/dev/SKILL.md` § step: execute and `shared/work.md` § Agents: no sentence still assumes the runner on the top tier.

**Gotchas.**

- The **Tiers** paragraph in `shared/work.md` is the one place that enumerates both tiers; README § Tiers and `docs/architecture.md` restate it and must stay byte-compatible in meaning.
- `${user_config.model_top}` and `model_mid` keep their semantics: a preference for the mid tier now reaches the runner too. The `plugin.json` descriptions need no change in this work.
- Follow-up, out of this mandate: README, `plugin.json` and `shared/work.md` say a tier preference can be "a model ID", but the Agent call's `model` parameter takes an alias only (`sonnet`, `opus`, `haiku`, `fable`), never a full model ID (https://code.claude.com/docs/en/sub-agents#choose-a-model). This already applied to every dispatch; after V1 it applies to the runner too. Recorded here for a later work.
- The ledger never records the runner's own model: its head holds the title, the `printenv` line (the two `FORCE` variables, empty when unset) and `Packet:`; task lines cover executors and reviewers. No line is added: the head is written by whoever runs the loop first (the conductor in the fallback, or at a resume with a rebuilt packet), so a runner-model line would be missing or wrong on those paths, and the runner could only copy its definition, never observe its model. `/tasks` is the observation.
- `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` still beats everything; the ledger head records it.
- The decision of 2026-10-29 (`slice-execution-runs-in-a-runner-subagent`) is not reopened: it names no tier, so nothing in it becomes false. Its "reopen when" line names "a measured work shows the runner costing more than the context it saves", and the 22% is such a measurement, so a later reader may think the trigger fired. Decision candidate at the close, referencing that decision: the measurement led to a tier change, not a reopening; the runner coordinates and writes the ledger, and its judgment calls are rulings on findings the top-tier reviews already shaped.

**Deviations found while planning V1**

- The throwaway-repo Done item needs an interactive session, so it can't run in the slice. T5 writes its procedure to `V1-check.md`, and the item ends as `pending:` for the conductor to run with the user at the close.

**V1 — done on 2026-11-05**

The slice runner moved to the mid tier: `model: sonnet` in its definition (effort kept at medium), the Slice runner row and the Tiers paragraph in `shared/work.md` § Agents, rule 5 and move 4 in `/flow:dev`, README § Tiers with a pointer from the `model_mid` setting, and `docs/architecture.md`. The `:204` sentence on a promoted mid role stayed true and gained the link for the Agent call's `effort` parameter. Five disjoint tasks ran side by side, each passed its first review; the two critical tasks and the final review ran on opus with effort high taken from `plan-reviewer.md`. No rulings. Low findings logged only: the throwaway check could name the expected ledger form for passed values, its "v2.1.242 or later" claim needs confirming against the docs page, and README and architecture omit the fidelity check from their tier lists (pre-existing). The throwaway-repo check (`V1-check.md`) is left pending for the conductor and the user.

**Throwaway-repo check — run on 2026-12-25: tiers pass, two ledger differences**

Six tasks, T6 `critical`, on Claude Code 2.1.352. Models read from the session's transcripts, not from `/tasks`, which was not looked at while the runner ran.

- Pass: the runner's dispatch carried no `model`, its instruction said `Models: none` and `Final review: run`, and all its turns ran on `claude-sonnet-5-5`. The six executors and the T1 to T5 reviews ran on Sonnet too; the T6 review and the final review were dispatched with `model: opus`, `effort: high`. `Final review: done`.
- Difference, ledger timing: the runner dispatched the T1 to T5 reviews before writing anything, then wrote both writes of the five tasks in one call. `shared/work.md` § Agents › Ledger wants a task's line at the first executor return with commits. An interruption in between would have left five committed tasks missing from the ledger.
- Difference, ledger format: lines say `definition: mid`, where the rule says `definition: <alias>` (`definition: sonnet`). The opus runner of this work's V1 wrote the alias.
- One run doesn't show whether the tier caused the two differences.

## V2 — Low findings are logged, never fixed; the ledger is written on time

**In.** The rule in the loop becomes binding, reaches the final review, and reaches the runner's own definition:

- `skills/dev/SKILL.md` § step: execute › The loop › **Findings** (`:344`): the existing clause "low findings are logged in the ledger, not fixed" is replaced, not joined by a second rule. The new text: a fix round starts only from a `high` or `medium` finding of the reviewer; a `Ruling:` may log a low, group lows, or send a low to `lessons.md` through the close draft, never raise one to `medium`; a low may be fixed only alongside a medium whose fix instruction already touches the same lines, and the instruction says so; a low that the runner (the conductor, in the fallback) believes is really a medium is written as a ruling, `Ruling: low kept as low — <why it looks higher> — <cost if wrong>`, written at once like every ruling.
- `skills/dev/SKILL.md` § The loop › **Final review** (`:346`): the final review's instruction carries, after the packet, the ledger's `Ruling:` lines that say `low kept as low`, so it may rank them again with the whole slice in view; its findings go to one fresh mid-tier executor with the high and medium findings only, then one review; what remains is ruled and opens no further fix round.
- `skills/dev/SKILL.md` § step: close move 4, the **second stop** (`:358`): the message names the `low kept as low` rulings, which the runner returns in `Rulings:`. With `Final review: skip` this is where the runner's doubt lands; the conductor may raise it with the user.
- `agents/slice-runner.md` § What you never do: "Raise a low finding to medium, or dispatch a fix round for lows alone."
- `agents/task-reviewer.md` severity scale (`:37`): `medium` defined ("wrong or missing, but the task's purpose holds"), and a finding that breaks a line of the task's text or of its Done is at least `medium`. Both rulings of `guidelines-folder` justified their raise by "the Done forbids it" or "the mandate says it": that judgment belongs to the reviewer, not to a ruling.
- `shared/work.md` § Agents › Ledger (`:215`): one clause, "a review's report is trimmed to its verdicts and its findings with severity", so the lows the rule logs have a place in the ledger. Same lines, same writes: the resume rules don't change.

Added on 2026-12-25, from the two ledger differences of V1's throwaway-repo check:

- `skills/dev/SKILL.md` § The loop › **Review** (`:343`): a task's first ledger write comes before its review is dispatched. When several executors have returned, one call may hold the first write of each of them, before the first of their reviews goes out. Today the loop says "two writes per task" (`:338`) but no step says when the first one happens, and the runner dispatched five reviews with nothing written.
- `shared/work.md` § Agents › Ledger (`:213`): the alias in `definition: <alias>` is the `model:` line of the agent's file in the agents folder (`sonnet`), never the tier's name (`mid`). The § Agents table names only tiers, so the runner has to read the alias from the file.
- `agents/slice-runner.md` § What you do, move 3 (`:29`): the same two points in one clause that points at the ledger rule, without restating it.

**Out.** The ledger's format and its number of writes: two per task stay two. The number of fix rounds (three, then a ruling) stays. The task reviewer's verdict format. The conductor's first stop. The severity scales of `plan-reviewer.md` and `impact.md`, which have the same gap on `medium` (a follow-up). Anything in V1's files beyond the lines named above.

**Done.**

- `claude plugin validate .` passes.
- A read-through of the new rule against the archived ledgers of `guidelines-folder`, quoted in the plan (the conductor reads them with `git show main:<path>`; `docs/work/archive/` is denied to `Read` and `Grep`): the lows raised in V1 T1 and V2 T2 would have been logged, or fixed only where round 1's medium fix already touched their lines, and round 1 would have carried the mediums; V1's final-review fix (three lows to an executor and a top-tier review) and V2's second final-review round (a medium plus two lows) would have sent only the mediums, and V1's would not have run.
- `rg -n 'Raise a low finding' agents/slice-runner.md` and `rg -n 'low kept as low' skills/dev/SKILL.md` each print at least one line; `rg -n 'medium' agents/task-reviewer.md` shows the definition.
- A read-through of `skills/dev/SKILL.md` § The loop and § step: close against `agents/slice-runner.md` and `shared/work.md` § Agents › Ledger: the rule is stated once in the loop, the final review and the second stop point at it, and no sentence still sends every final-review finding to the fix executor.
- A second throwaway-repo run, with the setup and the plan shape of `V1-check.md`. In the runner's transcript, the call that writes a task's executor line comes before the Agent call that dispatches that task's review, for every task; in the ledger, every dispatch made without a `model` reads `definition: sonnet`. It needs an interactive session, so the runner writes it as `pending:` and the conductor runs it with the user at the close.

**Gotchas.**

- The final review runs only when the plan has more than four `### T` tasks or a file shared with another slice (`SKILL.md:324`). On a small slice it doesn't exist: the `Rulings:` return and the second stop are the path then. Say so in the rule, so the runner has somewhere to put its doubt in both cases.
- The packet stays one verbatim text on top of every prompt (Cost discipline rule 2): the rulings go in the final review's instruction after the packet, never into the packet.
- The ledger's `Ruling: <what> — <why> — <cost if wrong>` format already fits a `low kept as low` ruling; no new format.
- The in-session fallback runs the same loop: write "the runner (the conductor, in the fallback)" as `:342` already does, so the rule binds both.
- The first write protects the resume: a task with commits in the ledger and no `complete` is reviewed again, while commits the ledger doesn't name are invisible to that rule (`shared/work.md:216`). The order matters most with parallel tasks, where one late write leaves several commits out.
- Write and dispatch may be two calls of the same turn only if the write comes first; the rule is about order, not about an extra turn, since each runner turn resends its context.
- One run on the mid tier showed the two differences, and nothing shows the tier caused them. If they come back after the rule is explicit, that is evidence for the "Reopen when" of the 2026-11-05 decision to be weighed with the user.

**Deviations found while planning V2**

- The read-through against `guidelines-folder` uses the evidence in § The evidence, not the archived ledgers through `git show`: the project's settings deny `docs/work/archive/`.
- The Done says V2's second final-review round "would have sent only the mediums"; under the In's rule ("what remains is ruled and opens no further fix round") that round doesn't run at all and the leftover medium is ruled. The plan follows the In.
- T4 adds one sentence the mandate doesn't name: a `fail` verdict rests on at least one `high` or `medium` finding. Without it, a `fail` with lows alone would neither pass the task nor open a fix round. The verdict format is unchanged.
- The throwaway-repo run is not done in the slice (it needs an interactive session): T5 writes its procedure to `V2-check.md`, a file the mandate doesn't name, and the item ends as `pending:`.
- The In lets a low be fixed only alongside a medium; the plan says alongside a high or medium finding, on the user's word at the first stop.
- V2's check also records the Claude Code version (2.1.354 or later) and the models read from each subagent's transcript, on the user's word at the first stop.

**V2 — done on 2026-12-28**

V2 closed the low-findings hole and the ledger timing: Findings now starts a fix round only from high or medium, lows are logged, a doubted low is written as `low kept as low` and ranked again by the final review or surfaced at the second stop; Review puts a task's first ledger write before its review; the ledger alias comes from the agent file's `model:` line; the task reviewer defines medium. Execution was interrupted once (session closed); the five tasks were already committed, so the resume redid their reviews (all pass) and the final review (no high or medium). Original executor reports were lost, so reviews saw the ledger's trimmed copies. The packet went by file path in the first run (executors T1, T3 skipped it) and pasted in full from the resume on, on the user's word.

The final review left one low for the close, not fixed: `skills/dev/SKILL.md:344` doesn't say outright that a per-task fix instruction carries only the high and medium findings. The same line already says a low is fixed only alongside a high or medium finding on the same lines, and that the instruction says so; the explicit rule is in `lessons.md`.

**Throwaway-repo check — run on 2026-12-25: pass, V1's two ledger differences are gone**

Six tasks, T6 `critical`, on Claude Code 2.1.354. Read from the session's transcripts and the throwaway ledger on 2026-12-28.

- Pass, ledger timing: the executor lines of T1 to T5 went in one write before the first of their reviews was dispatched, and T6's line before its review.
- Pass, ledger format: every dispatch made without a `model` reads `definition: sonnet`; no line holds another alias.
- Models: the runner, the six executors and the T1 to T5 reviews ran on `claude-sonnet-5-5`; the T6 review and the final review, dispatched with `model: opus`, on `claude-opus-5-5`; the planner and the plan review on `claude-opus-5-6`.
- Nothing here calls for the "Reopen when" of the 2026-11-05 decision. It is one run, with no findings, so the rule on lows was not exercised.
