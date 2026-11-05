# Slice packet — cheaper-runner, V1

Repo root: /Users/spleenteo/Sites/me/flow, branch work/cheaper-runner. Work dir: /Users/spleenteo/Sites/me/flow/docs/work/2026-11-05-cheaper-runner. The repo is Flow, a Claude Code plugin made of Markdown skills and agents; no build, no test framework.

## The slice (from slices.md)

### V1 — The slice runner runs on the mid tier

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

## lessons.md

None yet (first slice of the work).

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
- **A merge into `main` is a release.** Projects declare the `flow` marketplace without a `ref`, so whatever is on `main` is what they get. `main` never holds unreleased work: nothing is committed to it directly.
- **Version and tag.** `/flow:changelog` bumps `.version` and writes the changelog entry on the branch, before the merge. After the merge, tag the merge commit `v` followed by the content of `.version` and push the tag.
- **Develop with `--plugin-dir`.** Run `claude --plugin-dir /path/to/clone` to load the clone you are editing for one session; it takes the place of an installed `flow` for that session (https://code.claude.com/docs/en/plugins/cli-reference#flags-that-load-a-plugin-for-one-session).
- **Never add the marketplace from the clone you are editing.** A marketplace added from a local path loads its relative-path plugins in place, from that folder, not from a copy in the cache. `flow` has the source `./`, so every session would run the conductor from the files it is editing.

## Matching decisions (descriptions)

- docs/decisions-log/2026-10-29-slice-execution-runs-in-a-runner-subagent.md — A slice's execution runs in one background subagent, flow:slice-runner; the main session keeps stops, STATUS.md and commits. No /clear, no /compact.
- docs/decisions-log/2026-10-29-main-session-grows-less-not-cleared.md — The /flow:dev conductor keeps context low by growing less, not by asking for /clear at every slice close; a new session is only suggested at a natural pause.
- docs/decisions-log/2026-10-26-flow-writes-and-runs-its-own-plans.md — Flow writes, reviews and runs slice plans with its own prompts and agents; superpowers leaves dependencies.md. Rules worth keeping are absorbed with credit.
- docs/decisions-log/2026-10-26-atomic-commit-criteria-absorbed-not-a-dependency.md — One commit per task under atomic-commits' criteria, written once in Flow's executor prompt; the plugin is not a dependency and superpowers' commit default goes.

## Project lenses

none (no `docs/impact-lenses.md`).

## Presets

Stacks: `[generic]`. No preset; no `## Rules`.
