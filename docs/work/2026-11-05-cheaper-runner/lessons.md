# Lessons — cheaper-runner

One rule per line, the digest every later subagent reads.

- Before reporting a Verified check as passed, read the whole line it checks (`sed -n <n>p`), never a truncated grep; if it can't be read, report DONE_WITH_CONCERNS.
- Read the full output of `claude plugin validate .` and compare its warnings with the gate's expected list; untracked local files (.DS_Store) can add warnings that are not the slice's.
