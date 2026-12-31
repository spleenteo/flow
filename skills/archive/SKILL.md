---
name: archive
description: Use to archive a finished work: a `/flow:dev` work already recorded in the changelog, unless `changelog: none`, or a closed `/flow:project` home. Triggers include "/flow:archive", "archive the work X", "archive the project X", "put X away". Never archives on its own initiative.
---

# Flow: archive

Moves a finished work or project home out of the way and repairs what pointed at it. Nothing is lost: the folder moves to `<root>/work/archive/`; on an `archive` territory it goes to its copy there, and the repo's git history keeps the removed folder. Of projects, only a home in a plain folder moves, to its sibling `archive/`; one in git, or ignored by git, is marked where it is. Invoked on its own or from the closing sequence of `/flow:dev` or `/flow:project`, always after the user confirms.

## Layout

When an older configuration file is present (the work reference, § Upgrade, names it), even beside `.flow.yml`, stop and point to `/flow:dev`, which upgrades it.

Test in this order:

1. Project layout: a `STATUS.md` with a `project:` line, in the folder the user named, in the current one, or in a folder of the named name below it. A sub-project (`parent:` not `null`) isn't archived alone: name its project and stop. A home already archived, or already in `archive/`, is still that layout: step 0 of § Archive, project says what is left to do.
2. Repo layout: a repo with `<root>/work/` (default root `docs`).

If neither fits, ask the user which it is.

In the project layout, the script that tells how a home stands with git is `${CLAUDE_PLUGIN_ROOT}/shared/scripts/home-git`, run as the work reference § A project in git says.

## Procedure

Follow `${CLAUDE_PLUGIN_ROOT}/shared/work.md` (in the repo: [shared/work.md](../../shared/work.md)) § Archive for the chosen layout: Archive, repo or Archive, project. When `territories:` is declared in `.flow.yml` (any kind), read the contract (`${CLAUDE_PLUGIN_ROOT}/shared/territories.md`) first. With `archive` declared (repo layout only), follow § Archive, repo, on a territory (`#archive-repo-on-a-territory`); on repo layout without `archive`, follow Archive, repo; its step 2 goes through the adapters for a declared `changelog` or `decisions`.

With `changelog: none` (the reference's off test, § Closing a work, step 2), a missing entry isn't flagged and the index row says `changelog off`.

Report as that section says; a project's report has the line of § A project in git, **Pushing**.
