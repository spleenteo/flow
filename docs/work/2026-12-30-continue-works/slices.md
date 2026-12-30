---
shaping: true
---

# Continue works — Slices

From [shaping.md](shaping.md), shape A, confirmed by the owner on 2026-12-30: the quick file is removed at the close, and a project with a remote is offered the push at every slice close. The three slices ship in one release, 0.8.0.

## V1 — `/flow:quick` keeps a file while the branch is open, and resumes from anywhere

**In**
- `skills/quick/SKILL.md` is cut first: what it repeats from a shared section goes, what is needed only at one moment moves to `shared/work.md`. It ends within 12,500 bytes with this slice's additions in.
- `shared/work.md`, a new section on the quick file, `<root>/work/quick/<slug>.md`: frontmatter `opened`, `updated`, `mother`, `status`; body with the requests word for word, the context in two or three lines, what is done, what is left.
  - Written in the commit of the first approved change, updated in the commit of each later one. Before it, the requests are in the git config, as today.
  - Removed by one commit at the close, after the review's fixes and before the changelog entry and the Gate.
  - The file wins over the config; with no file, the config is read as in 0.7.0. The entry's sha stays in the config only.
- **Resume by name.** `/flow:quick <slug>` from another branch switches to `quick/<slug>`, asking first with uncommitted changes. On another computer, where the branch exists only on the remote, it creates the local branch and takes the mother from the file.
- **Hand-over.** `/flow:dev`'s adoption reads the file, moves requests and context into `STATUS.md` and removes it in the commit that opens the work.
- `agents/change-reviewer.md` leaves the file out of what it reviews.
- `README.md`, `docs/architecture.md`: the file, where it is and when it goes.

**Out**
- `/flow:continue` (V2). Finding open quick branches from `/flow:quick` itself, without a name.

**Done**
- In a throwaway repo with a bare `origin`: after two approved changes the file holds both requests, and the branch has two commits, not more; after the close the mother's files don't hold it, the branch's history does, and the branch has one commit more than in 0.7.0.
- A red Gate after the removal, and a mother that moves after it, end with one entry, one version and no file.
- From a second clone, after a push, `/flow:quick <slug>` resumes with the requests, the context and the mother.
- A branch opened with 0.7.0 (config, no file) resumes and closes.
- A hand-over ends with requests and context in `STATUS.md` and no quick file.

**Gotchas**
- One more request after the removal brings the file back from the branch's history, in that change's commit.
- A close interrupted after the removal: the resume finds no file and reads the last version from history; it must not take the branch for a 0.7.0 one.
- The entry's take-out (`git reset --keep`, or a revert) acts on the entry's commit only: the removal is a commit of its own, under it.
- `<root>/work/` may not exist yet: the quick file creates it, and `/flow:dev`'s first run is recognised by its absence.
- The file is committed and may be pushed to a public repo: the context says nothing the user wouldn't publish.
- A pull request merged by squash loses the file's history: accepted.

## V2 — `/flow:continue`

**In**
- `skills/continue/SKILL.md`, new and short: it finds, lists and hands over, with no resume rule of its own.
  - **Where it looks.** Local `work/*` and `quick/*` branches, handed-over ones included; `STATUS.md` files with a `project:` line in the current folder and up to two levels below; after a fetch, `work/*` and `quick/*` branches that exist only on the remote, listed apart.
  - **What it drops.** Finished works already merged, quick branches already merged, archived projects. A finished work waiting for its merge or its archive is listed as waiting.
  - **What it shows.** One line each: name, kind, where it stands, last activity; newest first. One open: it names it and asks. Several: the user picks a number or a name. None: it says so and names the three commands that start one.
  - **`/flow:continue <name>`** goes straight there; a name that matches two asks which.
  - **Hand over.** It invokes `/flow:dev`, `/flow:quick` or `/flow:project` with the name; that command runs its own checks, its switch of branch and its questions.
- The searches it needs live in `shared/work.md` § Finding open works, extended to quick branches and projects.
- `/flow:dev` and `/flow:project` accept a name to resume where they don't already.
- The descriptions of `/flow:dev` and `/flow:project`: "resume X" keeps working when the command is known; a bare "what did I leave open?" goes to `/flow:continue`.
- `README.md`, `docs/architecture.md`, `site/index.html`, `site/commands.html`: the ninth command; "Pick up a work from another day" points to it.

**Out**
- A list of projects outside the current folder. Switching to a work checked out in another git worktree: it is listed with its folder.

**Done**
- In a throwaway repo holding an open work, an open quick branch, a handed-over branch, a merged quick branch and a work only on the remote: `/flow:continue` from `main` lists the first three and the remote one apart, not the merged one.
- Picking each kind lands in the right command, on the right branch, at the right point.
- One open work: proposed without a list. None: said, with the three commands.
- In a folder with two projects, it lists both, with their slice.
- Offline: the local list, and a line saying the remote wasn't checked.

**Gotchas**
- It must not run the dependency, release and upgrade checks: the command it hands over to does, and they would run twice.
- A quick branch merged by a squashed pull request doesn't look merged to git: ask the host when `gh` is there, else list it as possibly merged.
- `phase: done` on a branch not merged is a work waiting, not a finished one.
- A sub-project is shown under its project, not as a project of its own.
- Branches by other people on the remote are listed apart and never switched to without asking.

## V3 — `/flow:project` in a git repo

**In**
- The wording, wherever it says or implies "no git": a folder, plain or in a git repo of documents; never inside a repo that holds code. In `skills/project/SKILL.md` (description, conventions, opening), `shared/work.md`, `README.md`, `docs/architecture.md`, `site/index.html`, `site/commands.html`.
- **Opening**, question 3: it says what it found. The folder is in a repo: Flow commits there, on the current branch. A plain folder: `git init` is offered, and a no is kept. For a repo on GitHub it prints the command, private by default, and the user runs it.
- **Push.** With a remote, the slice's close and the project's close each ask whether to push, naming the branch and the commits it publishes.
- The current branch is used, with no branch per project, and said at the opening.

**Out**
- A branch or a pull request per project. Creating the GitHub repository.

**Done**
- In three throwaway folders (plain, in a repo, in a repo with a remote) the opening says which case it is; the plain one with a no stays plain, with a yes has a first commit.
- A slice closed in the repo with a remote ends with one commit and the push asked; nothing is pushed unasked.
- A folder inside a repo that holds code: the opening says so and asks for another one.

**Gotchas**
- Telling a repo of documents from a repo of code needs a rule the user can overrule, not a guess that blocks.
- The repo may hold other files and other projects: explicit `git add`, only the home's paths.
- `constraints.md` holds money and people: before the first push to a remote, say so and ask whether the repo is private.
- `git init` inside a synced folder (a cloud drive) can go wrong: say it before offering.
