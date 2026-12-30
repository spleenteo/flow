# Packet — quick-dev, V1

Criterion: none (the work has no frame). Lessons: none yet. Previous plan: none. Project lenses: none. Stack: generic, no preset.

## The slice (from slices.md)

### V1 — `/flow:quick`, from the request to the merge

**In**
- `skills/quick/SKILL.md`, short, pointing to the existing sections instead of repeating them:
  - **Opening.** An old configuration file stops the run and points to `/flow:dev`. Release check. `.flow.yml` alone, then territories resolved, before any `docs/` file. Test level, sensitive areas and Gate from the guidelines, else from the presets, else asked and held for this session only; `/flow:dev` records them. Presets' Rules apply. Then the branch.
  - **Branch.** `quick/<slug>` cut from the current branch; the mother in `git config branch.quick/<slug>.flow-base`, the requests in `branch.quick/<slug>.description`, appended as they come. The slug is checked against local and remote `quick/*` and `work/*`, `docs/work/` and `archived.md`.
  - **Guidelines.** `applies: always` plus those matching the request's likely paths; matched again on the files touched.
  - **Loop.** In session, no subagents. One commit at each ok, before the next change, under `agents/executor.md` § Commit rules (cited, not copied). Tests by level: `none` runs none, `essential` covers the sensitive areas, `full` is test first; only the touched tests run.
  - **Design help.** The request-to-command table of the shaping doc, one command proposed with its reason; impeccable missing: its install commands, and on without it.
  - **Way out.** A migration, a new dependency, a sensitive area, or an outcome that "depends": propose `/flow:dev`. If the user stays, tests are required in the sensitive area. On a yes, uncommitted edits are committed or stashed as the user says, and the branch is renamed to `work/<slug>`, keeping its mother.
  - **Close.** Clean tree; fetch; mother fast-forwarded when behind; rebase onto the **local** mother when it isn't an ancestor; review proposed; fixes; the Gate once; the same check again (moved: rebase and Gate); merge `--no-ff` into the recorded mother on an ok. With `merge: pr`, a pull request whose base is the mother. Push and branch deletion each ask.
  - A Models paragraph of its own: the top-tier preference is resolved in the skill's text.
- `agents/change-reviewer.md`: read-only, top tier. Reviews `<mother>..HEAD` against the requests, the guidelines (matched on the changed files) and the presets' Rules. Ranked findings.
- `skills/dev/SKILL.md`: Step 2 adopts a branch renamed from `quick/*` and records its mother as `base:`; § The short path names `/flow:quick`; the dependency check reports plain `optional` rows.
- `skills/project/SKILL.md`: its dependency check skips rows it doesn't use.
- `dependencies.md`: the impeccable row (`impeccable@impeccable`, marketplace `pbakaus/impeccable`), optional, used by `/flow:quick` and `/flow:dev`; `install.sh` shows it as optional and still exits 0 without it.
- `shared/work.md`: § Agents (role, tiers), § Creating the home (the adopted branch), who reads the file and who runs the release check. `shared/territories.md`: the quick moments.
- `README.md`, `docs/architecture.md`: the skill, when to use it and when `/flow:dev`, the agent, the tiers, the optional dependency.

**Out**
- Everything about the changelog and the version (V2). The website. Impeccable inside `/flow:dev`'s phases: there it is only a reported optional dependency.

**Done**
- `claude plugin validate .` passes; a session on this copy lists `flow:quick` and `flow:change-reviewer`.
- In a throwaway repo with a bare `origin`, from a mother that isn't `main`: `quick/<slug>` is cut and its mother and requests recorded; two unrelated changes, both touching one file, end in two commits; origin moves and the close fast-forwards the mother and rebases; the review is proposed; the Gate runs after the fixes; the merge lands on that mother; nothing is pushed unasked.
- A mother that moved only locally also triggers the rebase; a diverged one stops with the next move named.
- A new session on the branch resumes with its requests.
- A request that needs a migration proposes `/flow:dev`; the work it opens has `base:` set to the mother.
- With impeccable absent (disabled for the throwaway repo), a frontend request prints its install commands and goes on.

**Gotchas**
- Remote side of the mother: `@{upstream}`, else `origin/<mother>`, else none, and the run says there is no origin check. A failed fetch asks; it never passes for "nothing new".
- A mother behind origin at the opening: propose the fast-forward. Diverged: say so at once.
- Missing mother (another clone, a renamed or deleted branch, detached HEAD): ask, never guess. A merged `quick/*` is closed, not resumable. A new request while on `quick/a`: ask whether it belongs there.
- A mother `work/*` whose slice is at `step: execute`: refuse, the runner owns the checkout.
- Uncommitted changes at the opening: ask before cutting.
- Rebase conflicts: resolved with the user; changes made resolving them after the review are shown again. A pushed quick branch: ask; refused, merge the mother into it; accepted, the push needs `--force-with-lease`, and the question says so.
- `merge: pr` needs the quick branch pushed and the mother on origin.
- Pushing a mother also publishes its earlier unpushed commits: say so.
- Files in `docs/design/` open in the design tool: the usual reminder before a switch or a rebase.
- Impeccable's `live` starts a helper server and leaves files behind: stop it and check `git status` before committing.
- `quick/*` stays out of every `work/*` scan.

#### Deviations found while planning V1

- A work adopted from a quick branch merges back into its mother: `shared/work.md` § Closing a work, step 4 prefers the default branch over `base:`, so it gains one item for works with `adopted:` in `STATUS.md`. Decided by the owner on 2026-12-29; every other work keeps today's rule.
- `shared/work.md` § Upgrade and the older-file sentence of `docs/architecture.md` also gain `/flow:quick`: they list the skills that stop on an old configuration file.

The slice's section points to the shaping doc for the request-to-command table: read /Users/spleenteo/Sites/me/flow/docs/work/2026-12-29-quick-dev/shaping.md, § B and § B3. V2 (the changelog) comes next in the same release and is out of scope here.

## Test level

none

## docs/development-guidelines.md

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

---
description: How a commit is written and staged in this repo, and what never goes at the repo root
applies: always
---

# Commits

Imperative mood, English, one concern per commit. Explicit `git add <paths>`, never `-A` or `.`. No `CLAUDE.md` at the repo root (`claude plugin validate` warns on it).

### docs/guidelines/language.md

---
description: The language of every file, commit message and work document
applies: always
---

# Language

English in every file, commit message and work document.

### docs/guidelines/naming.md

---
description: Naming rules for skill folders, skill and agent citations, dependency skills and examples; they bind every document, the README and the site included
applies: always
---

# Naming

- A skill's folder is its `name:`, kebab-case: `skills/dev/SKILL.md` has `name: dev`.
- User-invocable skills are cited as `/flow:<skill>` in every document. Skills that aren't user-invocable (`flow:docs`, `flow:stack-<name>`, `flow:design-<tool>`) and agents (`flow:planner`, …) are cited as `flow:<name>`, with no slash. Dependency skills are cited by bare name, with the plugin form in brackets at the first mention: `shaping` (`shaping-skills:shaping`). The brackets go only at a dependency's first mention in each skill, bare afterwards.
- No names of specific user projects or personal tools anywhere. Examples use invented names.

### docs/guidelines/releases.md

---
description: How a change reaches the projects that use the plugin; every merge into main is a release, with its version and tag, developed with --plugin-dir
applies: always
---

# Releases

How a change in this repo reaches the projects that use the plugin: see [Distribution](../architecture.md#distribution).

- **Work on branches.** Every change, a work's documents included, is made on a branch.
- **A merge into `main` is a release.** Projects declare the `flow` marketplace without a `ref`, so whatever is on `main` is what they get. `main` never holds unreleased work: nothing is committed to it directly. Why: [projects declare the marketplace without a ref](../decisions-log/2026-10-25-projects-declare-marketplace-without-ref.md).
- **Version and tag.** `/flow:changelog` bumps `.version` and writes the changelog entry on the branch, before the merge. After the merge, tag the merge commit `v` followed by the content of `.version` (`v0.4.0`) and push the tag.
- **Develop with `--plugin-dir`.** Run `claude --plugin-dir /path/to/clone` to load the clone you are editing for one session; it takes the place of an installed `flow` for that session ([flags that load a plugin for one session](https://code.claude.com/docs/en/plugins/cli-reference#flags-that-load-a-plugin-for-one-session)).
- **Never add the marketplace from the clone you are editing.** A marketplace added from a local path loads its relative-path plugins in place, from that folder, not from a copy in the cache ([in-place and copied plugins](https://code.claude.com/docs/en/plugins/loading#in-place-and-copied-plugins)). `flow` has the source `./`, so every session would run the conductor from the files it is editing: the conductor would edit itself. A user also has one marketplace per name ([marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference)), so the local one would replace the released `flow`.

## Matching decisions

- docs/decisions-log/2026-10-25-soft-dependencies.md — "The flow plugin declares no plugin dependencies: a list and a start check invite the user to install what's missing; rules out the plugin.json dependencies field."
- docs/decisions-log/2026-10-26-work-runs-on-a-branch-in-the-current-checkout.md — "A work runs on work/<slug> in the current checkout and closes with a local merge after an ok; no worktree unless asked, a PR only on request or by rule."
- docs/decisions-log/2026-10-26-atomic-commit-criteria-absorbed-not-a-dependency.md — "One commit per task under atomic-commits' criteria, written once in Flow's executor prompt; the plugin is not a dependency and superpowers' commit default goes."
- docs/decisions-log/2026-10-26-flow-writes-and-runs-its-own-plans.md — "Flow writes, reviews and runs slice plans with its own prompts and agents; superpowers leaves dependencies.md. Rules worth keeping are absorbed with credit."
- docs/decisions-log/2026-10-29-slice-execution-runs-in-a-runner-subagent.md — "A slice's execution runs in one background subagent, flow:slice-runner; the main session keeps stops, STATUS.md and commits. No /clear, no /compact."
- docs/decisions-log/2026-10-31-territory-adapters-run-in-the-conductor.md — "Territory adapters run in the conductor's main session; flow:docs stays file-based. Rules out adapters behind flow:docs and a local mirror."
- docs/decisions-log/2026-11-05-slice-runner-runs-on-the-mid-tier.md — "flow:slice-runner runs on the mid tier (sonnet, medium effort); reviews and planning stay on the top tier. Rules out moving the loop back or cutting reviews."
