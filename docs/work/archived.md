---
tags: [work, archive, index]
description: "Index of the works archived in docs/work/archive/, a folder Claude doesn't read. This file lives outside it and is the only trace those works existed."
---

# Archived works

> `docs/work/archive/` holds finished works. Claude doesn't read it: `.claude/settings.json` denies `Read` and `Grep` on that path. This file lives outside and says where each work's outcome is. Updated by `/flow:archive`.

| Work | Closed | What it did | Where the outcome is |
|---|---|---|---|
| `flow-plugin` | 2026-10-25 | Turned the four personal skills into the `flow` Claude Code plugin, installable from GitHub, with soft dependencies, project impact lenses and architecture docs | `docs/CHANGELOG.md` v0.1.0 · 3 decisions |
| `flow-own-engine` | 2026-10-26 | Made Flow plan and run its own work, own its memory and the project profile, and drop superpowers | `docs/CHANGELOG.md` v0.2.0 · 5 decisions |
| `design-flow` | 2026-10-27 | Added `/flow:design`, an agnostic design skill with a swappable tool adapter (Pen first), a design phase in `/flow:dev` and design rows in `/flow:project` plans | `docs/CHANGELOG.md` v0.3.0 · 2 decisions |
| `lean-conductor` | 2026-10-30 | Cut the context the main session carries through a work: each slice runs in a slice-runner subagent, design screens are checked by a screen-checker out of the session, and bookkeeping takes fewer writes | `docs/CHANGELOG.md` v0.4.0 · 2 decisions |
| `doc-territories` | 2026-11-01 | Let a project declare where each kind of document lives (decisions, changelog, guidelines, lenses, product context, archive) and which adapter serves it, with sources per path or step and a configurable changelog; unconfigured projects behave as before | `docs/CHANGELOG.md` v0.5.0 · 3 decisions |
| `guidelines-folder` | 2026-11-04 | Turned project guidelines into a `docs/guidelines/` folder of files with `description` and `applies`, chosen per slice; removed `sources:` with an upgrade case; made the guidelines territory multi-document; this repo, README and site adopt the folder | `docs/CHANGELOG.md` v0.6.0 · 2 decisions |
| `cheaper-runner` | 2026-12-28 | Moved the slice runner to the mid tier, stopped low findings from opening fix rounds and had a task's ledger line written before its review, so a slice costs less at the same stops and checks | `docs/CHANGELOG.md` v0.6.1 · 1 decision |
| `quick-dev` | 2026-12-30 | Added `/flow:quick`, a path for small changes from the request to the merge with one Gate, a change reviewer and a hand-over to `/flow:dev`; let `changelog: none` turn the entry and the version off; gave the site a page for the commands | `docs/CHANGELOG.md` v0.7.0 · 3 decisions |
| `continue-works` | 2026-12-31 | Added `/flow:continue`, which finds open works, quick changes and projects with one script and hands them over; gave quick branches a state file and resume by name; let `/flow:project` live and commit in a git repo, without pushing | `docs/CHANGELOG.md` v0.8.0 · 4 decisions |
