---
name: story-challenge
description: "ACTIVATE when an existing user story, Jira US or ticket has to be challenged for functional holes before refinement, estimation or a PBR — the team reads the result in the ticket, not in a local file. ACTIVATE for 'challenge l'US', 'trous fonctionnels', 'questions au PO', 'avant la PBR', 'DoR', 'cas non passants', 'qu'est-ce qui manque', 'incohérences dans le ticket', 'review this story'. Reads the story and its comments, walks a catalogue of functional gaps (partial data, legacy data, other writers, boundaries, rule versus criterion), runs product:grill-adversarial on dense zones, and returns numbered questions with a proposed default, no technical solution. DO NOT use for: cutting the story into stories or sub-tasks (see product:story-iterations), rewriting it (see product:story-writing), a developer's own spec before coding (see goal:spec)."
---

# Story challenge — find what the story does not say, before the team estimates it

> Companion skills: **`product:story-iterations`** takes the challenged story and decides
> whether it is too big and in which order it ships; **`product:story-writing`** rewrites
> it when the PO asks for it. This skill only finds holes and asks about them.

## The premise

A story reaching refinement already has rules and criteria. What it lacks is rarely a rule
someone forgot to write: it is the **combinations nobody walked** — half-filled data, data
that existed before the story, another screen or an import writing the same thing, a rule
and its criterion that disagree. Those holes surface during development, one at a time, as
questions the developer answers alone.

This pass surfaces them **in the ticket**, where the PO answers them once for the whole team.

Two limits hold throughout:

- **Functional only.** A technical fact is named only when it creates a functional
  question ("an import also writes this price: does it obey the same rule?"). Never a
  table, a class, an endpoint design or a solution.
- **The content is provisional, the comments are signal.** A story in refinement changes;
  the comments (refinement notes, estimates, objections, QA bots) say where the team
  already hesitates. Read both, trust neither blindly.

## Procedure

### 1. Read everything the ticket holds

The story's blocks, **all** its comments, its parent and its links. Through the tracker's
skill when one is installed, never by guessing a field.
List what is already flagged as pending ("waiting for the UI", "to be confirmed"): those
rules are not ready and every criterion built on them is not testable yet.

### 2. Number the rules and the criteria

Give every rule an id (`R1…Rn`) and every criterion its rule (`C3 → R6`), in your notes,
not in the ticket. Most holes appear right here: a rule with no criterion, a criterion
proving no rule, the same message written two different ways, a rule saying *read* that
the user story's sentence does not.

### 3. Decide whether the zone is dense

Use the count of `product:grill-adversarial` ("When to run"): count what the zone already
guarantees, name what the story adds. When the story touches a **form with several
interdependent fields**, a **state that changes over time**, or **data that already exists
in production**, it is dense: run `product:grill-adversarial` in its ticket mode. Its
unresolved cells and unowned invariants feed step 5 below.

### 4. Walk the gap catalogue

`references/gap-catalogue.md` lists the twelve families of holes, each with the question
that exposes it and what a real hole looks like. Walk **every** family, even the ones that
look irrelevant: the hole is usually in the family the author did not think about. A family
that yields nothing is fine; a family that was skipped is not.

### 5. Turn each hole into a question with a proposed answer

A question without a proposal costs the PO a meeting; a proposal makes it a yes/no. Each
hole becomes:

| Field | Content |
|---|---|
| **#** | Q1, Q2… |
| **Rule** | the rule or criterion it concerns (R6, C3), or « transverse » |
| **Question** | one question, in the domain vocabulary, answerable without code |
| **Proposed answer** | the default you would apply, stated as a rule |
| **Severity** | **bloquant** (estimation or development cannot start without the answer) · **à préciser** (development can start, the answer changes a criterion) · **incohérence** (two parts of the ticket contradict each other) |

Never phrase a hole as a statement of fault ("the story forgot…"). Never propose a
technical solution as the answer: "the save is refused with message X" is a rule; "add a
constraint on the column" is not.

### 6. Say what is out of reach of this story

Two findings are not questions to the PO and go in their own short list:

- **Criteria this story cannot prove alone** — a criterion only observable once other
  stories ship. Propose to recentre it on what this story delivers (see the permissions
  example in `references/gap-catalogue.md` §11).
- **Signals for slicing** — rules waiting for an input, a block of rules that could ship
  later, several actors or entry points. Hand them to `product:story-iterations`; do not
  split here.

### 7. Publish in the ticket

Write the result as **one comment**, in the ticket's language, through the tracker's skill
and its mandatory preview. Order:

1. one line: how many questions, how many blocking;
2. the questions table, blocking first;
3. « Hors de portée de cette US » (step 6), only if non-empty.

No restating of the story, no praise, no summary of what is fine. When the PO answers, the
answers become rules or criteria of the story: rewriting it is `product:story-writing`'s
job, on request.

## Self-check before the preview

- [ ] Every comment of the ticket was read, and the hesitations it raises are either a
      question or explicitly settled by the story.
- [ ] Every family of the catalogue was walked.
- [ ] Every question names its rule, proposes an answer and has a severity.
- [ ] No question carries a technical solution, no table or class name.
- [ ] No question is already answered by the story itself (re-read the rule it cites).

## Anti-patterns

- **The technical review in disguise** — questions on the API shape, the migration, the
  framework. The developer settles those; the PO cannot.
- **The open question** — "what about errors?". Name the case and propose its behaviour.
- **The catalogue dump** — twelve families, twelve generic questions. Only holes this
  story actually has, each tied to a rule.
- **The DoR checklist** — story points missing, template incomplete. A QA bot already says
  it; it is not a functional hole.
- **Splitting while challenging** — "this should be two stories" is a signal for
  `product:story-iterations`, listed in step 6, not a question.

## References

- `references/gap-catalogue.md` — the twelve families of functional holes, the question
  that exposes each one, and generic examples.
