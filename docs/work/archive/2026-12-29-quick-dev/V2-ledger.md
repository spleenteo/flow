# Ledger — V2

- T1 · flow:executor · definition: sonnet · DONE · cae9e72
  Status: DONE. Commits: cae9e72. Tests: none (level none); `rg OFF:` and `rg 'quick branch'` hits as planned, `claude plugin validate .` passes, off-test regex tried. Servers: none. Concerns: validate also warns on .DS_Store files; with several slugs and `release: one` the `major?` line does not say which slug.
- T1 · flow:task-reviewer · opus · Spec pass, Quality pass
  Low: skills/docs/SKILL.md:80-86 the off test does not say a missing `.flow.yml` is no match. Low: SKILL.md:112 `major?` line "the work's slug" with several slugs. Low: SKILL.md:154 **Work** rule names only the `work/` slug, not a quick slug. Low: the executor reported DONE with concerns listed.
- T1: complete
- T2 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 3fbbffd
  Status: DONE_WITH_CONCERNS. Commits: 3fbbffd. Tests: none (level none); Verified `awk`, diff and link check as planned; record/reset/unset/rename chain run in a mktemp repo. Servers: none. Concerns: added a "before another commit, a rebase, a merge or the way out" opening to Taking it out, and two small clauses; a `rm` refused by the user's hook (nothing ran, rerun without temp files); throwaway folders left outside the repo; revert, amended-sha and red-Gate paths not re-run.
Ruling: T4 also writes `git merge --no-ff --no-edit <mother>` for the refused-rebase merge of skills/quick/SKILL.md § Close step 2 — the same merge.ff=only failure the T2 review found, in V1's line, on a path this slice's Done exercises; T4 edits that file anyway — a merge commit where a fast-forward was impossible anyway, about 18 bytes of the skill's budget
- T2 · flow:task-reviewer · opus · Spec pass, Quality fail
  Medium: shared/work.md:300 `git merge <mother>` after the revert fails under merge.ff=only. Medium: shared/work.md:285 the "number may collide" check tests the stale local default. Low: shared/work.md:234 the Off request gives no `release` value.
- T2 · flow:executor (fix round 1) · definition: sonnet · DONE · 4343804
  Status: DONE. Commits: 4343804. Tests: none (level none); finding 1's chain run once under merge.ff=only; conflict case and fetch/ref choice not run. Servers: none. Concerns: none.
- T2 · flow:task-reviewer (fix round 1) · opus · Spec pass, Quality pass
  Low: shared/work.md:234 still open. Low: shared/work.md:285 no rule for a failed fetch.
- T2: complete
- T3 · flow:executor · definition: sonnet · DONE · acf1f7f
  Status: DONE. Commits: acf1f7f. Tests: none (level none); `claude plugin validate .` passes, `changelog: none` in § Declaring and Stops, nothing changed under `## The adapter skill`. Servers: none. Concerns: none.
- T4 · flow:executor · definition: sonnet · DONE · cfbe779
  Status: DONE. Commits: cfbe779. Tests: none (level none); 12432 bytes of 12500, guarded merge unchanged, step numbers as expected, the row's `awk` prints step 2 and the new section, validate passes. Servers: none. Concerns: none.
- T5 · flow:executor · definition: sonnet · DONE · 787f851
  Status: DONE. Commits: 787f851. Tests: none (level none); `rg` hits as planned, validate passes. Servers: none. Concerns: none.
- T6 · flow:executor · definition: sonnet · DONE · d7d548b
  Status: DONE. Commits: d7d548b. Tests: none (level none); `rg` hits the named places, numstat 6/6, validate passes. Servers: none. Concerns: none.
- T3 · flow:task-reviewer · definition: sonnet · Spec pass, Quality pass
  Low: the executor's report does not name the `claude plugin validate` warnings (cannot verify).
- T3: complete
- T6 · flow:task-reviewer · definition: sonnet · Spec pass, Quality pass
  Low: skills/dev/SKILL.md:393 move 2 says ask before the off exception. Low: SKILL.md:168 nested parenthesis in Step 0. Low: the executor's report does not name the validate warnings.
- T6: complete
- T5 · flow:task-reviewer · definition: sonnet · Spec pass, Quality pass
  Low: skills/changelog/SKILL.md:24 "Already there?" not limited to `quick/*`. Low: SKILL.md:21-22 a named work on `quick/*` matches two bullets. Low: SKILL.md:12 "When it runs" names only /flow:dev's close.
- T5: complete
Ruling: low kept as low — T4, skills/quick/SKILL.md § Close step 6: "Moved: rebase" does not say to take the entry out first, while step 5 says so for a red Gate; it looks higher because a moved mother is one of the slice's Done cases and a literal reading rebases with the entry on the branch — § Branch states the rule, and if missed the user is asked which commit is the entry, with a possible conflict in the changelog
- T4 · flow:task-reviewer · opus · Spec pass, Quality fail
  Medium: skills/quick/SKILL.md:20 the new Changelog row breaks "the same" in the Resolution row. Low: SKILL.md:96 step 6 "Moved: rebase" does not take the entry out first (ruled above).
- T4 · flow:executor (fix round 1) · definition: sonnet · DONE · a5018c8
  Status: DONE. Commits: a5018c8. Tests: none (level none); 12432 bytes. Servers: none. Concerns: none.
- T4 · flow:task-reviewer (fix round 1) · opus · Spec pass, Quality pass
  Low: SKILL.md:96 still open (ruled above).
- T4: complete
- T7 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 8462633
  Status: DONE_WITH_CONCERNS. Commits: 8462633. Tests: none (level none); `rg` checks and the Gate's link and old-names checks as expected, validate passes. Servers: none. Concerns: validate also warns on the untracked, ignored `.DS_Store` and `docs/.DS_Store`.
- T7 · flow:task-reviewer · definition: sonnet · Spec pass, Quality pass
  Low: docs/architecture.md:145 `flow-entry-territory` missing from State. Low: architecture.md:148 the entry is also taken out before any new commit and before the way out.
- T7: complete
- Final review · flow:task-reviewer · opus · Spec pass, Quality fail
  Medium (the ruled low, raised): skills/quick/SKILL.md § Close steps 2 and 6 rebase without taking the entry out. Low: shared/work.md:285 on a gathering branch that already holds an entry, the proposed base relists one slug and leaves out an earlier one. Low: the lows above at work.md:234 and :285, changelog/SKILL.md:12 and :21-22, dev/SKILL.md:393, architecture.md:145 and :148, docs/SKILL.md `major?` line are still open. Low: T1's report said DONE with concerns. Cannot verify: the Done runs, not yet run then.
- Final review fix · flow:executor · definition: sonnet · DONE · 1476db0
  Status: DONE. Commits: 1476db0. Tests: none (level none); 12477 bytes, validate passes. Servers: none. Concerns: none.
- Final review fix · flow:task-reviewer · opus · Spec pass, Quality pass
  Low: skills/quick/SKILL.md:92 and :96 after a pushed entry's revert and merge, a literal rebase would rewrite the branch; the reference forbids it.
- Done, git and files: the four scripts all ok (red Gate and moved mother; wrong branch and fallbacks; changed sha; off test and the row's awk).
- Done, headless: the eight runs as expected (gathering branch, one entry with `a`, `b`; quick branch, flow-entry equals HEAD; off, nothing written and the manual step reported; dev close with the key off, only the STATUS.md commit; without the key, one entry and one version; archive row `changelog off`; off beside a territory stops naming both keys; territory entry replaced, the slug once).
Live closes, run with the user on 2026-12-30 and checked in the repos: passed.
- Into `main`, with a colleague's 0.2.0 pushed while the merge waited: the entry asked, the Gate on its sha; the merge stopped, the entry taken out, rebase, 0.3.0 written, the Gate on c874fa9, which is the merged tip. One entry for the branch, `.version` 0.3.0, origin unchanged by the session.
- Into `staging`: no entry, and the reason said; the Gate's sha is the merged tip.
- Into `main` with `changelog: none`: off said, the manual step repeated after the merge, no changelog or version change.

Final review: done
Gate: green at 1476db0 (`claude plugin validate .` passes with warnings: version, icon, two untracked `.DS_Store`; old names only in the two allowed places; no broken link)

## Close draft

Narrative: built as planned in seven tasks. Execution added four things. The plain `git merge <mother>` fails where git has `merge.ff = only`, so the reference and `/flow:quick` now merge with `--no-ff --no-edit`, V1's refused-rebase line included (a ruling). The "number may collide" check now fetches and tests the newer default side. `/flow:quick`'s Close steps 2 and 6 now say to take the entry out before a rebase (ruled low by the runner, raised to medium by the final review). The Changelog row of the skill's table moved below Resolution, whose "the same" it had broken. `skills/quick/SKILL.md` ends at 12477 of 12500 bytes. The four scripts and the eight headless runs pass; the four live closes are with the user. Lows left open are listed in the ledger.
Lessons:
- A `git merge` a skill writes for a diverged branch says `--no-ff --no-edit`: with `merge.ff = only` the plain form fails.
- A rule that guards an action is repeated at every step that does the action, not only in the section that states it.
- A table cell that says "the same" breaks when a row is added above it: add rows after, or name what is reused.
- A check against the default branch fetches first and tests the ref it chose as base, not the local one.
- `skills/quick/SKILL.md` has 23 bytes left under its limit: the next change to it cuts before it adds.
Decision candidate: the entry of a quick branch is committed before the one Gate and taken out whenever the branch changes (reset if unpushed, else reverted and the mother merged); discarded: writing it after the Gate, and rewriting pushed history
