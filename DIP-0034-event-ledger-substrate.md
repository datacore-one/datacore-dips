# DIP-0034: Ledger

| Field | Value |
|-------|-------|
| **DIP** | 0034 |
| **Title** | Ledger |
| **Author** | Datacore Team |
| **Type** | Protocol |
| **Status** | Ratified |
| **Created** | 2026-07-30 |
| **Updated** | 2026-12-19 (Protocol alignment for Datacore 3.0: live runtime paths, HLC/org-tree-merge/storage protocols, Section 9a vNext fields — pending owner ratification of 3.0 updates). Before: 2026-12-06 (`org/nightshift.org` stays as a printed view); 2026-12-02 (rewritten whole, ratified by the owner) |
| **Tags** | `ledger`, `events`, `tasks`, `git`, `hash-chain`, `protocol` |
| **Affects** | `<space>/ledger/`, `.datacore/lib/taskledger.py`, `.datacore/lib/ledger_project_org.py`, `.datacore/lib/ledger_recover.py`, `.datacore/lib/ledger_attest.py`, `.datacore/lib/algos/hlc.py`, `.datacore/lib/algos/org_tree_merge.py`, `.datacore/lib/algos/storage.py` |
| **Specs** | `.datacore/lib/taskledger.py`, `.datacore/lib/ledger_project_org.py`, `.datacore/lib/ledger_recover.py`, `.datacore/lib/ledger_attest.py`, `.datacore/lib/algos/hlc.py`, `.datacore/lib/algos/org_tree_merge.py`, `.datacore/lib/algos/storage.py` |
| **Agents** | every agent that adds, changes, claims or releases a task |
| **Supersedes** | [DIP-0042](DIP-0042-canonical-ledger.md) (canonical ledger and finality), [DIP-0043](DIP-0043-org-projection.md) (org projection and genesis import), [DIP-0046](DIP-0046-git-transport.md) (git as ledger transport) |

## Summary

The ledger is how every writer (the owner on any machine, the app, every agent) records what happens to tasks.
- **Storage.** Each writer appends events to its own file in the space's git repository. Git carries the files between machines.
- **State.** Task state is what you get by replaying the events. The org task list is printed from that state.
- **Size.** Four event types, one check, and one recovery rule for conflicts. The reference implementation is under 400 lines.

## Motivation

The ledger this DIP first described (2026-07-30) grew to about 24,600 lines:
- signed events and a key registry;
- a hub with admission, policy, leases, pools and grants;
- seals, voids and reversals;
- conditional edits;
- an importer for hand edits of generated files.

The owner's target of 2026-10-04 was "one append-only file per writer per space, git transport, state by replay, org files printed from state, one door in, one check … a few hundred lines".

That target was built standalone and tested before this DIP was rewritten:
- **Simulation.** Six writers on six machines ran for a simulated week, four times, with the fleet's real faults: an offline machine, a partition, a host down, a crash mid-write, a destructive reset, hand edits, a published log reset and a forked writer. Every machine converged, no published file was ever rewritten, and tampering was refused or caught.
- **Real history.** All ten spaces' history (116,913 events) was replayed in the new design. It reproduced every one of the 7,622 tasks the current ledger shows. 71% of those events changed no task: they were receipts, metrics, spend, seals and refusal records.

## Specification

### 1. Files and events

- **Files.** Each writer has one file per space: `<space>/ledger/<actor>@<machine>.jsonl`. Only that writer appends to it.
- **Events.** An event is one JSON line with these fields:

| Field | Meaning |
|---|---|
| `id` | the event's own id |
| `writer` | `<actor>@<machine>`; must match the file name |
| `n` | 1, 2, 3… within the file |
| `prev` | sha256 of the previous line; `""` for the first |
| `lc` | logical clock: one more than the highest `lc` the writer can see in any file |
| `at` | wall-clock time, for people only, never used for ordering |
| `type`, `task`, `data` | what happened, to which task |

### 2. Event types

| Type | Meaning |
|---|---|
| `create` | a new task; its id is derived from this event (below) and never rewritten |
| `set` | any change of fields: state, title, assignee, schedule, tags, properties, corrections |
| `claim` | an agent asks to hold a task; it succeeds only if nobody holds it, and the claimant becomes the task's `worker` |
| `release` | the holder gives the task back |

**Task ids.** A task's id is the first 128 bits (32 hex characters) of the sha256 of its create event's `writer`, `n`, `at` and title. It is computed once, when the task is created. An edit of the title keeps the id, and a create re-appended by the recovery rule (section 6) keeps its original id.

### 3. State

- **State is a pure function of the files.** Replay sorts events by (`lc`, `writer`, `n`). This keeps cause before effect without trusting any clock, and gives the same order on every machine.
- **Concurrent edits.** When two `set`s touch the same field, the later one in that order wins. No writer takes precedence over another. The owner's writes publish at once to keep the window small.
- **A closed task stays closed.** After DONE or CANCELLED, `set`s and `claim`s are ignored and reported. The one deliberate way back is a `set` carrying `reopen: true`. A `set` to a final state also releases the holder.
- **The worker does not approve its own work.** A `set` to DONE by the task's `worker` is ignored and reported. The worker sets REVIEW, and someone else, normally the owner, confirms DONE.
- **Unknown tasks.** An event on a task that was never created is ignored and reported.
- **Assignment is approval.** Assigning a task to an agent is the delegation approval. There is no separate grant.

**Fields with a fixed meaning.** Any field can be set; these have rules:

| Field | Meaning |
|---|---|
| `repeat` | org repeater notation: `+1w` (next date = this date + interval), `++1w` (moved on until it is in the future), `.+1w` (completion date + interval). When an occurrence is set to REVIEW, DONE or CANCELLED, the same write creates the next occurrence with the new date. Removing `repeat` ends the series. |
| `series` | on a repeated occurrence, the id of the first occurrence |
| `external` | where the task is also tracked, for example `github:org/repo#123` (section 6) |
| `key` | optional hash of the normalised text; a create whose `key` matches an open or cancelled task in the space is refused, so a refused suggestion does not come back |

### 4. Printed task lists

- **Read-only.** Org task lists are printed from state, sorted and deterministic. They are never edited by hand: every change goes through the four commands.
- **One list per space.** Work for an agent is an ordinary task with the `AI` tag and an assignee. An agent finds its work by asking for open tasks with that tag, assigned to it, that nobody holds. The overnight runner prints that query's result as `org/nightshift.org`, a read-only view replaced in one step and never edited by hand (owner, 3 December 2026).
- **The inbox.** `inbox.org` stays free text, the single capture point, and is not part of the ledger. Captures wait there until processing creates a task, defers it or drops it.
- **Someday is a state, not a list.** A backlog item is a task in the DEFERRED state, optionally with a wake date, shown as a view of the one list.

### 5. One door in

Every writer, whether the owner, the app or an agent, uses the same four commands: `add`, `set`, `claim`, `release`. Org lists, MCP tools, the app and agents are clients of these commands.

### 6. Transport

- **Plain git, nothing else.** Append, commit, merge, push. There is no hub, sequencer, service or lease server.
- **Normal merges cannot conflict,** because each file has one writer.
- **When a merge does conflict on a ledger file, the published copy wins.** The writer re-appends its own unpublished events after it, with new `n`, `prev` and `lc`, so nothing it wrote is lost. This covers a reset log and two machines configured as the same writer.
- **A writer repairs its own file.** If someone else changed lines of a writer's file, the writer's committed copy wins. Valid events that only the published copy has are re-appended.
- **External trackers are mirrored.** Each tracker (GitHub, GitLab, Jira, Asana and others) has a mirror that is its own writer in the space. It turns changes on the tracker into `set` events and shows ledger claims and state changes on the tracker. Agents claim in the ledger, never only on the tracker. A reopen on the tracker becomes a `set` with `reopen: true`.
- **A machine changes its writer name only after it has synced.** If it changes anyway, the commit check does not discard what was written under the old name. The change is moved aside to `ledger-refused/` (never committed) and reported, for a person to decide.

### 7. The check

The check runs on every commit and on every read. It verifies that:
- every line is well formed;
- `n` counts up from 1;
- every `prev` matches the line before it;
- the `writer` field matches the file name;
- files only grow: no existing line is changed;
- a writer changes only its own file.

On read, a file is used up to its first bad line, and the bad line is reported. An unterminated last line (a crash mid-write) is ignored, and its own writer drops it before the next append.

### 8. The log, kept apart from the ledger

- **Files.** `<space>/log/<actor>@<machine>/<YYYY-MM>.jsonl`, one writer per file, the same line format as the ledger, and the same check.
- **Content.** Job verdicts and other metrics, receipts of outward actions, spend, run times, briefing facts, agent check-ins, and messages that change no task. An entry may name a `task` and a `ref` (the id of a ledger event it belongs to).
- **Never replayed.** No rule of task state reads the log, in the way an Ethereum contract cannot read the logs in its receipts. Old months can be archived without touching the ledger.

### 9. Extending

- **A new event type** (for example a message on a task, which would append to a list rather than overwrite a field) is added spec first, then test, then code.
- **Readers learn a new type before any writer uses it.** Until then, a reader that does not know the type ignores the event and reports it.
- **Types are added, never removed.** Events stay in the files for good, so every type ever written stays readable.
- **Data fields can be added at any time;** readers ignore fields they do not use. Optional top-level fields beyond the required Section 1 set are likewise ignored by 3.0 readers unless explicitly consumed.

### 9a. Reserved vNext fields (Datacore 3.0)

Datacore 3.0 reserves the following fields and structural boundary so solo git deployments and enterprise or anchored hosts evolve on one event format without breaking 3.0 JSONL replay:

- **Reserved task/event `data` fields** (preserved on replay; ignored by 3.0 readers that do not consume them):

| Field | Type | Meaning |
|---|---|---|
| `depends_on` | `list[str]` | Upstream task IDs that must complete before this task is ready (DAG edges; compatible with `algos.dag.topo_sort`). |
| `rrule` | `str` | RFC 5545 recurrence rule string (complements org `repeat` notation; compatible with `algos.scheduler.next_occurrence`). |
| `attempt_id` | `str` | Unique execution-attempt correlation ID (e.g., run ID) linking a claim, run log, and published result (stripped on repeating-task rollover). |
| `fence_token` | `int` | Monotonic positive integer issued by a `LeaseStore` (`result_publish.py` / `algos.scheduler.LeaseTable`) to fence stale writers (stripped on repeating-task rollover). |

- **Identity separation (`principal_id` vs `instance_id`):**
  - `principal_id` names the logical actor or role (for example `miles`, `winston`) that remains stable across restarts, containers, and hosts.
  - `instance_id` names the ephemeral runtime instance (host, container, or pod ID, for example `miles-k3s-7f9a`).
  - In 3.0 solo/git deployments, `writer` remains `<actor>@<machine>` (equivalent to `<principal_id>@<instance_id>`), and 3.0 replay (`taskledger.fold`) keys actor identity off `writer`. When an event emits explicit `principal_id` in solo/git mode it must match `<actor>` in `writer`; `command_payload(event)` prefers explicit `principal_id` and otherwise derives it by splitting `writer` on `@`.

- **Immutable command vs transport envelope separation:**
  - **Immutable command** — the logical state transition that future cryptographic signatures or external chain/ledger anchors digest: `{id, type, task, data, principal_id?, attempt_id?, fence_token?}`, extracted as a Python dict via `taskledger.command_payload(event)` and canonically serialized as compact UTF-8 JSON (`sort_keys=True, separators=(",", ":")`). `attempt_id` and `fence_token` may live in `data` (canonical 3.0 placement) or as optional top-level command fields; `command_payload()` checks top-level first and falls back to `data`.
  - **Transport envelope** — per-file delivery and ordering metadata: `{writer, instance_id?, n, prev, lc, at, sig?, anchor?}`. Re-appending an unpublished event during Section 6 conflict recovery (`taskledger.reappend`) updates only the transport envelope (`n`, `prev`, `lc`, `at`) while preserving top-level command fields (`principal_id`, `attempt_id`, `fence_token`), leaving the immutable command digest intact. Signatures and chain anchors are NOT required in 3.0.

### 10. Invariants

1. **Convergence.** After every machine has synced, every machine's state and printed lists are identical.
2. **No loss.** Every event a writer wrote appears in the final state. The only exceptions are events destroyed before publishing by something outside the ledger, such as a `git reset --hard`.
3. **Files only grow** in the shared history.
4. **One holder** per task.
5. **Tampering is caught.** A change to another writer's file is refused at commit time. If the check is bypassed, every reader reports it.
6. **Speed.** Replaying all of today's history takes under 5 seconds (measured: 0.6 s).

## Rationale

- **Why git and no hub.**
  - The remote is a meeting point, not an authority. Every machine holds the full history, works offline and catches up later, and any clone could become the remote.
  - Text clashes cannot happen, because files have one writer each. The rare structural clash (a reset log, or two machines using one writer name) has one rule: the published copy wins, and nothing unpublished is lost.
  - Logical clashes are decided the same way on every machine. When two agents claim the same task, the first in order wins. The simulation measured the cost: about one claim in six was wasted when agents raced. The cheap remedy is for an agent to sync after claiming and to start only if it still holds the task.
  - A hub would remove those wasted claims, at the cost of a central service every write depends on, and about 4,000 lines in the last implementation.
- **Why no signatures and no seals.** The fleet is closed and its machines are trusted. Accidental damage (hand edits, resets, forks, crashes) is caught by the hash chain, the files-only-grow check and git's own commit chain, which fixes the whole history up to each commit on every clone. Signatures would matter only against a trusted machine deliberately rewriting another's file and chain. Finality by signed seals can be added later if the threat model changes.
- **Why the two task rules.** Both rules were in the earlier design and did real work in the real history:
  - "Closed stays closed": 46 tasks received late events after they were closed.
  - "The worker does not approve its own work": agents tried more than 300 times to verify their own work. 19 tasks were closed DONE by their own worker through a route that lacked the check.
- **Why one ledger per space.** It is enough for now. A merged ledger across spaces can come later without changing the event format.

## Backwards Compatibility

- **The switch-over.** Each space's new ledger starts from the current ledger's decided state: one `create` per task, carrying its present fields and state. Tasks held at that moment are carried over unheld, with their assignee, so the switch-over runs when no agent run is in flight.
- **The old event files** (`<space>/.datacore/events/`, `telemetry/`) are frozen in git history and stay readable with the old tools from that commit.
- **Faithfulness was checked.** Folding the history the current ledger applied, in this design, reproduced all 7,622 tasks (snapshot of 2026-11-29). The only difference is the 19 self-closed tasks above. They exist only in event history, not in the state that is imported.
- **Readers of the old ledger.** 64 live readers, about 40 of them through `ledger.hub.authoritative_state`. They are pointed at a read function that returns tasks in today's shape, and the printer reproduces what readers rely on in `next_actions.org`. The list of readers and what each needs is in the reader inventory under References.
- **Retired with the old ledger:**
  - signing and keys;
  - the hub (admission, policy, leases, pools, grants, rejections);
  - seals;
  - voids and reversals;
  - conditional edits and edit conflicts;
  - the import of hand edits;
  - the `item.*` event types and HLC ordering.

## Security Considerations

- **Threat model.** A closed fleet of trusted machines, with the shared remote access-controlled as any private repository.
- **What the check catches.** A careless or buggy change to another writer's file is refused at commit and reported by every reader. A crash, reset or fork does not lose published work.
- **What it does not catch.** A trusted machine that deliberately rewrites another writer's file and recomputes the chain would go unnoticed, until a reader that has seen the old version sees the file shrink or change. Defending against that needs signatures, which are left out on purpose (see Rationale).
- **No secrets in the ledger.** Task data is ordinary repository content.

## Implementation

| Step | State (2026-12-02) |
|---|---|
| One-page spec, reference implementation, tests written first | done: `ledger-poc/SPEC.md`, `pocledger.py`, 21 tests pass (task ids from the create event added 2026-12-02) |
| The log, `repeat`, `external`, `key` | to do |
| Simulation: six writers, a week of faults, four seeds | done: all invariants hold; the one loss found is fixed (writes under an old name are kept aside) |
| Replay of the real history, compared task by task | done: 7,622 of 7,622 |
| Adapters for the live readers; printer matching `next_actions.org` | to do |
| Nightshift reads its work from the one task list | to do |
| Both ledgers side by side for a week, then the switch-over | to do |
| Remove the old ledger code, its tests and its jobs, in the same change | to do |

## Open Questions

- **A message event type** (`msg`). A message that changes no task goes in the log (section 8). A ledger type is added the way section 9 describes only if a message must change task state.
- **A view across spaces.** One ledger per space is deliberate: the space's repository is its access boundary. A view across spaces reads each ledger and prints them together; it needs no merge, because no rule spans spaces. Later.
- **Co-signing or multi-signature for risky actions.** Left out for now; added as its own change when needed.
- **A format version field on events.** Not needed until a format change requires it.

## References

**Evidence reports**, in `2-datacore/1-tracks/engineering/reports/`:
- `2026-11-28-datacore-development-retrospective-report.md`
- `2026-11-29-ledger-proof-of-concept-report.md`
- `2026-11-29-ledger-replay-and-readers-report.md`
- `2026-11-29-ledger-readers-inventory.md`
- `2026-12-01-dips-against-the-new-ledger-report.md`
- `2026-12-02-ledger-decisions-round-3-report.md`

**Reference implementation:** `2-datacore/2-projects/ledger-poc/` (`SPEC.md`, `pocledger.py`, `test_ledger.py`, `sim.py`, `migrate/replay.py`).

**History.** This DIP first described a signed, hub-arbitrated event ledger (2026-07-30), amended on 2026-09-14, 2026-10-23 (the hub) and 2026-10-31. It was rewritten whole on 2026-12-01 to the design above, with the owner's decisions of 2026-12-02 (task ids, the log, recurring tasks, external trackers, someday, assignment as approval) added before ratification. The earlier text and its amendments are in this repository's git history.
