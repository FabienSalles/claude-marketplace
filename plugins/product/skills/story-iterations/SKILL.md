---
name: story-iterations
description: "ACTIVATE when a refined user story or Jira US must get its coarse-grained iterations in the ticketing tool: is it too big, should it become several stories, which sub-tasks, in which launch order, behind which flag. ACTIVATE for 'US trop grosse', 'à spliter', 'sous-tâches', 'découpage de l'US', 'ordre de lancement', 'front back', 'BC break', 'feature flag sur l'US', '8 points', 'itérations grosse maille'. Gives a size verdict from signals, then either a vertical split into stories or ordered sub-tasks, each with its delivery strategy from product:delivery and the cross-story order. No file list, no technical design. DO NOT use for: finding functional holes (see product:story-challenge), slicing a spec into a developer's executable plan (see goal:plan and product:vertical-slice)."
---

# Story iterations — size verdict, then stories or sub-tasks, in launch order

> Companion skills: **`product:story-challenge`** runs first and closes the functional
> holes; **`product:vertical-slice`** supplies the splitting techniques;
> **`product:delivery`** decides how each piece ships. This skill applies them at the
> **ticket** level, for a team, at coarse grain.

## The premise

In refinement, three questions come up on every story and are answered by instinct:

1. **Is it too big?** — "8, à spliter".
2. **If not, in what pieces does the team build it?** — the sub-tasks, usually front and back.
3. **In what order do the pieces reach production** without breaking what exists or
   blocking on each other — "commencer par le back", "le flag d'abord", "les contrôles
   ensuite".

This skill answers the three explicitly, in the ticket, at the grain a team discusses:
one line of intent per piece, the rules it carries, how it ships, what it waits for. The
technical design stays with the developer who takes the piece (in the `goal` workflow,
`/goal:spec` then `/goal:plan`).

## Story or sub-task: two different cuts

| | Split into **stories** | Cut into **sub-tasks** |
|---|---|---|
| when | the story is too big (step 2) | the story is the right size |
| each piece | is **vertical**: shippable and valuable alone | is a **mergeable increment** of one story |
| per layer allowed? | **last resort only**, with a warning (step 3c) — a back story and a front story are horizontal slicing (`product:vertical-slice`, anti-patterns) | **yes**, if the team works that way — provided the order keeps every merge deployable (step 5) |
| estimate | each story is estimated by the team | the story carries the estimate |

Never use sub-tasks to hide a story that is too big. Turning per-layer sub-tasks into
stories is the last resort of step 3c, never the first proposal.

## Procedure

### 1. Start from a challenged story

Run `product:story-challenge` first if it has not run. Blocking questions still open are
**preconditions**: list them at the top of the proposal; the pieces that depend on their
answer are marked as such, never guessed.

### 2. Give the size verdict

Read the signals; each one points to a split axis (`product:vertical-slice` step 2).

| Signal | Points to |
|---|---|
| the team's estimate is at or above its split threshold (read it in the comments; ask if unknown — never assume a number) | split, axis from the other signals |
| a block of rules can ship later without making the rest false (controls, edge cases, legacy data) | Rules / Simple-Complex |
| several **writers** (screen, import, API) or several **actors** | Entry methods / Roles |
| CRUD where *create + read* already carries value, *edit / delete* can follow | Operations |
| rules marked pending an input (design, decision, another team) | the pending part goes last, or in its own story |
| criteria only observable once other stories ship | recentre, don't split (`story-challenge` catalogue §11) |
| front and back each carry several days with a contract between them | **sub-tasks**, not stories — unless one side ships value alone |

Verdict, one line: **« taille OK — découpage en sous-tâches »** or **« trop grosse — N US »**,
with the signal that decided it.

### 3a. Too big: split into stories

Apply `product:vertical-slice` steps 1, 2 and 5 (core complexity, techniques, choose and
verify against INVEST). At ticket level, for each new story:

- **title** in the project's naming convention (copy the existing tickets' prefix pattern);
- **value**: what is true for the user once it alone ships;
- **rules taken** from the original (`R1, R4…`) — every rule lands in exactly one story;
- **delivery** (step 4).

Watch the **"everything but the controls, then the controls"** split: it is valid only if
the first story can ship without letting bad data in. Either the controls that protect data
integrity stay in the first story (only UX comfort is deferred), or the first story ships
behind a flag that stays off until the controls land. Say which.

Each new story then goes through this skill again for its own sub-tasks.

### 3c. Last resort: one story per layer, released together

When the team proposes a front story and a back story, **challenge it first**: present the
best vertical split found in 3a, and the axis it uses. The per-layer split is acceptable
only when both hold:

- no vertical split carries value on its own — every candidate needs the other half to be
  usable;
- the team is organised by layer (separate people, boards or estimates), so one vertical
  story would sit half-blocked anyway.

Then keep it, under three conditions written in the proposal:

1. **one release flag shared by both stories**, off until both are merged — neither ships
   behaviour alone;
2. the **contract story first** (usually the back), additive, so the other merges against
   something real instead of a mock;
3. a **warning line**, verbatim in the comment: « ⚠ Découpage horizontal : aucune des deux
   US n'apporte de valeur seule ; la valeur n'arrive qu'à l'activation du flag, une fois
   les deux livrées. Retenu faute de découpage vertical acceptable : <raison>. » — in the
   ticket's language, with the reason filled.

The warning is the point: it keeps the trade-off visible to whoever reads the board, instead
of two stories that look independent and are not.

### 3b. Right size: cut into sub-tasks

A sub-task is one **mergeable, deployable** increment: after it merges, production still
works, with the new behaviour inactive or partial. Per sub-task:

| Field | Content |
|---|---|
| **title** | verb + outcome, in the team's words |
| **intent** | one sentence, no file, class or endpoint name |
| **rules** | the story rules it makes true (`R2, R6`) |
| **delivery** | additive · behind flag `<what it hides>` · expand/contract · **BC break: <who breaks>** |
| **waits for** | the sub-tasks or other stories it needs merged first |

Typical shape when a contract separates two layers — reorder it to the story, never apply it
blindly:

1. data and contract, **additive** — the new fields exist, optional, the existing callers
   are untouched;
2. the rules enforced where the data is written — they now bind every writer;
3. the screen, **behind a release flag** off by default;
4. the screen's own controls and messages;
5. **activation** — flip the flag: a product decision, a line in the proposal, not a dev
   sub-task;
6. **cleanup** — remove the flag and the old path: a separate ticket with its trigger
   (`product:delivery` §4), never a sub-task of this story.

### 4. Name the delivery strategy of each piece

Classify with `product:delivery` step 1. At ticket level, the cases that recur:

- **a field becomes mandatory on an existing contract** — every current writer that does not
  send it breaks (an import, another screen). Accept it optional first, enforce once the
  writers follow, or name the break and its consumers.
- **an existing field moves or changes meaning** — the old location's readers break; keep
  both until they move.
- **a permission is enforced before it is granted** — the users lose access at deploy.
  Grant first (configuration, roles), enforce after.
- **existing data does not satisfy a new rule** — decide (with the PO, through
  `story-challenge` §4) whether the rule applies to it, before any piece enforces it.
- **a visible change on a shared screen** — release flag, off by default.

For a flag, say only **what** it hides and **who** flips it; the mechanism is the
developer's choice (`product:delivery` §2).

### 5. Write the launch order

One ordered list covering this story's pieces **and** the other stories they depend on or
unblock: merge order, then release order (flag flips, configuration in each environment,
communication to users). Mark the pieces that can run **in parallel** — after the contract
piece, front and back usually can.

A per-layer cut is acceptable only if this order holds: **no merge leaves production
broken or exposes a half-built behaviour**.

### 6. Estimates

Never fill story points. Relay the estimates already written in the comments, and flag the
ones that do not add up (the parts exceed the whole, a split whose pieces each carry the
original estimate).

### 7. Publish in the ticket

One comment, in the ticket's language, through the tracker's skill and its preview:

1. preconditions (open blocking questions), if any;
2. the verdict line;
3. the stories **or** the sub-tasks table;
4. the launch order.

Then, **only after an explicit yes**, create the stories or sub-tasks through the
tracker's skill — one preview for the batch, each piece's text taken from its table row
plus its rules and criteria copied from the story (a sub-task carries what it must make
true). Never estimate, never assign a sprint unless the user gives it.

## Self-check before the preview

- [ ] Every rule of the story lands in exactly one story or sub-task.
- [ ] Every piece names its delivery strategy; every BC break names who breaks.
- [ ] After each merge in the launch order, production works.
- [ ] Stories are vertical, or per layer through step 3c with its shared flag and warning
      after a vertical split was proposed and refused.
- [ ] No cleanup sub-task, no activation sub-task: activation is a release step, cleanup
      a follow-up ticket.
- [ ] No file, class, table or endpoint name.

## Anti-patterns

- **The front story and the back story, unannounced** — horizontal slicing with story
  labels. Sub-tasks of one story or vertical stories first; per-layer stories only through
  step 3c, with its shared flag and its warning.
- **The integration sub-task** — "wire the front to the back" at the end: the risk lands
  last. The contract goes first.
- **Controls deferred, flag forgotten** — the nominal piece ships without the controls and
  without a flag: bad data enters production during the gap.
- **The technical plan in the ticket** — file lists, migrations, class names. That is the
  developer's plan (`goal:plan`), written when the piece is taken.
- **Splitting on the estimate alone** — "8 so split" without an axis gives two stories that
  each need the other.

## References

- `references/patterns.md` — the recurring refinement comments and the cut each one calls
  for, with generic examples.
