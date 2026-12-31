---
shaping: true
---

# Continue works — Slices

From [shaping.md](shaping.md), shape A, confirmed by the owner on 2026-12-30: the quick file is removed at the close, and a project with a remote is offered the push at every slice close. The three slices ship in one release, 0.8.0.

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

**V1 — done on 2026-12-30**

`/flow:quick` keeps `<root>/work/quick/<slug>.md` while a quick branch is open: written with the approved changes, removed at the close, read back from the branch's history, moved into `STATUS.md` on a hand-over. A branch resumes by name, also from another computer. The skill was cut first, with design help and the way out in `on-demand.md`, and ends at 12,177 bytes. Git scripts and headless runs on throwaway repos passed every Done item.

The hard part was telling a closed branch from an open one when it has two copies: three fix rounds on T2, one more from the final review, and a last sentence reworded in session. A `work/<slug>` pushed before `/flow:dev` adopted it was left open and given to V2.

The owner's live run, on a real pull request, passed (same request, one entry, one version, no file) and found two gaps the automatic runs had not: a request typed during the close was lost when the session stopped at Flow's question about it, and an answer that led to no change was asked again. A request is now recorded as waiting before any question (`flow-waiting`), and an answer with nothing to commit goes in the message of the commit that removes the file. Both cases were run again headless and pass. Known limit: an answer given after that commit is not kept.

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

**V2 — done on 2026-12-30**

What is open is computed by one script, `shared/scripts/open-work`: `/flow:continue` lists from it, `/flow:dev`, `/flow:quick` and `/flow:changelog` read a branch's row. The plan was written twice: the first version left the search in prose, and its review found a remote branch name that ran commands and an archived work adopted again. Execution showed that the risk sits where a command enters a sequence halfway: resuming an archived or closed work skipped the `applies: always` guidelines (two more rounds on T6, and one headless run of three still read them late), and a work archived with its pull request open was told to propose one. Rulings: the project search follows a symlinked home (`find -H`); the check tasks had no task review.

After the runner, three of its lows were fixed: an unchecked branch name no longer enters the `open-work` command (three headless runs on a hostile name stop before using it), the callers wait 180 seconds, past the script's own 143, and the README opens a named work with `/flow:dev <name>`. The other lows stay open, in [V2-ledger.md](V2-ledger.md). The owner's live run on GitHub passed: the squashed branch not listed, the open one resumed by its number, a "continua" inside a step going on with it, no permission prompt seen (the session's permission mode wasn't noted). Not tried: Linux, and the pick of an archived work with an open request on GitHub.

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

**V3 — done on 2026-12-31**

`/flow:project` works on a home in a git repo: it says the case at the opening, commits there, never pushes, and archives in place a home that git holds. The slice began with a script that also pushed; after three fix rounds it could still publish commits never shown, and the owner took the push out: "I order it by hand when it suits me". `shared/scripts/home-git` became a reader of 67 lines. The reviews found that the one-call commit block didn't chain with the writes before it, that removing `archived:` alone didn't reopen a project, that the unpushed count was read before Flow's own commit, that an ignored home was invisible to the memory search (`flow:docs`, fixed here though the plan had cut it), and that an archived home would have been moved again.

The owner's live run: the git question, third of seven, went unnoticed, and silence counted as the proposed no. The message after now says so in one line, and a change of mind later is written down (it already worked: repo in the home only, first commit, `gh repo create` printed and not run). Not checked: the permission prompts (the live session ran in auto mode), a home in a real cloud folder, the printed `gh repo create`. Left for another work: the repo-layout commit of `skills/docs` pastes path and message, and `skills/design-pen` has an indented `EOF`.
