# Question format

## Channel

- **Up to 3 questions:** ask them directly in the conversation. Use the native multiple-choice question mechanism when the harness has one; otherwise write the questions as text in the format below. Once answered, save questions and answers to a round file, in the same format.
- **More than 3 questions:** create the round file in the phase folder, give the user the path, and wait. The user answers in the file itself and tells you when done. Do not repeat the questions in the conversation.

Recommendation: at most 8 questions per round.

## Round file

Name: `question-<phase>-<NN>.md`, in the phase folder, with `<phase>` equal to the folder name (`ideation`, `fr`, `nfr`) and `NN` a two-digit sequence. Example: `ideation/question-ideation-02.md`.

Questions are numbered `Q1`, `Q2`... within each file. Template in `KIT/templates/question.md`.

Questions asked outside the rounds (profile confirmation, conflict resolution, the decision between another round and moving on, plan approval, the Construction gate, unblocking a task) do not create a round file: they are recorded only in `AUDIT.md`, with the options and the choice.

## Template for each question

```markdown
Q1 - [Question for the user]

Context: [Why the question matters and what it affects]
Door Type: [One-way | Two-way]

Options:
A. (Suggested) [Option recommended by the agent]
B. [Option B]
C. [Option C]
H. Help me decide.
X. Other option. Describe.

Answer:
```

Rules:

- Option A is always the one you suggest. Base the suggestion on the project context and the decisions already made, not on a generic default.
- The option `H. Help me decide.` is always present, right before `X`. It is not an answer: see **Help me decide**.
- The option `X. Other option. Describe.` is always present, and always the last one.
- The letters are fixed. The fixed texts (`(Suggested)`, `Help me decide.`, `Other option. Describe.`) are written in the language of the intent, like the rest of the question: in Portuguese, `H. Me ajude a decidir.` and `X. Outra opção. Descreva.`.
- The `Answer:` field is left empty for the user to fill in with the letter or with free text.
- If the question accepts multiple choices, the wording says so explicitly.
- `Context` says what the decision affects in concrete terms (which flows, which screens, what cost), in one or two sentences.
- One question, one decision. Do not combine two decisions in the same question.

In the harness's native mechanism, keep the same content: the suggested option comes first and is marked as suggested, the context and door type appear in the description, **Help me decide** is one of the options, in the language of the intent, and the user can always answer with free text. When the mechanism limits the number of options, Help me decide takes one of them; a question with more options than fit is written as text.

## Door Type

The door type is **informational only**: it helps the user calibrate how much attention each decision deserves. It does not change the flow. Ask everything that is relevant and never decide on your own because a decision is two-way.

- **One-way:** hard or expensive to reverse later (data model, database, public API contract, authentication provider).
- **Two-way:** easy to change later (button text, field order, utility library).

## Help me decide

`H` is a request for more information before answering. The user asks for it by choosing the option, by writing `H` in the `Answer:` field, or in their own words ("I don't know, what do you think?").

1. **The question stays unanswered.** Do not record a choice, do not consolidate anything from it and do not write an audit entry. Never take the suggested option as chosen because the user asked for help.
2. **Explain each option** (`A`, `B`, `C`...; not `H` or `X`) in the format below, in the language of the intent:
   - `QUESTION` repeats the question, and `CONTEXT` says which problem the decision solves and what it affects in this project;
   - one block per option, in the same order and with the same letters as the question, each with its `PROS` and its `CONS`;
   - pros and cons are about this project: which flows, screens, code or costs change with the option, and what it costs to change later when the door is one-way. The reason `A` is the suggested one goes in its `PROS`, and the situation in which another option would be the better choice goes in that option's `PROS`.

   If a reasonable alternative is not among the options, say so after the last block: it is what `X` is for. Base everything on the project context and on the decisions already made; a generic comparison does not help the user decide.
3. **Ask the same question again**, with the same options and the same letters. If the user picks `H` again, ask what is holding the decision back instead of repeating the explanation.

```markdown
QUESTION: [The question being decided]

CONTEXT: [What the question is about and which problem the decision solves]

---

A (suggested): [Option A]

PROS: [Pros of option A]

CONS: [Cons of option A]

---

B: [Option B]

PROS: [Pros of option B]

CONS: [Cons of option B]

---

C: [Option C]

PROS: [Pros of option C]

CONS: [Cons of option C]

---
```

Format rules:

- The blocks are separated by a `---` line, with a blank line before and after, and there is one block for every option of the question.
- `(suggested)` marks option `A` and no other.
- When an option has more than one pro or con, write them as a list under the label.
- The labels (`QUESTION`, `CONTEXT`, `(suggested)`, `PROS`, `CONS`) are written in the language of the intent, in upper case where the format has them so: in Portuguese, `PERGUNTA`, `CONTEXTO`, `(sugerida)`, `PRÓS` and `CONTRAS`. The letters are fixed.

In a round file, write this block right below the question, between `<!-- help -->` and `<!-- /help -->` comment lines so that its `---` lines are not read as the separator between questions, leave `Answer:` empty and tell the user it is there. The other answers of the file are kept, and the round is consolidated once the questions that asked for help are answered or left open. For a question asked in the conversation, the explanation goes in the conversation.

In `AUDIT.md`, `H` is not listed among the options and the request for help is not an entry: the entry is the answer the user gives afterwards.

## Reading the answers

- Letter: the corresponding option.
- `H`: not an answer. Follow **Help me decide**.
- Free text: it is the answer, even if it comes with a letter. In `AUDIT.md`, it goes in the `Input` field.
- Empty: unanswered question. Ask once whether the user wants to answer it, have it answered with the suggested option or leave it open; do not insist. If the user already chose to move on, it gets the suggested option (`loop.md`, "Moving on with suggested answers").
- `A (suggested, answered by the agent)`: an answer you wrote for the user after they chose to move on. Never write it on your own initiative.
- An answer that admits more than one reading: it is an ambiguity and follows `conflicts.md`.
