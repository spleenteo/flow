---
work: cheaper-runner
slice: V2
tags: [work, cheaper-runner, check]
description: "Procedure and expected observations of V2's throwaway-repo check, run by the conductor with the user at the close"
---

# V2 — Throwaway-repo check

This check needs an interactive session of its own. The runner does not run it: the conductor runs it with the user at the close of V2.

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
