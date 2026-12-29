---
name: review-followup
description: "ACTIVATE when review findings that will not be fixed in their PR or MR (merged anyway, out of scope, deferred) must be dispatched into a backlog — comments on existing tickets, a follow-up hub, child tasks. ACTIVATE for 'référencer dans Jira', 'suivi post-merge', 'épic des écarts', 'rattacher aux US', 'trier mes todo selon le backlog', 'track these findings', 'follow-up tickets'. Covers the inventory as a contract, reading ticket scope before routing, re-verifying each gap in the code, one subject per ticket, the comment format (today's behaviour, then defect, effect, fix), idempotent writes and the full mapping report. DO NOT use for: the review itself, writing a story from scratch (see product:story-writing)."
---

# Review follow-up — every finding lands once, where a reader of the backlog will find it

> Companion skills: **`product:story-writing`** writes a ticket from scratch;
> **`product:story-challenge`** finds holes in a story. This skill moves findings that
> already exist into tickets that already exist, or into a small hub when none fits.
> Tracker specifics (fields, markup, API, team rules) live in a tracker skill of the
> project; this one is the method.

A review produced findings; the change merges without them. Each finding must land in
exactly one place, written so that someone who never saw the review understands it.

## 1. Inventory: the count is the contract

Number every finding, each with its proof (`file:line` on the reviewed head). At the end,
each one is **tracked** (comment or task), **noted** without a ticket (an open question,
written in the hub), or **dropped** with a one-line reason. The three counts add up to the
inventory; a finding missing from all three is lost.

## 2. Read the backlog before routing

- For every candidate ticket, read its rules and acceptance criteria, its parent and its
  planning. The title is not enough to decide scope.
- Ask which tickets are planned. Never infer planning from a parent epic: a ticket under a
  planned epic can still be out of the plan, and the hub must not pretend otherwise.
- Ask what the user already plans elsewhere. A finding they will handle later (« on le
  rajoutera plus tard », « already planned next iteration ») is dropped, not duplicated.

## 3. Verify the current behaviour before calling it a gap

Re-read the code for each finding you route, on the merged head. « The edit publishes
nothing » was wrong once: the edit called a webhook, which settled the point. A gap you
have not re-read is a question, written « To confirm: … ».

## 4. Route by scope, one subject per ticket

| Rule | Example |
|---|---|
| A finding goes to an existing ticket only if that ticket's rules or criteria touch the same behaviour. Touching the same code is not enough. | « history written with author `system` » does not belong on a permissions story; it goes on the history ticket. |
| A finding that mixes two subjects is split. | « author read from the request body » (authentication) and « history author lost » (history) went to two tickets. |
| No ticket covers it: child task of the hub. | a field read from the wrong column → its own task, which `blocks` the ticket it would break. |
| A merge condition (red CI, rebase) or a question to the PO is not a ticket. | Noted in the hub, or dropped with its reason. |

## 5. The hub

One follow-up item, the only place that holds the whole map:

- what was merged, that findings remain, which one is planned, how the rest is handled;
- the defects grouped in plain words;
- the table **finding → ticket**, updated whenever a finding moves;
- the saved query that lists every linked ticket and child task.

Give it no parent and no planning unless the user says the work is planned. Link it to
every ticket that receives a comment; child tasks have it as parent; use a blocking link
when a finding is a prerequisite of another ticket.

## 6. Comment format

```
<Source: review of PR/MR link (subject)>, full map in <HUB>. <Verb>[, <condition>]:

Today, <how the code works now: the flow and the classes involved>.
- <Short defect title, bold>. <Concrete, observable effect>. Fix: <fix>.
- <Next defect> …

<If <condition>, the point falls away with it.>
```

The verb says what the ticket owner is asked to do:

| Verb | When |
|---|---|
| cover it in this ticket | the ticket is planned and its scope is the finding |
| remove it on the way | the ticket is not planned for it; fix it while touching that code |
| add it to change n | the ticket already plans its changes |

- Explain the mechanism before the defect. Never a bare list of class names and flags.
- Explain every term a reader may not know: « amplification » became « one identity-server
  call per request with wrong credentials »; `timeout` became « inactivity, not total
  duration ».
- Name the test that freezes the wrong behaviour when there is one.
- Uncertain parts start with « To confirm: ».
- No internal review numbering (« point 18 »): it means nothing outside the review file.
- Group a long comment under bold headings (*Computation*, *Propagation*, *Layout*).
- Write in the team's language and the tracker's markup.

## 7. Preview, then write idempotently

- Preview the hub, each task and **the exact text of every comment**, plus links and table
  changes, in one message; wait for an explicit yes. A change asked in reply gets a new
  preview.
- Find your own comment by a stable marker (the « full map in <HUB> » phrase) and edit it;
  never post a second one. Check a link exists before creating it.
- Re-read each written comment and compare it with the text sent.

## 8. Report: the full mapping, not the ticket count

Answer with the table of every finding → destination, then the noted and dropped ones with
their reason, then the query. « One hub and three tasks » alone reads as findings lost.

## Mistakes this skill prevents

| Seen | Instead |
|---|---|
| One-line bullets the user could not understand (« the check has no `max_duration` nor rate limit ») | « Today, … » then defect, effect, fix |
| Authorship and history parked on a permissions story | route by the ticket's criteria; split the finding |
| « The edit publishes nothing » without checking | re-read the code: it called the webhook |
| Hub attached to a planned epic | no parent while the work is unplanned |
| Comments proposed for findings already planned elsewhere | ask first, drop them |
| Reporting only what was created | full finding → destination table |
