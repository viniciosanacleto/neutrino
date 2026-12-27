---
name: neutrino-build
description: Neutrino phase 7 (Construction). Walks the task graph in topological order and, for each T-n task, invokes the task-builder and the reviewer, runs the build, lint and test gates, updates PROGRESS.md and makes a Conventional Commits commit. Before any code is written it offers a review of the third-party packages by the package-reviewer. Starts with a gate that tells the user how many tasks will be built and asks for confirmation and whether to build the tasks of each wave in parallel; after that it runs without user intervention unless something blocks. Use when the intent's STATE.md points to the Construction phase.
---

# Construction (automatic)

Implements the tasks of the approved plan, one by one, in topological order. It starts with a gate, where the user confirms the start; after that it runs without user intervention unless something blocks. You are the conductor: the `task-builder` implements, the `reviewer` checks, and you take care of the state, `PROGRESS.md` and the commits.

Read first, in `../neutrino/references/`: `core.md`, `worktrees.md`, `questions.md`, `conflicts.md`, `audit.md`, `commits.md`, `backlog.md`.

## Before starting

1. Confirm that the plan approval is in `AUDIT.md`. Without it, go back to Pre-Construction.
2. Confirm that you are in the intent's workspace (`Workspace` in `STATE.md`): in worktree mode, the intent's worktree, with the environment prepared (`worktrees.md`); in both modes, on the branch `neutrino/NNN-slug`. Every command of this phase, yours and the subagents', runs there.
3. Update `STATE.md` (Construction phase).
4. Read `plan/DEPEND.md` and `plan/PROGRESS.md` and identify the gates (build, lint and test commands, at the top of `PROGRESS.md`).
5. If **Package review** in the `Execution` section of `PROGRESS.md` is Pending, follow **Package review** below. It comes before the gate, because no code is generated on top of packages the user was not asked about.
6. If the **Construction gate** in the `Execution` section of `PROGRESS.md` is Pending, run the gate below before touching any task.
7. If a task is In progress, follow **Resuming** before picking a new one.

## Package review

Before any code is generated, the user is offered a review of the project's third-party packages: which ones have a newer stable version, or a version that fixes a known vulnerability (CVE). It is offered once per intent, and it runs only if the user accepts.

1. **Check whether it applies.** If the project has no dependency manifest (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml` and equivalents), as in an MVP whose first task still creates it, set **Package review** to `Not applicable`, tell the user in one line and go on to the gate.
2. **Ask**, in the standard question format (`questions.md`), in the conversation. The context says what the review does (lists outdated and vulnerable packages, changes nothing before asking again) and that it needs network access.

   ```markdown
   Options:
   A. (Suggested) Review the packages before building
   B. Skip the review
   H. Help me decide.
   X. Other option. Describe.
   ```

   Record the answer in `AUDIT.md` (`Actor: User`, `Artifact: plan/PROGRESS.md`). **Skip:** set **Package review** to `Skipped` and go on to the gate.
3. **Review.** Invoke the `package-reviewer` role in **report** mode, with the path of the project root (the intent's workspace) and of the intent folder: with subagents, the subagent (`neutrino-package-reviewer` in Claude Code); without subagents, read `../neutrino/agents/package-reviewer.md` and perform the role yourself. Nothing in the project changes in this mode.
4. **Show the report** to the user: the security updates first, with the advisory and the severity, then the other updates, each with the current version, the target version, whether the change is patch, minor or major, and the risk; then what could not be checked. With nothing to update, say so, set **Package review** to `Done at <timestamp>` and go on to the gate.
5. **Ask which updates to apply**, in the standard question format. Leave out the options that have nothing in them (with no vulnerability, there is no "security fixes only"):

   ```markdown
   Options:
   A. (Suggested) The security fixes and the patch and minor updates
   B. Only the security fixes
   C. Everything, including the major updates
   D. None
   H. Help me decide.
   X. Other option. Describe.
   ```

   The user can also name the packages. Updating is always the user's decision: never apply an update they did not accept, and never decide for them because an update is small. If the baseline gates fail, say that no update can be verified, do not offer to apply any, and take the failing gates to the user before the Construction gate: the tasks depend on them too.
6. **Apply.** Invoke `package-reviewer` in **update** mode with the accepted list. It applies one update at a time, runs build, lint and the whole test suite after each, commits the ones that pass (`chore(deps): ...`, "Dependency commits" in `commits.md`) and puts back the ones that fail, without changing the project's code. An update is never kept with a failing gate.
7. **Report the result** to the user: what was applied, with the commits, and what was not, with the gate that failed and what would have to change in the code.
8. **Record:**
   - one entry in `AUDIT.md` for the choice of step 5 (`Actor: User`) and one for each update applied or not applied (`Actor: Agent`, the package and the versions in `Choice`, the manifest in `Artifact`);
   - the new versions in `.neutrino/context/STACK.md`, when it lists the package;
   - in `.neutrino/BACKLOG.md` (`backlog.md`, type Package update), each security update that was not applied: the ones the user declined and the ones that failed the gates;
   - **Package review** as `Done at <timestamp>` in `PROGRESS.md`.

   Commit these with `docs(neutrino): record package review for intent NNN-slug`.

If the session dies in the middle, **Package review** is still Pending: run the review again from step 3 without asking step 2 again when its answer is already in the audit. The updates already committed no longer show up in the report.

An update that failed the gates does not block Construction. If a task of the plan depends on the newer version, say so when reporting: the plan has to be adjusted before the gate.

A `PROGRESS.md` whose `Execution` section has no **Package review** field comes from an intent planned before the review existed: if any task is already In progress, Done or Blocked, treat it as `Skipped`; if all are Pending, add the field as Pending and offer the review.

## Construction gate

No task starts before the user confirms. The plan approval says the plan is right; the gate says "build it now".

1. **Count** from `PROGRESS.md` and `DEPEND.md`: the tasks that will be built (the Pending ones), the waves they are in, and how many of them start out blocked because they depend on an open item.
2. **Check whether parallel execution is possible.** It is when both hold: the harness supports subagents with isolated workspaces (see **Parallelism**), and at least one wave of `DEPEND.md` has more than one task to build.
3. **Inform and ask**, in the standard question format (`questions.md`), in the conversation, in a single question. It states the numbers and, when parallel execution is possible, the waves that would run in parallel: "The plan has 12 tasks in 4 waves; 1 starts blocked (T-9, open item Q4 of FR). Waves 2 and 3 have 4 tasks each. Start Construction?"

   ```markdown
   Options:
   A. (Suggested) Start in parallel, wave by wave, following `plan/DEPEND.md`
   B. Start sequentially, one task at a time
   C. Not now
   H. Help me decide.
   X. Other option. Describe.
   ```

   The context says what each mode costs: parallel finishes sooner and uses more subagents at once; sequential is slower and simpler to follow. When parallel execution is not possible, do not offer it: the options are `A. (Suggested) Start Construction` (sequential), `B. Not now`, `H` and `X`, and the context says in one sentence why (the harness has no isolated workspaces, or every wave has a single task).

4. **Record** the answer in `AUDIT.md` (`Actor: User`, `Artifact: plan/PROGRESS.md`), with the task count and the mode in `Choice`.
5. Depending on the answer:
   - **Start**, in parallel or sequentially: set **Construction gate** to `Confirmed at <timestamp>` and **Mode** to `Parallel` or `Sequential` in `PROGRESS.md`, and go on to the first task. The change is committed along with the first task.
   - **Not now:** leave the gate as Pending, write in `STATE.md` that the next step is to confirm the Construction gate, commit `docs(neutrino): hold construction of intent NNN-slug` and stop. `resume` comes back to this gate.
   - **Anything else** (adjust the plan, reopen a phase): go back to Pre-Construction or follow `conflicts.md`. The gate stays Pending.

The user can change the mode later by asking ("go on in parallel", "finish sequentially"): update **Mode**, record it in the audit and apply it from the next task or wave on.

The gate is asked once per plan. When a reopening changes the plan after the gate was confirmed, the approval asked in step 5 of the reopening procedure (`conflicts.md`) states the new number of tasks to build and stands in for the gate.

A `PROGRESS.md` with no `Execution` section comes from an intent planned before the gate existed: if any task is already In progress, Done or Blocked, treat the gate as confirmed and the mode as Sequential; if all are Pending, add the section and run the gate.

## Choosing the next task

A task is **eligible** when it is Pending and its dependencies are all Done. Tasks that depend, directly or indirectly, on a Blocked one are not eligible.

- **Sequential mode:** the next task is the lowest-numbered eligible one.
- **Parallel mode:** the next batch is every eligible task of the lowest wave that still has one. See **Parallelism**.

## Cycle of each task

1. **Mark** the task as In progress in `PROGRESS.md` and fill in **In progress now**.
2. **Implement.** Invoke the `task-builder` role with the path of the project root (the intent's workspace), of the task file and of the intent folder. With subagents, use the subagent (`neutrino-task-builder` in Claude Code); without subagents, read `../neutrino/agents/task-builder.md` and perform the role yourself. The builder implements the code, writes the tests and runs the gates. It does not commit.
3. **Task tests:** unit tests for backend, e2e for frontend; full-stack tasks get both, each on its own side. Each test cites the `FR-n` it validates. Tests are written in every task, never left for the end.
4. **Gates:** build, lint and the **whole test suite**, to catch regressions. Check in the builder's report that all three passed; when in doubt, run them yourself.
5. **Review.** Invoke the `reviewer` role (`neutrino-reviewer`, or `../neutrino/agents/reviewer.md`) with the task and the changes in the working tree. It checks the result against the acceptance criteria and the requirements.
   - **Approved:** carry on.
   - **Rejected:** send the findings back to the builder and repeat from step 2. This counts as one attempt.
6. **Finish.** Mark the task as Done in `PROGRESS.md`, clear **In progress now** and make **one commit** with code, tests and `PROGRESS.md` together, as described in `commits.md`, with the footer `Refs: T-n, FR-n...`.

After each commit, choose the next task. Do not stop to ask for confirmation between tasks: the gate has already been confirmed. The package review is not offered again between tasks either.

## Decisions during Construction

- An implementation detail that does not change behavior defined in the documents (function name, internal structure, a choice between two equivalent forms): decide following `CONVENTIONS.md` and record it in `AUDIT.md` with `Actor: Agent`.
- Anything that changes what the user will see or what a requirement says: **do not decide**. It is an ambiguity or a conflict, and it blocks the task.
- **Never invent a requirement.** If the document does not say, the answer belongs to the user.

## Blocking

Block the task when:

- the gates or the review fail **three times in a row** on the same task;
- the task depends on something ambiguous, missing or open in the documents;
- a conflict between decisions shows up during implementation (`conflicts.md`).

When blocking:

1. Leave the working tree clean: discard the task's uncommitted changes (or keep them in a stash named `neutrino T-n` if there is work worth reusing, and note that in the reason).
2. Mark the task as Blocked in `PROGRESS.md`, with the reason: what failed, what was tried and what you need from the user.
3. Record the block in `AUDIT.md`.
4. **Carry on with the tasks that do not depend on it.**

When there is no eligible task left and there are blocked ones, commit `docs(neutrino): record block on T-n` and ask the user, one blocked task at a time, showing the reason and the options (standard question format). Depending on the answer:

- missing information: record it in the audit, update the corresponding phase document and the task file, set the task back to Pending and continue;
- conflict or requirement change: follow `conflicts.md`, including the reopening procedure;
- the user gives up on the task: keep it Blocked, with the reason updated; it will show up as pending at Closing, which adds it to the backlog.

## Parallelism

Used only when **Mode** in `PROGRESS.md` is `Parallel`, which the user chose at the gate. Never switch to parallel on your own.

It needs subagents with isolated workspaces (for example, git worktrees): each `task-builder` works on its own copy of the code, so two tasks never write to the same working tree. The waves come from `plan/DEPEND.md`: tasks in the same wave do not depend on each other.

For each batch (the eligible tasks of a wave):

1. Mark every task of the batch as In progress in `PROGRESS.md` and list them all in **In progress now**. A batch with a single task follows the sequential cycle.
2. Invoke one `task-builder` per task, at the same time, each in its own temporary workspace created from the intent branch's current commit. These task workspaces are separate from the intent's worktree. When each builder returns, note the path and the branch of its workspace: you are the one who removes it ("Task workspaces during Construction" in `worktrees.md`).
3. Integrate the results into the intent branch **one at a time**, in `T-n` order: apply the changes, run the full gates again, go through the `reviewer`, mark the task as Done in `PROGRESS.md`, make the task's commit and remove the task's workspace. The other tasks of the batch stay In progress until their turn.
4. If integrating a task conflicts with one already integrated, or the gates fail after integration, discard its result, remove its workspace and redo the task sequentially, on top of the tasks already integrated. This counts as one attempt.
5. A task whose builder reports a block is Blocked as in **Blocking**, and its workspace is removed too; the rest of the batch goes on.
6. When the batch is integrated, check that none of its workspaces is left (`git worktree list`) and choose the next one. A wave only starts after the tasks of the earlier waves it depends on are Done.

The end result is the same as sequential execution: one commit per task, in `T-n` order within the wave, with gates passing on each, and no task workspace left behind. In Claude Code the task workspaces are the worktrees in `.claude/worktrees/`, which the harness keeps whenever the builder changed something.

If the isolated workspaces stop being available in the middle of the phase (another harness resumed the intent), say so, set **Mode** to `Sequential`, record it in the audit (`Actor: Agent`) and carry on.

## Resuming

Read `STATE.md` and `PROGRESS.md`. If the package review is Pending, offer it first (**Package review**). If the Construction gate is Pending, run it; a confirmed gate is not asked again. For a task In progress:

- **A commit for it already exists** (`git log --grep "T-n"`): `PROGRESS.md` is out of date. Fix the status and carry on.
- **No commit and the working tree has changes:** inspect them against the task file. If the work is consistent (it compiles, it heads in the task's direction), continue from it, passing the builder what already exists. If it is inconsistent, discard it and restart the task. Record the decision in `AUDIT.md` (`Actor: Agent`).
- **No commit and the working tree is clean:** restart the task.

In parallel mode more than one task can be In progress. Apply the rules above to each one. The task workspaces of an interrupted batch are not reused: a task with no commit and nothing in the intent's working tree goes back to Pending and joins the next batch. Those workspaces may still be on disk, so before the next batch look for them and ask the user whether to remove them, as "Leftovers" in `worktrees.md` describes.

## End of the phase

The phase ends when all tasks are Done, or when the user decides to proceed to Closing with blocked tasks. In parallel mode, check first that no task workspace is left. Follow "Ending a phase" in `core.md` (the documentation commit is only needed if there is an uncommitted change in `.neutrino/`) and load `neutrino-close`.
