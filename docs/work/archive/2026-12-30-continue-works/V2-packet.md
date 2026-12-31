# Packet — continue-works, V2

Criterion: none (the work has no frame). Project lenses: none. Stack: generic, no preset, no preset Rules. Effective test level: none.

## The slice

## V2 — `/flow:continue`

**In**
- `skills/continue/SKILL.md`, new and short: it finds, lists and hands over, with no resume rule of its own.
  - **Where it looks.** Local `work/*` and `quick/*` branches, handed-over ones included; `STATUS.md` files with a `project:` line in the current folder and up to two levels below; after a fetch, `work/*` and `quick/*` branches that exist only on the remote, listed apart.
  - **What it drops.** Finished works already merged, quick branches already merged, archived projects, and a remote `quick/<slug>` beside a `work/<slug>`. A finished work waiting for its merge or its archive is listed as waiting: a `work/*` branch not merged, with no `flow-base` and no home outside `archive/`, told from the branch and path names alone.
  - **Merged** has one rule: the tip is the second parent of a merge on the mother or on its remote side; else one `gh pr list` call for all the branches; without `gh`, "possibly merged". Never `--is-ancestor` on a quick branch: one with no commits would look merged.
  - **What it shows.** One line each: name, kind, where it stands, last activity; newest first. One open: it names it and asks. Several: the user picks a number or a name. None: it says so and names the three commands that start one.
  - **`/flow:continue <name>`** goes straight there; a name that matches two asks which.
  - **Hand over.** It invokes `/flow:dev`, `/flow:quick` or `/flow:project` with the name, or with the home's absolute path for a project; that command runs its own checks and its switch of branch.
- The searches live in `shared/work.md` under a heading of their own, read only by `/flow:continue`; § Finding open works stays `/flow:dev`'s and is corrected: `<root>` in place of `docs`, from the repo's root, only the home whose slug is the branch's, no shell glob that zsh cancels (also in `skills/project/SKILL.md` § On start).
- `/flow:dev <name>` resolves the name before the checks on the current branch, creates the local branch of a work that exists only on the remote, after asking, and resumes a closed work not yet merged: not archived, at Step 6 move 3; archived, at move 4. `/flow:project` accepts the home's path.
- A `work/<slug>` handed over and pushed before `/flow:dev` adopted it, opened from a second clone, holds the quick file and has no `flow-base`: `/flow:dev` recognises it by the file and adopts it, so the file never reaches the mother (left open by V1).
- **No question twice.** A name that matches exactly answers "resume or new?" and, with a clean tree, the switch. Uncommitted changes, open design files and another session's runner are still asked, by the command only.
- The descriptions: `/flow:dev` says "resume the work X", `/flow:project` "resume the project X"; `/flow:continue` takes "what did I leave open?" and "resume X" when the kind isn't known, and not a "continue" inside a running Flow step.
- `README.md`, `docs/architecture.md`, `site/index.html`, `site/commands.html`: the ninth command; "Pick up a work from another day" points to it. The count is in `site/commands.html`'s meta description and heading and in `README.md`; the diagram in `docs/architecture.md`; the "New in 0.7" pill in `site/index.html`.

**Out**
- A list of projects outside the current folder. Switching to a work checked out in another git worktree: it is listed with its folder.

**Done**
- In a throwaway repo holding an open work, an open quick branch, a handed-over branch, a merged quick branch and a work only on the remote: `/flow:continue` from `main` lists the first three and the remote one apart, not the merged one.
- Picking each kind lands in the right command, on the right branch, at the right point.
- One open work: proposed without a list. None: said, with the three commands.
- In a folder with two projects, it lists both, with their slice.
- Offline: the local list, and a line saying the remote wasn't checked.
- A work archived and not merged is listed as waiting, and picking it lands at the merge.
- A work cut from another work, and a quick branch cut from a work, are each listed once. The same list comes from a subfolder, in zsh, and with `root:` set.
- `/flow:dev <name>` still selects the `applies: always` guidelines.

**Gotchas**
- It must not run the dependency, release and upgrade checks: the command it hands over to does, and they would run twice.
- A quick branch merged by a squashed pull request doesn't look merged to git: ask the host when `gh` is there, else list it as possibly merged.
- `phase: done` on a branch not merged is a work waiting, not a finished one.
- A sub-project is shown under its project, not as a project of its own.
- The text of a skill holds no bare `$0` or `$1`: Claude Code replaces them with the arguments (fixed for `/flow:dev` in 0.7.1).
- `/continue` is Claude Code's own alias for `/resume`: always write `/flow:continue` in full.
- Branches by other people on the remote are listed apart and never switched to without asking.

**Deviations found while planning V2**
- The searches are a script, `shared/scripts/open-work`; `shared/work.md` keeps the rules and how a row reads. `/flow:dev` and `/flow:quick` read a row by name, so the search isn't `/flow:continue`'s alone.
- § Finding open works no longer has a search of its own to correct: `/flow:dev` reads the script's `work/*` rows, so there is one search.
- **Merged** is V1's rule (the merge brought in the branch's state file), not only "second parent", extended to works, pull requests and squashes. "Possibly merged" is said only when git gives a sign, not for every unmerged branch without `gh`; a line says when pull requests weren't checked.
- An archived work is told by names, but its `base:` and `adopted:` are read from the last commit before the archive, outside `archive/`: without them an adopted work would merge into the wrong branch.
- From V1: `/flow:quick <name>` on a branch that is only on the remote now asks before switching.
- Still listed: a merged branch with requests waiting, a work merged before its last slice whose home is still open where it was merged. Listed but not handed over: a name outside `[a-z0-9-]`, a branch not fetched. `README.md` holds no count of the commands: its table gains a row.


## lessons.md

- A test for "this branch is merged" is run on every copy of it: older than the merge, newer, left on the remote, and with no commit of its own.
- Words typed by the user are never pasted into a shell command, double quotes included.
- In a command that may run in zsh, a variable followed by a colon is braced.
- What the user says is recorded before Flow asks a question about it: a session can stop at any question.
- An interruption is tested at a question Flow asks, not only between two steps.
- A search in a branch's history excludes both sides of its mother, local and remote.

## Matching decisions

- docs/decisions-log/2026-12-30-closed-quick-branch-is-told-by-its-merge.md — "A closed quick branch is told from git alone, by the merge that brought in its quick file; no record of closed branches is kept."
- docs/decisions-log/2026-12-30-quick-branch-keeps-a-file-only-while-open.md — "An open quick branch keeps its state in a committed file, removed at the close; rules out git config only, a kept record and one shared file."
- docs/decisions-log/2026-12-30-quick-path-is-a-separate-skill.md — "Small changes get their own skill, /flow:quick, sharing /flow:dev's rules by citation; no quick mode inside /flow:dev."
- docs/decisions-log/2026-12-29-adopted-works-merge-into-their-mother.md — "An adopted quick work merges into its mother branch (`base:`), as the PR base with merge: pr; other works still target the default branch."
- docs/decisions-log/2026-11-01-proposed-archive-stops-the-close-before-merge.md — "A proposed archive stops the close before the merge until the proposal is accepted; merging with the work folder still in the repo is ruled out."
- docs/decisions-log/2026-10-26-work-runs-on-a-branch-in-the-current-checkout.md — "A work runs on work/<slug> in the current checkout and closes with a local merge after an ok; no worktree unless asked, a PR only on request or by rule."
- docs/decisions-log/2026-10-29-main-session-grows-less-not-cleared.md — "The /flow:dev conductor keeps context low by growing less, not by asking for /clear at every slice close; a new session is only suggested at a natural pause."
- docs/decisions-log/2026-10-29-slice-execution-runs-in-a-runner-subagent.md — "A slice's execution runs in one background subagent, flow:slice-runner; the main session keeps stops, STATUS.md and commits. No /clear, no /compact."
- docs/decisions-log/2026-10-31-territory-adapters-run-in-the-conductor.md — "Territory adapters run in the conductor's main session; flow:docs stays file-based. Rules out adapters behind flow:docs and a local mirror."

## docs/development-guidelines.md, whole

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
