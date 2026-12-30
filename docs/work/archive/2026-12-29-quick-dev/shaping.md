---
shaping: true
---

# Quick dev — Shaping

Source: the owner's requests of 2026-12-29 and a project-local draft skill for fast UI revisions. The draft's project rules (component library, lockfile, who the screens are for) belong in that project's `docs/guidelines/`, which Flow already selects by file.

## Requirements (R)

| ID | Requirement | Status |
|----|-------------|--------|
| R0 | Build a small feature, a redesign, a new section or a component, with small queries where needed, without frame, shaping, plans or slices | Core goal |
| R1 | Each request lives on its own branch, cut from the branch the user is on; never a worktree | Must-have |
| R2 | Things that come up together end as atomic commits, made after the user's ok | Must-have |
| R3 | Nothing merges into the mother branch before checking origin and rebasing if it moved | Must-have |
| R4 | While iterating, only the touched tests run; the full suite runs once, on the code that will be merged | Must-have |
| R5 | A strong model with fresh eyes can review the whole change, and its fixes are tested too | Must-have |
| R6 | A project has one changelog writer, and can tell Flow not to write one | Must-have |
| R7 | Frontend work always comes with a proposal to use impeccable, with the command that fits the request, or how to install it | Must-have |
| R8 | A request that outgrows the quick path is handed to `/flow:dev` without losing the work done | Must-have |

## CURRENT: the short path of `/flow:dev`

A one-slice work: definition skipped, but planner, plan review, runner, executor, task review, ledger, two stops, close and archive all stay.

## A: A quick mode inside `/flow:dev`

| Part | Mechanism | Flag |
|------|-----------|:----:|
| A1 | Step 1 routes a small request to a new section of the conductor that skips the slice loop | |
| A2 | The 70 KB conductor is loaded for every small request | |

## B: A separate skill, `/flow:quick`

| Part | Mechanism | Flag |
|------|-----------|:----:|
| **B1** | **Opening.** Reads `.flow.yml` and the matching guidelines; fetches origin; cuts `quick/<slug>` from the current branch and records the mother and the requests in the branch's git config. On an existing `quick/*` branch it resumes from the config and the commits. No folder in `docs/work/` | |
| **B2** | **Loop.** In session, no subagents: edit, targeted check (touched tests; new tests by the project's level; the browser for looks), show, and one atomic commit at each ok, before the next change | |
| **B3** | **Design help.** For frontend work, one line proposes an impeccable command from a request-to-command table; missing, it prints the install commands from `dependencies.md` | |
| **B4** | **Close, before the merge.** Fetch, fast-forward the mother, rebase onto it; propose the review; fix; full Gate; check the mother again (moved: rebase and Gate again); changelog; merge `--no-ff` into the recorded mother on the ok. Push and branch deletion each ask. With `merge: pr`, a pull request instead | |
| **B5** | **Review.** A new read-only agent, `flow:change-reviewer`, top tier (opus, high effort), gets the branch's diff, the requests and the guidelines. Another model on request or through the top-tier preference | |
| **B6** | **Changelog.** `flow:docs` composes the entry and picks the version; a `changelog` territory's adapter only stores it. New value `changelog: none`: no Flow skill proposes or writes entry or version; reports and search stay. Honoured by `flow:docs`, the close, the archive check and `/flow:changelog` | |
| **B7** | **Way out.** On a migration, a new dependency, a sensitive area, or an outcome that "depends", it proposes `/flow:dev`: the branch is renamed to `work/<slug>` and the work's `base:` is the mother | |

### B3: request to command

| The request is about | Command |
|---|---|
| A new section or page | `shape`, then build |
| Spacing, order, hierarchy | `layout` |
| Labels, copy, error messages | `clarify` |
| Too much on screen | `distill` |
| Phone and desktop | `adapt` |
| Fonts and readability | `typeset` |
| Empty states, first use | `onboard` |
| Edge cases, long texts, errors | `harden` |
| Seeing variants in the browser | `live` |
| "It doesn't work, I don't know why" | `critique`, which then points to one of the above |
| Before the close | `polish` |

One command per request; `polish` is offered once, at the close.

## Fit check

| Req | Requirement | Status | CURRENT | A | B |
|-----|-------------|--------|---|---|---|
| R0 | Build a small feature, a redesign, a new section or a component, with small queries where needed, without frame, shaping, plans or slices | Core goal | ❌ | ✅ | ✅ |
| R1 | Each request lives on its own branch, cut from the branch the user is on; never a worktree | Must-have | ✅ | ✅ | ✅ |
| R2 | Things that come up together end as atomic commits, made after the user's ok | Must-have | ❌ | ❌ | ✅ |
| R3 | Nothing merges into the mother branch before checking origin and rebasing if it moved | Must-have | ❌ | ❌ | ✅ |
| R4 | While iterating, only the touched tests run; the full suite runs once, on the code that will be merged | Must-have | ❌ | ❌ | ✅ |
| R5 | A strong model with fresh eyes can review the whole change, and its fixes are tested too | Must-have | ❌ | ❌ | ✅ |
| R6 | A project has one changelog writer, and can tell Flow not to write one | Must-have | ❌ | ❌ | ✅ |
| R7 | Frontend work always comes with a proposal to use impeccable, with the command that fits the request, or how to install it | Must-have | ❌ | ❌ | ✅ |
| R8 | A request that outgrows the quick path is handed to `/flow:dev` without losing the work done | Must-have | ❌ | ❌ | ✅ |

**Notes:**
- A could grow B2 to B7 too; it would still load the whole conductor for each small request.

## Selected shape

B, confirmed by the owner on 2026-12-29, with two choices:

- The review runs **before** the merge, proposed every time and skippable, so the full suite runs on the code that is merged.
- The changelog is proposed only when the mother is the default branch and something changes for the product's users; otherwise the close says it is skipped and why.
