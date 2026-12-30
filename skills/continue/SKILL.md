---
name: continue
description: "Use to pick up open Flow work without remembering which command started it: lists the open works, quick changes and projects, and hands the chosen one to its command. Triggers include \"/flow:continue\", \"what did I leave open?\", and \"resume X\" when it isn't known whether X is a work, a quick change or a project. Not for a \"continue\" said inside a running Flow step."
allowed-tools: Bash("${CLAUDE_PLUGIN_ROOT}/shared/scripts/open-work" *)
---

# Flow: continue

It finds what is open, lists it and hands the chosen one to its command. That command holds every rule for resuming and runs its own checks, so here: no dependency, release or upgrade check, nothing written, no branch switched, and `/flow:dev`'s skill file not read. Always write its name in full, `/flow:continue`: `/continue` is Claude Code's own.

## Find

First, how the rows read:

```bash
awk '/^## /{p=0} /^## Finding what is open$/{p=1} p' "${CLAUDE_PLUGIN_ROOT}/shared/work.md"
```

Then the search, alone in its Bash call, timeout 120000, from the current folder:

```bash
"${CLAUDE_PLUGIN_ROOT}/shared/scripts/open-work"
```

Outside a repository it says `not a git repository` and lists the projects only.

## Show

A name given as the argument: see **A name given**. Otherwise:

- One numbered line each: `name — kind — where it stands — last activity`, branches and projects together, in the script's order, each sub-project below its project. Where it stands also gives a verdict other than `open`, an open pull request (`pr=open`), and the folder of a `worktree`.
- Rows with `copy=remote` are listed apart, after the others, with their author.
- A `pick=no` row has no number: "open it by hand".
- The lines about the remote and the pull requests are said as sentences, as are the others that limit what the list shows.

**One row in all**: no list; name it and ask whether to resume it. When it is `copy=remote`, name it and hand over, since the command asks. A `pick=no` one is only named, "open it by hand".

**Several**: ask for a number or a name, and stop.

**None**: say nothing is open, and what starts each kind: `/flow:dev` a software work, `/flow:quick` a small change, `/flow:project` a project that isn't software.

## A name given

Match it by reading the rows; never put it in a command.

- One exact match (the slug, `work/<slug>`, `quick/<slug>`, or a project's name): hand over with no question. A `pick=no` row is never handed over: "open it by hand".
- Two exact matches, or only partial ones: ask which.
- None: say nothing open has that name, that closed ones aren't listed, and show the list.

## Hand over

Invoke the command with the Skill tool:

| Row | Skill | Argument |
|---|---|---|
| `work` | `flow:dev` | the slug |
| `quick` | `flow:quick` | the slug |
| `project` | `flow:project` | `home`, an absolute path |
| `sub-project` | `flow:project` | `under`, its project's absolute path |

The slug is the name without its `work/` or `quick/` prefix. Ask nothing more first: the command asks about a branch that is only on the remote, uncommitted changes, design files and another session.
