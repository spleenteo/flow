---
work: cheaper-runner
slice: V1
tags: [work, cheaper-runner, check]
description: "Procedure and expected observations of V1's throwaway-repo check, run by the conductor with the user at the close"
---

# V1 — Throwaway-repo check

This check needs an interactive session of its own. The runner does not run it: the conductor runs it with the user at the close of V1.

- **Before.** `printenv CLAUDE_CODE_SUBAGENT_MODEL_FORCE CLAUDE_CODE_SUBAGENT_MODEL` prints nothing; the `flow` options `model_top` and `model_mid` are empty (`/plugin`, the plugin's configuration).
- **Setup.** Run `d=$(mktemp -d /tmp/flow-v1-check.XXXX) && cd "$d" && git init -q && printf '# Greetings\n' > README.md && git add README.md && git commit -qm 'Start'`, then `echo "$d"` and note the printed path, then start `claude --plugin-dir <absolute path of this clone>` in `$d`.
- **Run.** `/flow:dev`, a technical one-slice work: "Add `greetings/en.md`, `it.md`, `fr.md`, `de.md`, `es.md`, one line each, and `greetings/index.md` listing them". Profile answers by default, test level `none`, impact skipped. At the first stop: `rg -c '^### T' <plan>` prints 5 or more and `rg -n '^### T.*critical' <plan>` prints at least one line. If fewer than 5, ask the conductor to split the plan into one task per file (six tasks) in place; if none is `critical`, ask it to mark the `index.md` task `critical` in place. Then approve, and check that the runner's instruction says `Final review: run`.
- **Expected.**
  1. The Agent call that dispatches `flow:slice-runner` carries no `model` (expand the call in the transcript), and its instruction says `Models: none`.
  2. While the runner runs, its row in `/tasks` names a Sonnet model (Claude Code v2.1.242 or later: https://code.claude.com/docs/en/sub-agents#choose-a-model).
  3. In `docs/work/<dir>/V1-ledger.md`: the head's second line is empty or says the variables are unset; every `flow:executor` line has `definition: sonnet`, except a third-round or BLOCKED-escalation executor, which has `opus`; the `critical` task's `flow:task-reviewer` line and the final review's line have `opus` (the value taken from `plan-reviewer.md`); the runner's `Final review:` is `done`.
- **Record.** The conductor writes pass or the observed difference in V1's close; the user exits the throwaway session and runs `rm -rf <the noted path>` in the same terminal.
