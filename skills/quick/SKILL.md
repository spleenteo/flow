---
name: quick
description: "Use for a small change whose outcome is clear: a small feature, a frontend redesign, a new section, a component, a small query in a controller or presenter. Triggers include \"/flow:quick\" and \"quick change\". One branch per request, atomic commits, a merge into the branch you started from. For anything whose outcome depends on open choices, /flow:dev."
allowed-tools: Bash("${CLAUDE_PLUGIN_ROOT}/shared/scripts/open-work" *)
---

# Flow: quick

Running `/flow:quick` is the user's explicit choice of process: inside it no other process skill applies (brainstorming, grilling, planning, plan execution, test-driven development or worktree skills, from any plugin or personal). `impeccable` (`impeccable:impeccable`) is the exception; bare from here on.

No shaping, no plan, no `STATUS.md`: an open branch's state is one file on it (§ The quick file). One branch, `quick/<slug>`, cut from the current one; atomic commits; a merge back. No worktree. No subagent except `flow:change-reviewer` and the forked `flow:docs`.

## What to read, and how much

From the repo root; never a whole file.

| Part | File under `${CLAUDE_PLUGIN_ROOT}` | Command |
|---|---|---|
| Agents, Release check, Decisions, Before a switch, The quick file | `shared/work.md` | `awk '/^## /{p=0} /^## Agents$/{p=1} p' <file>`, one per heading |
| Resolution, Reads | `shared/territories.md`, only with `territories:` | the same, one per heading |
| Changelog | `shared/work.md` | `awk '/^2\. \*\*Ch/{p=1} /^3\. /{p=0} /^## /{p=0} /^### Changelog o/{p=1} p' <file>` |
| Guidelines folder | `skills/dev/SKILL.md` | `awk '/^\*\*Territories\./{p=0} /^\*\*Guidelines folder\./{p=1} p' <file>` |
| Presets | `skills/dev/SKILL.md` | `awk '/^\*\*Reading\./{p=0} /^\*\*Presets\./{p=1} p' <file>` |
| Stacks | `skills/dev/SKILL.md` | `rg '^\| Stacks ' <file>` |
| Old configuration file | `shared/work.md` | `awk '/^## Upgrade$/{p=1} p&&/^\| `\./{print;exit}' <file>` |
| Commit rules, Test policy, Server rule | `agents/executor.md` | whole |
| Design help, Way out | `skills/quick/on-demand.md`, when one applies | as the first row |

`awk` prints the **Presets.** paragraph with its variable unexpanded. `stack_presets` is `${user_config.stack_presets}`; empty, or beginning with `${`, means unset.

## Opening

In this order:

1. The old configuration file, named by the row above. Present, even beside `.flow.yml`: stop and point to `/flow:dev`, which upgrades it.
2. The release check (§ Release check), once, with the installed version in `${CLAUDE_PLUGIN_ROOT}/.version`.
3. A name: when the whole argument matches `^[a-z0-9-]+$`, run `"${CLAUDE_PLUGIN_ROOT}/shared/scripts/open-work" quick/<slug>`, alone in its Bash call, timeout 180000, and follow § The quick file, **By name**, before any check on the current branch; anything else is a request. After a switch, step 1 again on that branch, then on.
4. `.flow.yml` alone: `root` (default `docs`), `stacks`, `merge`, `changelog`, `territories`. Resolve the territories (§ Resolution) before any file under `docs/` is read.
5. The guidelines file, the `applies: always` files and those whose globs match the request's likely paths (§ Guidelines folder; on a territory the contract's Reads rows for `/flow:quick`). Matched again on the files touched.
6. Test level, sensitive areas and Gate: from the guidelines file, else the presets merged (§ Presets), else asked and held for this session only. Nothing is written; `/flow:dev` records them. The presets' `## Rules` apply to every edit.
7. Git state, then the branch.

## Branch

On `quick/*`, not merged by its row (step 3's call, with this slug; `possibly`, `merged, newer commits …` or **By name**'s unchecked pull request: ask): resume with **On a resume** (1), then **Reading**, then the rest of **On a resume**. Show the dates, mother, context, requests done, still to do and waiting, `git log --oneline <mother>..HEAD` and `git status --short`. A new request there, the close included: first record it (§ The quick file, **Waiting**), then ask whether it belongs to this branch; on a yes, append it. If it doesn't belong, it gets a branch cut from this one's mother, once this one is clean. A merged `quick/*` is closed: say so, name its waiting requests and start from its mother.

With `branch.quick/<slug>.flow-entry` set, take the changelog entry out (§ Changelog outside a work) before another commit, a rebase, a merge of the mother or the way out.

On `work/*` (a slug outside `[a-z0-9-]` enters no command: stop, ask to rename it), only when `git ls-files ':/<root>/work/[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]-<slug>/STATUS.md'` prints nothing, run `"${CLAUDE_PLUGIN_ROOT}/shared/scripts/open-work" work/<slug>` as in step 3: `handed over` is no mother; stop, give `/flow:dev <slug>`. Elsewhere, the current branch is the mother. Ask on a detached HEAD, a missing `flow-base` or a mother that is gone. Refuse a mother `work/*` whose `STATUS.md` says `step: execute`, now and again before the merge. Uncommitted changes: ask before cutting.

Remote side of the mother: `git rev-parse --abbrev-ref '<mother>@{upstream}'`, else `origin/<mother>`, else none, and say there is no origin check. Fetch its remote; a failed fetch asks, it never passes for "nothing new". `git rev-list --left-right --count <mother>...<remote side>`: behind only, propose the fast-forward; ahead and behind, say it diverged at once, with the next move.

With a clean tree, a known mother that is up to date and no gap in level or Gate, cut at once and say so in one line. The slug is checked against `git for-each-ref refs/heads/quick refs/heads/work`, `git ls-remote --heads <remote> 'quick/*' 'work/*'`, `<root>/work/` and `<root>/work/archived.md` (the `archive` territory's `op: list`, when declared); `git ls-remote` is skipped when no remote side was found above. Then:

```bash
git switch --no-track -c quick/<slug>
git config branch.quick/<slug>.flow-base <mother>
IFS= read -r l <<'EOF'
- <request>
EOF
git config --add branch.quick/<slug>.flow-request "$l"
```

`<request>` is typed on one line, any line breaks as spaces, here and in the quick file. Later requests are added with the last four lines only. The quick file comes with the first commit. `quick/*` stays out of every `work/*` scan. For the whole skill: `cd "$(git rev-parse --show-toplevel)"` first in each call but the script's; § Before a switch before every switch; before a rebase, when `docs/design/` holds files, ask the user to save and close them in the design tool.

## Loop

One change at a time: edit; check (only the touched tests, by § Test policy: `none` runs none, `essential` covers the sensitive areas, `full` is test first; the browser for looks; § Server rule); show; on the ok, match the guidelines again on the files touched, then commit under § Commit rules, where a task is one approved change, and the quick file, updated (§ The quick file, **Writing**), goes in the same commit. Exceptions to `executor.md`: its ban on rebase and push covers the loop, not the close's asked steps; a review fix's subject has no task id; for the browser, use the user's running server; with none running, give the command that starts it and the URL, or start it on an ok and stop it after the ok on the change. A visible change is shown with the way to see it, the page's URL or the command that opens the file, before asking for the ok, and the message says whether this session has looked at it. Two changes named together are still done, shown and committed one after the other, even in one file. A choice § Decisions would record: stop and ask, every time, with `work: <slug>`. Then ask: something else, or close?

## Design help

For frontend work, look for `impeccable` in the session's skill list, then propose one command in one line, chosen as § Design help of `on-demand.md` says.

## Way out

A migration, a new dependency, a sensitive area, or an outcome that "depends": read § Way out of `on-demand.md` first, then say which and propose `/flow:dev` as it says, since it also holds what applies when the user stays. A request separate from what the branch holds follows it too.

## Close

`set -e` doesn't stop a call here: the mother check, the Gate and the merge are separate calls, each result read before the next, and commands that depend on each other are chained with `&&`. The mother check and the Gate start by confirming that `git branch --show-current` is `quick/<slug>` (if not, say so and offer `git switch quick/<slug>`) and that `git status --short` is empty: the Gate runs on the files, the merge takes the commits.

1. Clean tree.
2. Mother check: fetch; fast-forward a mother behind with `git fetch . <remote ref>:refs/heads/<mother>` (`git merge --ff-only <remote ref>` when checked out); exit 1, diverged: stop and name the next move. Then `git merge-base --is-ancestor <mother> quick/<slug>`; if not, take the entry out, then `git rebase <mother>`, the **local** mother, so a mother that moved only locally counts. Conflicts are resolved with the user. A branch already pushed: ask first, saying the push will then need `--force-with-lease`; refused, `git merge --no-ff --no-edit <mother>` into it.
3. Before the Gate, stop and ask, every time: for frontend work `polish`, then the review. Recommend skipping when the change is tiny, but never skip in silence; only the user's own word ("close without review") settles it beforehand. On a yes to the review, dispatch `flow:change-reviewer` (the model by § Models) with the packet its definition lists: absolute repo root, the mother's and the head's shas, the requests word for word (from `git config --get-all branch.quick/<slug>.flow-request`), the quick file's path, the guidelines file whole and the files matched on the changed paths, the presets' `## Rules`, level and areas, the absolute path of `executor.md`. Edit nothing until it returns. One ranked message; the user picks; each fix is its own commit, `Fix review findings: <what>`. Changes made resolving rebase conflicts after the review are shown again.
4. § The quick file, **Removing**, whatever the changelog answers. Then the changelog (§ Changelog outside a work): the off test first, whatever the mother. On, when the mother is the default branch and something changes for the product's users, or a guideline asks for a version at this merge: stop and ask, every time, for the entry; a no holds for this close. Else one line: skipped, and why.
5. The whole Gate, once, noting the sha when it starts: `git rev-parse quick/<slug>`. Red: take the entry out, fix, commit, back to step 4.
6. The mother check again. Moved: take the entry out, rebase, show what conflict resolution changed, back to step 4.
7. On an ok, one call, whatever was checked before: `test "$(git rev-parse quick/<slug>)" = <sha> && test -z "$(git ls-tree --name-only <sha> -- <quick file>)" && git fetch <remote> && git merge-base --is-ancestor <remote side> <mother> && git merge-base --is-ancestor <mother> quick/<slug> && git switch <mother> && git merge --no-ff quick/<slug>`. With no remote side, or a failed fetch the user chose to go on from, drop the fetch and the first ancestor test. A test failing means nothing was switched: a sha mismatch goes back to step 5, a quick file still there to step 4, the others to step 6; never merge by another command. If the switch or the merge itself fails, show the error and ask. On a conflict, `git merge --abort`, `git switch quick/<slug>`, back to step 6.
8. Three separate asks. Push the mother, listing the earlier unpushed commits it also publishes. Delete the branch, once the merge into the mother is confirmed: `git branch --unset-upstream` first when it has one, then `git branch -d`, never `-D` on its own; not offered while a pull request is open or a request waits: propose its branch first. Delete its remote copy, if any.

With `merge: pr`, step 7 becomes: its sha and quick file tests first, before any push, failing as above; the mother must be on origin (`git ls-remote --exit-code --heads`), unpushed mother commits are named, the quick branch is pushed on an ok, then `gh pr create --base <mother> --head quick/<slug>`, unless one is open; nothing is merged. The user's word overrides either style.

## Models

Preference for the top tier: `${user_config.model_top}`; empty, or beginning with `${`, is unset. Which model each dispatch takes: § Agents, Model per dispatch. A model the user names for the review wins.
