# Flow: quick, on demand

`/flow:quick` reads one section of this file when it applies.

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

Look for `impeccable` in the session's skill list before proposing. Missing: the line says so, with the commands of the plugin's `dependencies.md` § impeccable, once; go on without it. On a yes, invoke it with the Skill tool by its qualified name. After `live`: stop its helper server and check `git status --short` before committing.

## Way out

A migration, a new dependency, a sensitive area, or an outcome that "depends": say which, and propose `/flow:dev`. If the user stays, tests are required in the sensitive area whatever the level; with no runner, agree the check by hand. On a yes, with no branch cut yet: end with `/flow:dev <request>`. A request separate from what the branch holds: recommend closing the branch first, then typing that line from the mother. Else hand the branch over: uncommitted edits are committed or stashed as the user says (`git stash push -u -m "quick/<slug>: <what>"`, named in the last message); `git branch -m quick/<slug> work/<slug>` (its config follows); `git branch --unset-upstream` when it was pushed, naming the remote branch left behind. With no `flow-base` in the config, § The quick file, **On a resume**, runs before the rename, which carries the keys along. End with the line to type, `/flow:dev`: its own checks must run first. It adopts the branch and sets `base:` to the mother.
