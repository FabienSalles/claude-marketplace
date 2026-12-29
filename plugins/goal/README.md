# goal: an agent writes the code, a program decides whether it ships

Most autonomous coding loops stop when the tests pass. That is the problem: **when the only stop
condition is *the test passes*, editing the test is a valid way to stop.**

This plugin removes that. A plan declares, per slice, the exact command that proves it done, the
files it may touch, and how many diff lines it may spend. The plan is then hashed and frozen.
From there, a **program**, not a prompt, judges each slice by running the declared command and
reading its exit code. That program is the only thing in the system allowed to commit.

## What no other harness does

No single mechanism here is unique any more: a program judging by exit code, a hash-frozen plan,
a declared-paths allowlist and a test counterfactual each have an independent implementation
somewhere in the 2026 field. **The conjunction has not turned up anywhere**, and the first two
rows below have no independent implementation at all:

- **A *numeric* per-slice diff budget.** Each slice halts if it touches an undeclared file or
  outgrows its declared diff line count. Not advice, a refusal. The blast radius is a number.
- **The judge is also the sole committer.** A deterministic program (exit code, declared paths,
  diff budget, secret scan) verifies, commits and ticks inside one process the writing agent
  cannot reach. No commit exists that a program did not verify.
- **The pull request stays shippable at every slice.** A slice reaches the pull request only
  after the gate has proven it green on the branch; the plugin does not push and let CI find out.
  A run that stops at 3 slices of 15 leaves 3 commits you can put in production, with no breaking
  change the plan did not choose (see the delivery strategy in step 2 below).
- **The counterfactual test.** Before accepting a slice, the gate sets the implementation aside
  and runs the test again. If the test still passes, the slice is refused: it proved nothing.
- **A plan that lives.** At every checkpoint the plan is reconciled against what actually changed
  in the code, so the plan you resume from tomorrow describes the repository as it is. The
  checkboxes are the entire run state, so a killed run resumes at the first unticked box.

The full survey (thirteen mechanisms across eight harnesses read in depth, including the rows
where this plugin loses) is [`docs/comparison.md`](docs/comparison.md).

## Four steps, from ticket to pull request

| Step | You run | What it buys you |
|---|---|---|
| 1 | `/goal:spec <source>` | The ticket becomes a **functional contract**. Any source (Jira via MCP, a GitHub issue, a file, pasted text) is normalised, then grilled: every functional gap, ambiguity or unstated rule becomes a question asked *now*, and every business rule an observable criterion. Opt in and [`grill-adversarial`](skills/grill-adversarial/SKILL.md) attacks the story instead of completing it (the case the ticket forgot, the rule that contradicts another), so holes surface while they are still questions, not bugs in a landed slice |
| 2 | `/goal:plan <source>` | Every criterion is **mapped to the command that proves it**. The work is cut into independently shippable slices with [`product:vertical-slice`](../product/skills/vertical-slice/SKILL.md), and each slice gets a delivery strategy with [`product:delivery`](../product/skills/delivery/SKILL.md): a breaking change accepted and named, or an additive change with a cleanup slice scheduled behind it. The mode is chosen, and the plan is hashed and frozen on a feature branch |
| 3 · `manual` | `/goal` + `/goal:next` | **One slice per session, you read every diff.** `/goal:next` does not trust the checkbox: it re-runs the finished slice's acceptance commands from scratch, reconciles the plan against the real code, then hands you the next instruction. This is where your skills sharpen. Autonomy is not declared, it is prepared here |
| 4 · `commit+pr` | `/goal:supervise [plan]` | **The whole plan, unattended.** One fresh implementer per slice, a gate verdict on each, a pull request that stays shippable from the first landed slice, a halt classified and repaired or discarded *once*, and every run audited to improve the workflow |

Two extra commands frame the path: `/goal:tickets <chantier>` upstream, when an initiative is too
big for one spec (ticket 1 detailed, the rest deliberately one-liners), and the runner's own
auditors downstream (see [the components table](#what-the-plugin-ships)).

**Steps 1–2 are deliberately not automated.** The ambiguity a source leaves cannot be lifted from
inside a run: an unattended implementer resolves it by guessing, and the guess surfaces thirty
turns later as work to throw away. The grill is the one place a human is load-bearing, for
minutes rather than hours.

**→ [`docs/walkthrough.md`](docs/walkthrough.md) is every step of all of this, with the concrete
reason for each one.**

## Two modes, and you pick one per plan

Asked during `/goal:plan`, **before** the work is split, because it changes how the work is split.

|  | `manual` | `commit+pr` |
|---|---|---|
| Who judges a slice | you, reading the diff | `goal-gate.ts`, by exit code |
| Who commits | you | the gate, and only the gate |
| Slice size | fine: one reviewable diff | coarser: one verifiable unit |
| You run | `/goal` then `/goal:next`, per slice | `/goal:supervise`, once |
| Pushes, opens a PR | never | yes, as it lands |
| Catch a mistake | at the next slice | at the pull request |
| Needs a `Remote:` line | no | yes, and it is never guessed |

**`manual` is the default**, and the right choice on unfamiliar code, on anything delicate, and
the first few times you use the plugin at all. Claude never commits, never pushes, never opens a
pull request. **Nothing is ever staged for you**, deliberately: staging is your review step, and
tidying the tree "to make it safe" would remove the very thing you were about to look at. The
handoff `/goal:next` emits lands on your clipboard, so it survives clearing the session. You
correct each slice at the moment it is cheap to correct: the blast radius of a bad slice is that
slice.

**`commit+pr` is where you hand over the whole feature and leave**, overnight or over lunch.
Every guarantee in this README is doing its work here, because you are not there to catch
anything. A run that stops at 3 slices of 15 still leaves a pull request you can merge and
deliver, not a local branch. The blast radius of a bad *plan* is the whole run, which is exactly
why the plan is grilled and frozen before anything starts.

Switching later means editing the `Policy:` line in the plan. The runner **refuses a `manual` plan
outright** rather than quietly committing under a policy that says it may not.
The `Policy:` line is a closed set, `manual`, `commit` or `commit+pr`: any other value is refused at
preflight, naming the legal ones. Under `commit` the run's last line says why nothing was pushed.

## Quick start

Both modes share the same first step: the plan.

```bash
cd ~/projects/<repo>

claude
> /goal:spec CT-1234    # the functional contract: Jira via MCP, a GitHub issue, a file, or 'inline'
> /goal:plan CT-1234    # the technical grill, the mode, then the locked plan on a feature branch
```

Then, from the branch the plan locked:

**Under `manual`**: one slice per session, and you review between them.

```text
> /goal <paste the handoff /goal:plan just gave you>
> /goal:next                       # verifies, reconciles, hands you the next one
```

**Under `commit+pr`**: the whole plan, once.

```text
> /goal:supervise <plans>/<work-id>-spec.md
```

Exit `0` landed · `1` the gate refused a slice · `2` refused before anything was attempted ·
`3` paused at a clean boundary, relaunch resumes there.

## Prerequisites

| Item | Needed for | Note |
|---|---|---|
| Node 24 | the runner and the gate | Types are stripped at run time, never checked; `npm run verify` runs `tsc --noEmit` and `eslint` (`strict-boolean-expressions`), as CI does, from the checks in `scripts/verify/checks.ts` |
| Clean tracked, ignored or external plan and git-ignored `<artifact-root>/runs/` (`.goal/runs/` by default) | every run | A tracked plan receives its gate-generated checkbox update in the same commit as the code. Failed staging or commit restores the plan and index without erasing implementation work. The run records must be out of git's sight too: the gate would read them as an undeclared scope leak. Ignore the records directory separately so planning-document versioning remains a Git choice |
| `betterleaks` or `gitleaks` | any push | The push is refused, not skipped, when neither is installed |
| `gh` authenticated | `Policy: commit+pr`, or a GitHub source | `gh auth login` |
| Atlassian MCP | a Jira source | Or paste with `inline` |

Optional plugins enhance and never gate: `pocock` (grill skills), `superpowers`
(`verification-before-completion`, `systematic-debugging`), `craft` and the language TDD packs.
The commands fall back to inlined behaviour when they are absent.

## Why you can leave it

Autonomy is only worth having if walking away is reasonable. That is what the harness buys:

- **The run spends its own time, not yours.** Your judgment is load-bearing for minutes (the
  grill, the plan, the mode) and the slices land while you are in another session, or asleep.
- **It verifies without getting tired.** Nine refusals before a byte is written, a base sweep,
  then per slice: the declared command replayed, the declared paths enforced, the diff budget
  counted, the test proven to bite, a secret scan before any push. A pace no human review
  sustains.
- **Every freedom is bounded by a refusal.** An agent left alone optimizes for finishing; here
  you are not releasing a model into the wild. You are handing a frozen plan to a program that
  refuses whatever the plan did not declare. Unattended never means unwatched.
- **A run you can kill.** It survives a killed process, a quota window, and an auto-updater that
  shuts down every Claude Code instance mid-slice. Checkboxes are the whole state; a relaunch
  tomorrow resumes at the first unticked box.
- **Something readable, and deliverable, at every stop.** A draft pull request is opened at the
  first landed slice and rewritten by each one after it. A halted run leaves work a human can
  open and merge, not a local branch nobody can see.
- **You were not there, and it does not matter.** Every stage is timed into a JSON event stream;
  an auditor writes a report naming what halted the run and which failures recur across earlier
  runs; an advisory reviewer reads the result with eyes the gate does not have. It has caught a
  real defect the gate structurally could not see.

## What the barriers actually hold

Each of these is a real mechanism with a real edge. Stated here so nobody plans against a
guarantee narrower than its slogan.

- **No commit the gate did not verify.** This holds per slice, absolutely. At run level it is
  narrower: slices publish as they land, so a global Definition-of-Done refusal arrives with the
  earlier slices already pushed. The **last** slice's push is held behind that barrier, so a
  single-slice run publishes nothing before it passes.
- **The implementer cannot commit, push or stash.** What enforces this is *detection*, not
  denial. Three snapshots bracket each session: the commit pointer, every ref including the stash,
  and the git directory's configuration and hooks. A permissions rule was tried and removed: it
  was read as a substring of raw JSON, which an `allow` entry satisfied just as well; it also
  restrained the developer's own session, and permissions are read at session start, so it
  described a future session and never the running one.
- **A test that passes without the implementation halts the slice**, unless the slice declares no
  `test_files`, which skips the check entirely. It proves the *new* test bites; **it does not
  prove a pre-existing test in the same files was not quietly weakened.**
- **The plan is hashed**, but the hash normalises ticks away, so un-ticking a finished slice would
  be invisible to it. A separate monotonicity check closes that, refusing a commit when the ticked
  set has shrunk since the run started.
- **The declared command is bounded by a 900-second wall clock; the implementer session is not.**
  There is no turn cap and no iteration ceiling. A session circling an impossible slice circles
  until the usage allowance runs out.
- **Nothing is read from GitHub except a pull request number and its state.** The one weak point is
  named: the reviewer agent holds `Bash`, so nothing mechanically stops it reading the pull request
  it posts to. There the invariant is prose again.

More, including the axes that are entirely empty: [`docs/comparison.md`](docs/comparison.md).

## What the plugin ships

| Component | Path | Role |
|---|---|---|
| [`/goal:tickets`](skills/tickets/SKILL.md) | `skills/` | Chantier → ordered backlog, elaborated just-in-time; opt-in GitHub milestone + issues |
| [`/goal:spec`](skills/spec/SKILL.md) | `skills/` | Any source → the functional contract; opt-in adversarial grill and GitHub issue |
| [`/goal:plan`](skills/plan/SKILL.md) | `skills/` | The technical grill → command-mapped DoD, slices, policy, remote → the locked plan on a branch |
| [`/goal:supervise`](skills/supervise/SKILL.md) | `skills/` | Launches the runner, classifies a halt, repairs or discards once. **Never exercised by a real run** |
| [`/goal:next`](skills/next/SKILL.md) | `skills/` | Manual-loop checkpoint: replay the DoD, reconcile plan against code, emit the next handoff |
| `goal-run.ts` + `run/*.ts` | `scripts/` + `src/run/` | The runner: the entry point plus its modules (preflight, sweep, lock, iteration, publish, close, report, among others) |
| `goal-gate.ts` + `gate/*.ts` | `scripts/` + `src/gate/` | The judge, and the only committer: the entry point plus its modules. Exit 0 runnable · 1 `HALT` with a reason · 2 misuse |
| `ports.ts` + `adapters/*.ts` | `src/` | The `AgentSessions` port (the runner names a role and a brief, and gets one normalized report back; Claude's adapter lives in `adapters/claude/`, and `tests/provider-neutral.test.ts` fails if a Claude token reappears in the runner), a test-only second adapter in `tests/support/test-agents.ts` that drives a run end to end, and the `CommandRunner`, `Clock` and `FileSystem` ports, and the real adapters that back them: every process spawn, wait and disk access in production code goes through one, so a rule is observable against a double instead of a repository fixture |
| `core/*.ts` | `src/core/` | The pure business rules (scope, bounds, commands, ticked, cross-iteration, never) the gate evaluates, plus verdict and preflight: no process, no clock, no disk |
| `transcripts.ts` · `digest.ts` | `src/` | Resolve a run's transcripts and compress them to a tool-call digest. `transcripts.ts` runs on every failed implementer attempt |
| `plan-guard.ts` | `src/` | Hashes every `gateN=`/`dodN=` line, plus whether each iteration's `test_files` is empty, so a supervised repair can prove it disarmed nothing. Nothing under `src/` calls it; only `/goal:supervise`'s prose asks a model to. **Never run** |
| `goal-run-implementer` · `goal-run-lens` · `goal-run-auditor` | `agents/` | Spawned by the runner: one implementer per slice, then an advisory lens and an auditor at close |
| `goal-run-reviewer` · `goal-session-auditor` | `agents/` | Post-publication review and transcript audit. **Never fired** |
| [`product:grill-adversarial`](../product/skills/grill-adversarial/SKILL.md) | *(plugin `product`)* | Opt-in, loaded during `/goal:spec`'s grill |
| [`product:vertical-slice`](../product/skills/vertical-slice/SKILL.md) · [`product:delivery`](../product/skills/delivery/SKILL.md) | *(plugin `product`)* | Loaded by `/goal:plan` to split the work and give each slice a shipping strategy |
| `tests/run.sh` | `tests/` | Runs every `tests/*.test.ts` file. Wraps `node --test` and additionally refuses a zero-pass run, an undeclared skip, and a missing summary (a bare `node --test` exits 0 on a glob matching nothing) |
| `tests/support/frozen.ts` · `tests/support/budget.ts` | `tests/support/` | `node tests/support/frozen.ts` checks that every test name in `tests/frozen-names.txt` (the names the 28 frozen files declared on `aef0e8d`) is declared exactly once across `tests/*.test.ts` and never skipped or todo'd, and names each one lost, renamed, skipped or duplicated. `node tests/support/budget.ts [--runs N] [--wall S] [--file S] [--test S] [--only <file>]` runs `run.sh` N times (default 3), refuses any run that is not green, and reports the median wall, the slowest file and the slowest test, failing on every one over its ceiling in seconds. CI runs it through `node scripts/verify.ts goal-gate` (`npm run verify` locally), whose ceiling lives in `scripts/verify/checks.ts` and applies on CI only (see `docs/open-questions.md` §8). A file's time is the sum of its tests' times, so process start-up is not in it |
| `done-criteria.template` · `goal-handoff.template` · `post-merge.template` | `templates/` | The DoD baseline, the handoff `/goal:next` fills, and the merge-day checklist. Printed, never executed |

The **work-id** generalises the old issue number: `issue-<N>` for a GitHub issue, the lowercased
key (`ct-1234`) for Jira, a slug for a file or inline source. New plans live at
`<plans>/<work-id>-spec.md`, using the resolver's absolute `plans` directory; a run's records go to
`<artifact-root>/runs/<work-id>/<run-id>/`: `.run.log`, `.run.jsonl`, `.run.session` and the
auditor's `report.md`. Locks live in `/tmp/goal-locks-<uid>/` (or `GOAL_LOCK_ROOT`), never beside the plan.
The artifact root comes from `GOAL_ROOT_PATH`: process/container environment, then the Git
project root's `.env.local`, then `.env`. Missing files are optional; absence of the variable
uses `.goal/`. A selected empty value, unreadable required source or unusable destination fails
instead of falling back. Relative paths resolve from the Git root; absolute paths and spaces
are supported. Environment-file values are parsed literally, without shell execution or
variable expansion, and unrelated variables are neither exported nor printed.

The run resolves its paths once at launch. Changing a project file affects the next launch,
while the active run's records and report links retain their original root. Ignore only the
in-repository `runs/` directory in the project `.gitignore`; an external root needs no repository exclusion. Do not ignore the whole
artifact root solely to hide run records.

Existing plans run in place when supplied by their explicit path, without migration. Old run
records are not consulted by default. Inspect an old work-id history explicitly with
`node plugins/goal/src/transcripts.ts <cwd> <plan> --runs-path <absolute-work-id-history-directory>`.
The override selects goal records only; Claude-native transcript storage remains unchanged.
The shared resolver is also callable as `node plugins/goal/src/artifacts.ts <project-directory>`;
it prints JSON containing only the project, root, plans, runs, source and supplied status.
All goal sessions and templates use this resolver. `<plans>` and `<runs>` denote its
absolute directories. Identifier discovery searches only `<plans>`; a miss asks for a
full path without searching an old directory. An explicit old plan stays in place;
new associated documents go in `<plans>` with `Source plan: <absolute selected plan path>`.
Locked commands and historical documents are never rewritten automatically.
During `/goal:spec`, `supplied: false` asks for `docs/goal/`, `.goal/` or a custom path,
then the developer's choice of `.env` or `.env.local`. Update only `GOAL_ROOT_PATH`,
preserving unrelated content, and pass the chosen value to the resolver for this session.
An effective process or file value suppresses the question; an invalid value fails.
Git ignore rules govern both the environment definition and planning-document versioning.
The plan's `Work-id:` header names the run and the expected branch when present; the file name
is the fallback only when the header is absent, and a branch refusal names both when they differ.

## Troubleshooting

Every row is a refusal the code can still reach today.

| Symptom | Cause | Fix |
|---|---|---|
| Exit 2, "the base is not green" | a command the plan holds every slice to already fails on the untouched tree | Fix the base. The sweep runs before a byte is written, so nothing needs undoing. The refusal ends with `declared by:` and every swept line that declares the command (`Iteration <n> gate<k>`, `the plan's Definition of Done dod<k>`); when one of them is a `dodN` line, it adds that a final-state check belongs in the `gate1` of the iteration that makes it true |
| Exit 2, "Policy is manual" | the runner has nowhere to put the work | That plan is for the manual loop: run it with `/goal` and `/goal:next`, or change the `Policy:` line |
| Exit 2, "the plan declares no Remote line" | never defaulted to `origin` | Write the remote on the plan. Guessing here pushes a fork's work to its parent |
| Exit 2, "could not fetch &lt;remote&gt;" | the declared remote (or `origin`) is unreachable: offline, bad URL, no access | Restore the connection or fix the URL, then relaunch. Every remote the branch is compared against is fetched by name in the run, so a stale ref is never read |
| Exit 2, "the branch is behind &lt;base&gt;" | the base moved after the branch was cut | Rebase, then relaunch. A green sweep against a stale base certifies nothing anyone will merge into |
| Exit 2, "the branch is behind &lt;parent-ref&gt;" on a `github.com` fork | the branch lacks commits of the fork's parent (`gh repo view` names it) | Rebase onto the parent's base. Also refused: a parent with no local remote (`git remote add upstream <url>`), unfetchable, or without the `PR base:` branch. `gh` unavailable warns under `commit`, refuses under `commit+pr` (`gh auth login`) |
| Exit 2, "no base resolves" | no `PR base:` resolves on the declared remote and neither `<remote>/HEAD` nor `origin/HEAD` exists, so there is nothing to compare the branch against | Declare `PR base:` in the plan, or run `git remote set-head <remote> -a`. The refusal lists the refs it tried |
| Exit 2, "another run holds this plan" | a lock in `/tmp/goal-locks-<uid>/` (or beside the plan, from an older version) survived a dead run | `node <plugin>/scripts/goal-gate.ts unlock <plan>` once you know the holder is gone |
| Exit 1, a slice was refused | the gate halted | The reason is in the run log and on the terminal. Reproduce it from the repo root: `node <plugin>/scripts/goal-gate.ts verify <plan> <n>` |
| Exit 3, "is not converging: paused after N attempt(s)" | the attempt ceiling `GOAL_RUN_QUOTA_MAX_RETRIES` was reached; the pause lists each attempt with its class (exhausted, burst, signal) | Relaunch when the cause has cleared. Checkboxes are the whole state, so it resumes at the first unticked box |
| Exit 3, "the implementer committed on its own" | the implementer ran `git commit` (or moved `.git/`, pushed, moved a ref) in an attempt, even one that then failed | Review the commit named by its SHA before relaunching: only the gate commits. The runner resets nothing |
| Exit 2, "refusing to start, N faulty setting(s)" | a setting is empty, not a whole number written in digits, out of range, or its name is unknown (`GOAL_RUN_*`, `GOAL_CMD_*`, `GOAL_PROC_*`) | Fix or unset each variable listed: the message gives its name, the value received, the expected range and the default. `goal-gate.ts` refuses its own `GOAL_CMD_TIMEOUT` and `GOAL_PROC_HEADROOM` the same way |
| Exit 2, "GOAL_RUN_SHUTDOWN_MAX_RETRIES is retired" | the setting no longer exists | Unset it and use `GOAL_RUN_QUOTA_MAX_RETRIES`: one ceiling bounds the attempts whatever their class |
| Exit 3, "publication refused, the run is paused here" | under `commit+pr` a landed iteration could not be published (push refused, pull request not created or updated, scanner refusal, fixup commit, or a closed or merged pull request); the line gives the reason and which iterations are local only | Fix the cause, then relaunch: it publishes before it implements anything. Nothing landed is lost or redone |
| Exit 3, "the implementer wrote nothing in this tree" | the work went somewhere else | Look for it in another checkout before assuming it does not exist: this is what a wrong working directory looks like from here |
| The gate halts on files you considered in scope | the slice's declared paths do not match reality | The declared list is the contract. Fix it in the plan, or keep the change out of this slice |
| The run finishes but the review is not on the pull request | a safety hook refuses to post under your GitHub identity without explicit consent | Expected, and not a failure: the review text is in the run log; posting is opt-in via a `Review: comment` header |

## Settings

Every setting is an environment variable. A numeric one is a whole number written in digits (`3`, `0`, `007`; not `3.5`, `1e3`, ` 3`, `+3`, `-1`). An empty value is refused: unset the variable to get the default. A path or command setting only has to be non-empty.

| Setting | Unit | Minimum | Maximum | Default |
|---|---|---|---|---|
| `GOAL_RUN_QUOTA_MAX_RETRIES` | total attempts (0 means no relaunch, like 1) | 0 | none | 3 |
| `GOAL_RUN_QUOTA_SLEEP` | seconds | 0 | 604800 | 1800 |
| `GOAL_RUN_SHUTDOWN_BACKOFF` | seconds | 0 | 604800 | 5 |
| `GOAL_RUN_BURST_CAP` | seconds | 0 | 604800 | 8 |
| `GOAL_CMD_TIMEOUT` | seconds | 1 | 604800 | 900 |
| `GOAL_PROC_HEADROOM` | processes | 1 | none | 400 |
| `GOAL_RUN_PROVIDER` | `claude` or `copilot`: the provider of the implementer, the lens, the reviewer and the run auditor | | | unset (`claude`) |
| `GOAL_RUN_IMPLEMENTER` | `claude` or `copilot`: overrides the implementer alone | | | unset (`GOAL_RUN_PROVIDER`, else `claude`) |
| `GOAL_RUN_COPILOT_CONTINUES` | Copilot autopilot continuations per session | 0 | 50 | 3 |
| `GOAL_RUN_SETTINGS_PATH`, `GOAL_RUN_PROJECTS_ROOT`, `GOAL_GATE` | path or command | non-empty | | unset |

An unknown name under `GOAL_RUN_*`, `GOAL_CMD_*` or `GOAL_PROC_*` is refused with the closest known name. The runner refuses with exit 2 before writing a run directory, listing every fault at once; once the settings are accepted it writes one `RUN settings` line to the run log giving each setting's effective value (a path's default resolved to the path it stands for) and whether it came from the environment or the default; `GOAL_GATE` shows its origin only, never the command, which may carry a credential.

### Copilot as the implementer

`GOAL_RUN_IMPLEMENTER=copilot node plugins/goal/scripts/goal-run.ts <plan>` hands every iteration to Copilot CLI instead of Claude. Prerequisite: `copilot` installed and authenticated on the machine. Copilot is refused from staging, committing and pushing; the gate still judges and commits each iteration. The close stage (lens, reviewer, run auditor) stays on Claude unless `GOAL_RUN_PROVIDER=copilot` moves the lens, the reviewer and the run auditor to Copilot: they get the role instructions of their Claude agent file, a read-only shell allowlist (`git log`, `git show`, `git diff`, `git status`, `git blame`, `git grep`, `git ls-files`, `git rev-parse`, `git branch`, `cat`, `head`, `tail`, `grep`, `ls`, `wc`) and the same git denials as the implementer; only the auditor may write, and only its `report.md`. The Copilot reviewer is also allowed `gh pr view` and `gh pr diff`; under a `Review: comment` header it may post one comment review, through a `gh` placed first on its PATH that refuses `--request-changes`, `-r`, `--approve` and every GitHub write but a comment review, and without the header it can write nothing to GitHub. With every role on Copilot a run starts no Claude session. The log names each close session's provider on a `RUN <role> on <provider>` line, and a failing Copilot close session is named there without changing the run's exit code. A Claude implementer keeps its quota sleep and postmortem whatever the close uses. The log names the implementer of each iteration on a `RUN implementer provider=<name>` line. Each Copilot session costs Copilot premium requests. Before anything is written, a Copilot launch runs one probe session (`copilot -p "Reply with the single word OK."`, shell and write denied; about 5 s and one premium request) because Copilot has no auth-status command; a missing `copilot` or a probe that fails is refused with exit 2, naming which. A failing Copilot session ends one of three ways, read from its terminal outcome only: a quota exhausted pauses the run (exit 3) with the steps to finish on Claude (`git stash push --include-untracked` or review and discard the unjudged partial work, then relaunch with `GOAL_RUN_IMPLEMENTER` unset); a rate limit is retried with Copilot after Claude's capped backoff (`GOAL_RUN_BURST_CAP`) up to `GOAL_RUN_QUOTA_MAX_RETRIES` attempts, then pauses the same way; any other failure pauses with the generic "ended unrecognised, review it before relaunching" message. The quota and rate-limit texts are hypotheses until a real run shows them.

### Copilot hosts the goal sessions

`/goal:tickets`, `/goal:spec`, `/goal:plan` (`commit+pr`) and `/goal:next` run from a Copilot CLI session. Install the plugin from the same source Claude Code reads:

```bash
copilot plugin marketplace add FabienSalles/claude-marketplace
copilot plugin install goal@fabien-claude-marketplace
```

Copilot holds a copy of the plugin: after a version bump, bring it current with `copilot plugin update goal@fabien-claude-marketplace`. Skills load live, so a new session picks up the installed copy. Each skill prints `goal <skill> · <host> · v<version>` first, and stops with `cannot locate the goal plugin scripts` plus the install command when it cannot find its scripts.

Manual mode needs Claude Code's `/goal`: hosted in Copilot or Codex, `/goal:plan` offers `commit+pr` only and `/goal:next` stops on a manual plan.

### Codex hosts the goal sessions

`/goal:tickets`, `/goal:spec`, `/goal:plan` (`commit+pr`) and `/goal:next` run from a Codex CLI session. Install the plugin from the same source Claude Code reads:

```bash
codex plugin marketplace add FabienSalles/claude-marketplace
codex plugin add goal@fabien-claude-marketplace
```

`codex plugin marketplace upgrade` refreshes Git marketplaces only, so a local marketplace is refreshed by re-running `codex plugin add goal@fabien-claude-marketplace` (it copies the local marketplace's checked-out working tree, so refresh from the branch Codex should run). Invoke a skill by name in the prompt, for example `$goal:spec`. Supervising launches the runner, which needs network and writes under `~/.claude`: start Codex with

```bash
codex -s workspace-write -c sandbox_workspace_write.network_access=true --add-dir "$HOME/.claude"
```

`/goal:supervise` runs from Codex with that launch command: it probes network and writes first, and launches nothing when a probe fails.

## Cost

Everything runs on your **Claude Code subscription**: the runner spawns `claude -p`, so no API
surcharge, and the 5-hour rate-limit window applies normally. A quota-exhausted implementer is
slept through and retried against the same slice, bounded, then paused rather than spun. A burst
rate limit gets seconds of backoff instead.

## Long runs and the auto-updater

**Observed, 2026-08-05:** installing an update to Claude Code shuts down every running instance on
the machine, including a `claude -p` implementer mid-slice. A run left unattended for hours is
exactly the shape an update lands under. The runner absorbs this: exit 143 is classified as a
shutdown rather than quota exhaustion and retried after a fixed 5s backoff, within the one attempt ceiling `GOAL_RUN_QUOTA_MAX_RETRIES` (default 3), after which the run pauses listing each attempt with its class (`GOAL_RUN_SHUTDOWN_MAX_RETRIES` is retired and refused); every non-zero implementer exit logs its exit code or signal and elapsed time; the implementer has no time ceiling of its own, by choice; every agent session is spawned with `DISABLE_AUTOUPDATER=1`; and preflight *warns*, never refuses, when
your own `~/.claude/settings.json` sets neither `env.DISABLE_AUTOUPDATER` nor
`"autoUpdatesChannel": "stable"`. Setting one of those stops the updater shutting down *other*
instances while a run is in flight. That file is yours; the plugin will not write to it.

Every agent session, the lens, the reviewer and the auditor included, also starts under the process
ceiling: your live process count plus `GOAL_PROC_HEADROOM` (default 400). A session that forks past
it fails with a fork error, which for the lens, the reviewer and the auditor stays an advisory
failure; raise `GOAL_PROC_HEADROOM` when a close-stage session legitimately needs more.

## See also

- [`docs/walkthrough.md`](docs/walkthrough.md): every step, and the concrete reason for it
- [`docs/adr/0001-shape-of-the-autonomous-loop.md`](docs/adr/0001-shape-of-the-autonomous-loop.md): why a command over a runner over `claude -p`, and the three shapes built and deleted before it
- [`docs/comparison.md`](docs/comparison.md): the field, the table, and where this loses
- [`docs/autonomous-architecture.md`](docs/autonomous-architecture.md): which layer holds which guarantee
- [`docs/target-harness.md`](docs/target-harness.md): the properties an unattended loop must hold
- [`docs/why-not-parallel.md`](docs/why-not-parallel.md): parallel tracks were built, measured, removed
- [`docs/open-questions.md`](docs/open-questions.md): what is still undecided, and what would settle it
- [`../../docs/workflows-decision-guide.md`](../../docs/workflows-decision-guide.md): `goal` vs the lighter workflows
