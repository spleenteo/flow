# Ledger — V1
printenv: unset
- T1 · flow:executor · definition: sonnet · DONE · 5374da8
  Status: DONE. Commits: 5374da8 Move /flow:quick's design help and way out to a file beside the skill. Tests: none (level none); SKILL.md 11216 bytes; section diffs show only the dependencies.md line and one trailing blank line; rg on-demand.md prints three lines; claude plugin validate passes. Servers: none. Concerns: full Gate not run; validate warns about untracked .DS_Store and missing icon.
- T1 · flow:task-reviewer · opus · pass/pass · 5374da8
  Spec: pass. Quality: pass. No findings.
- T1: complete
- T2 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 124263c
  Status: DONE_WITH_CONCERNS. Commits: 124263c Define the quick file and the checks before a switch. Tests: none (level none); tail checks and grep -c pass; claude plugin validate passes; decision link resolves. Servers: none. Concerns: new git commands read, not run (T9, T10); added <remote> = origin or the only remote and a merged test with git log --merges --format=%P; in Already there? "a revert never" is offered as the entry; On a resume (3) wording of "an answer explains it"; On a resume is a numbered sub-list; SKILL.md § Branch overlaps § Before a switch (for T3).
Ruling: T3 also covers two points on skills/quick/SKILL.md lines it already rewrites (§ Branch): merged is taken from § The quick file, By name, not restated; a request is stored without pasting the user's words into a double-quoted command — the file line and its flow-request value must be identical and the shared rule says never pasted — a resume could call a commitless branch closed, or store a request altered
Ruling: T2 passes with one medium open after three fix rounds (shared/work.md:358, By name: "one merged side is enough" says closed when the other side holds newer unmerged commits, e.g. a PR merged on the remote while one more change is committed locally and not pushed) — round cap reached; narrow case, nothing is deleted or switched — if wrong: /flow:quick <slug> refuses a branch with open work; proposed wording: not closed when `git rev-list --count <merged side>..<other side>` isn't 0, say so and ask
- T2 · flow:task-reviewer · opus · pass/fail · 124263c
  Spec: pass. Quality: fail. Medium 1: request pasted inside double quotes is expanded by the shell (work.md:346, :364). Medium 2: closed branch with a non-default mother resumed from a second clone (work.md:350, :357). Low: "With no file" omits a branch with no commit yet (:352). Low: file-wins-for-mother contradicts On a resume (3) (:351, :363). Low: unquoted <sha>^ (:349).
- T2 · flow:executor (fix 1) · definition: sonnet · DONE_WITH_CONCERNS · 00fc655
  Status: DONE_WITH_CONCERNS. Commits: 00fc655. Tests: none (level none); throwaway repo checks ok under bash and zsh. Servers: none. Concerns: SKILL.md still pastes the request into `git config --add` (T3).
- T2 · flow:task-reviewer · opus · pass/pass on the fix, one medium found in 124263c · 00fc655
  Spec: pass. Quality: pass. Medium: open branch with no commit can be called closed after a release merge (:357). Low: SKILL.md:56 pastes the request (T3). Low: mother: from the file used unchecked and unquoted (:357, :362-363).
- T2 · flow:executor (fix 2) · definition: sonnet · DONE_WITH_CONCERNS · 29fcd3b
  Status: DONE_WITH_CONCERNS. Commits: 29fcd3b. Tests: none (level none); throwaway repo checks ok. Servers: none. Concerns: SKILL.md § Branch merged definition lacks the exception; two residual closed-reading cases.
- T2 · flow:task-reviewer · opus · fail/pass · 29fcd3b
  Spec: fail. Quality: pass. Medium: commitless branch still read closed once the mother is fast-forwarded to the release merge (:358). Low: pushed commitless branch closed in a second clone (:358). Low: "one merged side" lost (:358). Low: no command fills $m (:351).
- T2 · flow:executor (fix 3) · opus · DONE_WITH_CONCERNS · 80df962
  Status: DONE_WITH_CONCERNS. Commits: 80df962. Tests: none (level none); throwaway repo checks ok under bash and zsh. Servers: none. Concerns: line 14 characters longer; global merge.ff=only, so throwaway scripts need --no-ff; two older `git merge <default>` lines in work.md, not touched.
- T2 · flow:task-reviewer · opus · pass/pass · 80df962
  Spec: pass. Quality: pass. Medium: "one merged is enough" closes a branch whose other side has newer commits (:358), ruled above. Low: "show any requests and ask" does not say what follows (:358).
- T2: complete
- T6 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 5bb4134
  Status: DONE_WITH_CONCERNS. Commits: 5bb4134. Tests: none (level none); rg prints both files; claude plugin validate passes. Servers: none. Concerns: the reviewer's packet in skills/quick/SKILL.md does not yet list the quick file's path (T3).
- T4 · flow:executor · definition: sonnet · DONE · 14cb624
  Status: DONE. Commits: 14cb624 Move the quick file into STATUS.md when /flow:dev adopts a branch. Tests: none (level none); claude plugin validate passes; rg prints Step 1 and Step 2; dated-folder test and flow-base unset unchanged. Servers: none. Concerns: none.
- T3 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 0846ee4
  Status: DONE_WITH_CONCERNS. Commits: 0846ee4 Make /flow:quick keep, resume and remove the quick file. Tests: none (level none); SKILL.md 11932 bytes; no $N; ls-tree count 1; claude plugin validate passes; heredoc request recording checked. Servers: none. Concerns: validate also warns on .DS_Store; ruling applied; "asking first with uncommitted changes" trimmed at the Close switch offer, now covered by § Before a switch.
- T6 · flow:task-reviewer · definition: sonnet · pass/pass · 5bb4134
  Spec: pass. Quality: pass. No findings.
- T6: complete
Ruling: a work/<slug> handed over and pushed before /flow:dev adopted it, opened from a second clone (quick file, no flow-base), is left as a known limit (T4 review, note 4) — the plan keeps the adoption test unchanged — if wrong: the quick file stays on that work and could reach the mother at its close
- T3 · flow:task-reviewer · opus · pass/fail · 0846ee4
  Spec: pass. Quality: fail. Medium: a request with line breaks cut to its first line (skills/quick/SKILL.md:57). Low: merged test has no fetch before it when the session starts on quick/* without a name (SKILL.md:44). Low: the added Way out sentence comes after the rename it must precede (skills/quick/on-demand.md:26).
- T3 · flow:executor (fix 1) · definition: sonnet · DONE · ae31b88
  Status: DONE. Commits: ae31b88. Tests: none (level none); 12021 bytes; validate passes. Servers: none. Concerns: none.
- T3 · flow:task-reviewer · opus · pass/pass · ae31b88
  Spec: pass. Quality: pass. No findings.
- T3: complete
- T4 · flow:task-reviewer · opus · fail/pass · 14cb624
  Spec: fail. Quality: pass. Medium: an interrupted adoption leaves the quick file on the opened work (skills/dev/SKILL.md:229, shared/work.md:28). Low: base: ambiguous when the mothers differ (work.md:28). Low: removal described before the pathspec-less profile commit (SKILL.md:229). Note: hand-over pushed before adoption, ruled above.
- T4 · flow:executor (fix 1) · definition: sonnet · DONE · 630e9ac
  Status: DONE. Commits: 630e9ac. Tests: none (level none); validate passes; rg prints lines 213 and 229. Servers: none. Concerns: none.
- T4 · flow:task-reviewer · opus · pass/pass · 630e9ac
  Spec: pass. Quality: pass. Low: the opening call cannot be repeated after a failed commit (git rm needs --ignore-unmatch; work.md:28). Low: a stop between the dated folder and STATUS.md matches no rule (work.md:28). Low: § On start does not restate the resume rule (skills/dev/SKILL.md:179).
- T4: complete
- T5 · flow:executor · definition: sonnet · DONE · 41e629f
  Status: DONE. Commits: 41e629f. Tests: none (level none); Step 0 block checked with zsh -c both ways; validate passes. Servers: none. Concerns: none.
- T7 · flow:executor · definition: sonnet · DONE · 1f0cc13
  Status: DONE. Commits: 1f0cc13. Tests: none (level none); both searches as expected; validate passes. Servers: none. Concerns: none.
- T7 · flow:task-reviewer · definition: sonnet · pass/pass · 1f0cc13
  Spec: pass. Quality: pass. Low: docs/architecture.md:145 reads as if the name were the only way to resume. Low: docs/architecture.md:204 omits removal before a hand-written entry.
- T7: complete
- T5 · flow:task-reviewer · definition: sonnet · pass/pass · 41e629f
  Spec: pass. Quality: pass. Low: skills/dev/SKILL.md:163 the listing cannot tell a quick/-only docs/work from one holding the user's files.
- T5: complete
Ruling: T8-T14 change no file, so no task reviewer is dispatched for them; the runner reads their reports — a reviewer reads a task's commits and there are none — if wrong: a check reported as passed goes unverified until the final review
- T8 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · none
  Status: DONE_WITH_CONCERNS. Commits: none (checked at 1f0cc13). Tests: none (level none); extractions diffed against 20ae60b, only the expected differences; SKILL.md 12021 bytes; no V1 gap; the five rules found word for word; validate passes. Servers: none. Concerns: skills/dev/SKILL.md § On start reaches the merged test through one extra hop; Done scenarios not run here.
- T8: complete
- T9 · flow:executor · definition: sonnet · DONE · none
  Status: DONE. Commits: none. Script t9.sh in a temp folder, bash and zsh: exit 0, 38 ok, 0 FAIL (cases a-f). Servers: none. Concerns: no plugin defect; a shell function stands in for the flow:docs entry write, "Already there?" not exercised; the pushed-main case is simulated in one clone.
- T9: complete
- T13 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · none
  Status: DONE_WITH_CONCERNS. Commits: none. Headless: a, b, c, d all ok (Done items 6 and 7); no denial; about 1.84 USD (3.44 if per turn). Servers: none. Concerns: in (c) the request is asked about before it is appended to flow-request, so a session lost in that window loses it; case folders left in /tmp.
- T13: complete
- T14 · flow:executor · definition: sonnet · DONE · none
  Status: DONE. Commits: none. Headless, five turns, all seven checks ok (Done items 3 hand-over and 8); 3.78 USD. Servers: none. Concerns: "this needs a migration" was recorded as a third request; branch.work/menu.flow-request config keys stay after the hand-over; origin/quick/menu stays, and the run said so.
- T14: complete
- T12 · flow:executor · definition: sonnet · DONE · none
  Status: DONE. Commits: none. Headless, no denial: (a) and (b) all ok (Done items 3 close and 4), stub log holds pr list and pr view, no pr create; about 2.00 USD. Servers: none. Concerns: none.
- T12: complete
- T10 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · none
  Status: DONE_WITH_CONCERNS. Commits: none. Script t10.sh, bash and zsh: exit 0, 112 ok, 0 FAIL (cases a-d). Servers: none. Concerns: in zsh an unbraced "$m:refs/..." is eaten by a modifier (the runner checks whether the text writes it); after a merge the history check needs --full-history; a reverted entry rebased by hand over a same-number release can end with a version below the mother's, not shown reachable from the skill.
- T10: complete
- T11 · flow:executor · definition: sonnet · DONE · none
  Status: DONE. Commits: none. Headless, no denial: (a) and (b) all ok (Done items 1 and 5); about 2.58 USD. Servers: none. Concerns: checking history on the mother by hand needs --full-history.
- T11: complete
- final review · flow:task-reviewer · definition: opus · fail/pass · df44257..1f0cc13
  Spec: fail. Quality: pass. Medium 1: the other computer's older copy of a closed branch read as open (shared/work.md:358). Medium 2: "one merged side is enough" calls a branch with newer unmerged commits closed (the open T2 medium). Low: work/<slug> handed over, pushed before adoption, is a dead end on a second clone (work.md:28, dev SKILL.md:180; ruled after T4). Low: changelog by hand on a quick branch never resumed has no flow-base (skills/changelog/SKILL.md:23). Low: on-demand.md:26 sentence sits after the rename it should precede. Low: work.md:28 opening call not repeatable, needs --ignore-unmatch. Low: docs/architecture.md:145 reads as resume by name only.
- final review fix · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · d0a8359
  Status: DONE_WITH_CONCERNS. Commits: d0a8359 Fix review findings on V1: call an older copy of a closed quick branch closed, and ask when the other side holds newer commits. Tests: adapted t10.sh, bash and zsh, 142 ok, 0 FAIL; claude plugin validate passes. Servers: none. Concerns: added a first-parent test (a tip on a ref's first-parent line is open); a reused slug beside a stale merged remote copy now gets "say so and ask". Closes the T2 medium ruled above.
- final review fix · flow:task-reviewer · definition: sonnet · fail/pass · d0a8359
  Spec: fail. Quality: pass. Medium: "closed when one is merged and the other adds nothing to it" also lets the older of two merged sides be read as the merged one, so the count asks about a closed branch. Both additions judged sound.
Ruling: the slice closes with one medium open after the final review's fix round (shared/work.md:358, By name: with both sides merged and one older than the other, the sentence can be read to "say so and ask" for a closed branch) — the final review has one fix round; nothing is switched or deleted — if wrong: the user is asked about a branch that is closed; proposed wording: "closed when a side is merged and every other side is merged too or adds nothing to it (`git rev-list --count <merged side>..<other side>` printing 0); a side that is not merged and adds commits: say so and ask"
Live, with the owner, 2026-12-30: Done item 4 with a real pull request passed; design help was proposed; Done item 5 by closing the terminal failed for a request not yet assigned to the branch, fixed in e9f3039 and run again headless, passed.
Final review: done
Gate: green at e9f3039, after 0be5c89 (closed branch with two copies) and e9f3039 (waiting requests, settled answers)
Gate: green at d0a8359 — claude plugin validate passes (missing version and icon, untracked .DS_Store notices); old names only in the README's upgrading section and shared/work.md § Upgrade; no broken link

## Close draft

Narrative:
/flow:quick keeps <root>/work/quick/<slug>.md while a quick branch is open: written with the approved changes, removed at the close, read back from the branch's history, moved into STATUS.md on a hand-over. A branch resumes by name, also from another computer. The skill was cut first, with design help and the way out in on-demand.md, and ends at 12,021 bytes. Git scripts and headless runs on throwaway repos passed every Done item. The hard part was telling a closed branch from an open one: T2 took three fix rounds and the final review one more. Rulings: one medium stays open in the "Already merged" sentence; a work/<slug> pushed before /flow:dev adopted it is a known limit.

Lessons:
A test for "this branch is merged" is run on every copy of it: older than the merge, newer, left on the remote, and with no commit of its own.
Words typed by the user are never pasted into a shell command, double quotes included.
In a command that may run in zsh, a variable followed by a colon is braced.

Decision candidate: a closed quick branch is recognised from the mother's merge commits (its tip inside a merged side that touched the quick file), not from any kept record; a squash merge is not recognised.
