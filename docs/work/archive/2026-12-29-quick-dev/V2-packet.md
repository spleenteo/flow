# Packet — quick-dev, V2

Criterion: none (the work has no frame). Project lenses: none. Stack: generic, no preset.

## The slice (from slices.md)

### V2 — The changelog: from a quick branch, and `changelog: none`

**In**
- **Quick branch.** In `/flow:quick`'s close, after the review, its fixes and the first check of the mother, before the one Gate (owner's decision of 2026-12-29: the suite runs once, on the code merged): the user is asked, every time, whether to write the entry, only when the mother is the default branch and something changes for the product's users; otherwise one line says it is skipped and why. A project rule that asks for a version at every merge wins over the skip. If the mother moves after the entry, Flow's own unpushed changelog commit is dropped, then rebase, the step again from the question, and the Gate; on a territory the entry is replaced, never added twice.
- `shared/work.md` § Closing a work, step 2: an "outside a work" variant: slug and base from the branch, `release: one`, a proposed link only reported, no archive line. Decisions are recorded with the quick slug, so the entry finds them.
- `/flow:changelog` by hand: on a `quick/*` branch, slug and base from the branch and its config; on a mother branch that gathered quick branches, one entry for `<default>..HEAD`.
- `skills/docs/SKILL.md`: a missing `<root>/work/` counts as no match.
- **`changelog: none`.** Turns off the writing only: no entry and no version are proposed or written. Tested before step 2 starts, so the version isn't asked either. The changelog ops get a return line of their own, distinct from `FAILED:`. `search` still reads `<root>/CHANGELOG.md` when it exists. The close still reports manual steps after the merge and missing decisions. The archive check doesn't flag the missing entry; `archived.md` says `changelog off`. With a `changelog` territory declared too: a stop.
- Readers of the key to align: `shared/work.md` (key list, archive check, both variants), `shared/territories.md` (§ Changelog, list of stops), `skills/dev/SKILL.md` (conventions, keys, memory, first run, close), `skills/archive/SKILL.md`, `skills/changelog/SKILL.md`, `README.md`, `docs/architecture.md`. The last two also say who composes, who stores, and how to turn it off.

**Out**
- Who composes when a territory is declared: Flow composes, the adapter stores.

**Done**
- In the throwaway repo: a quick branch merged into `main` writes one entry and one version; merged into another branch it writes none and says why; `/flow:changelog` on that branch then writes one entry.
- `main` moving after the entry ends with one entry and one version number, no duplicates.
- With `changelog: none`: the closes and `/flow:changelog` say it is off, no file changes, and a manual step after the merge is still reported.
- Without the key, a `/flow:dev` close writes both as today.

**Gotchas**
- A string value is a path today: without a test first, Flow creates a file called `none`. Only the bare string turns it off; `{path: none}` is still a path.
- Two branches with the same bump merge `.version` cleanly: the number must be recomputed, not trusted.
- The merge guard of V1 accepts only the sha the Gate passed on, so the entry is committed before the Gate and the guard stays as it is. A red Gate: the entry is taken out, the fix committed, the entry written again, the Gate run again.
- `skills/quick/SKILL.md` is at 11,998 bytes and is loaded for every small request: the changelog's how goes in `shared/work.md` or `skills/docs/`, the skill only says when and points there. It stays within 12,500 bytes.

## Lessons — Quick dev

- `set -e` does not stop a script in the shell tool: chain dependent commands with `&&`, or make separate calls.
- A guard before a merge tests the branch it merges and the sha the Gate passed on, never HEAD.
- Check that an optional tool is in the session before proposing it, not after the user says yes.
- A step the user may skip is asked every time; "proposed" alone gets skipped in silence.
- Try a conductor skill live, with the ground moving under it: five runs found what four rounds of reading had not.
- A key written with `git config --add` has several values: read it with `--get-all`, and write that read in every place that uses it.
- A reader of a work's STATUS.md fields that the archive removes must read them before the archive moves the folder, on every path that can run the archive alone.
- When a skill cites a rule's conditions, copy all of them (the adoption check had three, the first draft listed two).
- A skill that shares a reference section with another must give the path the section says "the skill gives" (the installed version's path).

## Test level: none

## docs/development-guidelines.md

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

- docs/decisions-log/2026-12-29-adopted-works-merge-into-their-mother.md — An adopted quick work merges into its mother branch (`base:`), as the PR base with merge: pr; other works still target the default branch.
- docs/decisions-log/2026-11-01-proposed-archive-stops-the-close-before-merge.md — A proposed archive stops the close before the merge until the proposal is accepted; merging with the work folder still in the repo is ruled out.
- docs/decisions-log/2026-10-31-territory-adapters-run-in-the-conductor.md — Territory adapters run in the conductor's main session; flow:docs stays file-based. Rules out adapters behind flow:docs and a local mirror.
- docs/decisions-log/2026-11-01-scratch-folder-is-one-mktemp-outside-the-repo.md — The session scratch folder is one `mktemp -d` outside the repo, one fresh subfolder per write.
- docs/decisions-log/2026-10-26-work-runs-on-a-branch-in-the-current-checkout.md — A work runs on work/<slug> in the current checkout and closes with a local merge after an ok; no worktree unless asked, a PR only on request or by rule.
- docs/decisions-log/2026-10-26-flow-own-engine-ships-as-one-release.md — flow-own-engine ships as one release, from one branch with one merge.
