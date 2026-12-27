---
name: neutrino-fr
description: Neutrino phase 3 (Functional Requirements). Turns the F-n flows into testable FR-n requirements with priority, Given/When/Then acceptance criteria and error cases, through question rounds. Use when the intent's STATE.md points to the Functional Requirements phase or when that phase is reopened.
---

# Functional Requirements (loop)

Turns the flows into testable requirements and stresses each one. The result of this phase is what Construction will implement and what the tests will validate, so each requirement must be verifiable: someone has to be able to tell, by looking at the system, whether it was met or not.

Read first, in `../neutrino/references/`: `core.md`, `loop.md`, `questions.md`, `conflicts.md`, `audit.md`.

## Inputs

- `ideation/IDEATION.md` (`F-n` flows, scope, assumptions, open items);
- `init/INIT.md`, `.neutrino/context/`, `AUDIT.md`.

If Ideation was skipped, there are no `F-n`: derive the requirements from `INIT.md` and leave the source flow as `-`.

## Focus of the questions

For each flow, ask what the code will need to decide:

- **Validations:** required fields, formats, sizes, uniqueness.
- **Permissions:** who can do, see and change what.
- **States:** which exist, which transitions are allowed, what happens on forbidden ones.
- **Business rules:** calculations, conditions, deadlines, exceptions.
- **Error messages:** what the user sees on each failure.
- **Limits:** maximum quantities, pagination, sizes, expiry times.
- **Concurrency:** two actions at the same time on the same data, the same request repeated.

Progression (`loop.md`): main flow, alternatives, errors and exceptions, limits and concurrency. Use the assumptions and open items from Ideation, and what its **For later phases** section addressed to this phase, as questions in the first rounds.

Round files: `fr/question-fr-NN.md`.

## Phase document

`fr/FR.md`, following the template `../neutrino/templates/FR.md`. Each `FR-n` has:

- **Description** in the form "The system must...";
- **Source flow** (`F-n`);
- **Priority:** Must, Should or Could;
- **Acceptance criteria** in Given / When / Then;
- **Error cases:** condition and system response.

Writing rules:

- One requirement, one behavior. If the description needs "and also", split it.
- Acceptance criteria use concrete values ("password with fewer than 8 characters"), not adjectives ("weak password").
- Priority is the user's decision. Suggest, but ask when it is not obvious; `Must` means the intent is not delivered without it.
- Do not write a requirement the user neither asked for nor confirmed. A gap becomes a question or an **Open item**, never an assumed requirement. The exception is the user choosing to move on with the suggested answers (`loop.md`): those requirements come from questions you wrote and answered at their request, and are listed in **Answered by suggestion**.

## Coverage summary

At the end of each round, show per flow:

- which `F-n` have requirements and which do not;
- which `FR-n` still lack acceptance criteria or error cases;
- which focus categories (validations, permissions, states, limits, concurrency) have not been touched yet in each flow;
- open items and accepted conflicts.

Example: "F-1 to F-3 covered; F-4 has no error cases; concurrency not discussed in F-2".

Then show the confidence and the recommendation, as described in "Confidence" and "Keep pushing" in `loop.md`.

**Confidence points:**

- each `F-n` has at least one requirement: 1 point per flow;
- each `FR-n` has acceptance criteria with concrete values: 1 point per requirement;
- each `FR-n` has error cases, or the user said it has none: 1 point per requirement;
- each `FR-n` has a priority the user confirmed: 1 point per requirement;
- each focus category (validations, permissions, states, business rules, error messages, limits, concurrency) was discussed for each flow, or marked as not applicable to it: 1 point per category and flow;
- each assumption and open item inherited from Ideation, and each note it left for this phase, was turned into a question: 1 point each.

Suggest another round while any of these is open, following the progression: a flow whose main path is covered still has alternatives, errors, limits and concurrency to go through. Recommend moving on when every flow has requirements with acceptance criteria, the requirements have error cases, the focus categories were gone through and you have no question left that would change `FR.md`.

## Ending

When the user decides to move on, follow "Ending a phase" in `core.md`. What the user explicitly left for later during the rounds goes to `.neutrino/BACKLOG.md` (`../neutrino/references/backlog.md`). Commit: `docs(neutrino): consolidate functional requirements for intent NNN-slug`.

## Reopening

If the phase was reopened, run rounds restricted to the point under review and follow the reopening procedure in `conflicts.md`: a change to an `FR-n` must be propagated to the `M-n` and `T-n` that cite it.
