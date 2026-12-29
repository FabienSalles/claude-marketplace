# Refinement patterns — the comment heard, the cut it calls for

Recurring refinement comments, what they actually signal, and the proposal to write. The
examples use a neutral domain (a back office managing products and their warranties).

## 1. "The criteria touch the screens, but we need every other story to validate them"

**Signal:** a story whose acceptance lives in other stories' deliverables — typically
access rights, configuration or a shared reference list. It can only be validated last.

**Cut:** recentre, don't split. The story proves what it delivers itself:

- the rights can be configured where they are managed;
- they reach the applications that consume them.

The screen-level checks ("an operator without the role does not see the button") move to
the stories that build those screens, each as one more criterion.

**Launch order:** this story first — it unblocks the others' criteria.

## 2. "Estimated 8: 3 front, 5 back. If you split, start with the back"

**Signal:** a contract between two layers, each side carrying real work. Neither side ships
value alone, so this is **not** two stories.

**Cut:** sub-tasks of one story, ordered so each merge is deployable:

| # | Sub-task | Delivery | Waits for |
|---|---|---|---|
| 1 | Accept the new data on the existing contract | additive, optional fields | — |
| 2 | Enforce the rules where the data is written | additive (new data only) | 1 |
| 3 | Show the block on the screen | release flag, off | 1 |
| 4 | Screen controls and messages | behind the same flag | 2, 3 |

Release: flag on once 4 is merged and checked by the PO. 2 and 3 run in parallel.

If the protected endpoints are shared with other screens, a step 0 appears: **grant before
enforce** (pattern 4).

If the team still wants **two stories**, one per layer: propose a vertical split first; if
none carries value alone, keep the two stories under one shared flag, back first, with the
warning of `SKILL.md` step 3c.

## 3. "8, to split. Everything but the controls, then the controls: 5 + 3"

**Signal:** Rules axis (Simple/Complex): the nominal path carries value, the controls refine
it.

**Cut:** two stories — valid only if the gap between them cannot let bad data in. Write
which of the two holds:

- the **integrity** controls (refusing data the rest of the system cannot handle) stay in
  the first story, only the comfort controls (inline messages, formatting help) move to the
  second; or
- the first story ships behind a release flag that stays off until the second lands.

For an import: the first story imports the nominal lines; the second adds per-line
rejections and the rejection report. Without one of the two guards, the first story imports
invalid lines into production.

## 4. "Apply the permissions to the endpoints the screen uses"

**Signal:** enforcing a permission is a **breaking change** for every user not yet granted
it.

**Cut and order:** grant (roles, mapping, in every environment) → deploy the check in
observe mode or behind a flag → enforce. Name who flips it and when.

## 5. "What if the secondary field is filled without the main one?"

**Signal:** a functional hole, not a slicing question. Send it back to
`product:story-challenge` (catalogue §3) as a blocking question; the pieces carrying that
rule wait for the answer.

## 6. "Do we duplicate the rule engine on the back?"

**Signal:** a technical design question raised during refinement. It does not change the
cut; record it as a question for the developer who takes the back piece, not as a sub-task.
If the answer may change the estimate, say so next to the estimate.
