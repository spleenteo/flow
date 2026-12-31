---
opened: 2026-12-31
updated: 2026-12-31
mother: main
---

# shell-safe-blocks

**Requests**
- Fix two old defects: (1) in skills/docs, the repo-layout commit command pastes the path and the message into the shell unprotected; (2) in skills/design-pen/SKILL.md (around line 43) an indented EOF makes the heredoc block do nothing when copied as is.

**Context**
Two defects noted while closing 0.8.0. In `flow:docs` the values also reached the searches and the history commands unquoted, so the rule sits once at the top of the file.

**Done**
- `flow:docs` quotes every value it puts in a command, and commit messages go on standard input
- the command block of `flow:design-pen` starts at the margin, so its `EOF` ends it

**Left**
