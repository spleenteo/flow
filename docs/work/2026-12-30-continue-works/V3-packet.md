# Packet — continue-works, V3

Criterion: none (the work has no frame). Project lenses: none. Stack: generic, no preset, no preset Rules. Effective test level: none.

## The slice

## V3 — `/flow:project` in a git repo

**In**
- The wording, wherever it says or implies "no git": a folder, plain or in a git repo of documents; never inside a repo that holds code. In `skills/project/SKILL.md` (description, conventions, opening), `shared/work.md`, `README.md`, `docs/architecture.md`, `site/index.html`, `site/commands.html`.
- The places: `README.md` ("in a folder outside any repo"), `docs/architecture.md` ("outside any repo", "writes nothing in a repo"), `skills/project/SKILL.md` (description, Home row, question 3), `shared/work.md` (the project layout), and the project's card on both site pages.
- **Opening**, question 3: it says what it found in the proposed folder; another folder named in the answer is checked and gets one short follow-up before Step 2. Under version control means `git -C <home> rev-parse --show-toplevel` answers and `git check-ignore` doesn't match: an ignored home is a plain folder, and it says so. The folder is in a repo: Flow commits there, on the current branch. A plain folder: `git init` is offered, and a no is kept. For a repo on GitHub it prints the command, private by default, and the user runs it.
- **Push.** With a remote, the slice's close and the project's close each ask whether to push, naming the branch and the commits it publishes. At a slice, the question is part of the second stop's message.
- **Commits** at the project's close (`report.md`, `phase: done`) and at its archive, before the push question: today neither commits.
- **Archive.** A home that is the repo's root is marked archived in place, not moved; a home in a subfolder moves with `git mv`, its sibling `archive/` and `archived.md` being the two paths outside the home it may touch. `skills/archive/SKILL.md` tests for a `project:` line before the repo layout.
- One optional key in the project's `STATUS.md` keeps the answers about git (a no to `git init`, the repo is private), so they aren't asked again.
- The current branch is used, with no branch per project, and said at the opening.

**Out**
- A branch or a pull request per project. Creating the GitHub repository.

**Done**
- In three throwaway folders (plain, in a repo, in a repo with a remote) the opening says which case it is; the plain one with a no stays plain, with a yes has a first commit.
- A slice closed in the repo with a remote ends with one commit and the push asked; nothing is pushed unasked.
- A folder inside a repo that holds code (told by `/flow:dev`'s stack signals): the opening says so and asks for another one, and the user can confirm the first.
- A home that is the repo's root closes and archives with its commits, nothing moved out of the repo. A home ignored by git closes a slice as a plain folder.

**Gotchas**
- The repo may hold other files and other projects: explicit `git add`, only the home's paths.
- `constraints.md` holds money and people: before the first push to a remote, say so and ask whether the repo is private.
- `git init` inside a synced folder (a cloud drive) can go wrong: say it before offering.

**Deviations found while planning V3**
- **No push, and no question about one**: the owner's decision, after `home-git push` could still publish commits never shown. It replaces the **Push** In item, "before the push question" in the **Commits** In item, and the second Done item: a slice ends with one commit and a line on what isn't pushed.
- **No question on privacy**, same decision: the Gotcha on `constraints.md` becomes one sentence at the opening. The key in the In item keeps the no to `git init` and a pending question (`ask`), not "the repo is private".
- **Archive**, and the fourth Done item: a home in git is archived in place, at the repo's root or in a subfolder, like an ignored one. Only a home in a plain folder moves; a sub-project goes with its project.
- A script holds the git tests; the slice named two commands in prose.
- Another folder with no code: the home is written before the follow-up, so a session stopped there loses nothing. With code the question comes first, and a stop there loses the answers.
- `.flow.yml` counts as a sign of code. A repo in a language `/flow:dev`'s signals don't know (Go, Python) reads as documents; the opening names it.
- `report.md` comes before `phase: done`; the opening is committed in every repo; a slice's commit takes its plan and `constraints.md`.
- `flow:docs` (`decision-write`) and `/flow:grill`, not named by the slice, change by a few lines: both misread a home that is ignored or in a repo.

## lessons.md

- A test for "this branch is merged" is run on every copy of it: older than the merge, newer, left on the remote, and with no commit of its own.
- Words typed by the user are never pasted into a shell command, double quotes included.
- In a command that may run in zsh, a variable followed by a colon is braced.
- What the user says is recorded before Flow asks a question about it: a session can stop at any question.
- An interruption is tested at a question Flow asks, not only between two steps.
- A search in a branch's history excludes both sides of its mother, local and remote.
- A path that jumps into a later step lists again what the earlier steps would have read.
- A new way into a closing step is tried with each value of the settings that step reads, `merge: pr` with a request already open included.
- A value read from git, a branch name included, is checked for its characters before it is pasted into a shell command.

## Matching decisions

- docs/decisions-log/2026-12-30-one-script-tells-what-is-open.md — One script, shared/scripts/open-work, computes what is open and merged; shared/work.md keeps the rules and never restates them as commands.
- docs/decisions-log/2026-10-25-no-grill-me-dependency.md — grill-me is not a dependency of the flow: upstream it is user-only, so a vague point is settled in dialogue.
- docs/decisions-log/2026-10-26-work-runs-on-a-branch-in-the-current-checkout.md — A work runs on work/<slug> in the current checkout and closes with a local merge after an ok; no worktree unless asked, a PR only on request or by rule.
- docs/decisions-log/2026-11-01-proposed-archive-stops-the-close-before-merge.md — A proposed archive stops the close before the merge until the proposal is accepted; merging with the work folder still in the repo is ruled out.
- docs/decisions-log/2026-10-31-territory-adapters-run-in-the-conductor.md — Territory adapters run in the conductor's main session; flow:docs stays file-based. Rules out adapters behind flow:docs and a local mirror.
- docs/decisions-log/2026-12-30-quick-branch-keeps-a-file-only-while-open.md — An open quick branch keeps its state in a committed file, removed at the close; rules out git config only, a kept record and one shared file.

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
