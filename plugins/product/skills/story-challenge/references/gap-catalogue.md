# Gap catalogue — twelve families of functional holes

Walk every family. For each: the question that exposes the hole, what a real hole looks
like, and the kind of answer to propose. Examples use a neutral domain: a back office where
an operator manages a product's **warranty** (duration, start date, provider name).

## 1. Scope boundary

**Ask:** which objects does the story apply to, and what happens to the others?

- the objects **outside** the scope: is the new block hidden, shown read-only, absent?
- an object that **changes category** after the data was entered (a product moves out of
  the warranty-eligible range): is its warranty kept, hidden, deleted?

**Hole:** "applies only to eligible products", with no word on a product that stops being
eligible. **Propose:** "the data is kept and hidden; it reappears if the product becomes
eligible again".

## 2. Actors and permissions

**Ask:** who may read, who may write, who may delete — and is anyone read-only?

**Hole:** the story names one role, the screen is shared by three. **Propose:** the role
matrix in one line per role.

## 3. Partial data

**Ask:** for a group of fields that belong together, list every fill combination — all,
none, each subset. Which ones are allowed at save?

**Hole:** "once a duration is entered, start date and provider become mandatory" says
nothing about a start date entered **without** a duration. **Propose:** one rule per
combination: refused with a message, or the orphan field is cleared, or allowed.

## 4. Data that existed before the story

**Ask:** what does the story do to records created before it?

- how they display (empty new fields, no invented default);
- whether a new mandatory rule **blocks saving an unrelated change** on them: an operator
  editing a product's name on a product with a legacy warranty and no start date — is the
  save refused?
- whether a bulk catch-up is expected, and by whom.

**Hole:** the most frequent and the most expensive one: the story is written for new data,
production holds old data. **Propose:** "the new controls apply only when the warranty
block itself is modified" or "the save is refused until completed", stated explicitly.

## 5. Boundaries and formats

**Ask:** for every value, the limits and the odd inputs.

- equality at every comparison (`≤` or `<`?), zero, negative, decimals and their rounding;
- dates: today included? whose timezone? a date far in the past?
- text: whitespace only, leading/trailing spaces, paste beyond the limit, line breaks,
  emojis;
- a number typed with the other locale's separator.

**Propose:** one line per boundary, in the criteria table.

## 6. Rules between fields

**Ask:** when a rule compares two values, **which** value exactly, **when** is it
re-evaluated, and in **which order** can the user type them?

**Hole:** "the price must not exceed the reference" — which price, when several exist
(tax included or not, promotional, per channel)? Re-evaluated when the *other* field
changes too? **Propose:** name the value and the triggers.

## 7. Lifecycle

**Ask:** for each piece of data: create, read, update, delete — and the partial versions:
delete one field of a group, empty then refill, cancel an unsaved change.

**Hole:** deleting the main field is described, deleting a secondary field is not.
**Propose:** the per-field result in a table.

## 8. Other writers

**Ask:** what else writes this data besides the screen of the story? An import, an API, a
batch, another screen, a synchronisation with another system.

- do the new rules apply to them as well?
- what happens to a line they send that breaks a rule: refused, accepted and flagged,
  accepted silently?

**Hole:** the screen refuses an inconsistent value that the nightly import writes anyway.
**Propose:** "the rule is a property of the data: every writer obeys it; a refused import
line is reported in the import result".

## 9. Downstream readers

**Ask:** who uses this data once saved? Exports, another application, a customer-facing
display, a report. Does a change reach them, and when? Is the previous value kept
(history, audit: who changed what, when)?

**Hole:** "reference information" with no reader named: nobody can tell what "reliable"
means. **Propose:** name the reader, or put it out of scope.

## 10. Feedback to the user

**Ask:** for every refused case — which message, where, until when?

- two failures at once: one message or two?
- a disabled button: what exactly re-enables it? Correcting the faulty field only, or any
  change?
- a rule whose message is "pending the design": the criterion cannot be written yet.

**Propose:** the exact message per case, and the re-enable trigger.

## 11. Testable within this story

**Ask:** can every criterion be observed once **this story alone** has shipped?

**Hole:** an access-rights story whose criteria are checked on screens delivered by four
other stories. It can only be validated last, so it blocks nothing and proves nothing.
**Propose:** recentre it on what it delivers itself — "the rights can be configured" and
"they reach the applications that consume them" — and move the screen-level checks to the
stories that build the screens.

## 12. Internal coherence

**Ask:** do the parts of the ticket say the same thing?

- the user-story sentence lists actions (create, edit, delete) that the rules do not cover,
  or the reverse (a rule on *read* the sentence omits);
- the same message written differently in a rule and in its criterion;
- a rule with no criterion, a criterion proving no rule;
- a rule marked pending while its criterion is written as final;
- the description and the mock-up disagree (placement, label, mandatory marker).

**Severity:** always **incohérence** — the PO picks which version is true.
