---
shaping: true
---

# Continue works — Shaping

## Source

From the owner, 2026-12-30 (translated):

> I find it unintuitive to use flow:dev to "continue a work" that maybe didn't start with flow:dev but with flow:project or quick. Would a flow:continue make sense?

> For project it is often taken for granted that there is no git repo, but it isn't an iron rule: I could do a documentation project and have it all on GitHub. For quick, maybe we should keep a text file under docs/, perhaps mixed with work, or a quick folder that is cleaned up at the end. Just to keep track of date, context and status.

## Requirements (R)

| ID | Requirement | Status |
|----|-------------|--------|
| R0 | Resume any open work without remembering which command started it | Core goal |
| R1 | See what is open, from any branch: name, kind, where it stands, last activity | Must-have |
| R2 | An open quick change keeps its date, its context and its status in a file the user can read | Must-have |
| R3 | A quick change that was pushed can be resumed on another computer | Must-have |
| R4 | `/flow:quick` stays light: at most one commit more per change, nothing left in the mother's files, the skill within 12,500 bytes | Must-have |
| R5 | Each command keeps its own resume rules, in one place | Must-have |
| R6 | A project in a git repo is a stated case: asked at the opening, committed, pushed only on an ok | Must-have |
| R7 | Quick branches opened with 0.7.0 still resume and close | Must-have |

## CURRENT

| Part | Mechanism |
|------|-----------|
| CUR1 | `/flow:dev` finds open works on every `work/*` branch, and branches handed over by `/flow:quick`; it doesn't look at projects |
| CUR2 | `/flow:quick` resumes only when its branch is checked out. Mother and requests are in the local git config, with no date and no context |
| CUR3 | `/flow:project` resumes from its home folder. It already commits when the home is under version control, on the current branch; it never asks about git and never offers a push. Its description says "never in a code repo", which reads as "no git" |

## Shapes

### A: A thin finder, plus a quick file that lives only while the branch is open

| Part | Mechanism | Flag |
|------|-----------|:----:|
| **A1** | **`/flow:continue`**, a new short skill that finds, lists and hands over; it holds no resume rule | |
| A1.1 | Looks at local `work/*` and `quick/*` branches, at `STATUS.md` files with a `project:` line in the current folder and up to two levels below, and, after a fetch, at `work/*` and `quick/*` that exist only on the remote, listed apart | |
| A1.2 | Drops what is finished: works `phase: done` and merged, quick branches already merged. A finished work still waiting for its merge or its archive is listed as such | |
| A1.3 | One line each: name, kind, where it stands, last commit date, newest first. One open: it says which and asks. Several: the user picks. None: it says so and names the three commands that start one | |
| A1.4 | `/flow:continue <name>` goes straight to that one | |
| A1.5 | Invokes `/flow:dev`, `/flow:quick` or `/flow:project` with the name. That command runs its own checks and its own switch of branch | |
| **A2** | **The quick file**, `<root>/work/quick/<slug>.md` | |
| A2.1 | Frontmatter: `opened`, `updated`, `mother`, `status`. Body: the requests word for word, the context in two or three lines, what is done, what is left | |
| A2.2 | Written in the commit of the first approved change, updated in the commit of each later one. Before that first commit the git config holds the requests, as today | |
| A2.3 | Removed by one commit at the close, after the review's fixes and before the changelog entry and the Gate. If the close is interrupted after that, the last version is read from the branch's history | |
| A2.4 | The file wins over the config; no file, the config is read as in 0.7.0. The entry's sha stays in the config only | |
| A2.5 | Handed over to `/flow:dev`: the opening reads the file, moves requests and context into `STATUS.md` and removes it | |
| **A3** | **`/flow:quick` resumes from another branch**, by name, switching to it; on another computer it takes the mother from the file | |
| **A4** | **Git in `/flow:project`** | |
| A4.1 | The wording everywhere: a folder, plain or in a git repo of documents; never inside a repo that holds code | |
| A4.2 | Opening question 3 also says what it found: already in a repo, so it will commit there; or a plain folder, with `git init` offered. A repo on GitHub is created by the user, from the command it prints | |
| A4.3 | Commits on the current branch, no branch per project. With a remote, the push is offered at the close of each slice and of the project | |

### B: The same finder, no quick file: more keys in the git config

| Part | Mechanism | Flag |
|------|-----------|:----:|
| B1 | As A1 | |
| B2 | `flow-opened`, `flow-context` and `flow-status` beside today's keys | |
| B3 | As A3 on the same computer, and A4 | |

### C: The same finder, a quick file that stays

| Part | Mechanism | Flag |
|------|-----------|:----:|
| C1 | As A1 | |
| C2 | As A2, but at the close the file is marked closed and kept in `<root>/work/quick/` | |
| C3 | As A3 and A4 | |

### D: No new command: every command finds everything

| Part | Mechanism | Flag |
|------|-----------|:----:|
| D1 | `/flow:dev`, `/flow:quick` and `/flow:project` each look for the others' open works and hand over | |
| D2 | As A2 and A4 | |

## Fit Check

| Req | Requirement | Status | A | B | C | D |
|-----|-------------|--------|---|---|---|---|
| R0 | Resume any open work without remembering which command started it | Core goal | ✅ | ✅ | ✅ | ✅ |
| R1 | See what is open, from any branch: name, kind, where it stands, last activity | Must-have | ✅ | ✅ | ✅ | ✅ |
| R2 | An open quick change keeps its date, its context and its status in a file the user can read | Must-have | ✅ | ❌ | ✅ | ✅ |
| R3 | A quick change that was pushed can be resumed on another computer | Must-have | ✅ | ❌ | ✅ | ✅ |
| R4 | `/flow:quick` stays light: at most one commit more per change, nothing left in the mother's files, the skill within 12,500 bytes | Must-have | ✅ | ✅ | ❌ | ❌ |
| R5 | Each command keeps its own resume rules, in one place | Must-have | ✅ | ✅ | ✅ | ❌ |
| R6 | A project in a git repo is a stated case: asked at the opening, committed, pushed only on an ok | Must-have | ✅ | ✅ | ✅ | ✅ |
| R7 | Quick branches opened with 0.7.0 still resume and close | Must-have | ✅ | ✅ | ✅ | ✅ |

**Notes:**
- B fails R2 and R3: the git config is local and hidden.
- C fails R4: one file per small change piles up in the mother; the changelog and git history already say what was done.
- D fails R4 and R5: the search is copied into three skills, and `/flow:quick` is 23 bytes under its limit.
- A meets R4 only if `/flow:quick` is cut first: the file's rules go in `shared/work.md`, the skill points there.

**Selected: A**, by the owner on 2026-12-30.

## Out

- A central list of projects across folders: `/flow:continue` sees the current folder only.
- A branch per project, and creating the GitHub repository.
- Works checked out in another git worktree are listed with their folder, not switched to.

## Choices settled, 2026-12-30

1. The quick file is removed at the close (A), not kept (C).
2. In a project with a remote, the push is offered at every slice close (A4.3), not only at the end.
