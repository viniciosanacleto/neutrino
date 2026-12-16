# Common rules for loop phases

Ideation, Functional Requirements, Non-Functional Requirements and Refined Mockup follow the same cycle. Each phase's skill defines the focus of the questions and the document format; the cycle is this one.

## Cycle of a round

1. **Read before asking.** Read `INIT.md`, the documents from earlier phases, `AUDIT.md` and `.neutrino/context/`. A question whose answer is already on disk wastes the user's attention.
2. **Update `STATE.md`** with the number of the round about to start.
3. **Generate the round.** Questions in the format of `questions.md` (or screens, in the Mockup phase). At most 8 questions, so the round does not turn into a form.
4. **Wait for the user to answer.**
5. **Check for conflicts** between each answer and earlier decisions (`conflicts.md`). Resolve them with the user before consolidating.
6. **Consolidate** the answers into the phase document, at the end of every round, and record each decision in `AUDIT.md` (`audit.md`). The phase document is always the consolidated, readable version; round files are the raw history.
7. **Show coverage and confidence, and recommend.** A short summary of what is covered and what is missing (for example: "F-1 to F-3 covered; F-4 has no error cases"), the confidence level (see **Confidence**) with what is still open, and a recommendation. While there is something relevant left to ask, the recommendation is another round (see **Keep pushing**).
8. **The user decides:** another round, move on to the next phase, or stop. The decision is always theirs, even if coverage is incomplete.

## Round progression

Rounds evolve from the most common cases to the edge cases:

1. main flow;
2. alternative flows;
3. errors and exceptions;
4. limits and concurrency.

Do not jump to edge cases while the main flow has gaps.

## Confidence

At the end of every round, say how much of what the phase should cover is covered, as a percentage and a level:

```text
Confidence: 70% (Medium) — 14 of 20 points covered
Still open:
- F-4 has no outcome defined
- concurrency not discussed in F-2
- Q5 of round 02 unanswered (who can cancel an order)
Noted for later phases:
- error messages of F-3 (Functional Requirements)
```

- **Points.** Each phase skill lists its **confidence points**: the coverage checklist applied to each item of the phase (each flow, each requirement, each topic, each screen). They are counted from the phase document, not from impressions, so another agent reading the same document gets the same number.
- **Covered.** A point is covered when the document answers it with a decision of the user. An assumption the user has not confirmed does not cover a point.
- **Open.** Each open item and each accepted conflict counts as one more point, not covered.
- **Not applicable.** A point the user said does not apply, or that the intent does not touch, is left out of the count. Do not drop a point on your own to raise the number.
- **Belongs to a later phase.** Something that came up here and that the focus of a later phase covers (detailed error cases during Ideation, a technology choice during Functional Requirements) is not a point of this phase. Leave it out of the count, write it in the **For later phases** section of the phase document with the phase that will take it, and show it under `Noted for later phases`, never under `Still open`. The phase that receives it turns it into a question in its first rounds, and there it counts as a point until it is answered. A note whose phase is skipped, or that reaches Pre-Construction without an answer, is treated as an open item.
- **Percentage:** covered points divided by applicable points, rounded to a whole number.
- **Level:** **Low** below 50%, **Medium** from 50% to 79%, **High** from 80% up.

Always list what is still open, grouped when there are many items (more than 8: the most important ones and the count of the rest). With 100%, say that nothing is open.

**The number, the list and the recommendation say the same thing.** `Still open` holds only what a round of this phase can still settle, and each of its items is a point that is not covered. So:

- with nothing in `Still open`, the confidence is 100%, whatever was noted for later phases;
- below 100%, `Still open` says exactly which points are missing, and the next round is made of them (see **Keep pushing**);
- never show a number below 100% while saying that what is missing belongs to other phases. If that is the case, those items were counted by mistake: take them out and compute again.

An open item the user chose to leave unanswered stays counted and listed, marked as left open by them. It is the one case where the confidence is below 100% and another round is not the recommendation.

Record the confidence in `STATE.md` at the end of every round, in the phase's row of the **Phases** table (`70% (Medium)`), and in the audit entry of the phase advance. Confidence measures the coverage of the questions, not the quality of the decisions: do not present it as a guarantee, and do not inflate it to justify moving on.

## Keep pushing

Your job in a loop phase is to find what has not been asked yet. As long as you can see questions that would still change the phase document, **suggest another round**; do not recommend moving on just because the minimum is there.

There is something left to ask when any of these holds:

- a confidence point is not covered;
- an open item could be asked again in another way, or an assumption is waiting for confirmation;
- a step of the round progression (main flow, alternatives, errors and exceptions, limits and concurrency) that applies to the phase has not been reached;
- the answers of the last round opened new points: a new flow, a new actor, a new rule, a new screen.

When suggesting another round, say **what it would cover**, in one or two lines ("Round 03 would cover the error cases of F-4 and concurrency in F-2, about 5 questions"), so the user can judge whether it is worth it. What it covers comes from `Still open`: you define the round, not the user. Ask the decision of step 8 in the standard question format (`questions.md`), with another round as the suggested option:

```markdown
Options:
A. (Suggested) Another round: [what it would cover]
B. Move on to [next phase]
C. Stop here for now
H. Help me decide.
X. Other option. Describe.
```

The option `Another round` always says what the round would cover, whether it is the suggested option or not, and choosing it starts the round: generate the questions for the items in `Still open` right away. **Never answer the choice of another round by asking the user which point they want to improve**, and never write the option as "tell me what to cover" while `Still open` has items. Only when nothing is open does the option read `Another round: on a topic you name`, and then asking for the topic is right. If the user asks for another round and names a topic, the round covers that topic and what is still open.

Recommend moving on, with moving on as option A, only when nothing relevant is left: the confidence points are covered, the progression went as far as the phase needs, and the last round changed nothing relevant in the document. Say that plainly ("I have no more questions that would change the document").

Limits, so that pushing does not become insisting:

- Push within the focus of the phase. What belongs to a later phase is not a reason for another round here, and it does not lower the confidence of this phase: note it in **For later phases** (see **Confidence**).
- Suggest once per round. If the user chooses to move on, move on: what was still open goes to **Open items**, and the phase ends with the confidence it has.
- Never ask a question whose answer is already on disk to fill a round, and never reword an answered question to ask it again.
- A round with fewer questions is fine. Do not pad it to reach a number.

## Ending in the middle of a round

The user can end the phase at any time, including with unanswered questions. In that case:

- consolidate what was answered;
- record each unanswered question in the **Open items** section of the phase document, with the question ID and the round file;
- record the early ending in `AUDIT.md`, with the confidence the phase ended with.

Open items are not decisions. Later phases cannot treat them as resolved: they either ask again or carry them as open until Pre-Construction, which lists them for the user along with the plan.

## Resuming

If `STATE.md` points to a round in progress:

- the round file exists with answers and the document does not contain them yet: resume at step 5;
- the round file exists without answers: remind the user of the path and wait;
- there is no round file: generate the round again.
