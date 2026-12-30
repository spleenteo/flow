---
shaping: true
---

# Quick dev — Slices

From [shaping.md](shaping.md), shape B. Corrected after impact on 2026-12-29: the changelog moved whole into V2. The two slices ship in one release.

## V1 — `/flow:quick`, from the request to the merge

**In**
- `skills/quick/SKILL.md`, short, pointing to the existing sections instead of repeating them:
  - **Opening.** An old configuration file stops the run and points to `/flow:dev`. Release check. `.flow.yml` alone, then territories resolved, before any `docs/` file. Test level, sensitive areas and Gate from the guidelines, else from the presets, else asked and held for this session only; `/flow:dev` records them. Presets' Rules apply. Then the branch.
  - **Branch.** `quick/<slug>` cut from the current branch; the mother in `git config branch.quick/<slug>.flow-base`, the requests in `branch.quick/<slug>.description`, appended as they come. The slug is checked against local and remote `quick/*` and `work/*`, `docs/work/` and `archived.md`.
  - **Guidelines.** `applies: always` plus those matching the request's likely paths; matched again on the files touched.
  - **Loop.** In session, no subagents. One commit at each ok, before the next change, under `agents/executor.md` § Commit rules (cited, not copied). Tests by level: `none` runs none, `essential` covers the sensitive areas, `full` is test first; only the touched tests run.
  - **Design help.** The request-to-command table of the shaping doc, one command proposed with its reason; impeccable missing: its install commands, and on without it.
  - **Way out.** A migration, a new dependency, a sensitive area, or an outcome that "depends": propose `/flow:dev`. If the user stays, tests are required in the sensitive area. On a yes, uncommitted edits are committed or stashed as the user says, and the branch is renamed to `work/<slug>`, keeping its mother.
  - **Close.** Clean tree; fetch; mother fast-forwarded when behind; rebase onto the **local** mother when it isn't an ancestor; review proposed; fixes; the Gate once; the same check again (moved: rebase and Gate); merge `--no-ff` into the recorded mother on an ok. With `merge: pr`, a pull request whose base is the mother. Push and branch deletion each ask.
  - A Models paragraph of its own: the top-tier preference is resolved in the skill's text.
- `agents/change-reviewer.md`: read-only, top tier. Reviews `<mother>..HEAD` against the requests, the guidelines (matched on the changed files) and the presets' Rules. Ranked findings.
- `skills/dev/SKILL.md`: Step 2 adopts a branch renamed from `quick/*` and records its mother as `base:`; § The short path names `/flow:quick`; the dependency check reports plain `optional` rows.
- `skills/project/SKILL.md`: its dependency check skips rows it doesn't use.
- `dependencies.md`: the impeccable row (`impeccable@impeccable`, marketplace `pbakaus/impeccable`), optional, used by `/flow:quick` and `/flow:dev`; `install.sh` shows it as optional and still exits 0 without it.
- `shared/work.md`: § Agents (role, tiers), § Creating the home (the adopted branch), who reads the file and who runs the release check. `shared/territories.md`: the quick moments.
- `README.md`, `docs/architecture.md`: the skill, when to use it and when `/flow:dev`, the agent, the tiers, the optional dependency.

**Out**
- Everything about the changelog and the version (V2). The website. Impeccable inside `/flow:dev`'s phases: there it is only a reported optional dependency.

**Done**
- `claude plugin validate .` passes; a session on this copy lists `flow:quick` and `flow:change-reviewer`.
- In a throwaway repo with a bare `origin`, from a mother that isn't `main`: `quick/<slug>` is cut and its mother and requests recorded; two unrelated changes, both touching one file, end in two commits; origin moves and the close fast-forwards the mother and rebases; the review is proposed; the Gate runs after the fixes; the merge lands on that mother; nothing is pushed unasked.
- A mother that moved only locally also triggers the rebase; a diverged one stops with the next move named.
- A new session on the branch resumes with its requests.
- A request that needs a migration proposes `/flow:dev`; the work it opens has `base:` set to the mother.
- With impeccable absent (disabled for the throwaway repo), a frontend request prints its install commands and goes on.

**Gotchas**
- Remote side of the mother: `@{upstream}`, else `origin/<mother>`, else none, and the run says there is no origin check. A failed fetch asks; it never passes for "nothing new".
- A mother behind origin at the opening: propose the fast-forward. Diverged: say so at once.
- Missing mother (another clone, a renamed or deleted branch, detached HEAD): ask, never guess. A merged `quick/*` is closed, not resumable. A new request while on `quick/a`: ask whether it belongs there.
- A mother `work/*` whose slice is at `step: execute`: refuse, the runner owns the checkout.
- Uncommitted changes at the opening: ask before cutting.
- Rebase conflicts: resolved with the user; changes made resolving them after the review are shown again. A pushed quick branch: ask; refused, merge the mother into it; accepted, the push needs `--force-with-lease`, and the question says so.
- `merge: pr` needs the quick branch pushed and the mother on origin.
- Pushing a mother also publishes its earlier unpushed commits: say so.
- Files in `docs/design/` open in the design tool: the usual reminder before a switch or a rebase.
- Impeccable's `live` starts a helper server and leaves files behind: stop it and check `git status` before committing.
- `quick/*` stays out of every `work/*` scan.

### Deviations found while planning V1

- A work adopted from a quick branch merges back into its mother: `shared/work.md` § Closing a work, step 4 prefers the default branch over `base:`, so it gains one item for works with `adopted:` in `STATUS.md`. Decided by the owner on 2026-12-29; every other work keeps today's rule.
- The requests live in `branch.<name>.flow-request`, not in git's own `description` key: several values there break `git branch --edit-description`.
- `shared/work.md` § Upgrade and the older-file sentence of `docs/architecture.md` also gain `/flow:quick`: they list the skills that stop on an old configuration file.

### V1 — done on 2026-12-29

V1 added /flow:quick (100-line skill, state only in the branch's git config), the read-only flow:change-reviewer, the optional impeccable dependency, /flow:dev's adoption of a branch renamed from quick/*, and the README and architecture text. Reviews moved the adopted work's merge target into step 3 of § Closing a work (adopted: and base: read before the archive moves the folder, also on the territory archive's re-run), made every reader of the requests use `git config --get-all`, fixed the default root to docs, and kept /flow:dev as a reporter only of impeccable. The packet went to subagents as a file to read, not pasted. Live runs with the owner then changed the close: a guarded merge in one call that tests the quick branch, its Gate sha and both mothers; the mother check, the Gate and the merge as separate calls; the review asked every time; the page shown before each ok; impeccable looked for before it is proposed; a request separate from what the branch holds closes the branch first. Not tried live: the close of an adopted work merging back into its mother.

## V2 — The changelog: from a quick branch, and `changelog: none`

**In**
- **Quick branch.** In `/flow:quick`'s close, after the review, its fixes and the first check of the mother, before the one Gate (owner's decision of 2026-12-29: the suite runs once, on the code merged): the user is asked, every time, whether to write the entry, only when the mother is the default branch and something changes for the product's users; otherwise one line says it is skipped and why. A project rule that asks for a version at every merge wins over the skip. If the mother moves after the entry, Flow's own unpushed changelog commit is dropped, then rebase, the step again from the question, and the Gate; on a territory the entry is replaced, never added twice.
- `shared/work.md` § Closing a work, step 2: an "outside a work" variant: slug and base from the branch, `release: one`, a proposed link only reported, no archive line. Decisions are recorded with the quick slug, so the entry finds them.
- `/flow:changelog` by hand: on a `quick/*` branch, slug and base from the branch and its config; on a mother branch that gathered quick branches, one entry for `<default>..HEAD`.
- `skills/docs/SKILL.md`: a missing `<root>/work/` counts as no match.
- **`changelog: none`.** Turns off the writing only: no entry and no version are proposed or written. Tested before step 2 starts, so the version isn't asked either. The changelog ops get a return line of their own, distinct from `FAILED:`. `search` still reads `<root>/CHANGELOG.md` when it exists. The close still reports manual steps after the merge and missing decisions. The archive check doesn't flag the missing entry; `archived.md` says `changelog off`. With a `changelog` territory declared too: a stop.
- Readers of the key to align: `shared/work.md` (key list, archive check, both variants), `shared/territories.md` (§ Changelog, list of stops), `skills/dev/SKILL.md` (conventions, keys, memory, first run, close), `skills/archive/SKILL.md`, `skills/changelog/SKILL.md`, `README.md`, `docs/architecture.md`. The last two also say who composes, who stores, and how to turn it off.

**Out**
- Who composes when a territory is declared: Flow composes, the adapter stores.

**Done**
- In the throwaway repo: a quick branch merged into `main` writes one entry and one version; merged into another branch it writes none and says why; `/flow:changelog` on that branch then writes one entry.
- `main` moving after the entry ends with one entry and one version number, no duplicates.
- With `changelog: none`: the closes and `/flow:changelog` say it is off, no file changes, and a manual step after the merge is still reported.
- Without the key, a `/flow:dev` close writes both as today.

**Gotchas**
- A string value is a path today: without a test first, Flow creates a file called `none`. Only the bare string turns it off; `{path: none}` is still a path.
- Two branches with the same bump merge `.version` cleanly: the number must be recomputed, not trusted.
- The merge guard of V1 accepts only the sha the Gate passed on, so the entry is committed before the Gate and the guard stays as it is. A red Gate: the entry is taken out, the fix committed, the entry written again, the Gate run again.
- `skills/quick/SKILL.md` is at 11,998 bytes and is loaded for every small request: the changelog's how goes in `shared/work.md` or `skills/docs/`, the skill only says when and points there. It stays within 12,500 bytes.

### Deviations found while planning V2

- The entry is dropped only while it is the unpushed tip of the quick branch; pushed or under other commits, it is reverted and the mother is merged in, so shared history is never rewritten.
- The entry is written before the Gate, not after it: one Gate covers the code and the entry, and the guard's text stays as V1 wrote it.
- `flow:docs` also accepts several slugs in `work` and a commit as `base`, for one entry on a branch that gathered quick branches.
- `skills/docs/decisions.md` joins the files: its `work` row must allow a quick slug.
- On a quick branch with `changelog: none`, the manual steps and the unrecorded decisions come from the session: there is no plan or `STATUS.md` to read.

### V2 — done on 2026-12-30

built as planned in seven tasks. Execution added four things. The plain `git merge <mother>` fails where git has `merge.ff = only`, so the reference and `/flow:quick` now merge with `--no-ff --no-edit`, V1's refused-rebase line included (a ruling). The "number may collide" check now fetches and tests the newer default side. `/flow:quick`'s Close steps 2 and 6 now say to take the entry out before a rebase (ruled low by the runner, raised to medium by the final review). The Changelog row of the skill's table moved below Resolution, whose "the same" it had broken. `skills/quick/SKILL.md` ends at 12477 of 12500 bytes. The four scripts and the eight headless runs pass; the live closes passed with the user, two of them joined in one run. Lows left open are listed in the ledger.
