# Changelog

All notable changes to Neutrino are recorded in this file.

Versions follow the `<major>.<minor>.<fix>` format:

- **major**: changes that break existing installations or intents (renamed skills, a different `.neutrino/` layout, incompatible templates).
- **minor**: new features that keep compatibility (new skills, agents, phases or options).
- **fix**: corrections that do not change behavior on purpose (bugs, typos, documentation).

## [1.5.0] - 2026-12-27

### Added

- Package review: before any code is generated, Construction asks whether to review the project's third-party packages. If the user accepts, the new `package-reviewer` agent lists the packages that have a newer stable version or a version that fixes a known vulnerability (CVE), with the kind of change and the risk, and the user chooses which updates to apply. Each update is applied on its own and verified with build, lint and the whole test suite: the ones that pass get a `chore(deps): ...` commit, and the ones that fail are put back and reported, without the project's code being changed. Security updates that were not applied go to the backlog, with the new type `Package update`. Rules in "Package review" in `skills/neutrino-build/SKILL.md`, role in `agents/package-reviewer.md`. ([#12](https://github.com/viniciosanacleto/neutrino/issues/12))
- `PROGRESS.md` has a new `Package review` field in its `Execution` section. Intents planned before it keep working: one with tasks already started is treated as having skipped the review.
- Moving on with suggested answers: the user can stop answering at any time, including in the middle of a round. When they choose to move on while something is still open, the agent keeps generating the rounds and answers every remaining question with the suggested option, until nothing is left open, then shows what it decided, one-way decisions first, and moves on. Those answers are marked in the round files and in the audit (`Actor: Agent`, at the user's request) and listed in a new `Answered by suggestion` section of `IDEATION.md`, `FR.md` and `NFR.md`. What only the user can answer stays an open item, and a screen is never approved this way. Rules in "Moving on with suggested answers" in `skills/neutrino/references/loop.md`. ([#13](https://github.com/viniciosanacleto/neutrino/issues/13))
- `STATE.md` has a new `Answers` field, so an interrupted session resumes in the same mode. Intents without it keep working.

### Changed

- "Help me decide" answers in a fixed format: the question and its context, then one block per option with its pros and cons, the suggested one marked, separated by `---` lines. It replaces the "what it means, pros, cons" list and the closing "why A is suggested" line; the reason for the suggestion now goes in the pros of option A. ([#14](https://github.com/viniciosanacleto/neutrino/issues/14))
- Moving on from a loop phase with something still open no longer leaves it as open items by default: the rest is answered with the suggested options. Leaving it open is still possible by asking for it.
- The Claude Code installer adds a fifth subagent, `neutrino-package-reviewer`. Run the installer again to get it.

## [1.4.0] - 2026-12-16

### Added

- "Help me decide": every question has a new option, `H. Help me decide.`, right before `X`. When the user chooses it, the agent explains each option in more detail (what it means in the project, pros and cons), says why the suggested one is suggested and asks the same question again; nothing is recorded as decided until the user answers. The option text is written in the language of the intent, and so are `(Suggested)` and `Other option. Describe.`; the letters are fixed. Rules in "Help me decide" in `skills/neutrino/references/questions.md`. ([#10](https://github.com/viniciosanacleto/neutrino/issues/10))
- `IDEATION.md`, `FR.md` and `NFR.md` have a new `For later phases` section, for what comes up in a phase and belongs to another one. Documents without it keep working.

### Fixed

- Confidence no longer counts what belongs to a later phase. Those items are noted in `For later phases`, shown apart from what is still open and taken up as questions by the phase they belong to. The list of what is still open holds only what a round of the current phase can settle, so the percentage, the list and the recommendation agree: with nothing open, the confidence is 100%. ([#7](https://github.com/viniciosanacleto/neutrino/issues/7))
- Choosing another round starts it: the agent asks the questions for what is still open instead of asking the user which point to improve. The option always says what the round would cover. ([#7](https://github.com/viniciosanacleto/neutrino/issues/7))
- Parallel construction no longer leaves task workspaces behind. The harness keeps the worktree of a subagent that changed something (in Claude Code, under `.claude/worktrees/`), and the `task-builder` always does, so they piled up after every batch. Construction now notes the path and the branch of each task workspace and removes both as soon as the task is integrated, discarded or blocked. The ones left by an interrupted session are listed when the intent is resumed and at Closing, and removed if the user accepts. Rules in "Task workspaces during Construction" in `skills/neutrino/references/worktrees.md`. ([#8](https://github.com/viniciosanacleto/neutrino/issues/8))

## [1.3.0] - 2026-12-10

### Added

- Construction gate: after the plan is approved, Construction opens with a gate that states how many tasks will be built, in how many waves and how many start out blocked, and asks for confirmation to start. Answering "not now" keeps the intent at the gate, and `resume` comes back to it. ([#3](https://github.com/viniciosanacleto/neutrino/issues/3))
- Parallel construction by choice: when the harness supports isolated workspaces and some wave of `plan/DEPEND.md` has more than one task, the gate asks whether to build the tasks of each wave in parallel or sequentially. ([#2](https://github.com/viniciosanacleto/neutrino/issues/2))
- `PROGRESS.md` has a new `Execution` section, with the `Construction gate` and `Mode` fields. Intents planned before it keep working: one with tasks already started is treated as confirmed and sequential.
- Future backlog: what the user decides to leave out is recorded in `.neutrino/BACKLOG.md`, shared across intents, with `B-NNN-n` IDs: items out of scope in Ideation, things left for later in an answer, Should and Could requirements that did not enter the plan, blocked tasks the user gave up on and open items left at Closing. Initiation reads it and asks which related entries the new intent takes up. Rules in `skills/neutrino/references/backlog.md`, template in `templates/BACKLOG.md`. ([#4](https://github.com/viniciosanacleto/neutrino/issues/4))
- `INIT.md` has a `Related backlog` section and `SUMMARY.md` a `Backlog` section.
- Confidence level: at the end of every round of a loop phase the agent shows a percentage and a level (Low, Medium or High), computed from the confidence points each phase defines, with the list of what is still open. The value is kept per phase in a new `Confidence` column of `STATE.md`, goes to the audit when the phase ends and is shown with the plan. ([#5](https://github.com/viniciosanacleto/neutrino/issues/5))

### Changed

- Loop phases keep suggesting rounds: while the agent sees questions that would still change the phase document, it suggests another round and says what it would cover, and it recommends moving on only when nothing relevant is left to ask. The decision is still the user's. ([#5](https://github.com/viniciosanacleto/neutrino/issues/5))
- Parallel execution of tasks no longer starts on the agent's initiative: it runs only when the user chooses it at the Construction gate.
- Closing has a new step, before the summary, that adds what the intent left behind to the backlog.

## [1.2.0] - 2026-11-13

### Added

- Workspaces: during Initiation the agent asks where the intent will be built, in a new git worktree (`.neutrino/worktrees/NNN-slug`, the suggested option) or as a common branch in the current directory. With worktrees, several intents can be built at the same time, one session each. Rules in `skills/neutrino/references/worktrees.md`.
- `STATE.md` has two new fields, `Base branch` and `Workspace`; `SUMMARY.md` has `Base branch`. Intents without them keep working and are treated as branch mode.
- `resume` and `status` find intents in their worktrees, and `resume` recreates a worktree that no longer exists.
- Closing opens the pull request against the recorded base branch and, in worktree mode, asks whether to remove the worktree (the branch is kept).

### Changed

- The next intent number also takes into account the existing worktrees and the `neutrino/*` branches, so parallel intents do not get the same number.
- `new` no longer asks for confirmation when another intent is in progress.
- Agent roles receive the project root from the caller, which is the intent's worktree in worktree mode.

## [1.1.0] - 2026-11-12

### Added

- Out-audit: changes made outside an intent (on a branch that is not `neutrino/NNN-slug`) are recorded in `.neutrino/out-audit/out-audit-<YYYY-MM-DD>.md`, and `.neutrino/context/` is updated when the change makes it necessary. Rules in `skills/neutrino/references/out-audit.md`, entry template in `templates/out-audit-entry.md`.
- Claude Code adapter: the installer copies the out-audit hook to `.claude/hooks/neutrino-out-audit.sh` and registers it in `.claude/settings.json` (`UserPromptSubmit` and `Stop`). New `--no-hooks` option; `--uninstall` removes the hook.
- Generic adapter: the `AGENTS.md` block has a rule for recording changes made outside an intent.

## [1.0.0] - 2026-11-10

First release.

### Added

- Eight-phase workflow that takes an idea to committed, tested code: Initiation, Ideation, Functional Requirements, Non-Functional Requirements, Refined Mockup, Pre-Construction, Construction and Closing, as described in [docs/specification.md](docs/specification.md).
- Skills: the `neutrino` orchestrator, with shared references (audit, commits, conflicts, core, loop, questions), and one skill per phase (`neutrino-init`, `neutrino-ideation`, `neutrino-fr`, `neutrino-nfr`, `neutrino-mockup`, `neutrino-plan`, `neutrino-build`, `neutrino-close`).
- Agent roles: `codebase-analyzer`, `planner`, `task-builder` and `reviewer`.
- Templates for intent documents (`INIT`, `IDEATION`, `FR`, `NFR`, `DEPEND`, `PROGRESS`, `REVIEW`, `STATE`, `SUMMARY`, audit entries) and for project context.
- Installers for Claude Code (per project or `--global`) and for harnesses that read an `AGENTS.md`.
- README with installation and usage instructions for new (greenfield) and existing (brownfield) projects.

[1.5.0]: https://github.com/viniciosanacleto/neutrino/compare/v1.4.0...HEAD
[1.4.0]: https://github.com/viniciosanacleto/neutrino/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/viniciosanacleto/neutrino/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/viniciosanacleto/neutrino/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/viniciosanacleto/neutrino/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/viniciosanacleto/neutrino/releases/tag/v1.0.0
