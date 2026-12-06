# DIP-0011: The overnight runner

| Field | Value |
|-------|-------|
| **DIP** | 0011 |
| **Title** | The overnight runner |
| **Author** | Gregor, Claude |
| **Type** | Module |
| **Status** | Ratified (6 December 2026, datacore-dips 21; rewritten whole, replacing the text ratified 2025-12-10 and its amendments) |
| **Created** | 2025-12-10 |
| **Updated** | 2026-12-03 |
| **Module** | nightshift |
| **Depends on** | DIP-0034 (the task ledger), DIP-0009 (GTD) |

## Summary

The overnight runner does the work assigned to an agent, one task at a time, from the one task list of each space. Tonight's work is a query over the task ledger, not a queue file. Each task is claimed, its attempt is recorded, the agent does it, its check is run, and the task goes to REVIEW for someone else to confirm. Work that is not approved runs as a plan only. An unknown outcome holds that task for a person and never stops the night. Every run writes one record per space to the log.

**What the owner said:**
- **17 November 2026:** "claim loop should be the one that is used. Nightshift tasks can be identified via tags or something similar. Basically, it can be just a search query in existing task pool."
- **17 November 2026,** decision board: "the tag is enough" for approved work.
- **3 December 2026,** on `nightshift.org`: "keep it, it's just a rendered view, a query result. It shouldn't be edited by hand."

## Why it was rewritten

The text of 2025-12-10 described:
- a queue optimizer, a context enhancer, an evaluation panel of personas, a learning extractor;
- a committed queue file;
- run branches;
- cron, systemd and launchd adapters.

Fourteen months of amendments then layered:
- attempt recovery;
- publication and workspace ownership;
- a default-branch invariant;
- one schedule;
- a review setting.

**The code grew to match:**
- about 9,500 core lines in the module, plus a second task selector (the claim loop, about 1,060 lines);
- about nine files that change task state;
- at least six gates and checkers.

The two selectors picked disjoint work (17 November). In 14 days the runner completed 32 tasks across 323 runs.

A rebuild beside the old runner (fat-loss run, 3 December) does the same live work in under 300 lines. On today's data it picks the same tasks in every space, apart from differences that are all explained. The evidence is in `2-datacore/1-tracks/engineering/reports/2026-12-03-nightshift-fat-loss-*`.

## Specification

1. **Input.** The task ledger state of each space the agent serves. No org file is read.
2. **Tonight's work** is the open tasks (TODO or NEXT) that:
   - are assigned to the agent;
   - nobody holds;
   - are not held for a person;
   - are due.

   They are ordered by priority, then scheduled date, then creation, and capped at a limit per run (default 20).
3. **The tag is enough for approved work.** Before the query, the run assigns to the agent the open tasks that:
   - are tagged `AI`;
   - have no assignee and name no runner;
   - carry `SURFACE` and `DONE_WHEN`;
   - are approved.

   The agent holds at most the limit at once.
4. **Approved** means a person created the task, a person assigned it, or it carries `APPROVED_BY`.
   - A person is a principal of kind human in the identity roster.
   - Work that is not approved runs in **plan-only** mode: the agent proposes and changes nothing. The task then waits for the owner ("approval of the plan").
   - No environment switch on any machine changes this rule.
5. **Each task:**
   1. Claim it, and skip it if another holder won.
   2. Record the attempt.
   3. Run the agent with a time limit.
   4. **Then, by outcome:**
      - **Finished:** run the task's own check, if it has one. If it passes, or there is none, the task goes to REVIEW, and the runner never sets DONE. If it fails, the failure is counted; at the third, the task waits for the owner with the reason.
      - **Outcome unknown** (timeout, crash, no answer, or commits on main outside the ledger and the log): the task is held, keeping its attempt, until a person clears it. The run goes on.
      - **Usage limit:** the task is held, and the run stops.
6. **Delivery** is the agent's work: code on a task branch plus a pull request, never onto main; other output into the folder the task's SURFACE names, or the space's `0-inbox/` when it names none (owner, 6 December 2026). **Until code delivery is built** (the agent working in a worktree on a task branch and opening the pull request), the agent commits nothing: a commit, or a branch switch, in a space holds the task, keeps the space out of every sync, and marks it held for a person (`.datacore/taskrun-held`) until a person has looked. The runner checks main after each task (point 5).
7. **Records.** One run record per space per run, in that space's log (`log/<writer>/`), for that space's own tasks. Empty runs and spaces that sat out write one too. Nothing replays the log.
8. **The view.** Each run prints `org/nightshift.org` from the query: read-only, never edited by hand, not committed.
9. **Schedule.** The job list's (hourly). The run syncs each space's ledger first and again at the end. A space that cannot sync sits out and is named in its record.
10. **Safety limits** are exactly three: plan-only for unapproved work, the time limit, and code never on main.

### What it must not do

It must not:
- merge, or push code to main;
- run work that is neither assigned to it nor taken on under point 3;
- run plan-only work for real;
- rerun a held task;
- set DONE;
- write org files other than its view;
- let one task's failure end the run.

### Invariants (each is a test in the reference implementation)

1. **One holder.**
2. **The attempt is recorded before the agent starts.**
3. **A held task is never picked again** until a person clears it.
4. **One task's failure never ends the run.**
5. **One record per space per run.**
6. **Success means REVIEW, never DONE.**
7. **The view equals the query.**
8. **A usage limit stops the run,** and nothing later is claimed.

## Absorbed and superseded

| Earlier text | Now |
|---|---|
| Queue optimizer, context enhancer, learning extractor | gone: priority is the task's own; memory reaches agents through PLUR (DIP-0019) |
| Evaluation panel and consensus engine | gone (owner, 2026-12-03): the task's check and the owner's review decide |
| Containment for a broken or malicious agent | gone (owner, 2026-12-03): the three safety limits remain |
| Committed queue file; queue-file writers | the view (point 8) |
| Run branches; rescue and publication amendments | delivery per task (point 6) |
| Durable task-attempt recovery (proposed 2026-09-14) | point 5: the attempt is recorded before work; an unknown outcome holds the task, not the night |
| Default-branch invariant (2026-07-13) | the main-branch check (point 5) |
| 31 October 2026 amendment (one schedule, assignments as the queue) | points 2 and 9 |
| 3 November 2026 amendment, review setting | withdrawn (owner, 2026-12-03): replaced by point 4 |
| 3 November 2026 amendment, no committed queue file | point 8 |
| Platform scheduling adapters, server operation modes | the job list (point 9) |
| Analytics schema, nightly summary files | the run records (point 7) |

## Documents that depend on this one

| DIP | What changes |
|---|---|
| DIP-0034 (task ledger) | One line: an agent's queue may be printed as a read-only view (`nightshift.org`), instead of "no separate agent list is printed" |
| DIP-0009 (GTD) | `:AI:` delegation becomes assignment, or the tag plus `SURFACE` and `DONE_WHEN` on approved work; the states stay as they are |
| DIP-0038 (action loop) | The claim loop's consumer is this runner |
| DIP-0035 (job contracts) | The overnight job's evidence is its newest run record in the log |
| DIP-0039 (server-first artifacts), DIP-0017 (outbox) | Output routing as in point 6 |
| DIP-0040 (agent consolidation), DIP-0019 (learning) | The evaluator and learning-extractor agents are no longer called by the runner |
| DIP-0023 (messaging) | The runner sends no alerts of its own; the job verifier reports a failed run |

## Reference implementation

`2-datacore/2-projects/nightshift-poc/taskrun.py`: 282 lines and 21 tests. It is moved into the live code at fat-loss step 8, wired to nothing until each space switches.
