# Packet — continue-works, V1

Criterion: none (the work has no frame). lessons.md: none yet. Project lenses: none. Stack: generic, no preset, no preset Rules. Effective test level: none.

## The slice

## V1 — `/flow:quick` keeps a file while the branch is open, and resumes from anywhere

**In**
- `skills/quick/SKILL.md` is cut first: the way out and the design help table move to a file beside the skill, keeping the triggers and the pointer in it. It ends within 12,500 bytes with this slice's additions in. Every citation of what moves is updated in the same commit (`skills/dev/SKILL.md` § On start, `shared/work.md` § Changelog outside a work).
- `shared/work.md`, a new `## ` section on the quick file (its own heading, so the skill's changelog extraction doesn't print it), listed among the sections `/flow:quick` reads. The file is `<root>/work/quick/<slug>.md`: frontmatter `opened`, `updated`, `mother`; body with the requests word for word, the context in two or three lines, what is done, what is left.
  - Written in the commit of the first approved change, updated in the commit of each later one. Before it, the requests are in the git config, as today.
  - Removed by one commit at the close, after the review's fixes and before the changelog entry and the Gate.
  - The file wins for the mother, the dates and the context. The requests are the union of file and config; one found only in the config is shown as still to do. With no file, now or in the branch's history, the config is read as in 0.7.0.
  - Read back from history only within the branch's own range: `git log -1 --format=%H --diff-filter=D <tip> --not <mother> <its remote side> -- <file>`, then `git show <sha>^:<file>`. A hit also tells a 0.8.0 branch from a 0.7.0 one.
  - The close checks the file at the start of the entry step and removes it if present; the merge call and the `merge: pr` sha test refuse a tip that still holds it.
- **Resume by name.** `/flow:quick <slug>` resumes only when the whole argument is the slug of an open `quick/<slug>`, local or remote; anything else is a request. The name is resolved before the checks on the current branch. It switches to the branch, asking first with uncommitted changes.
- **Before any switch**, a shared rule: on a `work/*` branch whose `STATUS.md` says `step: execute`, say so and stop, since the runner owns the checkout; during a rebase, say to finish or abort it; a branch open in another worktree is named with its folder.
- **On another computer**, where the branch exists only on the remote: create the local branch; rebuild `flow-base` and `flow-request` in the config from the file, so their other readers (changelog, review packet, hand-over) need no change; create the local mother from its remote side, asking when it was never pushed. With no `flow-entry`, look for the entry in `<mother>..HEAD` with the check of § Changelog outside a work, "Taking it out" (b), before asking for one.
- **Hand-over.** `/flow:dev`'s adoption reads the file, moves requests and context into `STATUS.md` and removes it in the commit that opens the work. A `quick/<slug>` left on the remote beside a `work/<slug>` is not resumed: the work is named instead.
- `/flow:dev`'s first run (Step 0) is told by a dated folder or `archived.md` under `<root>/work/`, not by the folder itself.
- `agents/change-reviewer.md` leaves the file out of what it reviews.
- `README.md`, `docs/architecture.md`, `site/commands.html` ("no state file"): the file, where it is and when it goes.

**Out**
- `/flow:continue` (V2). Finding open quick branches from `/flow:quick` itself, without a name.

**Done**
- In a throwaway repo with a bare `origin`: after two approved changes the file holds both requests, and the branch has two commits, not more; after the close the mother's files don't hold it, the branch's history does, and the branch has one commit more than in 0.7.0.
- A red Gate after the removal, and a mother that moves after it, end with one entry, one version and no file.
- From a second clone, after a push, `/flow:quick <slug>` resumes with the requests, the context and the mother, and goes on to a full close; another one goes to a hand-over.
- From a second clone made with the pull request open (file removed, entry pushed), closing again leaves one entry and one version.
- A request asked and not yet committed survives an interrupted session.
- `/flow:quick b` typed on `quick/a` resumes `b`; typed on a work at `step: execute`, it stops.
- A branch opened with 0.7.0 (config, no file) resumes and closes.
- A hand-over ends with requests and context in `STATUS.md` and no quick file.

**Gotchas**
- One more request after the removal brings the file back from the branch's history, in that change's commit.
- A close interrupted after the removal: the resume finds no file and reads the last version from history; it must not take the branch for a 0.7.0 one.
- The entry's take-out (`git reset --keep`, or a revert) acts on the entry's commit only: the removal is a commit of its own, under it.
- `<root>/work/` may not exist yet: the quick file creates it.
- The file is committed and may be pushed to a public repo: the context says nothing the user wouldn't publish.
- A pull request merged by squash loses the file's history: accepted.
- `/flow:changelog` by hand on an open quick branch writes the entry over the file: it removes the file first.
- A slug can be reused after a close: a search of the file's history without the range finds the old branch's.
- These rules of `/flow:quick` survive the cut word for word: the case with no branch cut yet, a separate request closes the branch first, `stash -u` with its message, `--unset-upstream` naming the remote branch left behind, looking for `impeccable` before proposing it.

**Deviations found while planning V1**
- The history commands end in the branch's tip instead of `HEAD`, so the file can be read before a switch.
- They exclude both sides of the mother, not only the local one: with a stale local mother, its own release would pass for the branch's entry and be reverted (plan review).
- One history search uses the wider range `<remote>/<default>..<tip>`, for a second clone where the file is already removed and no config names the mother; its result counts only if the branch's own range gives the same sha.
- Two guards added: a local branch behind its remote is fast-forwarded on an ok at a resume; a `<root>/work/` ignored by git keeps the config alone, as in 0.7.0.
- `shared/work.md` § Changelog outside a work held no path to the way out, so it gains one instead of having one updated.
- The pull request case runs headless with a stub `gh`; the user checks the real one.

## Matching decisions

- docs/decisions-log/2026-12-30-quick-branch-keeps-a-file-only-while-open.md — "An open quick branch keeps its state in a committed file, removed at the close; rules out git config only, a kept record and one shared file."
- docs/decisions-log/2026-12-30-quick-entry-is-written-before-the-one-gate.md — "Quick commits changelog entry and version before the one Gate; the merge takes only the sha it passed, so a changed branch drops and rewrites the entry."
- docs/decisions-log/2026-12-30-quick-path-is-a-separate-skill.md — "Small changes get their own skill, /flow:quick, sharing /flow:dev's rules by citation; no quick mode inside /flow:dev."
- docs/decisions-log/2026-12-29-adopted-works-merge-into-their-mother.md — "An adopted quick work merges into its mother branch (`base:`), as the PR base with merge: pr; other works still target the default branch."
- docs/decisions-log/2026-10-26-work-runs-on-a-branch-in-the-current-checkout.md — "A work runs on work/<slug> in the current checkout and closes with a local merge after an ok; no worktree unless asked, a PR only on request or by rule."
- docs/decisions-log/2026-10-29-slice-execution-runs-in-a-runner-subagent.md — "A slice's execution runs in one background subagent, flow:slice-runner; the main session keeps stops, STATUS.md and commits. No /clear, no /compact."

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
