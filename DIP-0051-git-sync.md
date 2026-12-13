# DIP-0051: Git Sync

| Field | Value |
|-------|-------|
| **DIP** | 0051 |
| **Title** | Git Sync |
| **Author** | Datacore Team |
| **Type** | Infrastructure |
| **Status** | Ratified (owner, 9 December 2026); go-live requirements of 13 December added |
| **Created** | 2026-12-06 (rewritten whole 2026-12-13) |
| **Tags** | `git`, `sync`, `lock`, `updates` |
| **Affects** | every scheduled or interactive path that commits, merges, pulls or pushes a Datacore repository for the sync |
| **Specs** | `.datacore/lib/gitsync.py` (the door), `.datacore/lib/gitsync_compare.py` (the daily comparison); `2-datacore/2-projects/sync-poc/SPEC.md` and `READERS.md` (every caller) |
| **Agents** | every agent that runs on a machine holding Datacore repositories |
| **Absorbs** | what was still in use from DIP-0046 (git as ledger transport): repository categories, merge never rebase, "offline is not a failure". DIP-0046 is already superseded by DIP-0034 |
| **Relates to** | DIP-0034 (Ledger: the rules for ledger files stay there), DIP-0011 (Nightshift), DIP-0050 (Cadences) |

## Summary

Each machine has one syncer. It goes through every Datacore repository the machine holds, one at a time, under one lock per repository. Spaces are committed, merged and pushed to main. Code repositories only take updates. Whatever it will not do by itself, it reports once and keeps on a list for that machine's agent.

## Motivation

The owner's target (2026-12-06): "one syncer per repository, no two able to run at once, and every machine able to take updates."

Before this design:
- up to five jobs on one machine committed and pushed the same space, on their own schedules, and raw pulls took no lock;
- in one space, 2,794 of 3,115 commits in two weeks were autosaves and merges;
- one machine sat 51 commits behind because a staged edit blocked its pull, and agents that embed the core had no update path for six weeks;
- merges ran inside checkouts that agents were writing in. In a reproduction, the old transport destroyed 103 of 465 lines written while it ran, and 255 of 576 in a second run. Whether this happened in production is not known.

## Specification

### 1. One door

`gitsync.py run` syncs every repository on the machine, or the ones named. The schedule, the overnight runner, the watcher, commands and sessions all use it. Nothing else pulls or pushes a space for the sync. Agents and people may still commit their own work; the sync publishes it.

Each machine has one scheduled run. The file is `gitsync.py`, because the old calendar and task sync package already holds the name `sync` in the same folder.

**Through the doors that exist today.** Until the old code is deleted, every existing caller reaches the door through the function it already calls: the task ledger's cycle (the hourly cycle, the delegation watcher, the overnight runner), the old transport's converge and sync (the box's 15-minute sync, the pods' sync scripts, commands), and the fleet sync. Each of them sends a repository to the door when that repository is switched (section 9), and runs its old code otherwise.

### 2. One lock per repository

- The lock is a file lock in the repository's common git folder. Every checkout and worktree of that repository on the machine shares it.
- It is held from the first check to the push.
- The operating system releases it when the process dies, so there is no stale lock to break.
- A second sync waits, then reports "busy". Busy is not a failure.
- The task ledger's cycle takes this lock. So does the old transport's lock, so every syncer on a machine excludes every other. A job whose own code must not change while it runs holds its code repository's lock.
- **The overnight runner holds a space's lock while a task works in that space** (owner, 13 December), so the sync never commits a half-finished deliverable and never writes the checkout the agent is writing. The lock is re-entrant within one process: the runner's own syncs before and after the task do not wait for themselves.

The lock covers one machine. Between machines, a rejected push is fetched, merged and tried again, at most three times.

### 3. Categories

The repository registry says what each repository is. A repository is looked up by its folder, then by its remote's name. A top-level space may register itself by its marker. An unregistered repository is refused and reported.

| Category | The sync | How work reaches main |
|---|---|---|
| Space (knowledge) | commits, merges, pushes | directly: reports, knowledge, tasks and journals need no branch |
| Agent's own repository | the same; an embedded core also takes updates (section 6) | directly |
| Code | takes updates only; never commits, never pushes | by pull request only |

**Code flow (owner, 2026-12-06).** The machine that wrote the code opens the pull request. The overnight agent picks that work up, and the chief of staff reviews it and nudges when it stalls. Research content is finalised and published by the communications agent in the same way. The chief of staff may merge only where a case is defined, one by one, and never into `development` or `main`. It may consolidate reviewed changes into one bigger pull request to `development`, which waits for that repository's merge gate (owner, 2026-12-06).

### 4. Syncing a space

Commit, fetch, merge, push, in that order.

**Never committed:**
- a deletion, staged or not;
- a file with conflict markers;
- a private-layer file (`*.local.*`);
- a submodule pointer;
- a file of 50 MB or more;
- a file the repository's commit hook refuses. Only that file is held back.

Ledger and log files are committed by whole lines, and only when they grew.

**A file the commit hook refuses is left out and alerts** (owner, 13 December). The rest of the space commits and syncs; the refused file stays in the working tree and is named in the alert.

**An incoming loss is held for a person.** This is a merge that would delete 10 or more files here, or cut a file of 50 lines or more to a fifth. Files moved unchanged, and files already gone here, do not count. The hold alerts, and it names the exact command that takes the change after a person has checked it (owner, 13 December): `git -C <repository> merge origin/<branch> && python3 <lib>/gitsync.py run --repo <name>`.

**The task ledger always goes out** (owner, 13 December). When a space is held for any reason (a loss, a side branch, a merge that waits for a person, a refused push), its ledger and log files that grew here by whole lines are pushed alone: one commit on the remote branch made from a temporary index, without touching the checkout, its index or HEAD. Ledger files have one writer each, so this cannot conflict. A file that does not extend the published copy is not pushed.

**The live checkout never runs a merge.** The merge is made outside it, then each changed file is swapped in one step. The old file stays linked aside until writers have finished with it, and what they added is carried over. A file that a writer changed meanwhile keeps both sides.

### 5. Conflicts

- **A ledger file** follows the ledger's own rule (DIP-0034, section 6).
- **An inbox file** (`inbox.org`): when this machine only added entries, the result is the published inbox plus this machine's new entries, keyed on `:ID:` (owner, 13 December). An entry the other side processed (removed) never comes back. Otherwise it is merged as any org file.
- **An org file** is merged task by task on `:ID:`. When that is not possible, this machine's copy stays and the other side is dropped. The report names the commit that still holds the dropped side, so the agent can check it and file a follow-up.
- **Other text** keeps both sides. Where one side deleted the file, the surviving edit stays. A binary or `.json` file keeps this machine's copy, and the report names the commit that holds the other.
- **One task** is filed for each conflict that needs a check, with a seven-day deadline.
- **A conflict that cannot be settled** leaves both commits as they are and blocks only that repository.

### 6. Taking updates

A code repository merges its default branch when all of these hold:
- it is on its default branch, with nothing in progress;
- nothing is staged;
- the update touches no uncommitted file;
- the merge is clean.

The repository's own unpushed commits do not stop it. Otherwise it is left exactly as it was and reported.

A core embedded in an agent's own repository follows the same rules from its `upstream` remote. In addition, the merged code must compile and its hooks must validate, tried in a scratch copy first.

### 7. Reporting

- **One status line per run** (`sync-status.txt`), for the job verifier.
- **Each new problem is printed once.**
- **A refusal alerts the owner** the first time, and again each day while it lasts (owner, 13 December). So does a file the commit hook refused, and an incoming loss that was held. The alert goes through the machine's own alert route (`DATACORE_ALERT_COMMAND`, or `command:` in `~/.datacore/alerts.yaml`). An alert that could not be sent is tried again on the next run. A refusal that cleared and returns alerts as new. Before this, a space on the owner's laptop stayed refused from 7 to 13 December and nobody was told.
- **`sync-attention.txt` lists what is still open on this machine:** forgotten code edits by name, dropped org sides, held files, blocked repositories. The machine's agent reads it at the start of each run and cleans up. Keeping its own code clean is part of every agent's maintenance.
- **A blocked repository makes the run exit non-zero** and never stops another repository.
- **Conditions are not failures:** being offline, or an unreachable repository with nothing waiting here.
- **A side branch** is a failure on an agent's machine and a note on a person's machine.

`gitsync.py check` gives the same picture without changing anything.

### 8. What it must not do

Rebase, force-push, stash, clean, switch branches, discard a working file, or carry another machine's work. A machine that cannot push gets its access fixed.

### 9. The switch, and the daily comparison

- **A space switches by its own marker:** `.datacore/sync-phase` saying `gitsync`, committed in the space, so it reaches every machine with the next sync and every writer changes at once. Code repositories follow the marker in the root.
- **Each machine has its own off switch,** `~/.datacore/state/gitsync-off`. While it exists, every door on that machine runs the old code. The shared marker is never deleted by a machine.
- **The daily comparison** (`gitsync_compare.py daily`) runs in the first hourly cycle of each day, before anything is synced. It copies each space (its uncommitted files included) and its remote into the machine's state folder, runs the old cycle on one copy and the door on the other, and compares what each published, path by path. Each difference is put in a registry class with the place its explanation is recorded: session work the old cycle left behind, a space the old cycle refused, a file held by a rule, the inbox rule, a held loss. **A difference outside the registry writes the machine's off switch.** The results are kept in `~/.datacore/state/gitsync-compare/`. The live space and its remote are only read.

## Rationale

- **Why one door and not better locks.** Every extra syncer had its own commit, merge and error handling, and fixes landed in some copies and not others.
- **Why the sync commits in spaces but not in code.** Knowledge has no reviewer waiting; code does.
- **Why drop a side of an org file.** The owner prefers a clean task list and a follow-up to a list with doubled tasks. The dropped side stays in history.
- **Why no guard for a branch switch during a sync.** It has been seen only in simulation. The owner's answer is isolation: simulations run in their own sandbox with their own data, such as a container, never beside live checkouts.

## Known limits

- A program that keeps a tracked file open for writing for more than a tenth of a second after the sync replaced it writes into the old copy. `git pull` has the same limit. Programs that open, write and close are safe.
- An editor that read a file before the sync replaced it, and saves its whole copy afterwards, undoes the other side's change. That is true of any sync; history keeps both.
- Switching branches in a checkout while a sync runs there can misplace work.
- The embedded-core update is covered by a test only.
- The alert reaches the owner only on a machine whose alert route works; a machine without one prints the line and keeps it in `sync-attention.txt`.

## Rollout

1. Move the code into the library after an independent review; the existing doors reach it only under the marker. **Done 13 December.**
2. One lock: the task ledger's cycle and the old transport take the door's lock, and the overnight runner holds it while a task runs. **Done 13 December.**
3. Compare the old sync and the door once on every machine's real spaces; no unexplained difference. Then the daily comparison.
4. Switch: the owner's decision of 13 December is all spaces at once ("Let's make the switch active on all spaces for all parts that we refactored").
5. Delete the old sync, the relay, the wrappers and their jobs, on the owner's word (not yet).

## Documents that change after the switch

| Document | Change |
|---|---|
| DIP-0034 (Ledger), section 6 | point to this document for how files travel; the ledger-file rules stay |
| DIP-0011 (Nightshift), points 6 and 9 | the run syncs through the one door; code delivery by pull request is unchanged |
| DIP-0050 (Cadences) | replace `ledger_transport._repo_lock` and `git_fleet_sync` with this lock and door |
| DIP-0044, DIP-0047, DIP-0009 | their references to DIP-0046 point to a superseded document; update them |
| DIP index (`README.md`) | add this document |
| `/sync`, `/today`, `/tomorrow`, `/wrap-up` | call `gitsync.py run` |
