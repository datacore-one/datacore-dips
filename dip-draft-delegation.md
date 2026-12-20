# DIP-XXXX: Delegation

| Field | Value |
|-------|-------|
| **DIP** | XXXX (number given at ratification) |
| **Title** | Delegation |
| **Author** | Datacore Team |
| **Type** | Core |
| **Status** | Draft; the owner ratified the design on 9 December 2026; this pull request is for the owner to merge |
| **Created** | 2026-12-06 |
| **Tags** | `delegation`, `approval`, `canary`, `requests`, `task-ledger` |
| **Affects** | `.datacore/lib/delegation.py` (new; replaces `delegation_watch.py`, `delegation_canary.py` and `delegation_receipt.py` at the deletion change), `delegation_compare.py` (side by side, deleted with them), `taskrun.is_canary`, the Hermes plugin's `datacore_who_has_what` and filing door, the chief-of-staff module's review, the delegation jobs in `lib/jobs/manifest.yaml` and the box's pod schedule (`8-firm/1-tracks/ops/k3s/values-firm.yaml`) |
| **Specs** | `2-datacore/2-projects/delegation-poc/SPEC.md` (one page), `.datacore/lib/delegation.py` (565 code lines, live since 13 December 2026) |
| **Depends** | [DIP-0034](DIP-0034-event-ledger-substrate.md) (the task ledger: four commands, files only grow, the worker does not approve its own work), [DIP-0011](DIP-0011-nightshift-module.md) (the overnight runner: one query, plan-only for unapproved work) |
| **Supersedes** | in [DIP-0009](DIP-0009-gtd-specification.md): the "Delegation review evidence change control" section of 13 September 2026, and items 3 and 4 of the 31 October 2026 amendment |

## Summary

Delegation is how work reaches an agent and how the owner knows it happened. Under this DIP it is three things over the task ledger:
1. **One door in.** A delegation is an ordinary task created through the task ledger. When the chief of staff files one, a single check runs first. A request the owner typed himself is filed under his own name, so it is his approval.
2. **One approval rule.** A task runs for real when a person approves it, or when the chief of staff approves a task that another agent made (owner, 6 December 2026).
3. **One watcher.** A read-only scan of every space finds delegated work that should have happened and did not. It tells the owner each finding once, follows his own requests to their result, and runs one daily canary through the real runner.

## Motivation

The owner's words:
- **3 November 2026:** "a delegated task whose agent never runs leaves no failure and no record."
- **5 November 2026:** "I tell Winston what needs doing, and it gets done without me following up."

By 6 December, delegation was seven files and 2,196 code lines: a watcher, a canary, a drill, a weekly round, a review receipt, requirements helpers and the nightly review. It had six ways of writing, seven checkers and six scheduled jobs.

When every space switched to the task ledger (6 December), most of it stopped meaning anything:
- the review's approvals named an agent, which the runner then ignored (399 tasks);
- the receipt and the drill had no reader left;
- the weekly round wrote through a writer that now refuses;
- the watcher's who-has-what listed 3,281 rows that were not delegations;
- the watcher could not see the tasks and spaces the runner holds for a person.

A rebuild in a sandbox, proven on all ten spaces, gives the same answers where the old code was right in 457 lines.

## Specification

### 1. The door in

- **A delegation is a task:** a `create` in the space's task ledger, with an assignee. The runner's query (DIP-0011) is how the agent receives it. No other route exists (DIP-0009's 31 October amendment, item 1, stands).
- **The chief of staff files through `file`.** It refuses:
  - a delegation with no title or no assignee;
  - one filed where the assignee's runner does not listen (`listens_in` in the roster);
  - cap table, equity and co-founder work, which is never given to an agent;
  - an owner's request whose `check` is missing, or would pass for any file on the topic.

  It unescapes an HTML-escaped check, and it keeps only the fields a delegation may carry (never approval, keys or run bookkeeping).
- **The owner's own requests.** When the chat gateway (never the model) says the owner typed the message, the task is created under the owner's own writer and carries `asked_by`. A person created it, so it is approved (owner, 6 December: "yes, if you mean approval for the task itself"). An `asked_by` that comes only from a model's words is dropped.

### 2. Approval

A task runs for real, rather than as a plan (DIP-0011), when, at or after the last change to the work by anyone not a person:
- **a person** created it, assigned it to this agent, or wrote an APPROVED_BY naming a person; or
- **the chief of staff** wrote an APPROVED_BY on a task **another agent** made.

The rule has three boundaries:
- **The chief of staff never approves a task it made itself.**
- **No other agent's approval counts.**
- **Code still reaches main only through pull requests the owner merges.**

The daily canary's own fixed task runs without approval (owner, 6 December). **Cap table, equity and co-founder work never runs on an agent, whoever approved it** (owner, 6 December): the runner refuses it and holds it for a person.

### 3. The nightly review (the chief of staff)

Once a night, in every switched space, through the ledger's door:
- **Wake:** a DEFERRED task whose scheduled date has come, or whose goal lane is switched back on, returns to TODO.
- **Approve:** an open task another agent made is approved when it:
  - names where the work lands (SURFACE) and what done means (DONE_WHEN);
  - hits no hard gate of the intent graph;
  - scores 6 or more;
  - is not human-only.

  The review writes `approved_by` naming itself. A task that misses any of these is left alone and runs as a plan.

The review leaves no receipt: approval is read from the ledger itself. **A task the chief of staff approved runs without the owner's sign-off** (owner, 6 December: "the CoS should be autonomous for the tasks it's sure"); this replaces the earlier answer that meridian's learning-gap tasks wait for him.

### 4. The watcher

**One read-only scan** of every switched space's ledger and log, read from the published copy after a fetch. It never syncs, commits or pushes. Its findings:

| Kind | When |
|---|---|
| not picked up | open, assigned to an agent, nobody holds it, more than 2 hours past its date |
| claimed, not finished | held more than 24 hours |
| held for a person | the runner left it held (outcome unknown, a usage limit), with the run record's reason |
| given up | WAITING after three failed checks |
| addressed to nobody | AI work with no assignee, more than 2 hours old |
| space held for a person | a runner's latest run record says the space sits out, held |
| human-only work assigned to an agent | any open cap table, equity or co-founder task with an agent assignee |

A task assigned to a person is never a finding. A task WAITING for a person is the owner's list, not a finding.

**Views of the scan:**
- **Alerts:** one message for new findings and one when they clear, each told once, on the host's alert route. An undelivered message is retried, never recorded as told.
- **The owner's requests:** each stage once, in the owner's own chat with the chief of staff: who has it (at first sight), not picked up, waiting for approval, held, an attempt failed and why, given up, done and checked, done and not yet checked, confirmed, cancelled, and "24 hours and not checked". The bar (owner, 5 November): who has it within 15 minutes; checked by something other than the doer within 24 hours; told the result, or why not, without asking. "Checked" means confirmed DONE by someone else, or in REVIEW after the task's own check passed.
- **Who has what:** open agent work by agent, held work first.
- **The weekly outcome:** of the agents' work that could start between seven days ago and one day ago, the share finished or closed by a person. This is the owner's ongoing test (14 days in a row at 90% or better).

**An unreadable space is named and the rest are scanned.** A report never stops the watcher.

### 5. The canary

- **One fixed task a day** for the chief of operations, seeded by the chief of staff through the ledger's door. Its lines are in its body, so nothing is committed. Its check compares the number the agent writes with the count.
- **Each run judges the previous canary first:**
  - finished in REVIEW by another writer: the canary confirms it DONE and seeds the next;
  - still within its budget (20 hours): nothing new is seeded;
  - past its budget: `failed`, not replaced in that run.
- **A failed canary only alerts** (owner, 6 December). The 31 October rule that it pauses agent-made work is withdrawn.
- **The canary alone proves that hand-offs work** (owner, 6 December). There is no weekly round and no offline drill.
- **The canary's task form is defined once,** in `delegation.is_canary`; the runner asks it.

### 6. What it must not do

- Write any task except the canary's own, a wake, a review approval and a filed delegation.
- Approve a task its own writer made, or count an agent's word that the owner asked.
- Stop because one space cannot be read.
- Tell a finding twice, or record an undelivered message as told.

## Scheduled jobs

| Job | Where | When |
|---|---|---|
| `delegation.py check` | the chief of staff's host | every 15 minutes |
| `delegation.py outcomes` | the chief of staff's host | daily |
| `delegation.py canary` | the chief of staff's host | daily |
| `delegation.py review` | the chief of staff's host | nightly, before the runner's night |

These replace `box-delegation-watch`, `box-delegation-outcome`, `box-delegation-canary` and `box-delegation-review`. Two jobs go: `box-delegation-round` and `nightshift-delegation-drill`. The release subscriber in `registry/hooks.yaml` goes too: its message is a request stage now.

**Until the deletion change,** the box's schedule is generated from the pod values file and applied by a `helm upgrade`, which only the owner can run. So the scheduled command lines keep their old names, and each old entry point hands the spaces switched to this DIP over to `delegation.py` (`delegation_watch.py check` runs `delegation.py check`, the canary line seeds the new canary, the chief of staff's review runs `delegation.py review`). The outcome job, which had been scheduled nowhere since 19 November 2026, gets its own line.

## The switch (fat-loss steps 9 to 12, 13 December 2026)

- **A marker per space.** A space runs on this DIP when `.datacore/delegation-phase` says `delegation` (committed in the space, so every host agrees). Without it the old watcher, canary and review keep the space. Every reader decides with `delegation.on(space)`, the one place the switch is read.
- **Switching back.** Each day the first watcher run also runs `delegation_compare.py daily`: the old readers and this DIP's readers on the same spaces, every finding, who-has-what row, weekly outcome and owner request compared. A difference in its registry of explained classes is listed with where it is explained; any other is unexplained. An unexplained difference writes a stop note on that host (`~/.datacore/state/delegation-stopped/<space>`), which hands the space back to the old code there, and alerts the owner (owner, 13 December: "a difference means the part's marker is removed"). Each day's result is kept as a dated file, and the job contract requires "0 unexplained".
- **The migration.** The old watcher's memory of what it told (findings and request stages) is carried into `delegation.json`, mapped item by item; the old canary verdict file is read as it is.

## Rationale

- **One scan, many views.** Seven checkers had drifted apart; one scan cannot disagree with itself.
- **Approval read from the ledger,** not from a receipt or a property an agent may re-send. Who wrote what is already recorded by the door.
- **The owner's request is filed under his own name** rather than trusted from a field. It is the one route where "the owner asked" cannot be faked by a model.
- **The canary confirms its own task.** Finished probes piled up in REVIEW (111 were cancelled by hand on 6 December).
- **Reading the published copy** removes the stale-copy case (8 November) without a writer inside a reader.

## Backwards compatibility

- **At the switch,** the watcher's memory of what it has told is seeded from the old watcher's state file on the chief of staff's host. Otherwise every standing finding and every finished request is sent again.
- **The old code stays in the tree** until the deletion change, on the owner's word. The promise evals for delegated work, round robin, the owner's requests and repairs (AGT-12, AGT-13, AGT-14, NS-9) call the old drill and watcher. They are rewritten for the new ledger, with the owner's approval, before that change.
- **Existing `APPROVED_BY: winston` marks count** on tasks another agent made, never on one the chief of staff made (the runner since core commit 27843008; a migrated task is judged by its original author). On 6 December that turns 169 more open tasks into approved work: 197 of the 287 open marked tasks; the other 90 were made by the chief of staff itself.

## Security considerations

- The owner's identity on a request comes from the chat gateway's authenticated sender, never from model output.
- The filing door keeps only whitelisted fields. A model cannot write approval, keys or run bookkeeping.
- Human-only subjects are refused at the door and at the runner, and named if they slip through.

## Documents that must change after the switch

| Document | Change |
|---|---|
| DIP-0009 (GTD) | remove the 13 September delegation review evidence section; mark items 3 and 4 of the 31 October amendment superseded by this DIP; point Part 4's delegation to this DIP |
| DIP-0011 (overnight runner) | the approval rule of section 2 (the chief of staff's approval of another agent's task); refuse human-only work; take the canary's form from `delegation.is_canary` |
| DIP-0034 (ledger) | "assignment is approval" stays; add a pointer to section 2 for APPROVED_BY |
| DIP-0016 (agent registry) | `listens_in` is read by the filing door |
| DIP-0038 (action loop) | its approval grant is not used by delegation; check what still reads it |
| root `CLAUDE.md`, the chief-of-staff module instructions, memory notes | the delegation commands and jobs above |

## Open questions

1. **The line budget.** Settled: the owner set no fixed target (2026-12-06). Live: 565 code lines (the sandbox's 457, plus the switch, the filing door's roster lookups, and the guards the independent review asked for, so one malformed task never stops a reader).
2. **Runners for Hermes and OpenClaw agents.** The overnight runner (DIP-0011) has only a Claude Code executor. The old claim loops of Tris, Mr Data and the chief of staff were removed from the pod schedule on 13 December (they claimed through the deleted old ledger), so work assigned to them waits until an executor for their runtime exists. Choosing to run them on another executor would spend differently and is the owner's decision.
3. **The owner's own requests (section 1).** Filing under the owner's own writer needs the chat gateway's authenticated sender. The Hermes plugin does not receive it today, so the chief of staff's filings are still made under its own writer and run as plans until a person approves them.

## History

Made live on 13 December 2026 (fat-loss steps 8 to 12): code merged into the core, every space switched by its marker, the daily comparison running; the old code stays until the deletion change on the owner's word.


Drafted whole on 6 December 2026 from the fat-loss run on delegation (`2-datacore/1-tracks/engineering/reports/2026-12-06-delegation-fat-loss-step-*-report.md`), with the owner's five answers of the same day.
