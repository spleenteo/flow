---
work: cheaper-runner
slice: V2
updated: 2026-12-25
tags: [work, cheaper-runner, plan]
description: "Plan of V2: low findings are logged and never open a fix round; a task's first ledger write comes before its review, with the alias read from the agent's file"
---

# V2 — Low findings are logged, never fixed; the ledger is written on time — Plan

**Mandate**: [slices.md](slices.md) § V2 · **Guidelines**: [development-guidelines.md](../../../development-guidelines.md) · **Lessons**: [lessons.md](lessons.md) · **Execution rules**: `executor.md` in the agents folder of the loaded plugin (Test policy, level `none`; commit rules; server rule)

**Summary**
1. T1 (critical) edits `skills/dev/SKILL.md` in two commits: the low-findings rule in **Findings**, with **Final review** and the second stop pointing at it; then the first ledger write before the review, in **Review**.
2. T2 (critical) edits `shared/work.md` § Agents › Ledger: where the `definition:` alias comes from, and what a review's trimmed report keeps.
3. T3 binds `agents/slice-runner.md`: one "never" line, one clause in move 3.
4. T4 defines `medium` in `agents/task-reviewer.md` and sets when a finding is at least `medium`.
5. T5 writes `V2-check.md`, the second throwaway-repo run, for the conductor and the user at the close.
6. All five tasks edit disjoint files and run side by side. The throwaway-repo item ends as `pending:`.

**Files**: skills/dev/SKILL.md, shared/work.md, agents/slice-runner.md, agents/task-reviewer.md, docs/work/2026-11-05-cheaper-runner/V2-check.md

## The slice, decided here
- Text that holds backticks is quoted in a double-backtick span: what goes in the file is what lies between the opening ``` `` ``` plus one space and one space plus the closing ``` `` ```.
- Line numbers are at `7248067`. Every replaced passage occurs once in its file, and every edit stays within its line, so the numbers hold after the edits (except in `agents/slice-runner.md`, which gains one line).
- The rule is about fix rounds that a review opens. The gate's own fix round (close move 1) starts from a red gate and stays as it is, so the text says "a fix round on a review".
- The `low kept as low` ruling opens its reason with the task and `file:line`: the final review and the user must know which finding it is about. The ledger's format is unchanged.
- **Read-through of the rule against `guidelines-folder`.** The evidence, from `slices.md` § The evidence: "In V1 (T1) and V2 (T2) the runner raised low findings to medium by ruling; round 1 would have run anyway on the reviewer's own mediums, so the lows rode along and widened the fix. The dispatches paid for lows alone are in the final reviews: V1's final review sent three wording lows to a fresh executor and then a top-tier review while its only medium went to the user as a STOP; V2's final-review fix round was followed by one more fresh executor and one more review for a leftover medium plus two lows." Under the new rule:
  - V1 T1 and V2 T2: no ruling can raise the lows. Round 1 runs on the reviewer's mediums; a low is logged, or fixed only where a medium's fix already touches its lines.
  - V1's final review: the three lows are logged, so the executor and the top-tier review don't run. The medium still goes to the user as a `STOP`.
  - V2's final review: the first fix round carries high and medium findings only. The second round doesn't run: the leftover medium is ruled and the two lows are logged.

## Tasks

### T1 — The loop: lows never open a fix round, the first write precedes the review · critical
- **What**, in `skills/dev/SKILL.md`, two commits, in this order (edit 1 to 3, commit; edit 4, commit):
  1. Line 344, **Findings**: replace everything from `A task passes when both verdicts are` to the end of the line with `` A task passes when both verdicts are `pass` and no `high` or `medium` finding remains; then `- T<n>: complete`, in the task's second write (a reopened task: one more write when it passes again). A fix round on a review starts only from a `high` or `medium` finding of the reviewer. A low finding is logged in the ledger with its review's report; a `Ruling:` may log a low, group lows, or send a low to `lessons.md` through the close draft, never raise one to `medium`. A low is fixed only alongside a high or medium finding whose fix instruction already touches the same lines, and the instruction says so. A low that the runner (the conductor, in the fallback) believes is really a medium is written as a ruling, at once like every ruling: `Ruling: low kept as low — <T<n>, file:line: why it looks higher> — <cost if wrong>`. With `Final review: run`, the final review ranks it again; with `skip` there is no final review, and it reaches the user at the second stop, through `Rulings:`. ``
  2. Line 346, **Final review**: replace `` as § Agents › Ledger says) and the `executor.md` path, only when `` with `` as § Agents › Ledger says), the `executor.md` path and, in the instruction after the packet and never in the packet, the ledger's `Ruling:` lines that say `low kept as low`, if any, to rank again with the whole slice in view; only when ``. On the same line replace `Its findings go to one fresh mid-tier executor, then one review; what remains is ruled.` with `Its high and medium findings, if any, go to one fresh mid-tier executor, then one review; its lows follow **Findings**; what remains is ruled and opens no further fix round.`
  3. Line 358, **Second stop**: replace `the new rules, the decision candidate if any` with `` the new rules, the `low kept as low` rulings if any (from the runner's `Rulings:`, or the ledger's `Ruling:` lines in the fallback or on a resume; after `Final review: skip` nobody has ranked them again, and the conductor may raise one with the user), the decision candidate if any ``. The rest of the line stays.
  4. Line 343, **Review**: append to the end of the line, after ``top tier when the task is `critical`.``, one space and `The task's first ledger write (its executor line and report) comes before its review is dispatched; the two calls may share a turn if the write comes first. When several executors have returned, one call may hold the first write of each of them, before the first of their reviews goes out.`
- **Files**: skills/dev/SKILL.md
- **Verified**:
  - `rg -n -o -F 'low kept as low' skills/dev/SKILL.md` prints lines 344, 346 and 358;
  - `rg -c -e 'not fixed\. Then' -e 'Its findings go to one fresh' skills/dev/SKILL.md` prints nothing (exit 1);
  - `rg -n -o -F 'A fix round on a review starts only from' skills/dev/SKILL.md` prints line 344 only;
  - `rg -n -o -F 'comes before its review is dispatched' skills/dev/SKILL.md` prints line 343 only;
  - `sed -n '343,346p;358p' skills/dev/SKILL.md`, read whole, matches the texts above;
  - `claude plugin validate .` passes; warnings are the gate's expected ones, plus any for the untracked `.DS_Store` files; read the full output.
- **Done**: two commits, `Keep low findings out of the fix rounds in /flow:dev` (edits 1 to 3) and `Write a task's first ledger line before its review` (edit 4).

### T2 — The ledger rule: the alias, and what a review's report keeps · critical
- **What**, in `shared/work.md` § Agents › **Ledger**:
  1. Line 213: replace `` or `definition: <alias>` when none was passed, plus `forced` when the variable is set. `` with `` or `definition: <alias>` when none was passed, plus `forced` when the variable is set. The alias is the value of the `model:` line of the agent's file in the agents folder, never the tier's name (`mid`). ``
  2. Line 215: replace `` trimmed to status, commits, tests run, `Servers:`, concerns. `` with `` trimmed to status, commits, tests run, `Servers:`, concerns; a review's report is trimmed to its verdicts and its findings with severity. ``
  The number of writes, the resume rules (line 216) and the tail (line 217) are not touched.
- **Files**: shared/work.md
- **Verified**: `rg -n -o -F "never the tier's name" shared/work.md` prints line 213; `rg -n -o -F 'its verdicts and its findings with severity' shared/work.md` prints line 215; `sed -n '213p;215p' shared/work.md`, read whole, matches the texts above; `git diff --stat` before the commit shows 2 insertions and 2 deletions in the file.
- **Done**: one commit, `Say what the ledger's alias and review lines hold`.

### T3 — The runner's definition points at both rules
- **What**, in `agents/slice-runner.md`:
  1. Line 29, move 3: replace `two writes per task, rulings at once, the tail in one write.` with `` two writes per task, rulings at once, the tail in one write; for when a task's first write happens, follow the loop's **Review**, and for the alias in `definition:`, § Agents › Ledger. ``
  2. § What you never do: add as the last bullet, after the `Ask the user.` one, `- Raise a low finding to medium, or dispatch a fix round for lows alone.`
- **Files**: agents/slice-runner.md
- **Verified**: `rg -n 'Raise a low finding' agents/slice-runner.md` prints line 41; `rg -n -o -F "follow the loop's **Review**" agents/slice-runner.md` prints line 29; `sed -n '29p;35,42p' agents/slice-runner.md`, read whole, matches the texts above; `claude plugin validate .` passes; warnings are the gate's expected ones, plus any for the untracked `.DS_Store` files; read the full output.
- **Done**: one commit, `Bind the slice runner to the low-findings and ledger rules`.

### T4 — The reviewer's scale defines medium
- **What**, in `agents/task-reviewer.md` line 37: replace `` **medium**, **low** (polish), each with `file:line` and a fix. `` with `` **medium** (wrong or missing, but the task's purpose holds), **low** (polish), each with `file:line` and a fix. A finding that breaks a line of the task's text or of its Done is at least `medium`. A `fail` verdict rests on at least one `high` or `medium` finding. `` The rest of the line and the verdict block (lines 32 to 35) stay.
- **Files**: agents/task-reviewer.md
- **Verified**: `rg -n 'medium' agents/task-reviewer.md` prints line 6 (`effort: medium`) and line 37, which holds the definition and the two sentences; `claude plugin validate .` passes; warnings are the gate's expected ones, plus any for the untracked `.DS_Store` files; read the full output.
- **Done**: one commit, `Define a medium finding in the task reviewer`.

### T5 — The second throwaway-repo check, written for the close
- **What**: create `docs/work/2026-11-05-cheaper-runner/V2-check.md`. Front matter `work: cheaper-runner`, `slice: V2`, `tags: [work, cheaper-runner, check]`, `description: "Procedure and expected observations of V2's throwaway-repo check, run by the conductor with the user at the close"`. Title `# V2 — Throwaway-repo check`. No relative links. It opens with "This check needs an interactive session of its own. The runner does not run it: the conductor runs it with the user at the close of V2.", then lists:
  - **Before.** `claude --version` prints 2.1.354 or later. `printenv CLAUDE_CODE_SUBAGENT_MODEL_FORCE CLAUDE_CODE_SUBAGENT_MODEL` prints nothing; the `flow` options `model_top` and `model_mid` are empty (`/plugin`, the plugin's configuration).
  - **Setup.** `d=$(mktemp -d /tmp/flow-v2-check.XXXX) && cd "$d" && git init -q && printf '# Greetings\n' > README.md && git add README.md && git commit -qm 'Start'`, then `echo "$d"` and note the printed path, then `claude --plugin-dir <absolute path of this clone>` in `$d`, with this clone on `work/cheaper-runner`.
  - **Run.** `/flow:dev`, a technical one-slice work: "Add `greetings/en.md`, `it.md`, `fr.md`, `de.md`, `es.md`, one line each, and `greetings/index.md` listing them". Profile answers by default, test level `none`, impact skipped. At the first stop: `rg -c '^### T' <plan>` prints 5 or more and `rg -n '^### T.*critical' <plan>` prints at least one line. If fewer than 5, ask the conductor to split the plan into one task per file (six tasks) in place; if none is `critical`, ask it to mark the `index.md` task `critical` in place. Then approve and wait for the second stop.
  - **Read.** The runner's transcript is in `~/.claude/projects/<project>/<session>/subagents/` (https://code.claude.com/docs/en/sub-agents#resume-subagents). This block prints, in order, each of its dispatches and each of its calls that names the ledger:

    ```bash
    cd "$(ls -dt ~/.claude/projects/*flow-v2-check*/*/subagents | head -1)" && for m in $(rg -l '"agentType": *"flow:slice-runner"' -g '*.meta.json' .); do echo "== $m"; jq -r 'select(.type=="assistant") | .message.content[]? | select(.type=="tool_use") | if .name=="Agent" then "AGENT \(.input.description) model=\(.input.model // "none")" elif (.name|test("^(Bash|Write|Edit)$")) and (.input|tostring|test("ledger")) then "LEDGER " + ((.input.command // .input.content // .input.new_string // "")|gsub("\n";" / ")) else empty end' "${m%.meta.json}.jsonl"; done
    ```

    This block prints, for every subagent of the session, its `agentType`, its description and the `.message.model` values of its transcript:

    ```bash
    cd "$(ls -dt ~/.claude/projects/*flow-v2-check*/*/subagents | head -1)" && for m in *.meta.json; do printf '%s\t%s\t%s\n' "$(jq -r '.agentType' "$m")" "$(jq -r '.description // "-"' "$m")" "$(jq -r 'select(.type=="assistant") | .message.model // empty' "${m%.meta.json}.jsonl" | sort -u | paste -sd, -)"; done
    ```
  - **Expected.** (1) For every task, the `LEDGER` line that writes its `flow:executor` line comes before the `AGENT` line of its review; one `LEDGER` line may hold several tasks. (2) In `docs/work/<dir>/V1-ledger.md` of the throwaway repo, every dispatch the block prints with `model=none` has `definition: sonnet`, and `rg -n 'definition: ' <ledger> | rg -v 'definition: sonnet'` prints nothing.
  - **Record.** The conductor writes pass or the observed difference in V2's close, with the Claude Code version from **Before** and the models the second block of **Read** printed for each subagent. If a difference of V1's check is back, it is evidence to weigh with the user against the "Reopen when" of the decision `2026-11-05-slice-runner-runs-on-the-mid-tier`. The user exits the throwaway session and runs `rm -rf <the noted path>` in the same terminal.
- **Files**: docs/work/2026-11-05-cheaper-runner/V2-check.md
- **Verified**: `rg -c '^- \*\*(Before|Setup|Run|Read|Expected|Record)\.\*\*' docs/work/2026-11-05-cheaper-runner/V2-check.md` prints `6`; `rg -n -P '\]\((?!http)' docs/work/2026-11-05-cheaper-runner/V2-check.md` prints nothing; the whole file, read against the text above, matches, and the two `bash` blocks match character for character.
- **Done**: one commit, `Write the throwaway-repo check of V2`.

## Order
- T1 to T5 edit disjoint files and run side by side. T3 points at the **Review** bullet and at § Agents › Ledger, which exist today, so no task consumes another's output and none has Interfaces.
- After them, the runner checks the slice's Done: `claude plugin validate .`; the three `rg` lines of the Done; and a read-through of `skills/dev/SKILL.md` § The loop and § step: close against `agents/slice-runner.md` and `shared/work.md` § Agents › Ledger: the low-findings rule is stated once, in **Findings**; the final review and the second stop point at it; no sentence sends every final-review finding to the executor.
- The `guidelines-folder` read-through is checked by comparing the committed **Findings** and **Final review** text with the bullets in § The slice, decided here. Nothing under `docs/work/archive/` is read, by any means. V2's second round is expected not to run (see Deviations).
- The throwaway-repo item goes in `Pending:` as `pending: second throwaway-repo run, procedure in V2-check.md`.

## Deviations from the mandate
- The read-through against `guidelines-folder` uses the evidence in `slices.md` § The evidence, not the archived ledgers through `git show`: the project's settings deny `docs/work/archive/`, and that overrides the way of reading the Done names.
- The Done says V2's second final-review round "would have sent only the mediums". Under the rule the In asks for ("what remains is ruled and opens no further fix round") that round doesn't run at all, and the leftover medium is ruled. The plan follows the In.
- T4 adds one sentence the mandate doesn't name, that a `fail` verdict rests on at least one `high` or `medium` finding. Without it, a `fail` with lows alone would neither pass the task nor open a fix round. The verdict format is unchanged.
- The throwaway-repo run is not done in the slice: it needs an interactive session. T5 writes its procedure to `V2-check.md`, a file the mandate doesn't name, and the item ends as `pending:`.
- The In lets a low be fixed only alongside a medium; the plan says alongside a high or medium finding, on the user's word at the first stop.
- V2's check also records the Claude Code version (2.1.354 or later) and the models read from each subagent's transcript, on the user's word at the first stop.
