# Continue works — Lessons

- A test for "this branch is merged" is run on every copy of it: older than the merge, newer, left on the remote, and with no commit of its own.
- Words typed by the user are never pasted into a shell command, double quotes included.
- In a command that may run in zsh, a variable followed by a colon is braced.
- What the user says is recorded before Flow asks a question about it: a session can stop at any question.
- An interruption is tested at a question Flow asks, not only between two steps.
- A search in a branch's history excludes both sides of its mother, local and remote.
- A path that jumps into a later step lists again what the earlier steps would have read.
- A new way into a closing step is tried with each value of the settings that step reads, `merge: pr` with a request already open included.
- A value read from git, a branch name included, is checked for its characters before it is pasted into a shell command.
- An action that must match what the user was shown takes the shown list as its input: recomputed at action time, it can differ.
- A block meant to be chained after writes is run with a failing write: one that opens with its own `read` breaks the chain.
- A figure read from git for a message is read after the last commit the message reports.
- A sentence that tells the user how to undo a state is followed once, through every branch of the next start.
- A search that must see a folder git ignores says so to `rg`, and runs from the folder its globs are written against.
- When silence counts as an answer, the next message says what it decided.
