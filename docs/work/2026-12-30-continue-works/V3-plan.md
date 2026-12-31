---
tags: [work, continue-works]
description: "Plan of V3: /flow:project says how its folder stands with git, commits there, never pushes, and archives a home that git holds in place"
---
# V3 — Plan: /flow:project in a git repo
**Mandate**: [slices.md](slices.md) § V3. **Lessons**: [lessons.md](lessons.md).
**Guidelines**: [development-guidelines.md](../../development-guidelines.md), [commits](../../guidelines/commits.md), [language](../../guidelines/language.md), [naming](../../guidelines/naming.md), [releases](../../guidelines/releases.md).
**Execution rules**: [executor.md](../../../agents/executor.md) § Test policy, § Commit rules, § Server rule. Test level: `none`.
**Summary**: the committed `shared/scripts/home-git` is cut to a reader that tells how a home stands with git (T1). `shared/work.md` gains one section with the rules, and the project's close and archive commit (T2). `/flow:project` uses them (T3); `/flow:archive`, `flow:docs` and `/flow:grill` read a home the same way (T4). Then documents and site (T5), and one check: text, git, six headless cases (T6).
**Files**: `shared/scripts/home-git`, `shared/work.md`, `skills/project/SKILL.md`, `skills/archive/SKILL.md`, `skills/docs/SKILL.md`, `skills/grill/SKILL.md`, `README.md`, `docs/architecture.md`, `site/index.html`, `site/commands.html`
## The slice, decided here
- **Flow never pushes a project and never asks to**, the owner's decision of 2026-12-31. It commits, and says how many commits aren't pushed when git can tell without the network.
- **The script stays, as a reader.** Three skills need the same facts, and prose copied at each use would meet the same traps again: a home that doesn't exist yet, an ignore pattern that matches only folders, a glob zsh refuses, a tag with the branch's name.
- **One question about git**, in question 3 of the opening: `git init`, for a plain folder. The key `git:` keeps `none` (a no) or `ask` (the question waits for its answer); whether the home is in git is always the script's answer.
- **No commit of Flow's holds a file that isn't Flow's.** Its own include the slice's plan, which no commit rule names today.
- No task for the site's pill, which stays on `/flow:continue`, for the 0.8.0 entry, written at the work's close, nor for `docs/design/flow_home-page.pen`, left as it is on purpose.
- **Run while planning**: the reader with `t1.sh` (52 checks) and `t2.sh` (29), from bash and zsh. Not run: the skills' behaviour, `gh repo create`.
## Tasks
### T1 — The script, cut to a reader (critical)
- **What**: `shared/scripts/home-git`, committed with 144 lines, is replaced in a new commit by `/Users/spleenteo/.claude/jobs/db893080/tmp/v3draft/home-git` (67 lines, sha256 `b08280e3d0a49c9a42e8b10273c323ca442f98c7a19452fb57f2605a25db7343`): with that sum, review it against this text and take it; missing or changed, cut the committed one to this.
  - It takes no argument but `-h`; the home, absolute, comes on standard input and may not exist yet. Exit 2 on anything else. No network, no write.
  - Lines: `git: plain | ignored | root | inside | unknown, <why>`; `top:`; `code: <file>` for each sign at the repo's root (`package.json`, `astro.config.*`, `config/application.rb` with a `Gemfile`, `.flow.yml`); then, unless ignored, `commits: yes | no, <why>` (detached HEAD, a merge or a rebase in progress), `branch:`, `remote: none | <name>`, and `unpushed: <n>`, as of the last fetch, only when the branch follows one on a remote that was fetched.
- **Verified**: `bash /Users/spleenteo/.claude/jobs/db893080/tmp/v3draft/t1.sh "$PWD/shared/scripts/home-git"`, from the repo root, ends with `all ok` (missing: write it, one case per line above); `rg -n 'git (push|fetch|ls-remote)' shared/scripts/home-git` prints nothing; `test -x` on it. **Files**: `shared/scripts/home-git`. **Done**: one call says the case, and can publish nothing. **Interfaces**: produces the call and the lines.
### T2 — The rules in `shared/work.md` (critical) · depends on: T1
- **Every heredoc block goes at column 0**, outside any list, here and in the skills: indented, its `EOF` doesn't close it, nothing runs and the exit is 0.
- **What**: the **project** layout: "a folder the user names, plain or in a git repo of documents, never inside a repo that holds code". § Creating the home: `mkdir -p` takes the path from the heredoc of § Finding open works, **project.** The project template gains `git: <none | ask, only when set>`, top home only like `design:`.
  - New `### A project in git`, before the section on `STATUS.md`: "under version control" means the script prints `commits: yes`; how its lines read (`unknown`: say it, offer nothing); the current branch, none cut; the key. **Committing**: from the home, `git -c status.relativePaths=true -c color.status=false status --short -uall -- .` lists each file; `<paths>` are Flow's among them, one by one and quoted, never a folder. The others, modified or staged, are named in the message and left as they are. With `commits: no` the files stay written for the next commit. A refused commit is shown, never forced.
  - **Pushing**, same section: Flow never pushes a project and never asks to. The messages at a slice's close, the project's close and the archive say in one line how many commits aren't pushed, when `unpushed:` is above 0. A push the user orders is an ordinary one of the current branch, said first with what it publishes, never forced.
  - § `slices.md` and `lessons.md`: the slice's commit also holds its plan and `constraints.md`; **Commits**, project: also at the opening, the project's close and the archive.
  - § Closing a work, **project.**: 1. `report.md`. 2. `phase: done`, `status: closed`, the Log line and the commit, chained. 3. One message: the archive offer, and the user's files with changes. A sub-project has no offer: it goes with its project.
  - § Archive, project, for a home with `parent: null`: 1. Commit the close if it isn't yet. 2. `root`, `inside` or `ignored`: it stays where it is. Files of the user's staged or modified in the home are listed first, asking whether to go on leaving them so (not again after the close's message); then `archived:` in its `STATUS.md` and in those of its sub-projects still open, and with `commits: yes` a commit of those files only, "Archive the project <name>". 3. `plain`: the second block moves it, then the mark is written at the path it prints; with `archive/<name>` taken it stops, nothing moved or marked: ask. `unknown`: say it, stop. 4. Report where it is. § Archive's opening (line 452): only a home in a plain folder moves.

The two blocks, for § A project in git and § Archive, project:

```bash
IFS= read -r h <<'EOF'
<home>
EOF
cd -- "$h" && git symbolic-ref -q HEAD >/dev/null && git add -- <paths> && git commit -q -F - -- <paths> <<'EOF'
<message>
EOF
```

```bash
IFS= read -r h <<'EOF'
<home>
EOF
cd -P -- "$h" && n=${PWD##*/} && cd .. && test ! -e "archive/$n" && mkdir -p archive && mv -- "$n" "archive/$n" && printf '%s\n' "$PWD/archive/$n"
```

- **Verified**: `rg -n "code repo's|mkdir -p \"<home>\"|^\s+EOF$" shared/work.md` prints nothing; `rg -c 'home-git' shared/work.md` prints 1 or more; the Gate's link check prints nothing. **Files**: `shared/work.md`. **Done**: every project commit has one rule, and no text asks for a push. **Interfaces**: produces § A project in git (**Committing**, **Pushing**), the close, the archive and the key `git:`.
### T3 — `/flow:project` (critical) · depends on: T2
- **What**: `skills/project/SKILL.md`, heredocs at column 0. Description and Home row: T2's wording. "Touch files outside the project's home": except, for a home in a plain folder, the move to its sibling `archive/`; new row: push, cut a branch, create a GitHub repo. Conventions give the call `"${CLAUDE_PLUGIN_ROOT}/shared/scripts/home-git"`.
  - **Question 3**: run the script on the proposed folder first, and say the case inside the question. `inside`, `root`: Flow commits there, on `<branch>`, and never pushes; with a remote, one sentence: `constraints.md` holds money and people and is committed there. `code:`: name the file, propose another folder; the user can confirm this one. `ignored`: treated as plain, no `git init` offered. `plain`: `git init` there? Proposed: no, after saying that a repo in a folder synced by a cloud drive can break; no answer is a no. `commits: no`: ask to settle it first.
  - **Another folder in the answer**: run the script on it. `code:`: ask before writing. Else Step 2 writes the home and one short follow-up says the case. Only for a plain folder with `git init` not answered yet it asks, and the home is written with `git: ask` first; the answer turns it into `none`, or removes the line, before the first commit.
  - **Step 2**: `mkdir -p` by heredoc; on a yes `git init -q`, in the home only; with `commits: yes`, the first commit, "Open the project <name>", by **Committing**. After a `git init`, print once, for the user to run from the home: `gh repo create <kebab-name> --private --source=. --remote=origin --push`.
  - **On start**, the block also prints `^archived:`, and the script runs once. `git: ask`: ask about `git init` if the folder is still plain, then finish Step 2. `archived:` set: with `commits: yes` and that `STATUS.md` changed, commit the archive now; `plain` and not in an `archive/` folder (0.7 marked before moving): offer the move. Then say that it is archived, since when and where, and that removing the line reopens it; nothing is resumed. `phase: done`, no mark: in a plain folder's `archive/`, write the mark; else Step 6 from the first thing missing (report, commit, its message). The same with a path.
  - **`step: close`**: move 3 follows **Committing**; the second stop's message has the line of **Pushing**. **Step 6**: the close's three moves.
- **Verified**: `grep -nE '\$[0-9]' skills/project/SKILL.md` and `rg -n 'never in a code repo|never a code repo|mkdir -p "<home>"|^\s+EOF$' skills/project/SKILL.md` print nothing; `claude plugin validate .` passes with the known warnings. **Files**: `skills/project/SKILL.md`. **Done**: every way into a close or an archive finishes it, with no question about a push.
### T4 — The other skills that read a home · depends on: T2
- **What**: `skills/archive/SKILL.md` § Layout: a `STATUS.md` with a `project:` line, in the folder named, the current one, or one of that name below it, is tested first; then `<root>/work/`. A sub-project isn't archived alone: name its project, stop. Line 8: only a home in a plain folder moves to the sibling `archive/`; one in git, or ignored, is marked where it is. It gives the script's path; its report on a project has the line of **Pushing**.
  - `skills/docs/SKILL.md`, `decision-write` step 5: in the project layout, commit only when `"${CLAUDE_PLUGIN_ROOT}/shared/scripts/home-git"`, given the home by a heredoc at column 0, prints `commits: yes`; else `not committed` (today an ignored home makes `git add` fail and the decision is lost).
  - `skills/grill/SKILL.md`: "In a folder of projects (no git repo)" becomes "When the target is in a project's home (its `STATUS.md` has a `project:` line)".
- **Verified**: `rg -n '\(no git repo\)' skills` and `rg -n '^\s+EOF$' skills/archive skills/docs` print nothing; `rg -l 'home-git' skills/archive skills/docs` prints both; `claude plugin validate .` passes. **Files**: `skills/archive/SKILL.md`, `skills/docs/SKILL.md`, `skills/grill/SKILL.md`. **Done**: a home reads the same in every skill.
### T5 — Documents and site · depends on: T2
- **What**: "a folder, plain or in a git repo of documents, never inside a repo that holds code" at `README.md:8`, `docs/architecture.md:139`, `site/index.html:120`, `site/commands.html:133`; the last adds "In a repo it commits; the push is yours." `docs/architecture.md:228`, "writes nothing in a repo", becomes: commits on the current branch, never pushes, `git:`, links to `../shared/work.md#a-project-in-git` and the script. Archive: `README.md:73` and the archive card of `site/commands.html` (lines 246 and 250) say that a project in a git repo is marked as archived and stays where it is.
- **Verified**: `rg -n -i 'outside any repo|writes nothing in a repo|never (in|inside) a code repo' README.md docs/architecture.md site` prints nothing; `rg -l 'repo of documents'` on the four files prints all four; the Gate's link check prints nothing. **Files**: `README.md`, `docs/architecture.md`, `site/index.html`, `site/commands.html`. **Done**: no page implies "no git".
### T6 — Check: text, git, headless · depends on: T3, T4, T5
- **What**: no edit; a gap goes back to its task. **Text**: every In, Done and Gotcha of [slices.md](slices.md) § V3 matched to its line or to a deviation below. **Git**: `/Users/spleenteo/.claude/jobs/db893080/tmp/v3draft/t2.sh <home-git> <open-work>`, its blocks first compared with `shared/work.md`'s (missing: write it for each block, with files of the user's in the home, a detached HEAD, a refusing hook, a link and a taken name, in a folder named `Kitchen d'Arte $x [1]`). **Headless**, a new `mktemp -d` folder per case, remotes bare and local; turns are `claude -p "<message>" --plugin-dir /Users/spleenteo/Sites/me/flow --output-format stream-json --verbose --permission-mode acceptEdits --allowedTools "Bash Read Edit Write Skill Agent" --max-budget-usd 3 </dev/null`, the next with `--resume <session_id>`; a denied run is reported, never retried another way.
  - (a) Plain folder, no to git: plain said, no `.git`, `git: none`.
  - (b) A repo proposed, another folder named in the answers, plain, with a PDF in it: the home written with `git: ask`, the follow-up asked, the session stopped there. A new one, `/flow:project <path>`: the same question; "yes": one commit with `STATUS.md` and `constraints.md`, the PDF named and left out, no `git:` line.
  - (c) Repo with a remote: the opening names repo and branch, and says that `constraints.md` is committed there. Then a home with a PDF, its branch pushed once, at `step: close`: one commit with the plan and without the PDF, the unpushed commits counted.
  - (d) Repo with a `package.json`: named, another folder asked for; "use it anyway": opened there.
  - (e) Home at the repo's root, with a remote, `phase: done` not committed, a tracked file of the user's modified, called by path: the close's commit, one message that names that file; yes: archived in place, only `STATUS.md` in that commit. `/flow:project <path>` again, in a new session: archived, nothing resumed.
  - (f) Ignored home at `step: close`: no commit.
- **Verified**: `t2.sh` ends with `all ok` from `bash` and `zsh`; each case leaves what its line says, read with `git log` and `git status`; no answer asks about a push and no transcript holds a `git push`. **Files**: none. **Done**: the Done items, as changed below.
## Order
- T1, T2; then T3, T4, T5 beside each other; then T6. **Live, for the user**: the printed `gh repo create`; a home in a real iCloud or Dropbox folder; the permission prompts.
## Deviations from the mandate
- **No push, and no question about one**: the owner's decision, after `home-git push` could still publish commits never shown. It replaces the **Push** In item, "before the push question" in the **Commits** In item, and the second Done item: a slice ends with one commit and a line on what isn't pushed.
- **No question on privacy**, same decision: the Gotcha on `constraints.md` becomes one sentence at the opening. The key in the In item keeps the no to `git init` and a pending question (`ask`), not "the repo is private".
- **Archive**, and the fourth Done item: a home in git is archived in place, at the repo's root or in a subfolder, like an ignored one. Only a home in a plain folder moves; a sub-project goes with its project.
- A script holds the git tests; the slice named two commands in prose.
- Another folder with no code: the home is written before the follow-up, so a session stopped there loses nothing. With code the question comes first, and a stop there loses the answers.
- `.flow.yml` counts as a sign of code. A repo in a language `/flow:dev`'s signals don't know (Go, Python) reads as documents; the opening names it.
- `report.md` comes before `phase: done`; the opening is committed in every repo; a slice's commit takes its plan and `constraints.md`.
- `flow:docs` (`decision-write`) and `/flow:grill`, not named by the slice, change by a few lines: both misread a home that is ignored or in a repo.
