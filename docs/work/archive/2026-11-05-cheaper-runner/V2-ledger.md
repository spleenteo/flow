# Ledger — V2
env: CLAUDE_CODE_SUBAGENT_MODEL_FORCE and CLAUDE_CODE_SUBAGENT_MODEL unset
- T1 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · cd6ec9c c702aa0
  Status DONE; tests none (level none); greps and validate passed; Servers: none. Concerns: did not read executor.md or the whole-line sed read-through.
- T2 · flow:executor · definition: sonnet · DONE · 40f4a5b
  Report returned only "pending"; diff checked by the runner, lines 213 and 215 match the plan. Servers: none.
- T3 · flow:executor · definition: sonnet · DONE_WITH_CONCERNS · e021482
  Verified greps and validate passed; Servers: none. Concerns: skipped packet, executor.md and plan (task text self-contained).
- T4 · flow:executor · definition: sonnet · DONE · b856e1b
  Verified rg and validate passed; Servers: none.
- T5 · flow:executor · definition: sonnet · DONE · 5379c75
  Verified rg counts passed; bash blocks not diffed mechanically. Servers: none.
Ruling: T2–T5 dispatched with the packet by file path, not pasted — the packet is large and the file is the same text; cost if wrong: an executor skips it (T1, T3 did) — the tasks were exact replacements, reviews check them.
Ruling: user's word at the resume replaces the ruling above — every dispatch from the resume on (reviews, fix rounds, final review) carries the packet's full text pasted at the top, not its path — the user asked for it — cost if wrong: none beyond tokens. The original executor reports were lost with the first session: the resumed reviews got the ledger's trimmed copy.
- T1: review (top tier, round 1) · spec pass · quality pass
  low: skills/dev/SKILL.md:343-346,358 — executor evidence incomplete (skipped the whole-line sed read-through); code matches the task text; logged, no fix.
- T1: complete
- T2: review (top tier, round 1) · spec pass · quality pass
  low (cannot verify): executor report was only "pending", fields missing; the diff matches the plan; logged, no fix.
- T2: complete
- T3: review (mid tier, round 1) · spec pass · quality pass
  low: process — executor skipped packet, executor.md and plan; no harm in the diff; logged, no fix.
- T3: complete
- T4: review (mid tier, round 1) · spec pass · quality pass · no findings
- T4: complete
- T5: review (mid tier, round 1) · spec pass · quality pass · no findings
- T5: complete
- Final review (top tier, one round) · spec pass · quality pass · no high or medium
  low: skills/dev/SKILL.md:344 — per-task fix instruction not said to carry only high and medium findings (executor.md:13 hands "the review findings"); logged, no fix round, goes to the close for the conductor.
  low (process): executors' evidence incomplete in T1, T2, T3; already logged.
pending: second throwaway-repo run, procedure in V2-check.md
Final review: done
Gate: green — claude plugin validate passes (warnings: icon, version, marketplace manifest, .DS_Store files untracked), old-names rg only in README Upgrade section, link check clean; Done rg lines print as expected.
## Close draft
Narrative: V2 closed the low-findings hole and the ledger timing: Findings now starts a fix round only from high or medium, lows are logged, a doubted low is written as `low kept as low` and ranked again by the final review or surfaced at the second stop; Review puts a task's first ledger write before its review; the ledger alias comes from the agent file's `model:` line; the task reviewer defines medium. Execution was interrupted once (session closed); the five tasks were already committed, so the resume redid their reviews (all pass) and the final review (no high or medium). Original executor reports were lost, so reviews saw the ledger's trimmed copies. The packet went by file path in the first run (executors T1, T3 skipped it) and pasted in full from the resume on, on the user's word.
Lessons:
- A fix instruction for a per-task round carries only the high and medium findings (plus lows on the same lines), never the reviewer's report verbatim.
- An executor that skips the packet or the whole-line read-through reports DONE_WITH_CONCERNS; the runner never reconstructs a missing report as DONE.
Decision candidate: none
