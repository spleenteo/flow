# Lessons — cheaper-runner

One rule per line, the digest every later subagent reads.

- Before reporting a Verified check as passed, read the whole line it checks (`sed -n <n>p`), never a truncated grep; if it can't be read, report DONE_WITH_CONCERNS.
- Read the full output of `claude plugin validate .` and compare its warnings with the gate's expected list; untracked local files (.DS_Store) can add warnings that are not the slice's.
- A fix instruction for a per-task round carries only the high and medium findings (plus lows on the same lines), never the reviewer's report verbatim.
- An executor that skips the packet or the whole-line read-through reports DONE_WITH_CONCERNS; the runner never reconstructs a missing report as DONE.
