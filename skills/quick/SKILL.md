---
name: quick
description: "Use for a small change whose outcome is clear: a small feature, a frontend redesign, a new section, a component, a small query in a controller or presenter. Triggers include \"/flow:quick\" and \"quick change\". One branch per request, atomic commits, a merge into the branch you started from. For anything whose outcome depends on open choices, /flow:dev."
---

# Flow: quick

Running `/flow:quick` is the user's explicit choice of process: inside it no other process skill applies (brainstorming, grilling, planning, plan execution, test-driven development or worktree skills, from any plugin or personal). `impeccable` (`impeccable:impeccable`) is the exception; bare from here on.

No shaping, no plan, no `STATUS.md`. One branch, `quick/<slug>`, cut from the current one; atomic commits; a merge back. No worktree. No subagent except `flow:change-reviewer` and the forked `flow:docs`.

## What to read, and how much

From the repo root; never a whole file.

| Part | File under `${CLAUDE_PLUGIN_ROOT}` | Command |
|---|---|---|
| Agents, Release check, Decisions | `shared/work.md` | `awk '/^## /{p=0} /^## Agents$/{p=1} p' <file>`, one per heading |
| Resolution, Reads | `shared/territories.md`, only with `territories:` | the same, one per heading |
| Changelog | `shared/work.md` | `awk '/^2\. \*\*Ch/{p=1} /^3\. /{p=0} /^## /{p=0} /^### Changelog o/{p=1} p' <file>` |
| Guidelines folder | `skills/dev/SKILL.md` | `awk '/^\*\*Territories\./{p=0} /^\*\*Guidelines folder\./{p=1} p' <file>` |
| Presets | `skills/dev/SKILL.md` | `awk '/^\*\*Reading\./{p=0} /^\*\*Presets\./{p=1} p' <file>` |
| Stacks | `skills/dev/SKILL.md` | `rg '^\| Stacks ' <file>` |
| Old configuration file | `shared/work.md` | `awk '/^## Upgrade$/{p=1} p&&/^\| `\./{print;exit}' <file>` |
| Commit rules, Test policy, Server rule | `agents/executor.md` | whole |

`awk` prints the **Presets.** paragraph with its variable unexpanded. `stack_presets` is `${user_config.stack_presets}`; empty, or beginning with `${`, means unset.

## Opening

In this order:

1. The old configuration file, named by the row above. Present, even beside `.flow.yml`: stop and point to `/flow:dev`, which upgrades it.
2. The release check (§ Release check), once, with the installed version in `${CLAUDE_PLUGIN_ROOT}/.version`.
3. `.flow.yml` alone: `root` (default `docs`), `stacks`, `merge`, `changelog`, `territories`. Resolve the territories (§ Resolution) before any file under `docs/` is read.
4. The guidelines file, the `applies: always` files and those whose globs match the request's likely paths (§ Guidelines folder; on a territory the contract's Reads rows for `/flow:quick`). Matched again on the files touched.
5. Test level, sensitive areas and Gate: from the guidelines file, else the presets merged (§ Presets), else asked and held for this session only. Nothing is written; `/flow:dev` records them. The presets' `## Rules` apply to every edit.
6. Git state, then the branch.

## Branch

On `quick/*`: not merged, resume. Show the mother, the requests (`git config --get-all branch.quick/<slug>.flow-request`), `git log --oneline <mother>..HEAD` and `git status --short`. A new request there: ask whether it belongs to this branch; on a yes, append it. If it doesn't belong, it gets a branch cut from this one's mother, once this one is clean. A merged `quick/*` is closed, not resumable: say so and start from its mother. Merged means its tip is the second parent of a merge on the mother; with `merge: pr`, the pull request's state decides, else ask.

With `branch.quick/<slug>.flow-entry` set, take the changelog entry out (§ Changelog outside a work) before another commit, a rebase, a merge of the mother or the way out.

On a `work/*` branch with `flow-base` set and no home (its home is `<root>/work/[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]-<slug>/`): it was handed over; stop and give the line `/flow:dev`, it is not a mother. Elsewhere, the current branch is the mother. Ask, never guess, on a detached HEAD, a missing `flow-base` or a mother that no longer exists. Refuse a mother `work/*` whose `STATUS.md` says `step: execute`, now and again before the merge: the runner owns the checkout. Uncommitted changes: ask before cutting.

Remote side of the mother: `git rev-parse --abbrev-ref '<mother>@{upstream}'`, else `origin/<mother>`, else none, and say there is no origin check. Fetch its remote; a failed fetch asks, it never passes for "nothing new". `git rev-list --left-right --count <mother>...<remote side>`: behind only, propose the fast-forward; ahead and behind, say it diverged at once, with the next move.

With a clean tree, a known mother that is up to date and no gap in level or Gate, cut at once and say so in one line. The slug is checked against `git for-each-ref refs/heads/quick refs/heads/work`, `git ls-remote --heads <remote> 'quick/*' 'work/*'`, `<root>/work/` and `<root>/work/archived.md` (the `archive` territory's `op: list`, when declared); `git ls-remote` is skipped when no remote side was found above. Then:

```bash
git switch --no-track -c quick/<slug>
git config branch.quick/<slug>.flow-base <mother>
git config --add branch.quick/<slug>.flow-request "- <request>"
```

Later requests are added with the last line only. `quick/*` stays out of every `work/*` scan. One rule for the whole skill: before every switch and rebase, when `docs/design/` holds files, ask the user to save and close them in the design tool.

## Loop

One change at a time: edit; check (only the touched tests, by § Test policy: `none` runs none, `essential` covers the sensitive areas, `full` is test first; the browser for looks; § Server rule); show; on the ok, match the guidelines again on the files touched, then commit under § Commit rules, where a task is one approved change. Exceptions to `executor.md`: its ban on rebase and push covers the loop, not the close's asked steps; a review fix's subject has no task id; for the browser, use the user's running server; with none running, give the command that starts it and the URL, or start it on an ok and stop it after the ok on the change. A visible change is shown with the way to see it, the page's URL or the command that opens the file, before asking for the ok, and the message says whether this session has looked at it. Two changes named together are still done, shown and committed one after the other, even in one file. A choice § Decisions would record: stop and ask, every time, with `work: <slug>`. Then ask: something else, or close?

## Design help

For frontend work, one line proposes one command and its reason, from this table:

| The request is about | Command |
|---|---|
| A new section or page | `shape`, then build |
| Spacing, order, hierarchy | `layout` |
| Labels, copy, error messages | `clarify` |
| Too much on screen | `distill` |
| Phone and desktop | `adapt` |
| Fonts and readability | `typeset` |
| Empty states, first use | `onboard` |
| Edge cases, long texts, errors | `harden` |
| Seeing variants in the browser | `live` |
| "It doesn't work, I don't know why" | `critique`, which then points to one of the above |

Look for `impeccable` in the session's skill list before proposing. Missing: the line says so, with the commands of `${CLAUDE_PLUGIN_ROOT}/dependencies.md` § impeccable, once; go on without it. On a yes, invoke it with the Skill tool by its qualified name. After `live`: stop its helper server and check `git status --short` before committing.

## Way out

A migration, a new dependency, a sensitive area, or an outcome that "depends": say which, and propose `/flow:dev`. If the user stays, tests are required in the sensitive area whatever the level; with no runner, agree the check by hand. On a yes, with no branch cut yet: end with `/flow:dev <request>`. A request separate from what the branch holds: recommend closing the branch first, then typing that line from the mother. Else hand the branch over: uncommitted edits are committed or stashed as the user says (`git stash push -u -m "quick/<slug>: <what>"`, named in the last message); `git branch -m quick/<slug> work/<slug>` (its config follows); `git branch --unset-upstream` when it was pushed, naming the remote branch left behind. End with the line to type, `/flow:dev`: its own checks must run first. It adopts the branch and sets `base:` to the mother.

## Close

`set -e` doesn't stop a call here: the mother check, the Gate and the merge are separate calls, each result read before the next, and commands that depend on each other are chained with `&&`. The mother check and the Gate start by confirming that `git branch --show-current` is `quick/<slug>` (if not, say so and offer `git switch quick/<slug>`, asking first with uncommitted changes) and that `git status --short` is empty: the Gate runs on the files, the merge takes the commits.

1. Clean tree.
2. Mother check: fetch; fast-forward a mother behind with `git fetch . <remote ref>:refs/heads/<mother>` (`git merge --ff-only <remote ref>` when checked out); exit 1, diverged: stop and name the next move. Then `git merge-base --is-ancestor <mother> quick/<slug>`; if not, take the entry out, then `git rebase <mother>`, the **local** mother, so a mother that moved only locally counts. Conflicts are resolved with the user. A branch already pushed: ask first, saying the push will then need `--force-with-lease`; refused, `git merge --no-ff --no-edit <mother>` into it.
3. Before the Gate, stop and ask, every time: for frontend work `polish`, then the review. Recommend skipping when the change is tiny, but never skip in silence; only the user's own word ("close without review") settles it beforehand. On a yes to the review, dispatch `flow:change-reviewer` (the model by § Models) with the packet its definition lists: absolute repo root, the mother's and the head's shas, the requests word for word (from `git config --get-all branch.quick/<slug>.flow-request`), the guidelines file whole and the files matched on the changed paths, the presets' `## Rules`, level and areas, the absolute path of `executor.md`. Edit nothing until it returns. One ranked message; the user picks; each fix is its own commit, `Fix review findings: <what>`. Changes made resolving rebase conflicts after the review are shown again.
4. Changelog (§ Changelog outside a work): the off test first, whatever the mother. On, when the mother is the default branch and something changes for the product's users, or a guideline asks for a version at this merge: stop and ask, every time, for the entry; a no holds for this close. Else one line: skipped, and why.
5. The whole Gate, once, noting the sha when it starts: `git rev-parse quick/<slug>`. Red: take the entry out, fix, commit, back to step 4.
6. The mother check again. Moved: take the entry out, rebase, show what conflict resolution changed, back to step 4.
7. On an ok, one call, whatever was checked before: `test "$(git rev-parse quick/<slug>)" = <sha> && git fetch <remote> && git merge-base --is-ancestor <remote side> <mother> && git merge-base --is-ancestor <mother> quick/<slug> && git switch <mother> && git merge --no-ff quick/<slug>`. With no remote side, or a failed fetch the user chose to go on from, drop the fetch and the first ancestor test. A test failing means nothing was switched: a sha mismatch goes back to step 5, the others to step 6; never merge by another command. If the switch or the merge itself fails, show the error and ask. On a conflict, `git merge --abort`, `git switch quick/<slug>`, back to step 6.
8. Three separate asks. Push the mother, listing the earlier unpushed commits it also publishes. Delete the branch, once the merge into the mother is confirmed: `git branch --unset-upstream` first when it has one, then `git branch -d`, never `-D` on its own; not offered while a pull request is open. Delete its remote copy, if any.

With `merge: pr`, step 7 becomes: the sha test first, a mismatch goes back to step 5; the mother must be on origin (`git ls-remote --exit-code --heads`), unpushed mother commits are named, the quick branch is pushed on an ok, then `gh pr create --base <mother> --head quick/<slug>`, unless one is open; nothing is merged. The user's word overrides either style.

## Models

Preference for the top tier: `${user_config.model_top}`; empty, or beginning with `${`, is unset. Which model each dispatch takes: § Agents, Model per dispatch. A model the user names for the review wins.
