---
shaping: true
---

# Quick dev — Slices

From [shaping.md](shaping.md), shape B.

## V1 — `/flow:quick`

**In**
- `skills/quick/SKILL.md`: opening (B1), loop (B2), design help with the request-to-command table (B3), close (B4), way out to `/flow:dev` (B7). Short: it points to `shared/work.md` for the changelog step and the agent tiers instead of repeating them.
- `agents/change-reviewer.md` (B5): read-only, top tier, reviews a whole branch against the requests and the guidelines. Ranked findings, no process checks on an executor's report.
- `dependencies.md`: an impeccable row, optional, used by `/flow:quick` only, with user and project scope commands. `install.sh` still parses the table; `/flow:dev` and `/flow:project` don't report the row.
- `shared/work.md` § Agents: the new role in the table and in the tiers.
- `README.md`, `docs/architecture.md`, `CREDITS.md` when something is absorbed: the new skill, when to use it and when to use `/flow:dev`.

**Out**
- `changelog: none` (V2). The website.

**Done**
- `claude plugin validate .` passes, and a session loaded with this copy lists `flow:quick` and `flow:change-reviewer`.
- In a throwaway repo with a bare `origin`, one full run: a request cuts `quick/<slug>` with its mother recorded; two unrelated changes end in two commits; origin moves meanwhile and the close rebases; the review is proposed; the full suite runs after the fixes; the merge lands on the mother branch; nothing is pushed unasked.
- In the same repo, a request that needs a migration stops and proposes `/flow:dev`.
- With impeccable absent, a frontend request prints its install commands and goes on without it.

**Gotchas**
- The mother may be any branch, not `main`, and may have no upstream: then there is no origin check, and the run says so.
- A mother that has diverged from origin is a stop, never an automatic fix.
- A `quick/*` branch already pushed is not rebased without asking.
- With uncommitted changes at the opening, ask before cutting the branch.
- `quick/*` branches must not show up as open works in `/flow:dev`, which scans `work/*`.
- A quick branch has no work folder: `flow:docs` goes on from the git facts, and there is nothing to archive.
- The project's full suite is its Gate; a project with no guidelines file needs a proposal.

## V2 — `changelog: none`

**In**
- `.flow.yml` accepts `changelog: none`: no Flow skill proposes or writes the entry or the version file.
- `flow:docs`: the value in § Configuration; changelog ops answer that it is off; `search` skips the changelog.
- `shared/work.md`: the close skips the changelog step and says so; the archive check doesn't flag a missing entry.
- `/flow:changelog`, `/flow:dev`, `/flow:quick`, `/flow:archive`: honour it with one line, not silently.
- `shared/territories.md`: `none` together with a `changelog` territory is a contradiction, reported as a stop.
- `README.md` and `docs/architecture.md`: who composes, who stores, and how to turn it off.

**Out**
- Changing who composes when a territory is declared: Flow composes, the adapter stores.

**Done**
- In a throwaway repo with `changelog: none`, the close of a quick branch and `/flow:changelog` both say it is off, and neither the changelog nor the version file changes.
- Without the key, a close still writes both as today.

**Gotchas**
- A string value is a path today: `none` must be tested before the path rule, or Flow creates a file called `none`.
- With no entry, `archived.md` still needs something in "Where the outcome is".
