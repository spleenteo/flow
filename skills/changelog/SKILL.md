---
name: changelog
description: Use to run by hand the changelog and version step for a finished `/flow:dev` work, a quick branch or a branch that gathered several: record it in the changelog and bump the version. Triggers include "/flow:changelog", "write the changelog", "bump the version". The rules for the entry and the version live in `flow:docs`. Never runs on its own initiative.
allowed-tools: Bash("${CLAUDE_PLUGIN_ROOT}/shared/scripts/open-work" *)
---

# Flow: changelog

Records a finished `/flow:dev` work, a quick branch or a branch that gathered several in the changelog and bumps the version: on the work's or quick branch before the merge, or on the branch that gathered them.

## When it runs

By hand, on the user's request. The close of `/flow:dev` follows the same step itself, so this entry point exists for running it separately. Never on its own initiative: if a work looks finished, say so in one line and stop.

## Procedure

When an older configuration file is present (the work reference, § Upgrade, names it), even beside `.flow.yml`, stop and point to `/flow:dev`, which upgrades it.

The work reference is `${CLAUDE_PLUGIN_ROOT}/shared/work.md` (in the repo: [shared/work.md](../../shared/work.md)). Pick the path by the current branch, or by the work the user names, and follow it in full: ask the questions it lists, then send the requests it describes to `flow:docs`.

- **`work/<slug>` handed over by `/flow:quick`** (on a `work/*` branch with no home whose row says `handed over`, as § Creating the home › A branch adopted from /flow:quick says): stop, `/flow:dev <slug>` adopts it first. Run `"${CLAUDE_PLUGIN_ROOT}/shared/scripts/open-work" work/<slug>`, alone in its Bash call, timeout 180000, only when `git ls-files ':/<root>/work/[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]-<slug>/STATUS.md'` prints nothing. A slug outside `[a-z0-9-]` is never put in a command: stop and ask the user to rename the branch by hand.
- **Any other `work/<slug>`**, its home present, archived or gone, **or a work the user names**: § Closing a work (repo), step 2, with that slug. It asks for `base` when no `STATUS.md` is readable. The run ends with step 2.
- **`quick/*`, or any other branch**: § Changelog outside a work.
  - On a `quick/*` branch, look up the mother first (**Which branch**). When it isn't the default branch, recommend running this later on the mother, and write only on a yes.
  - **Already there?** applies, by `git config branch.quick/<slug>.flow-entry`. An entry already in the branch is named, and redone only on a yes, taking it out first (**Taking it out**).
  - Once the user wants the entry on `quick/*`, the quick file is removed first (the reference, § The quick file, **Removing**); a later request brings it back.
  - After an entry on `quick/*`, say that the close of `/flow:quick` runs the Gate on it.

With `changelog: none`, the reference's off test comes before any of these questions: report its off line, write nothing.

Nothing else of its own: the entry format, the version rule and the commit are `flow:docs`'s (with a `changelog` territory, the reference commits the version file once the adapter holds the entry), the flow is the reference's.
