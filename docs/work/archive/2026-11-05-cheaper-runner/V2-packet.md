# Slice packet — cheaper-runner, V2

Repo root: /Users/spleenteo/Sites/me/flow, branch work/cheaper-runner. Work dir: /Users/spleenteo/Sites/me/flow/docs/work/2026-11-05-cheaper-runner. The repo is Flow, a Claude Code plugin made of Markdown skills and agents; no build, no test framework.

## The slice (from slices.md)

### V2 — Low findings are logged, never fixed; the ledger is written on time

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

## lessons.md

# Lessons — cheaper-runner

One rule per line, the digest every later subagent reads.

- Before reporting a Verified check as passed, read the whole line it checks (`sed -n <n>p`), never a truncated grep; if it can't be read, report DONE_WITH_CONCERNS.
- Read the full output of `claude plugin validate .` and compare its warnings with the gate's expected list; untracked local files (.DS_Store) can add warnings that are not the slice's.

## Test level

`none` (the project's level; no raise).

## docs/development-guidelines.md (whole)

# Development guidelines

Rules the plans and the changes in this repo must follow. The repo is a Claude Code plugin made of Markdown skills: there is no build and no test framework.

## References

- The brief behind this layout: [Guidelines as a folder](briefs/2026-11-03-guidelines-folder.md).
- How a change is released: [`docs/guidelines/releases.md`](guidelines/releases.md); how commits are written: [`docs/guidelines/commits.md`](guidelines/commits.md). `naming.md` and `language.md` sit next to them; all four have `applies: always` and travel in every packet.
- The skills hold the behaviour: [`skills/`](../skills/), the conductor in [`skills/dev/SKILL.md`](../skills/dev/SKILL.md).

## Tests

Level: none
Sensitive areas:

No test framework. A slice is verified by running what it changed:

- `claude plugin validate .` for anything under `.claude-plugin/` or `skills/`;
- a throwaway test repo, created outside this repo (in the session scratchpad or `/tmp`), for loading, naming and settings behaviour. Never committed;
- for a change to a skill's instructions, a read-through against the brief and the skills that cite it.

Every behaviour of Claude Code a document states is either verified in a spike or a slice, or linked to the official docs page that says it.

## Gate

Green before a slice closes, in order, from the repo root. The link check skips links inside fenced code blocks, where templates hold placeholder links. It also skips the packets (`docs/work/**/*-packet.md`): a packet copies this file and the chosen `docs/guidelines/` files whole, so their relative links never resolve from the work folder. Both `rg` calls name the path (`.`): without one, `rg` reads stdin when it isn't a terminal and hangs.

```bash
claude plugin validate .        # passes; expected warnings: missing version and icon, the folder also holding a marketplace manifest
# old names: the only allowed matches are in shared/work.md § Upgrade and in the README's
# § Upgrading from an older Flow; nothing else.
# --hidden so .claude-plugin/ is searched too
rg -n -i --hidden '\bdevflow\b|devflow-(docs|archive)|projectflow|\.devflow\.yml' \
  --glob '!.git' --glob '!.git/**' \
  --glob '!docs/work/**' --glob '!docs/briefs/**' --glob '!docs/CHANGELOG.md' \
  --glob '!docs/development-guidelines.md' .
# every relative Markdown link resolves: prints "file -> target" per broken link, nothing when green.
# Add --glob '!path' to the rg --files call for the narrowing a work's slices.md sets.
rg --files --glob '*.md' --glob '!docs/work/archive/**' --glob '!docs/work/**/*-packet.md' . | while read -r f; do
  awk '/^ *```/{x=!x; next} !x{s=$0; while(match(s,/\]\([^) ]+/)){print substr(s,RSTART+2,RLENGTH-2); s=substr(s,RSTART+RLENGTH)}}' "$f" |
    while read -r t; do
      case "$t" in http*|mailto:*|\#*) continue;; esac
      test -e "$(dirname "$f")/${t%%#*}" || echo "$f -> $t"
    done
done
```

While a work is in progress, its `slices.md` may narrow the Gate (for example, files a later slice rewrites); the narrowing ends with that work.

## Guidelines

### docs/guidelines/commits.md

# Commits

Imperative mood, English, one concern per commit. Explicit `git add <paths>`, never `-A` or `.`. No `CLAUDE.md` at the repo root (`claude plugin validate` warns on it).

### docs/guidelines/language.md

# Language

English in every file, commit message and work document.

### docs/guidelines/naming.md

# Naming

- A skill's folder is its `name:`, kebab-case: `skills/dev/SKILL.md` has `name: dev`.
- User-invocable skills are cited as `/flow:<skill>` in every document. Skills that aren't user-invocable (`flow:docs`, `flow:stack-<name>`, `flow:design-<tool>`) and agents (`flow:planner`, …) are cited as `flow:<name>`, with no slash. Dependency skills are cited by bare name, with the plugin form in brackets at the first mention: `shaping` (`shaping-skills:shaping`). The brackets go only at a dependency's first mention in each skill, bare afterwards.
- No names of specific user projects or personal tools anywhere. Examples use invented names.

### docs/guidelines/releases.md

# Releases

How a change in this repo reaches the projects that use the plugin: see [Distribution](../architecture.md#distribution).

- **Work on branches.** Every change, a work's documents included, is made on a branch.
- **A merge into `main` is a release.** Projects declare the `flow` marketplace without a `ref`, so whatever is on `main` is what they get. `main` never holds unreleased work: nothing is committed to it directly. Why: [projects declare the marketplace without a ref](../decisions-log/2026-10-25-projects-declare-marketplace-without-ref.md).
- **Version and tag.** `/flow:changelog` bumps `.version` and writes the changelog entry on the branch, before the merge. After the merge, tag the merge commit `v` followed by the content of `.version` (`v0.4.0`) and push the tag.
- **Develop with `--plugin-dir`.** Run `claude --plugin-dir /path/to/clone` to load the clone you are editing for one session; it takes the place of an installed `flow` for that session ([flags that load a plugin for one session](https://code.claude.com/docs/en/plugins/cli-reference#flags-that-load-a-plugin-for-one-session)).
- **Never add the marketplace from the clone you are editing.** A marketplace added from a local path loads its relative-path plugins in place, from that folder, not from a copy in the cache ([in-place and copied plugins](https://code.claude.com/docs/en/plugins/loading#in-place-and-copied-plugins)). `flow` has the source `./`, so every session would run the conductor from the files it is editing: the conductor would edit itself. A user also has one marketplace per name ([marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference)), so the local one would replace the released `flow`.

## Matching decisions (descriptions)

- docs/decisions-log/2026-11-05-slice-runner-runs-on-the-mid-tier.md — flow:slice-runner runs on the mid tier (sonnet, medium effort); reviews and planning stay on the top tier. Rules out moving the loop back or cutting reviews.
- docs/decisions-log/2026-10-29-slice-execution-runs-in-a-runner-subagent.md — A slice's execution runs in one background subagent, flow:slice-runner; the main session keeps stops, STATUS.md and commits. No /clear, no /compact.
- docs/decisions-log/2026-10-26-flow-writes-and-runs-its-own-plans.md — Flow writes, reviews and runs slice plans with its own prompts and agents; superpowers leaves dependencies.md. Rules worth keeping are absorbed with credit.
- docs/decisions-log/2026-10-29-main-session-grows-less-not-cleared.md — The /flow:dev conductor keeps context low by growing less, not by asking for /clear at every slice close; a new session is only suggested at a natural pause.
- docs/decisions-log/2026-10-26-atomic-commit-criteria-absorbed-not-a-dependency.md — One commit per task under atomic-commits' criteria, written once in Flow's executor prompt; the plugin is not a dependency and superpowers' commit default goes.

## Project lenses

none (no `docs/impact-lenses.md`).

## Presets

Stacks: `[generic]`. No preset; no `## Rules`.
