# Ledger — V1
env: CLAUDE_CODE_SUBAGENT_MODEL_FORCE and CLAUDE_CODE_SUBAGENT_MODEL unset

Ruling: packet passed to every subagent as a file to read first, not pasted — the dispatch text would otherwise repeat 13 KB per call — cost if wrong: a subagent skips the read (each prompt says to read it whole first)

- T2 · flow:executor · definition: sonnet · DONE · a5c083c
  Status DONE; a5c083c Add the change-reviewer agent; tests: none (level none); validate passed with expected warnings, frontmatter diff empty, 37 lines; Servers: none; concerns: none.
- T1 · flow:executor · definition: sonnet · DONE · f591525
  Status DONE; f591525 Add impeccable as an optional dependency; tests: none (level none); bash -n ok, stub install.sh shows missing impeccable (optional) and exits 0, no "both flows"; Servers: none; concerns: new sentence is a separate paragraph at the end of dependencies.md.
- T3 · flow:executor · definition: sonnet · DONE · 2d42b31
  Status DONE; 2d42b31 Teach the shared references the quick path; tests: none (level none); rg shows each place, link check clean, diff touches only step 4 in § Closing a work; Servers: none; concerns: no numeric citations of step 4 existed; adopted rule is item 2 of step 4 (see report); slug-check row added beside Step 1's; § Upgrade lists /flow:quick first.
  - review T1 · flow:task-reviewer · definition: sonnet: spec pass, quality pass; one low (none needed): kickoff-doc row says "/flow:project only", stays checked.
- T1: complete
  - review T2 · flow:task-reviewer · definition: sonnet: spec pass, quality pass; no findings.
- T2: complete
Ruling: T3 changes § Closing a work step 3 and § Archive (repo, on a territory) beyond the plan's Verified line — the reviewer found step 4 could not read adopted: after the folder moved, which defeats the owner's decision of 2026-12-29 — cost if wrong: extra edits in two sections of shared/work.md
  - review T3 r1 · flow:task-reviewer · opus (passed) · spec fail, quality fail: medium (heading placed before the project paragraph; adopted: read after the folder moved; quick rows not at end of By moment); lows 4-7 left (readers sentence in the configuration paragraph, Agents row order, repeated op: none sentence, Upgrade pointer)
  - fix r1 · flow:executor (same) · definition: sonnet · DONE · 0cb3ab2 Fix review findings on T3: heading place, adopted read before archive, territory rows
  - review T3 r2 · flow:task-reviewer · opus (passed) · spec fail: medium (standalone territory archive removed the folder before adopted:/base: were read); lows: scope beyond Verified (ruled above), plain report wording
  - fix r2 · flow:executor (same) · definition: sonnet · DONE · 3f79d99 Fix review findings on T3: read adopted before the territory archive removes the folder
  - review T3 r3 · flow:task-reviewer · opus (passed) · spec pass, quality pass; lows kept: step-number ambiguity at work.md:247, step 3 heading name at :356, plain-repo archive report does not carry adopted:/base: (older gap)
- T3: complete
- T5 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 15935bd, 3da354d
  Status DONE_WITH_CONCERNS; 15935bd Teach /flow:dev to adopt a branch from /flow:quick; 3da354d Name flow-base in Step 1 of /flow:dev; tests: none (level none); numstat 13 added 2 removed; rg finds On start, Step 1, Step 2, short path, lifecycle (Dependencies matches flow:quick only); Servers: none; concerns: two commits (first sed failed on BSD sed); impeccable written with `impeccable:impeccable` in brackets-free form; two Step 1 lines edited in place.
- T4 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · a03269a
  Status DONE_WITH_CONCERNS; a03269a Add the /flow:quick skill (100 lines, 9689 bytes); tests: none (level none); validate passes and lists flow:quick; section-1 awk/rg commands print their parts; git walk in scratchpad quick-git passes (two request lines, flow-base staging, fast-forward and rebase, local-only rebase, diverged ff exit 1, merge two parents, origin unchanged, rename keeps config); Servers: none; concerns: nested-session listing check not run; scratch walk folder not removed (hook bans rm).
Ruling: T5 keeps two commits (15935bd, 3da354d) — history is not rewritten mid-run and the second only completes the first — cost if wrong: one extra commit in the log
  - review T5 r1 · flow:task-reviewer · opus · spec fail, quality pass: medium (question 1 read only the last request: needs --get-all; On start lacked the third adoption condition), process medium (two commits, ruled); low: Step 1 question 2 edited in place (kept)
  - fix r1 · flow:executor (same) · definition: sonnet · DONE · d7843b3 Fix review findings on T5: all requests, anchored folder condition
  - review T5 r2 · flow:task-reviewer · opus · spec pass, quality pass; low kept: last sentence of the On start paragraph says "without flow-base" though three conditions now apply (wording only)
- T5: complete
  - review T4 r1 · flow:task-reviewer · opus · spec fail, quality pass: medium (default root written docs/work, should be docs; requests read with --get, should be --get-all); lows: fetch exit code 1 also when only ahead (wording, kept), archived.md path (fixed alongside), Files field missing from report
  - fix r1 · flow:executor (same) · definition: sonnet · DONE · 07e3628 Fix review findings on T4: default root, read all requests
  - review T4 r2 · flow:task-reviewer · opus · spec pass, quality pass; lows kept: "under docs/" hardcoded at skill line 35, "--get-all" without the key at line 90
- T4: complete
- T6 · flow:executor · definition: sonnet · DONE · 87327c1
  Status DONE; 87327c1 Document /flow:quick in the README and the architecture; tests: none (level none); rg counts README 8, architecture 9; link check and old-names check clean; validate not run; Servers: none; concerns: architecture says /flow:quick reads only the impeccable row (executor's reading of the skill).
  - fix r1 · flow:executor (same) · definition: sonnet · DONE · b728910 Fix review findings on T6: /flow:dev only reports impeccable (review T6 r1 · opus-less: spec fail medium on impeccable wording)
  - review T6 r2 · flow:task-reviewer · definition: sonnet · spec pass, quality pass; no findings
- T6: complete
- final review · flow:task-reviewer · opus · spec fail, quality pass: medium (quick's release check lacked the installed-version path; architecture did not say /flow:project skips rows); lows (kept, for lessons or a later slice): requests stored in git's own branch.<name>.description key breaks `git branch --edit-description`; /flow:quick on a renamed work/* and /flow:dev on a quick/* misread each other's branch; an adopted branch is not found from another branch; a stash at the way out is never named; the readers sentence in shared/work.md omits the Upgrade row; small wording leftovers (step-number ambiguity, "under docs/", "--get-all" without its key, exit 1 wording, "Any other branch", repeated op: none sentence, Agents row order)
- fix · flow:executor · definition: sonnet · DONE · b866f79 Fix review findings on V1: release check version path, architecture rows
- review of fix · flow:task-reviewer · opus · pass, no findings
T4, T5, T3 reopened after the live run (the conductor, in session)
- Live run 1 (two changes, resume): passed. Live run 2 (origin moved, rebase, review, Gate on the merged tip, merge into staging, nothing pushed): passed.
- Live run 3, first try: failed. The mother had moved locally; the close ran as one call under `set -e`, which the shell tool ignores, and went on to the merge. A conflict stopped it.
- fix · flow:executor · definition: sonnet · DONE · 8127a4d 6c4995a 36c5872 3c30aad
- review · flow:task-reviewer · opus · Spec pass, Quality fail: high, the guard tested HEAD instead of the quick branch; medium, a commit after the Gate, no way out offline, /flow:dev on a merged quick branch; 9 low
- fix · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · 47654c2 30f4001 dd61e9d; guard tried in five cases, all as expected
- review · flow:task-reviewer · opus · Spec pass, Quality fail: medium, the Gate on a dirty tree, no permission left to start a server; 4 low
- Ruling: third round applied by the conductor, in session — five one-sentence fixes worded by the reviewer, no fresh executor and no further review — cost if wrong: a wording slip, caught by the live runs that follow.

- Live run 3, second try: passed. Local move: rebase before the Gate, conflict resolved with the user, Gate on the tip to merge. Origin moved after the Gate: the guard stopped the merge with no switch, and named the next moves.
- Found in it: the review was not proposed. Ruling: fixed by the conductor, in session — one sentence in § Close step 3 — cost if wrong: live run 4 shows it.

- fix · the conductor, in session · DONE · 5bdf871 (the review is asked every time), 735dba9 (the way out before a branch is cut)
- Live run 4: passed. A request that needs a migration proposed /flow:dev, before a branch was cut and after; on a cut branch with one commit, it was renamed work/call-to-order-line, /flow:dev adopted it with both requests, STATUS.md holds base: staging and adopted: quick/call-to-order-line, flow-base unset. Not tried live: the merge back into staging at that work's close (the rule was only read).
- Found in it: impeccable proposed without checking that it was installed, and no rule for a request separate from what the branch holds. fix · the conductor, in session · DONE · 5492f46. Ruling: no further review of 5bdf871, 735dba9 and 5492f46 — a few sentences each — cost if wrong: a wording slip.
- Live run 5, headless, on a clone with impeccable disabled: passed. `layout` proposed as not installed, install commands printed, the run went on.

Every pending Done item was run with the user in live runs 1 to 5.
Final review: done
Gate: green, run again whole on 5492f46 after the live-run fixes (validate passed with warnings: version, icon, marketplace manifest, and two untracked .DS_Store files; old names only in README § Upgrading and shared/work.md § Upgrade; link check clean); listing check run by the runner: flow:quick and flow:change-reviewer listed

## Close draft
Narrative: V1 added /flow:quick (100-line skill, state only in the branch's git config), the read-only flow:change-reviewer, the optional impeccable dependency, /flow:dev's adoption of a branch renamed from quick/*, and the README and architecture text. Reviews moved the adopted work's merge target into step 3 of § Closing a work (adopted: and base: read before the archive moves the folder, also on the territory archive's re-run), made every reader of the requests use `git config --get-all`, fixed the default root to docs, and kept /flow:dev as a reporter only of impeccable. The packet went to subagents as a file to read, not pasted.
Lessons:
- `set -e` does not stop a script in the shell tool: chain dependent commands with `&&`, or make separate calls.
- A guard before a merge tests the branch it merges and the sha the Gate passed on, never HEAD.
- Check that an optional tool is in the session before proposing it, not after the user says yes.
- A step the user may skip is asked every time; "proposed" alone gets skipped in silence.
- Try a conductor skill live, with the ground moving under it: five runs found what four rounds of reading had not.
- A key written with `git config --add` has several values: read it with `--get-all`, and write that read in every place that uses it.
- A reader of a work's STATUS.md fields that the archive removes must read them before the archive moves the folder, on every path that can run the archive alone.
- When a skill cites a rule's conditions, copy all of them (the adoption check had three, the first draft listed two).
- A skill that shares a reference section with another must give the path the section says "the skill gives" (the installed version's path).
Decision candidate: A work adopted from a quick branch merges into its mother instead of the default branch (owner's decision of 2026-12-29), recorded as the `adopted:` item in § Closing a work step 4.
