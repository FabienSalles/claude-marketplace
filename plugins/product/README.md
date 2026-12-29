# product

**Product delivery discipline**: how a functional spec becomes a sequence of thin
slices, and how each slice reaches production without waiting for the others.

Seven skills:

| Skill | Answers | Read it when |
|---|---|---|
| [`vertical-slice`](skills/vertical-slice/SKILL.md) | *What goes in each iteration?* | you are about to write a list of iterations |
| [`delivery`](skills/delivery/SKILL.md) | *How does this iteration ship while the rest is unfinished?* | an iteration touches behaviour that already exists |
| [`story-writing`](skills/story-writing/SKILL.md) | *How does it read, for the PO and for the developer?* | you write or rewrite a story, an epic or an analysis |
| [`grill-adversarial`](skills/grill-adversarial/SKILL.md) | *Which states, invariants and transitions did nobody enumerate?* | a plan, a spec or a story lands in a dense zone, before anything is frozen |
| [`story-challenge`](skills/story-challenge/SKILL.md) | *What does the ticket not say yet?* | a story reaches refinement and the team must not discover its holes during development |
| [`story-iterations`](skills/story-iterations/SKILL.md) | *Too big? Which pieces, in which launch order?* | a refined story needs its split or its sub-tasks in the tracker |
| [`review-followup`](skills/review-followup/SKILL.md) | *Where does each finding left out of a merged change go?* | a change merges with review findings still open and they must reach the backlog |

They are deliberately separate and mutually referential: a slice you cannot ship is not a
slice, and a delivery strategy with nothing to deliver is theatre.

## vertical-slice

17 splitting techniques (SPIDR, the Humanizing Work catalogue, hamburger, elephant
carpaccio, conjunctions, roles, entry methods, branch by abstraction…) plus (the actual
point) a **selection procedure**:

1. name the **core complexity** (paths? rules? data? workflow? an unknown?)
2. pick the techniques that isolate it, and **combine** them (real features slice on two
   axes)
3. apply the **technical constraints** (migrations, contracts, legacy seams, deploy
   coupling): they reorder and merge slices
4. adapt granularity to the **execution mode**: reviewing each diff yourself vs
   a gated agent running unattended are not the same slice size, ordering or acceptance
5. choose between candidate splits (80/20 test, comparable sizes, earliest feedback) and
   verify against INVEST

Plus the anti-patterns that produce fake slices (horizontal splits, the integration
slice, the technical enabler, the spike that ships) and the three objections that always
come up in refinement, with what they actually mean.

Full catalogue: [`references/techniques.md`](skills/vertical-slice/references/techniques.md).

## delivery

Separating **deploy** from **release**, then the four moves that make it real:

- **Flag it**: the four toggle types, and the cheapest mechanism that fits *this*
  project (env var → runtime config → per-user setting → flag platform). No default
  answer, and a SaaS platform for a solo project is as wrong as a constant for a
  multi-tenant one. [`references/feature-flags.md`](skills/delivery/references/feature-flags.md)
- **Make it additive**: never break an existing consumer in the deploy that introduces
  its replacement. Expand/contract, additive contracts, tolerant reader, branch by
  abstraction, strangler fig, dark launch / parallel run / canary.
  [`references/additive-change.md`](skills/delivery/references/additive-change.md)
- **Clean up**: the removal slice, with a **trigger condition** and evidence that the
  old path is dead. Cleanup that lives as an intention never happens.
  [`references/cleanup.md`](skills/delivery/references/cleanup.md)
- **Adapt to the mode**: in an autonomous run the flag defaults to off and the agent
  never flips it, additive and removal never share a slice, and cleanup moves to a
  follow-up plan because its trigger depends on production evidence no agent can observe.

## story-writing

One document, two readers. A **business part** a PO reads in two minutes, in a fixed order
(status, problem, expected outcome, functional solution as numbered rules, one acceptance
criterion per rule, out of scope, dependencies), with no technical name in it. Below a
separator, a **technical annex** that keeps every finding of the analysis (where it lives,
who writes what and when, the evidence with its date) so nobody redoes the investigation.
Works at coarse grain (epic, deferred subject) without splitting, and reuses the
conjunction and acceptance-criteria rules of `vertical-slice` to keep rules and criteria
one-to-one. Template: [`references/template.md`](skills/story-writing/references/template.md).

## grill-adversarial

Generates the branches a normal grill never raises: names the states, extracts the
invariants with their owner, walks the `(state × action)` matrix as a hostile user, and
turns every hole into a testable rule. Runs inside `goal:spec` (it writes into the
functional contract) or `story-challenge` (its holes become questions in the ticket).

## story-challenge

Reads a ticket **and its comments**, walks a catalogue of twelve families of functional
holes (scope boundary, partial data, data that existed before, other writers such as an
import, rules between fields, feedback, criteria the story cannot prove alone, internal
coherence…), runs `grill-adversarial` on dense zones, and posts **one comment**:
numbered questions, each tied to a rule, with a proposed answer and a severity. Functional
only: no technical solution reaches the PO. Catalogue:
[`references/gap-catalogue.md`](skills/story-challenge/references/gap-catalogue.md).

## story-iterations

Applies `vertical-slice` and `delivery` at the **ticket** level: a size verdict from
signals, then either a vertical split into stories or ordered sub-tasks (per layer allowed,
provided every merge stays deployable), each with its delivery strategy (additive, flag,
named BC break), and a launch order across the story and its neighbours. Activation is a
release step, cleanup a follow-up ticket, the technical design the developer's. Recurring
refinement comments and the cut each calls for:
[`references/patterns.md`](skills/story-iterations/references/patterns.md).

## review-followup

Moves the findings a merged change left open into the backlog, each exactly once: an
inventory whose tracked, noted and dropped counts add up, the scope of each candidate ticket
read before routing, every gap re-verified in the code, one subject per ticket, a hub that
holds the finding → ticket map, and comments that explain today's behaviour before each
defect, its effect and its fix. Tracker specifics stay in the project's tracker skill.

## Typical uses

- refining a Jira US in a grooming session
- challenging a ticket before a PBR, then proposing its sub-tasks and launch order
- deciding whether a change needs a flag before opening the PR
- planning a legacy migration you intend to ship weekly rather than at the end
- arguing, with something better than instinct, that a story *is* splittable
