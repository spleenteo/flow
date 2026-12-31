# Changelog

What shipped, by version, newest first. Each entry names the work it came from; the version lives in `.version`.

## v0.8.2 — 2026-12-31 — Paths and keywords stay plain text in flow:docs

`flow:docs` put paths, branches and keywords into its shell commands without protecting them, so the shell could split a value or run what it held. A command block of `flow:design-pen` also did not work when copied as it was.

- **Quoting**: `flow:docs` now quotes every value it puts in a command, so a folder or keyword holding a command substitution is no longer run.
- **Commit messages**: the messages of its commits go on standard input, not on the command line.
- **Pencil commands**: the heredoc block for the command-line tool in `flow:design-pen` now ends where it should.
- **Work**: `shell-safe-blocks`

---

## v0.8.1 — 2026-12-31 — Site and docs catch up with 0.8

The site and the documentation had not caught up with what 0.8 added. They now describe how to find and resume open work, and how a project behaves in a git repo.

- **Resuming work**: the README, the site and its commands page say how `/flow:continue` and resume by name work, also for a branch pushed from another computer.
- **Projects in git**: the README says what `/flow:project` commits, that it never pushes, and where a finished project goes.
- **Updating**: the site gives the two commands that update an installed Flow.
- **Quick branches**: the README's file tree, the site's file tree and the architecture page show the file kept while a quick branch is open.
- **Work**: `site-and-docs-0-8`

---

## v0.8.0 — 2026-12-31 — Pick up open work from anywhere, and keep a project in git

Open work no longer depends on remembering which command started it, or on the computer it started on. A project that isn't software can now live in a git repo of documents, where Flow commits its changes and leaves the push to you.

- **Continue**: `/flow:continue` lists the open works, quick changes and projects and hands the one you pick to its command.
- **Resume by name**: `/flow:dev <name>` and `/flow:quick <name>` take up an open branch by its name, including one that exists only on the remote.
- **Quick branches**: `/flow:quick` keeps a small file with the requests and what is left while the branch is open, and removes it at the close.
- **Projects in git**: `/flow:project` says at the opening whether the folder is under git, commits there and never pushes. A project home that git holds is archived in place.
- **Work**: `continue-works`
- **Decision**: [quick branch keeps a file only while open](decisions-log/2026-12-30-quick-branch-keeps-a-file-only-while-open.md)
- **Decision**: [closed quick branch is told by its merge](decisions-log/2026-12-30-closed-quick-branch-is-told-by-its-merge.md)
- **Decision**: [one script tells what is open](decisions-log/2026-12-30-one-script-tells-what-is-open.md)
- **Decision**: [Flow never pushes a project](decisions-log/2026-12-31-flow-never-pushes-a-project.md)

---

## v0.7.1 — 2026-12-30 — /flow:dev reads the guidelines' frontmatter again

`/flow:dev` could not read the frontmatter of the files in `docs/guidelines/`: Claude Code replaces `$0` in a skill's text with the words typed after the command, so the command that lists them printed nothing. It is now written without argument placeholders.

- **Guideline selection**: the files in the guidelines folder can be chosen for a slice again, whatever follows `/flow:dev`.
- **Log example**: the cost in the example `STATUS.md` log line is written as `2.10 USD`, so it is not replaced either.
- **Work**: `fix-dev-guidelines-selection`

---

## v0.7.0 — 2026-12-30 — Flow gets a quick path for small changes

A small change with a clear outcome no longer needs a whole work: `/flow:quick` takes it from the request to the merge. The changelog can now also be turned off for a project.

- **Quick path**: `/flow:quick` cuts one branch per request, commits each change once you approve it, proposes a review, runs the Gate and merges into the branch you started from.
- **Back to the full flow**: a migration, a new dependency, a sensitive area or an outcome that depends on open choices makes it propose `/flow:dev`, which adopts the branch.
- **Review and design help**: a new read-only agent reviews the branch before the merge, and impeccable, an optional dependency, is proposed for frontend requests.
- **Changelog from a quick branch**: a change that reaches the default branch and matters to users can be recorded at the close, and `/flow:changelog` writes one entry for a branch that gathered several.
- **No changelog**: `changelog: none` in `.flow.yml` turns off the entry and the version.
- **Site**: the site shows the quick path and has a new page for the commands.
- **Work**: `quick-dev`
- **Decision**: [An adopted quick work merges into its mother branch](decisions-log/2026-12-29-adopted-works-merge-into-their-mother.md)
- **Decision**: [The quick entry is written before the one Gate](decisions-log/2026-12-30-quick-entry-is-written-before-the-one-gate.md)
- **Decision**: [The path for small changes is its own skill, `/flow:quick`](decisions-log/2026-12-30-quick-path-is-a-separate-skill.md)

---

## v0.6.1 — 2026-12-28 — Slice runner on the mid tier, low findings only logged

A slice now costs less to run, with the same two stops and the same checks. The slice runner moves to the mid tier, and the rule that low findings are logged and never open a fix round is now binding inside its loop.

- **Runner tier**: the slice runner runs on the mid tier (sonnet, medium effort); planning, the critical-task review and the final review stay on the top tier.
- **Low findings**: a low finding is written to the ledger and does not start a fix round; a medium finding is now defined in the task reviewer, so the line between the two no longer depends on the model's reading.
- **Ledger**: a task's first ledger line is written before its review, and a dispatch without an explicit model records the agent's real model alias (`definition: sonnet`), so a stopped session leaves an accurate record.
- **Docs**: the work reference, the `/flow:dev` skill, the README and the architecture map name the runner's tier.
- **Work**: `cheaper-runner`
- **Decision**: [The slice runner runs on the mid tier](decisions-log/2026-11-05-slice-runner-runs-on-the-mid-tier.md)

---

## v0.6.0 — 2026-11-04 — The guidelines folder

A project's guidelines now live in a folder of small documents instead of one file, and Flow picks the ones that apply to each slice. The old `sources:` key goes away, and the upgrade converts it.

- **Guidelines folder**: each guideline is its own document with a short frontmatter saying when it applies; the conductor reads their descriptions and sends each slice's agents only the guidelines that concern it; the first stop names them.
- **Sources removed**: the `sources:` key is dropped from the conductor, the dispatch contract and the slice runner; the upgrade converts an existing one into guideline documents.
- **Territories**: guidelines on a territory can be many documents, and the contract gained the fields and operations to list and read them; an old guidelines adapter now stops the run instead of being half-used.
- **Templates**: the development-guidelines and impact-lenses templates send guideline prose to the folder and say a lens is not a rule; the README's "Customizing a stack" section is rewritten around the folder.
- **This repo**: naming, language, commits and releases moved into `docs/guidelines/`; the architecture map, the README and the site show the folder.
- **Link check**: it now skips packets for good.
- **Work**: `guidelines-folder`
- **Decision**: [Guidelines are a folder and sources goes away](decisions-log/2026-11-03-guidelines-are-a-folder-and-sources-goes-away.md)
- **Decision**: [A guidelines territory stops on an old adapter](decisions-log/2026-11-03-guidelines-territory-stops-on-an-old-adapter.md)

---

## v0.5.0 — 2026-11-01 — Documentation territories

A project can now say, for each kind of document, where it lives and which tool serves it, so Flow reads and writes there instead of only under `docs/`. A project that declares nothing behaves exactly as before.

- **Territories**: a kind of document (decisions, changelog, guidelines, product context) can be declared with its place, its adapter and its writing peculiarities; the new shared contract describes reading, writing and searching a territory.
- **Adapters in the conductor**: the conductor reads from the territory and puts the excerpt in each agent's packet, since the agents have no connectors; `flow:docs` stays file-based. If a territory can't be reached, Flow stops and says so.
- **Sources**: a step can list `sources:` files, and they now reach the agents that need them instead of depending on the model opening them by chance.
- **Changelog map**: the changelog path can be declared, and the work folder is found by its dated name.
- **Proposals**: a write can end as "proposed, with a link" instead of "written"; the work's close lists the proposals still pending and stops before the merge when an archive is only proposed.
- **Scratch folder**: territory text is composed in one temporary folder outside the repo, so nothing from a territory is copied into git.
- **Docs**: the README and the architecture describe territories, sources and proposals.
- **Work**: `doc-territories`
- **Decision**: [Territory adapters run in the conductor, not behind flow:docs](decisions-log/2026-10-31-territory-adapters-run-in-the-conductor.md)
- **Decision**: [The scratch folder is one mktemp outside the repo](decisions-log/2026-11-01-scratch-folder-is-one-mktemp-outside-the-repo.md)
- **Decision**: [A proposed archive stops the close before the merge](decisions-log/2026-11-01-proposed-archive-stops-the-close-before-merge.md)

---

## v0.4.1 — 2026-10-30 — Flow tells you when a newer release is out

Flow now checks, at the start of a session, whether a newer release exists, so an installed copy no longer falls silently behind.

- **Update notice**: `/flow:dev` and `/flow:project` compare the highest `v*` tag of Flow's repository with the installed version, after the dependency check, and add one line with the update commands to the first message when a newer release exists.
- **Quiet when it cannot know**: offline, or on a development copy, nothing is shown.
- **Docs**: the README's Update section mentions the notice.
- **Work**: `update-check`

---

## v0.4.0 — 2026-10-30 — Lighter work sessions, and screens checked without filling the session

A slice's execution no longer piles up in the main session, so long works stay well under the point where the context is compacted. Design screens can now be checked by a separate agent that returns only a verdict.

- **Slice runner**: in `/flow:dev`, executing a slice (executors, reviewers, fix rounds, the ledger, the final review and the gate) runs in one background subagent that returns a short summary; the main session keeps the stops, `STATUS.md` and the commits. With nested subagents turned off, the loop runs in the main session as before.
- **Leaner hand-offs**: the slice packet is written to a file and passed by path, the planner returns a ten-line summary and the plan's files, and the ledger and the slice close are written in fewer calls.
- **Screen check**: a new screen-checker agent looks at an exported screen and reports a verdict, and `/flow:design` and the Pen adapter use it so screenshots stay out of the main session.
- **Projects**: the project close chains its bookkeeping in one call.
- **Docs**: the README and the architecture describe the runner, the ledger writes and the screen checker.
- **Work**: `lean-conductor`
- **Decision**: [A slice's execution runs in a runner subagent, not in the main session](decisions-log/2026-10-29-slice-execution-runs-in-a-runner-subagent.md)
- **Decision**: [The main session grows less instead of being cleared at every slice](decisions-log/2026-10-29-main-session-grows-less-not-cleared.md)

---

## v0.3.0 — 2026-10-27 — A design phase for Flow, with /flow:design

Flow can now carry design work alongside the code: design files live in the repo, and a new `/flow:design` skill composes screens from a shared library and promotes new components back to it. Pen is the first supported tool.

- **/flow:design**: a skill that works by hand or when called by a work; it sets up the place and index for design files, composes screens from the library, and promotes reusable components.
- **Tool adapter**: the skill is agnostic of the design tool; `flow:design-pen` is the adapter for Pen, and `stack_presets` can map another adapter in its place.
- **Dev phase**: `/flow:dev` gains a design phase inside a work, with a reminder to close design files before a branch switch.
- **Projects**: `/flow:project` can propose design actions in its plans and works in a project home; the project `STATUS.md` template records design and presets.
- **Brainstorm**: real artifacts produced in a brainstorm can be handed on to `/flow:design`.
- **Docs and site**: the README, the architecture, the guidelines and the site's phase overview describe the design phase and its adapters.
- **Work**: `design-flow`
- **Decision**: [Design is an agnostic skill plus a tool adapter](decisions-log/2026-10-27-design-is-agnostic-skill-plus-tool-adapter.md)
- **Decision**: [Design runs as a dev phase](decisions-log/2026-10-27-design-runs-as-a-dev-phase.md)

---

## v0.2.1 — 2026-10-27 — A simpler DatoCMS preset

The DatoCMS preset now holds only the essentials, grouped by theme, and adds naming conventions for models and fields.

- **CLI**: work goes through the `datocms` CLI linked to the repo; the live schema is read with `schema:inspect` before planning; API details come from the DatoCMS skills or `cma:docs`, never memory.
- **Environments**: schema changes run in a sandbox fork and are promoted after review; in place on the primary only for additive changes; tokens stay server-side.
- **Schema**: every change is a committed migration; query types are generated and checked in CI; optional and localized fields are nullable.
- **Naming**: `… Page` models and `… Block` blocks with snake_case API keys matching the components; standard field names; appearance only through `layout` and `style`.
- **Lenses**: four, one per theme plus tokens; the rendering, image, SEO and cache rules are left to the DatoCMS skills.

---

## v0.2.0 — 2026-10-26 — Flow runs on its own engine

Flow no longer borrows its planning, review and dialogue steps from other plugins: it writes, reviews and runs its own work, keeps its own memory, and knows each project's profile. Existing projects move over with a guided upgrade.

- **Work layer**: the rules for opening, running, closing and resuming a work live once, in a shared reference that `/flow:dev`, `/flow:project` and `/flow:archive` all follow. A work runs on its own branch in the current checkout and closes with a local merge after an ok.
- **Changelog and memory**: `flow:docs` records changelog entries and versions, and searches past decisions; `/flow:changelog` is now only an entry point to it.
- **Decisions**: decisions have one format (kind, area, files touched, status log) with a check script, and `flow:docs` writes, updates and checks them.
- **Project profile**: the first time, `/flow:dev` asks which stacks, tests and merge rules the project uses, and writes them on the work branch; the guidelines template is shorter.
- **Stack presets**: Astro, DatoCMS and Rails knowledge ships as `flow:stack-<name>` skills; a project or a user can map a stack to a skill of their own, which replaces the shipped one entirely.
- **Own agents**: planner, plan reviewer, impact, executor and task reviewer run slice plans and reviews, with a ledger of each dispatch and one commit per task. The plan and review skills of other plugins leave the dependencies, with credit given in `CREDITS.md`.
- **Brainstorm and grill**: `/flow:brainstorm` and `/flow:grill` replace the borrowed dialogues, before the frame and when stress-testing a plan; both also work by hand.
- **Upgrade**: projects on the old layout are upgraded as a run of their own, on a branch, merged after an ok; the old-name fallbacks are removed. README and architecture are rewritten for the new shape.
- **Work**: `flow-own-engine`
- **Decision**: [Flow writes and runs its own plans](decisions-log/2026-10-26-flow-writes-and-runs-its-own-plans.md)
- **Decision**: [stack presets are replaceable skills](decisions-log/2026-10-26-stack-presets-are-replaceable-skills.md)
- **Decision**: [a work runs on a branch in the current checkout](decisions-log/2026-10-26-work-runs-on-a-branch-in-the-current-checkout.md)
- **Decision**: [atomic commit criteria absorbed, not a dependency](decisions-log/2026-10-26-atomic-commit-criteria-absorbed-not-a-dependency.md)
- **Decision**: [flow-own-engine ships as one release](decisions-log/2026-10-26-flow-own-engine-ships-as-one-release.md)

---

## v0.1.0 — 2026-10-25 — The conductors become the `flow` plugin

The four personal skills are now one Claude Code plugin, installed from GitHub instead of symlinked from a clone, so every project can use the same released version and a teammate gets it from the project's settings.

- **Plugin and marketplace**: the repository `spleenteo/flow` (formerly `spleenteo/devflow`) is a marketplace named `flow` that serves the plugin `flow` and a pinned `shaping-skills` entry. Install with `claude plugin marketplace add spleenteo/flow` and `claude plugin install flow@flow`.
- **New names**: `/devflow` is `/flow:dev`, `/projectflow` is `/flow:project`, `/devflow-docs` is `/flow:changelog`, `/devflow-archive` is `/flow:archive`. Configuration moves to `.flow.yml`; an existing `.devflow.yml` is still read.
- **Soft dependencies**: `dependencies.md` lists the skills the flow hands work to (superpowers, shaping-skills). `/flow:dev` and `/flow:project` check them at start and at the phase that needs one, print the install commands, and never install. `install.sh` is now a report-only checker. `grill-me` is no longer a dependency: a vague point is settled in dialogue.
- **Project impact lenses**: a project can write its own lenses in `docs/impact-lenses.md`; `/flow:dev` applies them at impact and as a fifth row of every plan review, and offers a template.
- **Documentation**: `docs/architecture.md` explains distribution, the `/flow:dev` lifecycle, what a project holds and where the plugin ends, with diagrams; the README covers install, project setup and migration from the symlinked skills; the guidelines gain release rules (a merge into `main` is a release, tagged).
- **Work**: `flow-plugin`
- **Decision**: [soft dependencies](decisions-log/2026-10-25-soft-dependencies.md)
- **Decision**: [projects declare the marketplace without a ref](decisions-log/2026-10-25-projects-declare-marketplace-without-ref.md)
- **Decision**: [grill-me is not a dependency](decisions-log/2026-10-25-no-grill-me-dependency.md)

---
