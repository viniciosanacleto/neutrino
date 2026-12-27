# Future backlog

`.neutrino/BACKLOG.md` keeps what was **decided to leave out**: features cut from the scope, requirements that did not enter the plan, tasks the user gave up on. It belongs to the project, not to one intent, so that the next intents can consult it instead of rediscovering the same ideas.

It is not a list of requirements. An entry says "this was considered and left for later, for this reason"; when it is taken up, it goes through the phases like any other idea.

## The file

One file for the whole project, `.neutrino/BACKLOG.md`, versioned with the code. Template in `KIT/templates/BACKLOG.md`. Create it from the template the first time an entry is added.

An intent writes to the copy in its own workspace (in worktree mode, `<worktree>/.neutrino/BACKLOG.md`), and the change goes in the phase's documentation commit. The entries reach the other intents when the branch is merged.

## Entries

```markdown
### B-003-1 [Short title]

- **Status**: [Open | Taken by NNN-slug | Discarded]
- **Type**: [Out of scope | Requirement left out | Abandoned task | Open item | Package update]
- **Origin**: [NNN-slug, phase, IDs involved (F-2, FR-7, T-5, Q3)]
- **Added at**: [YYYY-MM-DD]
- **Description**: [What was left out, in one or two sentences that make sense without reading the intent]
- **Reason**: [Why it was left out, in the user's words when there are any]
```

- **ID:** `B-NNN-n`, where `NNN` is the number of the intent that added the entry and `n` is a sequence within that intent, starting at 1. Because the intent number is part of the ID, two intents built in parallel never create the same ID. IDs are never reused.
- **Order:** entries are grouped under one heading per intent (`## 003-social-login`), in the order they were added. A new intent adds its heading at the end of the file.
- **Description** is written for someone who has not read the intent: say what the feature is, not "item 3 of the scope".
- **Reason** is what makes the entry useful later. "Out of the MVP: needs a payment provider, which the user wants to choose after launch" is a reason; "out of scope" is not.

## What creates an entry

Only what the **user decided** to leave out, or accepted leaving out. Do not add ideas of your own, and do not add something the user rejected for good ("we will never do this" is not backlog; it stays in the audit).

| Moment | What goes in | Type |
| --- | --- | --- |
| End of Ideation | Each item of **Scope → Out** in `IDEATION.md`. | Out of scope |
| Any round, in any phase | Something the user explicitly leaves for later in an answer ("not now", "in a next version"). Add it when the phase ends. | Out of scope |
| Plan approval (Pre-Construction) | Each `FR-n` with Should or Could priority that no task covers. | Requirement left out |
| Package review (Construction) | Each security update that was not applied: declined by the user, or put back because the gates failed. The description names the package, the versions and the advisory. | Package update |
| Closing | Each blocked task the user gave up on, and each requirement not delivered because of it. | Abandoned task |
| Closing | Each open item still unanswered that describes something to build or decide later. | Open item |

Before adding, look for an entry of the same intent with the same origin: the phases can run more than once (a reopening), and an item is added only once. If its text changed, update the entry.

When the phase ends, tell the user in one line which entries were added (`B-003-1`, `B-003-2`). Do not ask for confirmation for each one: the decision to leave the item out was already made and is in the audit. The user can ask to remove or rewrite any entry.

## What changes an entry

- **Taken up by an intent:** `Status` becomes `Taken by NNN-slug`, with the intent that will build it. This happens during Initiation (below), or in the same intent when a reopening brings the item back into the scope.
- **The user no longer wants it:** `Status` becomes `Discarded`. Keep the entry: it records that the idea was considered.

Entries are not deleted. Each addition and each status change is recorded in the intent's `AUDIT.md`, with the `B-NNN-n` in `Ref` and `.neutrino/BACKLOG.md` in `Artifact`.

## Consulting the backlog

During Initiation of every new intent, after summarizing the idea:

1. Read `.neutrino/BACKLOG.md`, if it exists, and pick the **Open** entries related to the idea: the same feature, a part of it, or something the idea depends on.
2. List them in `INIT.md`, in the **Related backlog** section, with the ID, the title and why each one is related. If there are none, write "None".
3. If there are related entries, ask the user, together with the profile confirmation, which ones this intent takes up (a question that accepts multiple choices; the suggested option is the entries the idea already describes). Taking none is a valid answer.
4. For each entry taken up, set `Status` to `Taken by NNN-slug` and record it in the audit. Its description and reason become input for Ideation, next to `INIT.md`. They are context, not decisions: the questions still have to be asked.

In the other phases, consult the backlog when a question touches something that is there ("export to CSV was left out in intent 002, with this reason; does this intent bring it back?").

## Merges

Two intents built in parallel may each add a heading at the end of the file, and git will report a conflict when the second branch is merged. The resolution is always the same: keep both headings, in intent number order. The IDs never collide.
