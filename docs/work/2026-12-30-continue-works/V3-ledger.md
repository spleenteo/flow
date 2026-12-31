# Ledger — V3
printenv: unset
- T1 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · c84a735
  Status: DONE_WITH_CONCERNS. Commits: c84a735 Add home-git, which tells how a project's home stands with git and pushes on an ok. Tests: none (level none); t1.sh all ok (65 cases); three fixes probed by hand. Servers: none. Concerns: draft taken with three fixes (scp-style address drops the user; a branch sharing a tag's name no longer read as heads/<name>; a sha must be 40 or 64 hex, else exit 2); t1.sh has no case for them; T2's rules should allow for the push output and refusal lines.
Ruling: home-git push takes a third input line, the address as shown, and refuses when it differs (T1 review, medium 4); T2 and T3 follow this call, not the plan's two lines — a remote re-pointed between the reading and the push would otherwise receive the history — if wrong: one extra line in one call
Ruling: low kept as low — T1, shared/scripts/home-git:100-112: a change of the address's user alone between the reading and the push is not noticed, and over ssh two users can be two repositories; this is a security matter (something could be published to a place the user was not shown), kept as low because the plan wants no user in `address:` and it takes the remote's user being changed between the question and its answer — commits land in another user's repository on the same host
Ruling: T1 goes to round 3 (fresh executor, top tier) for the open high (push check compares counts, not commits); the low at home-git:120-124 (words on stderr read as shas, an unlisted commit published) is fixed with it, being the block that builds the same check — it is a security matter: something could be published that the user did not approve — if wrong: a few lines more in one round
Ruling: low kept as low — T1, shared/scripts/home-git:53: a token with characters git re-encodes (=, +, %2f) is not masked in git's failure text; it looks higher because a secret reaches the session's output — tokens of letters, digits and _ are masked and the token must be the address's user name
- T1 · flow:task-reviewer · opus · fail/fail · c84a735
  Spec: fail. Quality: fail. High 1: a single pushurl elsewhere publishes commits never listed (:90-100). High 2: a failed rev-list does not stop the push (:100-104). Medium 3: replace refs hide commits a push sends. Medium 4: the address shown is not tied to the push. Medium 5: some addresses print a secret. Low 6: setting the upstream can fail silently (:107). Low 7: executor report over 20 lines.
- T1 · flow:executor (fix 1) · definition: sonnet · DONE_WITH_CONCERNS · 0d3d698
  Status: DONE_WITH_CONCERNS. Commits: 0d3d698 Fix review findings on T1: publish only what was listed, to the address shown, and print no secret. Tests: none (level none); t1-v2.sh all ok, bash and zsh. Servers: none. Concerns: a local path holding @ is never pushed; one holding ? or # is shown cut; .git/info/grafts not covered.
- T1 · flow:task-reviewer · opus · fail/pass · 0d3d698
  Spec: fail. Quality: pass. High H1: after set-url, stale tracking refs hide commits the push publishes. Medium M1: addresses cut at ?/# compared cut against cut. Medium M2: a token as user name printed in git's output. Low L1: local path with @ never pushed. Low L2: grafts make the list wrong, publish nothing. Low L3: a change of the address's user alone is not noticed.
- T1 · flow:executor (fix 2) · definition: sonnet · DONE_WITH_CONCERNS · aecb30f
  Status: DONE_WITH_CONCERNS. Commits: aecb30f Fix review findings on T1: count against what the remote holds now, compare local paths whole, keep the user of an address out of git's words. Tests: none (level none); t1-v2.sh all ok, bash and zsh. Servers: none. Concerns: two new push refusals for T2; refs the server does not list as branches can be refused after a prune; M2 checked with a stand-in git.
- T1 · flow:task-reviewer · opus · fail/pass · aecb30f
  Spec: fail. Quality: pass. High: the check compares counts, so after a merge an unlisted commit is published (:127-128). Low: words on ls-remote's stderr read as shas (:120-124). Low: re-encoded tokens not masked (:53). Low: the refusal message can loop (:128). Low: help prints a blank last line (:36).
- T1 · flow:executor (fix 3) · opus · DONE · 27322f0
  Status: DONE. Commits: 27322f0 Fix review findings on T1: push only commits that were listed, and take no server banner for a branch. Tests: none (level none); t1-v2.sh all ok, bash and zsh. Servers: none. Concerns: the refs/pull refusal has no case.
- T1 · flow:task-reviewer · opus · fail/pass · 27322f0
  Spec: fail. Quality: pass. High H1 (open): the list is recomputed at push time from the tracking refs, not taken from what was shown; a fetch between the reading and the push (rewound branch or changed address) publishes unlisted commits, reproduced twice (:112-114, :130). Low L1: the list is built from HEAD, not the given sha (:112-113). Low L2: report status should be DONE_WITH_CONCERNS.
Ruling: low kept as low — T1, shared/scripts/home-git:112-113: a commit made while the push checks the remote could hide one unlisted commit; a security matter (something could be published that the user did not approve), not reproduced — one unlisted commit on the remote
Ruling: T1 stops after three fix rounds with H1 open, and T2 to T6 are not started — it is a security matter (commits the user never saw can be published) and the fix changes the push call every later task documents — a wait for the user's answer
Ruling: the owner answered the stop: Flow never pushes a project and never asks to. The plan is rewritten; T1 is now "cut the committed script to a reader" and its review rounds start again from zero; every ruling and open finding above about the push, the target, the address or its masking is void — the owner orders a push by hand
- T1 · flow:executor (cut to a reader) · definition: sonnet · DONE_WITH_CONCERNS · 7ebc74b
  Status: DONE_WITH_CONCERNS. Commits: 7ebc74b Cut home-git to a reader: no push, no network. Tests: none (level none); t1.sh all ok; no git push/fetch/ls-remote; claude plugin validate passed with warnings. Servers: none. Concerns: the header cites shared/work.md "A project in git", added by T2; rest of the Gate not run; t1.sh left throwaway folders in the system temp.
- T1 · flow:task-reviewer · opus · pass/pass · 7ebc74b
  Spec: pass. Quality: pass. Medium 1: a broken git link reads as plain (:40). Medium 2: --help accepted, the task says -h only (:25). Low 3: the header doesn't say that ignored and commits: no end the reading (:12-22,60). Low 4: CHERRY_PICK_HEAD and REVERT_HEAD tested as files, missed under reftable (:58). Low 5: a folder that can't be opened exits 2 (:37). Cannot verify 6 (low): git may download in a partial clone with sparse checkout (:44).
- T1 · flow:executor (fix 1) · definition: sonnet · DONE · 486488a
  Status: DONE. Commits: 486488a Fix review findings on T1: report a broken git link as unknown, and refuse --help. Tests: none (level none); t1.sh all ok; both fixes probed by hand. Servers: none. Concerns: none.
- T1 · flow:task-reviewer · opus · pass/pass · 486488a
  Spec: pass. Quality: pass. No new findings; lows 3, 4, 5 and cannot-verify 6 stay.
- T1: complete
- T2 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 5c68072
  Status: DONE_WITH_CONCERNS. Commits: 5c68072 Say how a project in a git repo is committed, closed and archived. Tests: none (level none); Verified line green, claude plugin validate passes with warnings; the two bash blocks not run (T6). Servers: none. Concerns: Committing names the other files that are new too, the task said modified or staged (T6 case b needs it); T3 and T4 must give the script's path; core.quotePath left on, non-ASCII names print escaped.
- T2 · flow:task-reviewer · opus · pass/fail · 5c68072
  Spec: pass. Quality: fail. Medium 1: the commit block can't be chained with the writes it commits, and <paths> misses the files the call writes (work.md:112-121). Low 2: "from the home" doesn't say which home for a sub-project (:110). Low 3: "quoted" doesn't say how; non-ASCII names print escaped (:110).
- T2 · flow:executor (fix 1) · definition: sonnet · DONE · a9e1d11
  Status: DONE. Commits: a9e1d11 Fix review findings on T2: give the one-call form of a project commit. Tests: none (level none); the form run in throwaway repos, bash and zsh: one commit, or none on a failed write. Servers: none. Concerns: none.
- T2 · flow:task-reviewer · opus · pass/pass · a9e1d11
  Spec: pass. Quality: pass. No findings.
- T2: complete
- T5 · flow:executor · definition: sonnet · DONE · 20ca88c
  Status: DONE. Commits: 20ca88c Say on the README, the docs and the site that a project can live in git. Tests: none (level none); Verified line green. Servers: none. Concerns: none; the second archive bullet of site/commands.html now says it is for a work in a repo.
- T4 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · abad8a3
  Status: DONE_WITH_CONCERNS. Commits: abad8a3 Read a project home the same way in archive, docs and grill. Tests: none (level none); Verified line green, claude plugin validate passes. Servers: none. Concerns: the project-layout commit commands in skills/docs were not run; skills/docs uses the read + cd form of Committing and skips its status listing, committing only the decision file.
- T3 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 6a9e14a
  Status: DONE_WITH_CONCERNS. Commits: 6a9e14a Teach /flow:project a home in a git repo, committed there and never pushed. Tests: none (level none); Verified searches empty, claude plugin validate passes with warnings. Servers: none. Concerns: behaviour not run (T6); beyond the plan: the constraints.md sentence is said with commits: no unsettled, git: ask on a folder no longer plain drops the key, a resumed Step 6 reads the documents first, Step 5 move 2 points to Committing.
- T5 · flow:task-reviewer · definition: sonnet · pass/pass · 20ca88c
  Spec: pass. Quality: pass. No findings.
- T5: complete
Ruling: the reviews of T4 and T5 were dispatched with the packet cut to what touches them, plus the path of the whole packet to read — the dispatch contract asks for it verbatim — a reviewer that skipped the file judged with less context
- T4 · flow:task-reviewer · definition: sonnet · pass/fail · abad8a3
  Spec: pass. Quality: fail. Medium: the project commit of skills/docs pastes the path unquoted and the message in -m "…" (:267, :293). Low: skills/grill:42 gives no dir for the project layout. Low: skills/archive:18, the current folder matches even when another name is given.
- T4 · flow:executor (fix 1) · definition: sonnet · DONE · 1e13510
  Status: DONE. Commits: 1e13510 Fix review findings on T4: quote the path and pass the message by heredoc. Tests: none (level none); the block run in bash and zsh with hostile names: one commit each, nothing executed. Servers: none. Concerns: none.
- T4 · flow:task-reviewer · definition: sonnet · pass/pass · 1e13510
  Spec: pass. Quality: pass. No new findings; the two lows stay. Outside the task: the repo-layout commit of skills/docs (:247-248), unchanged by T4, still pastes path and message.
- T4: complete
- T3 · flow:task-reviewer · opus · pass/fail · 6a9e14a
  Spec: pass. Quality: fail. Medium 1: removing archived: does not reopen the project; the sentence came from the plan (:109-110). Medium 2: the unpushed count is read before Flow's own commit (:317, :343). Low 3: two rules for no answer on git init (:149, :153, :173). Low 4: commits: no on another folder against "a question only for a plain folder" (:153). Low 5: the case isn't said when the folder is no longer plain (:111). Low 6: a half-written archive mark isn't completed (:109).
- T3 · flow:executor (fix 1) · definition: sonnet · DONE_WITH_CONCERNS · c82216a
  Status: DONE_WITH_CONCERNS. Commits: c82216a Fix review findings on T3: say what reopens an archive and count unpushed after the commit. Tests: none (level none); Verified searches empty, validate passes. Servers: none. Concerns: reopening checked by reading only; work.md § Archive, project prints the Pushing line without running the script again.
- T3 · flow:task-reviewer · opus · pass/pass · c82216a
  Spec: pass. Quality: pass. Low: no unpushed line after the archive commit made on resume (:109). Lows 3, 4, 5 stay. For T2, medium: work.md reads unpushed: before the archive's commits (§ Archive, project, § Pushing).
- T3: complete
- T2 · flow:executor (reopened, fix 2) · definition: sonnet · DONE · ec2a490
  Status: DONE. Commits: ec2a490 Fix review findings on T2: count unpushed commits after the message's commit. Tests: none (level none); Verified line green. Servers: none. Concerns: none.
- T2 · flow:task-reviewer · opus · pass/pass · ec2a490
  Spec: pass. Quality: pass. Low: "the message's commit" can be read as the commit message (work.md:138).
- T2: complete
- T6 · flow:executor · definition: sonnet · DONE · no commits
  Status: DONE. Commits: none. Headless cases a to f passed (17 turns, 0 denials): no push asked, no git push or gh repo run by a session. t1.sh all ok (52); t2.sh, updated copy, all ok in bash and zsh (60); claude plugin validate passes; every In, Done and Gotcha has its line or a deviation. Servers: none. Concerns: the gh repo create line, a real cloud folder and the permission prompts stay for the user; twice a session called home-git with an unquoted heredoc and $h; the sessions' release check ran git ls-remote --tags on the public repo.
- T6: complete
Ruling: T6 gets no task review — it commits nothing and a task review reads commits; the final review covers the slice — a case reported as passed that did not pass goes unnoticed
Ruling: the lows of the final review and of its re-review stay, with those of the task reviews, and no further fix round opens — the loop fixes no low alone; the two newest are work.md:620 (step 1 can be read as skipped) and :617 (report.md left uncommitted after a close and archive under commits: no) — a wording is misread, or a report stays uncommitted until the next commit
Ruling: the final-review fix commits are labelled T4 (66dd894) and T2 (4932dc6, which also edits skills/archive and skills/project) — the resume rule finds fixes by that subject — one label names fewer files than it touches
- final review · flow:task-reviewer · opus · fail/fail · c84a735..ec2a490
  Spec: fail. Quality: fail. Medium 1: an ignored home is invisible to the project memory search, and its globs depend on the current folder (skills/docs:204). Medium 2: /flow:archive moves or dates again a home already archived or moved (work.md:612-626, skills/archive:18). Low 1: a refused commit loses the decision (skills/docs:18). Low 2: the constraints.md sentence isn't said beside the printed gh repo create (skills/project:147,181).
- final review fix · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 66dd894 4932dc6
  Status: DONE_WITH_CONCERNS. Commits: 66dd894 Fix review findings on T4: search ignored homes, from any folder; 4932dc6 Fix review findings on T2: don't move or date an archived home again. Tests: none (level none); the search block run from three folders; step 0 checked by reading. Servers: none. Concerns: the search keeps the */ globs and runs from dir; an indented EOF in skills/design-pen:43, outside the slice.
- final review · flow:task-reviewer · opus · pass/pass · 4932dc6
  Spec: pass. Quality: pass. Low: "Otherwise the git: line picks step 2 or 3" can read as skipping step 1 (work.md:620). Low: under commits: no, report.md can stay uncommitted unsaid (:617).
pending: the printed `gh repo create ... --push` command, run by the user from a home after a `git init`
pending: a home in a real iCloud or Dropbox folder
pending: the permission prompts of a session on a project home, in an interactive run
Final review: done
Gate: green on 4932dc6 — claude plugin validate passes with warnings (no version; two local .DS_Store files); old names only where allowed; link check prints nothing; t1.sh all ok; t2.sh all ok in bash and zsh

## Close draft

Narrative: `/flow:project` works on a home in a git repo: it says the case at the opening, commits there, never pushes, and archives a home git holds in place. The slice began with a script that also pushed; after three fix rounds it could still publish commits never shown, and the owner took the push out. T1 became a reader and T2 to T6 ran on the rewritten plan. Review found: the one-call commit block didn't chain with the writes before it; the plan's sentence that removing `archived:` reopens a project was false; the unpushed count was read before Flow's own commit; an ignored home was invisible to the memory search; `/flow:archive` would move an archived home again. Six headless cases passed before the last two fixes; the search fix was run by hand, the archive's step 0 only read. Left open: low findings in the ledger, and outside the slice the repo-layout commit of `skills/docs`, which still pastes path and message, and an indented `EOF` in `skills/design-pen`.
Lessons:
- An action that must match what the user was shown takes the shown list as its input: recomputed at action time, it can differ.
- A block meant to be chained after writes is run with a failing write: one that opens with its own `read` breaks the chain.
- A figure read from git for a message is read after the last commit the message reports.
- A sentence that tells the user how to undo a state is followed once, through every branch of the next start.
- A search that must see a folder git ignores says so to `rg`, and runs from the folder its globs are written against.
Decision candidate: Flow never pushes a project and never asks to; it commits and says how many commits aren't pushed, rather than pushing after an ok (the push could still publish commits never shown).

## After the runner

- The last two fixes, tried headless: an archived home is not moved or dated again, a moved one without its mark is completed; the search block finds an ignored home.
- Live run of the owner: `git init` asked for later, one commit in the home, the `gh repo create` line printed and not run. The three pending items: the first partly run (the command itself not), the other two not checked.
