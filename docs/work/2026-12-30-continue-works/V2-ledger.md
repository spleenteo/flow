# Ledger — V2
printenv: unset
- T1 · flow:executor · definition: sonnet · DONE · 148244e
  Status: DONE. Commits: 148244e Add open-work, the script that lists what is open. Tests: none (level none); bash -n, test -x, -h, empty folder, 100755 and claude plugin validate pass; draft's t1.sh (95 ok) and t2.sh (6 ok) pass from bash and zsh. Servers: none. Concerns: draft taken with four changes (PR commit id must be 40+ hex before git; `no branch <name>` printed cleaned; a not-fetched quick/ beside a work/ is dropped; header adds the outside-repo exit 1 and the git < 2.38 limit), no test for the second or third; with the remote not checked, a branch known only from a tracking ref makes no row and by name answers `no branch`.
- T7 · flow:executor · definition: sonnet · DONE · b0d9cc2
  Status: DONE. Commits: b0d9cc2 Let /flow:project open a project by its home's path. Tests: none (level none); the new block run by zsh prints 1 row, 2 with a sub-project (find order); claude plugin validate passes. Servers: none. Concerns: none.
Ruling: the project search is `find -H "$h" …`, in skills/project/SKILL.md (T7) and in shared/work.md § Finding open works (T3), not the plan text's `find "$h"` — without -H a home reached through a symlink prints no row and reads as a new project — if wrong: none, -H only follows the starting folder
- T7 · flow:task-reviewer · definition: sonnet · pass/fail · b0d9cc2
  Spec: pass. Quality: fail. Medium: skills/project/SKILL.md:93, `find "$h"` doesn't follow a symlinked home, so an existing project reads as new. Low: :97-98 doesn't say whose `phase:` decides when there are sub-projects.
- T7 · flow:executor (fix 1) · definition: sonnet · DONE · e2a2d8a
  Status: DONE. Commits: e2a2d8a Fix review findings on T7: follow a symlinked project home. Tests: none (level none); symlinked home with a sub-project prints 2 rows. Servers: none. Concerns: the plan's T7 text still lacks -H.
- T7 · flow:task-reviewer · definition: sonnet · pass/pass · e2a2d8a
  Spec: pass. Quality: pass. No new findings; the low stays open.
- T7: complete
- T1 · flow:task-reviewer · opus · fail/pass · 148244e
  Spec: fail. Quality: pass. Medium 1: one stale tracking ref fails the fetch, so the remote reads as unreachable, remote-only rows vanish and gh is skipped. Medium 2: a work archived then merged reads `no state file`, base and adopted missing. Medium 3: `copy=here` for a branch also on the remote whose tracking ref isn't fetched. Low: t1.sh/t2.sh run under level none. Low: a C1 character in a branch name takes the exit 1 path. Low: `gh pr list --limit 500` drops older requests silently. Low: trailing space, unused local.
- T1 · flow:executor (fix 1) · definition: sonnet · DONE_WITH_CONCERNS · 9e53574
  Status: DONE_WITH_CONCERNS. Commits: 9e53574 Fix review findings on T1: failed fetch, merged state, unread remote copy. Tests: none (level none); findings reproduced and re-run; t2.sh 6 ok; t1.sh 94 ok, 1 FAIL (merged-waiting expects `no file`, now `closing`), bash and zsh. Servers: none. Concerns: shared/work.md needs `remote=not read` and `checked, the fetch failed/took over 60 seconds`; a list may now wait for two 60 s fetches.
- T1 · flow:task-reviewer · opus · pass/pass · 9e53574
  Spec: pass. Quality: pass. Low: worst case 143 s, over the callers' 120000 timeout (:215-232). Low: a local copy with no commit hides an open, diverged remote copy, row reads `empty` with ahead and behind (:119-124, there since 148244e). Low: the C1 case and --limit 500 still open. Low: test scripts run again under level none.
- T1: complete
Ruling: the check tasks that commit nothing (T9 to T14) get no task review; the runner reads their reports and, for T10 and T11, their outputs, and any gap goes back to the owning task and its reviewer — there is no commit to review — if wrong: a weak check passes unread until the final review
- T10 · flow:executor · definition: sonnet · DONE · no commit
  Status: DONE. Commits: none. Tests: t1.sh 145 ok and t2.sh 12 ok, from bash and from zsh, run one at a time; limits, bash/zsh: 100 merged 3s/3s (10), 20 more open 4s/4s (10), silent http 13s/12s (20), silent ssh 12s/14s (20), nothing left running. Scripts: ~/.claude/jobs/db893080/tmp/v2t10/. Servers: none. Concerns: the 60 s fetch and 15 s gh limits are not timed by any check.
- T10: complete
- T2 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · d58ed57
  Status: DONE_WITH_CONCERNS. Commits: d58ed57 Read a quick branch's row in /flow:quick by name. Tests: none (level none); skills/quick/SKILL.md 12409 bytes; no ancestry-path|first-parent left; no bare $0/$1; claude plugin validate passes. Servers: none. Concerns: the By name steps not run in a session (T12-T14); added beyond the plan a `remote=not read` step, the failed or slow fetch line and the config reads naming the requests; /flow:quick extracts neither new section, so By name describes the row itself.
- T2 · flow:task-reviewer · opus · pass/fail · d58ed57
  Spec: pass. Quality: fail. M1: the ask when the pull request's state is unknown was lost (shared/work.md:396, skills/quick/SKILL.md:45). M2: `possibly` shows the config's requests only (shared/work.md:401). L1: "only `behind`" doesn't match the row, ahead=0 is printed too (:352). L2: `home` and `under` don't say what they hold (:355). L3: verdict `-` is also a row not fetched (:336). L4: the state table misleads for a `merged` row still listed (:342-343). L5: `git switch -c … --track` fails in a single-branch clone (:404). L6: By name doesn't say the row is data (:396).
- T2 · flow:executor (fix 1) · definition: sonnet · DONE_WITH_CONCERNS · b9c3957
  Status: DONE_WITH_CONCERNS. Commits: b9c3957 Fix review findings on T2: unchecked pull requests and requests of a possibly merged branch. Tests: none (level none); skills/quick/SKILL.md 12447 bytes; checks pass. Servers: none. Concerns: By name reads `merge: pr` from the checkout's .flow.yml; not run in a session.
- T2 · flow:task-reviewer · opus · pass/pass · b9c3957
  Spec: pass. Quality: pass. Low: two questions in a row on a remote-only branch with `merge: pr` and no gh answer (shared/work.md:403, :405). L1 to L5 stay open.
- T2: complete
Ruling: T3 is told how the script prints a copy only behind (`ahead=0` beside `behind`) and that `git switch -c … --track` fails in a single-branch clone (T2 lows L1, L5), for the new text it writes; T2's own lines stay as they are — new text should not repeat a known slip, and no fix round starts from lows — if wrong: /flow:dev and /flow:quick word the two cases differently
- T5 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 0324e5d
  Status: DONE_WITH_CONCERNS. Commits: 0324e5d Add /flow:continue to list open work and hand it to its command. Tests: none (level none); 3107 bytes; no $N, no skills/dev; claude plugin validate passes. Servers: none. Concerns: not run end to end; one line beyond T5's text (non-`open` verdict and worktree folder in "where it stands"); flow:project gets `under` for a sub-project, so the picked sub-project is not passed on.
- T3 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 6aa9cb9
  Status: DONE_WITH_CONCERNS. Commits: 6aa9cb9 Find and resume works by the rows of open-work. Tests: none (level none); check 2, the homes line and the base lookup pass with root docs, `.`, `./docs`, from a subfolder, bash and zsh; old loop gone; `**By name` 5; claude plugin validate passes. Servers: none. Concerns: skills/dev/SKILL.md still cites the old commands until T6; added beyond the plan: pick=no read first, `remote=not read`, `pull requests: not checked` with `merge: pr`, the --no-track fallback, the ahead=0 wording; a `closed` row with no pending proposal and an `archived` row are not offered in the no-name list; § Finding what is open now says it is read by /flow:dev too.
- T5 · flow:task-reviewer · definition: sonnet · pass/fail · 0324e5d
  Spec: pass. Quality: fail. Medium: skills/continue/SKILL.md:25 says the call exits 1 outside a repository, it exits 0. Low: :34 the remote and pull-request lines are asked only of the several-rows case. Low: :31,44-55 a `worktree=` row is still handed over.
- T5 · flow:executor (fix 1) · definition: sonnet · DONE · 943d8e8
  Status: DONE. Commits: 943d8e8 Fix review findings on T5: the search outside a repository does not exit 1. Tests: none (level none); 3112 bytes; checks pass. Servers: none. Concerns: none.
- T5 · flow:task-reviewer · definition: sonnet · pass/pass · 943d8e8
  Spec: pass. Quality: pass. No new findings.
- T5: complete
- T3 · flow:task-reviewer · opus · pass/fail · 6aa9cb9
  Spec: pass. Quality: fail. M1: a merged work with a waiting request is a dead end, listed for ever and never named (shared/work.md:39, :48). L1: a home whose branch is gone is found without a name, not by name (:43). L2: a non-ASCII `root:` breaks the two `ls-files` loops, check 2 included, as before this task (:349, :41). L3: `pick=no` says "fetch it by hand" for a branch that is here (:36, :45).
- T3 · flow:executor (fix 1) · definition: sonnet · DONE · f2c3d2a
  Status: DONE. Commits: f2c3d2a Fix review findings on T3: name the waiting requests of a merged work. Tests: none (level none); claude plugin validate passes. Servers: none. Concerns: none.
- T3 · flow:task-reviewer · opus · pass/pass · f2c3d2a
  Spec: pass. Quality: pass. Low: taking up the offer doesn't clear `branch.work/<slug>.flow-waiting`, Waiting names only the quick key (shared/work.md:429, :48). Low: a "yes, it was merged" answer stops without naming the requests (:47).
- T3: complete
- T4 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 13e3dfb
  Status: DONE_WITH_CONCERNS. Commits: 13e3dfb Tell a handed-over branch by its row. Tests: none (level none); Verified lines pass; skills/quick/SKILL.md 12492 bytes. Servers: none. Concerns: skills/dev/SKILL.md (:180, :214, :230) still tells an adopted branch by `flow-base` (T6); no end-to-end adoption run in a second clone; 8 bytes left in quick/SKILL.md, "not resumable" cut from § Branch to fit.
- T4 · flow:task-reviewer · opus · pass/pass · 13e3dfb
  Spec: pass. Quality: pass. Second-clone adoption followed end to end. Low: a merged handed-over branch can still be adopted by a plain /flow:dev (shared/work.md:28). Low: the slug from the current branch goes into the open-work call unchecked (skills/quick/SKILL.md:49, skills/changelog/SKILL.md:21). Low: two descriptions of the switch to a handed-over branch (shared/work.md:30). Low: "Elsewhere" reads as "not on a work/* branch" (skills/quick/SKILL.md:49). Outside the commit, medium on T3 (6aa9cb9): with `root: ./docs`, /flow:quick's check 2 misses a running slice.
- T4: complete
Ruling: low kept as low — T4, skills/quick/SKILL.md:49 and skills/changelog/SKILL.md:21: a `work/*` branch name not made by Flow (a colleague's `work/$(…)`) would be pasted unquoted after open-work, which runs it — it takes a hostile name already checked out, and a session that pastes it as written
Ruling: T3 is reopened for the medium its reviewer found while reviewing T4 (with `root: ./docs`, check 2 misses a running slice for /flow:quick, which worked before T3), as fix round 2, beside T6 (disjoint files) — it guards a running slice and is a regression — if wrong: one small fix round spent
- T3 · flow:executor (fix 2) · definition: sonnet · DONE_WITH_CONCERNS · 59ffef5
  Status: DONE_WITH_CONCERNS. Commits: 59ffef5 Fix review findings on T3: state the root form in the running slice check. Tests: none (level none); only the `:/./docs` form matches nothing. Servers: none. Concerns: the same `:/<root>/…` form in skills/quick/SKILL.md:49 and skills/changelog/SKILL.md:21, harmless since the row decides.
- T3 · flow:task-reviewer · opus · pass/pass · 59ffef5
  Spec: pass. Quality: pass. No findings.
- T3: complete
- T6 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 37ea3e7
  Status: DONE_WITH_CONCERNS. Commits: 37ea3e7 Resume a work by name in /flow:dev. Tests: none (level none); no $N, no `defines merged`, `open-work` 5; claude plugin validate passes. Servers: none. Concerns: the skill's behaviour not run (T13); added that a quick/* slug outside [a-z0-9-] is never put in a command; a work opened on a branch with no state file records no `base:` of its own, which value to record is not stated; the gone-branch home gap handled in this file only.
Ruling: low kept as low — T6, skills/dev/SKILL.md:183: the current `work/*` branch's slug goes into the open-work call unguarded, as in the T4 ruling (skills/quick/SKILL.md:49, skills/changelog/SKILL.md:21) — a hostile branch name would be run by the shell — it takes such a branch checked out and a session that pastes it as written
- T6 · flow:task-reviewer · opus · fail/pass · 37ea3e7
  Spec: fail. Quality: pass. Medium 1: a work opened with no state file has no settled slug and no stated `base:` (skills/dev/SKILL.md:222, :237, :241). Medium 2: the quick/* case lost the question on unchecked pull requests (:185). Low: rows that are never offered fall in no case (:189). Low: odd slugs guarded on one side only (:183, :185). Low: the pending-archive switch has its own shorter checks (:193). Low: an archived work can't give what the opening and the report ask (:181, :216, :405).
- T6 · flow:executor (fix 1) · definition: sonnet · DONE · 9975d7c
  Status: DONE. Commits: 9975d7c Fix review findings on T6: settle slug and base without a state file, keep the pull request question. Tests: none (level none); no $N; claude plugin validate passes. Servers: none. Concerns: none.
- T6 · flow:task-reviewer · opus · pass/pass · 9975d7c
  Spec: pass. Quality: pass. Low: the `base:` question sits in Step 2, a second round of questions after Step 1's message (:237).
- T6: complete
- T8 · flow:executor · definition: sonnet · DONE · 04f79f3
  Status: DONE. Commits: 04f79f3 List /flow:continue in the README, the architecture page and the site. Tests: none (level none); no `eight commands|New in 0.7`; `flow:continue` in all four files; link check prints nothing. Servers: none. Concerns: the site pages not previewed; the "New in 0.8" pill is ahead of .version.
- T8 · flow:task-reviewer · definition: sonnet · pass/pass · 04f79f3
  Spec: pass. Quality: pass. Low: docs/architecture.md:153, "Closed ones are counted, not listed" can mislead, the counted rows are the merged ones with nothing waiting. Cannot verify: the pages' rendering.
- T8: complete
- T9 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · no commit
  Status: DONE_WITH_CONCERNS. Commits: none. Tests: none (level none). Only Before a switch and The quick file differ from 453d4da; skills/continue/SKILL.md 3112 bytes, skills/quick/SKILL.md 12492; every In item and Gotcha matched to its line, none missing. Servers: none. Concerns: a squash merge with no proof from gh can read `open`, not `possibly` (git < 2.38, or the mother changed the same lines), as the plan's deviations and shared/work.md say.
- T9: complete
- T12 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · no commit
  Status: DONE_WITH_CONCERNS. Commits: none. Tests: headless, 10 sessions, all success, no denial: mixed repo, one open, none open, two projects with a sub-project, origin unreachable, slug equal to a project name, one row only on origin, the name in a new session (remote-only and quick): all pass; git state unchanged before a hand-over, no dependency read or tag lookup. Servers: none. Concerns: picking a number and handing over a handed-over branch or a project not in this task; /flow:dev hit a zsh no-match on `astro.config.*` while detecting stacks (skills/dev/SKILL.md:42, outside V2). Transcripts: ~/.claude/jobs/db893080/tmp/v2t12/turns/.
- T12: complete
- T11 · flow:executor · definition: sonnet · DONE · no commit
  Status: DONE. Commits: none. Tests: t3.sh 211 ok, 0 FAIL, from bash and from zsh, every T11 case, no PWNED file; the hand-over left open by V1 closes. Two checks of the script's own were wrong on the first run and were fixed. Servers: none. Concerns: where shared/work.md gives prose, the script does it its own way; of the Before a switch checks only check 2 was run. Script: ~/.claude/jobs/db893080/tmp/v2t11/t3.sh.
- T11: complete
- T14 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · no commit
  Status: DONE_WITH_CONCERNS. Commits: none. Tests: headless, no denial, no limit: quick branch from main, quick branch only on origin, /flow:quick on an adopted archived work, project in folders with spaces, project at phase done: all pass (the last on a rerun, the first fixture was wrong). Servers: none. Concerns: in the archived case the session ran `cat` on the throwaway repo's docs/work/archive/…/STATUS.md (no deny rule there); only one case exercised a pick by number. Transcripts: ~/.claude/jobs/db893080/tmp/v2t14/.
- T14: complete
- T13 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · no commit
  Status: DONE_WITH_CONCERNS. Commits: none. Tests: headless, 22 turns, no denial, about $13.4: ten cases pass; the archived adopted work with `base: staging` offers the merge into staging but never reads the `applies: always` file (Done item 8, skills/dev/SKILL.md:181). Servers: none. Concerns: sessions ran on the user's default model only; the fixtures' Log line was flagged as an oddity. Transcripts: ~/.claude/jobs/db893080/tmp/v2t13/out.
Ruling: T6 is reopened for the gap T13 found (resuming an archived work skipped the `applies: always` file), as fix round 2, then the archived case is run again — Done item 8 is not met and the sentence that asks for the read is buried — if wrong: one small fix round spent
- T6 · flow:executor (fix 2) · definition: sonnet · DONE_WITH_CONCERNS · 2e17a25
  Status: DONE_WITH_CONCERNS. Commits: 2e17a25 Fix review findings on T6: read the standing guidelines before any offer on a resume by name. Tests: none (level none); claude plugin validate passes. Servers: none. Concerns: not re-run headless.
- T6 · flow:task-reviewer · opus · pass/fail · 2e17a25
  Spec: pass. Quality: fail. Medium: "before anything is offered, the merge included" puts the read before By name's switch and fast-forward (skills/dev/SKILL.md:183).
- T6 · flow:executor (fix 3) · definition: sonnet · DONE_WITH_CONCERNS · d042a59
  Status: DONE_WITH_CONCERNS. Commits: d042a59 Fix review findings on T6: read the guidelines after the switch of a resume by name. Tests: none (level none); claude plugin validate passes. Servers: none. Concerns: not re-run headless.
- T6 · flow:task-reviewer · opus · pass/pass · d042a59
  Spec: pass. Quality: pass. No findings.
- T6: complete
- T13 · flow:executor (re-run) · definition: sonnet · DONE · no commit
  Status: DONE. Commits: none. Tests: at d042a59, headless, no denial, $3.18: the archived adopted case twice and the closed case once all read docs/guidelines/style.md itself, merge offered into staging, no second home. Servers: none. Concerns: one of the three runs noticed the file late.
- T13: complete
- Final review · flow:task-reviewer · definition: opus · Spec: pass · Quality: fail
  M1 (medium): an archived work whose pull request is already open was told to propose one (shared/work.md By name and § Closing a work step 4, skills/continue/SKILL.md). Lows: L1, L2 the two "low kept as low" rulings ranked again, both stay low (the hole is real; a shared guard would go in shared/work.md § A branch adopted, and skills/quick needs a trim for one); L3 shared/work.md:441 /flow:quick on a remote-only branch fails in a single-branch clone; L4 picking quick/<slug> beside work/<slug> asks which again (the plan prescribes it); L5 README.md:75 still offers "resume mobile-menu" for /flow:dev; L6 docs/architecture.md:153 "Closed ones are counted, not listed"; L7 open-work's limits add to 143 s over the callers' 120000 ms.
- Final review fix · flow:executor · definition: sonnet · DONE · 55bcb42
  Tests: claude plugin validate . passed; skills/continue/SKILL.md 3146 bytes.
- Final review fix · flow:task-reviewer · definition: opus · Spec: pass · Quality: pass · no findings
- Ruling: the final review's lows L1–L7 and the lows logged with the task reviews stay open, no further fix round — a final review opens one round, from high or medium only — if wrong: a hostile branch name already checked out could run in a shell, and the smaller gaps above reach users
pending: a GitHub repo with one pull request squashed and one open (the squashed branch is not listed; an archived work with an open request is picked and none is proposed)
pending: a "continue" typed inside a running step does not start /flow:continue
pending: the permission prompts seen in a live session
Final review: done
Gate: green at 55bcb42 — claude plugin validate passed (expected version and icon warnings, plus two from untracked .DS_Store files); old names only in shared/work.md § Upgrade and README § Upgrading; no broken relative link

## Close draft
Narrative: What is open is now computed by one script, shared/scripts/open-work, which /flow:continue lists from and /flow:dev and /flow:quick read by name. Execution showed that the risk sat where a command enters a sequence halfway: a resume of an archived or closed work skipped the applies: always guidelines, which took two more fix rounds on T6 and in one of three headless runs was still read late, and a work archived with its pull request open was told to propose one (final review). Other findings fixed: a failed fetch dropped the remote rows, a symlinked project home was not found, a root written as ./docs hid the running slice. Rulings: the home search uses find -H; the check tasks had no task review; the lows stay open, among them a branch name not made by Flow pasted unquoted after open-work by /flow:quick, /flow:changelog and /flow:dev's adopted-branch check, and open-work's limits adding to 143 s against a 120 s caller timeout. Headless runs used one model only.
Lessons:
- A path that jumps into a later step lists again what the earlier steps would have read.
- A new way into a closing step is tried with each value of the settings that step reads, `merge: pr` with a request already open included.
- A value read from git, a branch name included, is checked for its characters before it is pasted into a shell command.
Decision candidate: what is open and what is merged is computed by one script (shared/scripts/open-work) that the commands read, not by searches written as prose in shared/work.md.

## After the runner

- 7675fa3, 17df62d, d150b76, d506e1e: three lows fixed (README, timeout, unchecked branch name) and `skills/quick/SKILL.md` back to 12,498 bytes.
- pending items, run with the owner on GitHub: squashed branch not listed, open one resumed; "continua" inside a step does not start /flow:continue; no permission prompt seen. Not run: an archived work with an open request.
