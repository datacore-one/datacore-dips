# DIP-0035: Job health — one check, one repair per job

| Field | Value |
|-------|-------|
| **DIP** | 0035 |
| **Title** | Job health: one check, one repair per job |
| **Author** | Gregor, Claude |
| **Type** | Infrastructure |
| **Status** | Accepted: ratified by the owner on 9 December 2026 (rewritten whole; replaces "Job Contracts + Unified Verifier", ratified 2026-08-27, and its follow-ups) |
| **Created** | 2026-07-30 |
| **Updated** | 2026-12-13 |
| **Depends on** | DIP-0034 (the task ledger), DIP-0011 (the overnight runner) |

## Summary

Every scheduled job is declared once, in the job list, with the files it must leave behind and what each must hold. On each machine one check reads that list, judges each job of that machine against its contract, and writes one verdict per job per run to the space's log. A failing job gets one repair task, filed through the task ledger's one door under the key `repair:<job>`. It is assigned to the agent that lives on the job's machine, or to a person when the list or the machine says so. A pass closes the repair, and a later failure reopens the same task. The repair's own check is the same check, with the job's contract unchanged.

**What the owner said:**
- **5 November 2026:** watchers and repair jobs are to be "simplified and refactored, not added to".
- **6 December 2026,** accepting this rewrite's target: "one check of job health, and one repair per failing job, keyed."
- **6 December 2026,** decision board `jobs-fat-loss`:
  - a repair runs without approval ("it should not add bloat, minimum changes");
  - a cancelled repair stays cancelled;
  - the job list, not the error text, says what belongs to a person;
  - only jobs in the list are judged;
  - nobody is messaged per failing job, and the owner hears once when a repair becomes his ("there can be an update in the daily briefing").

## Why it was rewritten

The text of 2026-07-30 described a declared job list and one verifier that only detected and alerted. It left remediation as an open question. Four months of follow-ups then answered it several times, each in its own file:
- a streak counter that changed the alert's wording after three failures;
- a repair intake with its own circuit breaker, usage pause, failure classes and code fingerprints;
- a "job-verify: ... is failing" task in the inbox for recurring failures;
- a morning sweep on the box with seven finders of its own, a second repair intake, a re-check and its own paging rule;
- an escalation report, judged again by the verifier through a file.

**The code grew to match:** five judges of job health, three ways a failing job became a task, five rules deciding whether to message a person, and 4,146 code lines in 14 files.

**What the real history showed (6 September to 6 December 2026):**
- 174,762 verdicts across five machines, 25% failing;
- 1,177 machine-made tasks about job health, up to 54 for one job;
- of the 937 repair tasks, 13 were done and 16 sit in review; 906 were cancelled, most by the owner.

## Specification

1. **The job list** is the one declaration of scheduled work: the tracked `.datacore/lib/jobs/manifest.yaml`, with the installation's `manifest.local.yaml` laid over it. A local job replaces the tracked job of the same name; local-only jobs follow.
   - **A job** has `name`, `machine`, `schedule`, `cmd` and `artifacts` (at least one).
   - **Optional job fields the check reads:**
     - `repair: host` and `delegate: false` (the repair is a person's);
     - `require_synced_repos`;
     - `every` with `after` (a visitor's gated duty).
   - **An artifact** has:
     - `path`, where `~`, `{today}` and `*` (its newest match) are expanded;
     - `check`, with an optional `arg`;
     - optional `max_age_hours` and `since` (`join` or `arrival`).
   - **Check types:**
     - `exists`, `nonempty`, `min_bytes`, `json_has_keys`;
     - `regex` (any line);
     - `last_line_regex` (the last non-empty line);
     - `no_crash` (no crash marker in the last 40 lines, unless the last line says `result: ok`).
   - **Fields other tools read stay in the list:**
     - `required_env` (the config plane, DIP-0036);
     - `exit_ok` (the run envelope);
     - `scope` and `trigger` (the visitor join).
   - `on_fail` is no longer read.
   - **A malformed entry** is reported as ignored, and every other job is still checked.
2. **The one check** judges each artifact of each job on its machine:
   - it exists;
   - it is no older than `max_age_hours`, in wall-clock age on every machine (a visitor checks itself only after its join has run its duties);
   - a visitor's duty was written in this session, or in this window for a gated duty;
   - its type check holds;
   - a job whose repository is behind its upstream gets only that failure.

   An empty file is read once more after three seconds. Nothing raises: a bad file, pattern or entry is that job's failure, never the end of the run.
3. **One verdict per job per run** goes to the space's log (`metric.attest`, data `{metric: job.verify, job, ok, failures}`). The log is never replayed. The record's shape is unchanged, so the delegation gate and the reliability scoreboard read it as before.
4. **One repair task per job, ever.** A failing job's repair is `Ledger.ensure("Repair <job>: failing on <machine>", key="repair:<job>")` in the system space. It carries the job, the machine, the failures, the hash of the job's entry, and its check.
   - **Who repairs:** the agent that lives on the job's machine (owner, 2026-10-01).
     - A person's machine, or a job marked `repair: host` or `delegate: false`, gives the repair to that machine's person or the owner, without the `AI` tag.
     - A job nobody can repair is reported, and nothing is filed.
   - **A pass closes it.** The check sets it DONE, writing as its own writer (`jobcheck@<machine>`), so the agent that did the repair never confirms its own work.
   - **A later failure reopens the same task,** with the current contract and failures, and its run bookkeeping cleared.
   - **A cancelled repair stays cancelled** until a person reopens it (owner, 2026-12-06).
5. **A repair runs without approval** (owner, 2026-12-06). This narrows the rule of 2026-08-28 and 2026-11-17 that machine-made work waits for approval; for repairs filed by the one check, the owner's merge of any code change is the gate.
   - The overnight runner counts the one check's own writes on a `repair:` task as approval, as it counts the daily canary's task.
   - Any other agent changing what the work is voids that approval, as for every task.
   - A code change is still a pull request only the owner merges (owner, 2026-09-25).
   - After three failed checks the runner hands the task to a person (DIP-0011).
6. **The repair's check** is `jobcheck.py check --job <job> --machine <machine> --contract <hash> --task <id>`. It passes only when the job's entry is byte for byte what it was when the repair was filed, and either the job passes or the task's pull request is open.
7. **Who hears about it.**
   - Nobody is messaged per failing job.
   - The check prints one line, once, when a repair becomes a person's, and one line per job nobody can repair. The existing alert wrapper relays these lines.
   - The daily briefing reports repairs that became the owner's, one line each: open `repair:` tasks assigned to him, or tasks waiting for a person after three failed tries.
8. **One door in:**
   - `jobcheck.py run --machine M [--space DIR] [--dry]`, on each machine's schedule;
   - `jobcheck.py check ...`, as each repair's check.

   `run` exits 1 when any job fails. `--dry` writes nothing and sends nothing.

### What it must not do

- File a second repair task for a job.
- Leave a repair open for a job that passes.
- Refile a repair a person cancelled.
- Change the job list.
- Run, restart or edit a job.
- Merge anything.
- Guess from an error's text who must repair it.
- Judge anything that is not a job in the list.
- Message a person per failure.
- Stop because one job or one entry is bad.

### Invariants (each is a test in the reference implementation)

1. One repair task per job, whatever the sequence of runs, passes and failures.
2. A passing job has no open repair after the run that saw it pass.
3. Exactly one verdict per job per run; none on a dry run.
4. Nothing raises on bad input.
5. A repair goes where its check can run: the job's machine's agent, or a person.
6. A changed contract is never a fix.
7. A cancelled repair is never reopened by the check.
8. Only jobs in the list are judged.

## Absorbed and superseded

| Earlier text or code | Now |
|---|---|
| Alert routing per job (`on_fail`, `--alert`), the daily cool-down, the 24-hour withheld window, grouped escalations | point 7: a person hears once when a repair is theirs |
| Open question 2 (remediation policy) and the streak counter that answered it (2026-09-03) | points 4 and 5: the open repair is the streak; the runner's three failed checks (DIP-0031's threshold) hand it to a person |
| The repair intake, its circuit breaker, usage pause, failure classes and fingerprints | point 4 and the runner's own limits |
| The "job-verify: ... is failing" task | point 4: the repair is the task |
| The morning sweep and re-check, their seven finders and second repair intake | gone (owner, 2026-12-06): what is worth repairing is a job in the list |
| The escalation report and its job | a ledger query: repairs a person must take |
| Text markers for faults no agent can fix | the list's `repair: host` field (owner, 2026-10-23 and 2026-12-06) |
| Sleep accounting for the laptop | wall-clock age (point 2): it changed no verdict on 30 of 30 Mac jobs |
| `fix_check.py` (contract unchanged and the job verifies; an open pull request waits) | point 6 |
| Verdicts as signed events in the old event files | point 3: the log, unsigned (owner, 2026-12-06, phase E board) |
| Open question 1 (paths still marked to verify) | unchanged: the list's honesty convention stays |
| Open questions 3 and 4 (cross-machine view, schedule syntax) | withdrawn: no reader needs them |

**Kept as they are, outside this document:**
- the run envelope (`jobs/run.py`);
- the job list's two lints (`grounded`, `fixtures`), run as tests;
- the cadence counter (`cadence_liveness.py`), a producer whose file one job's contract reads;
- the roster helpers in `jobs/manifest.py`.

## Documents that depend on this one

| DIP | What changes |
|---|---|
| DIP-0011 (overnight runner) | A `repair:` task the one check wrote runs without a person's approval, like the daily canary's task. "The job verifier reports a failed run" becomes "the one check" |
| DIP-0031 (error handling) | None: its three-run threshold is the runner's three failed checks |
| DIP-0034 (task ledger) | None: the repair uses `Ledger.ensure`, `set reopen=true` and `Log` as specified |
| DIP-0036 (config plane) | The audit moves from `job_verify.py --doctor` to its own command line in `config_plane.py` |
| DIP-0037 (grounded briefings) | None: the `job.verify` record is unchanged |
| DIP-0039 (server-first artifacts) | The server's verifier cron becomes the one check |
| DIP-0041 (executor adapters) | Its example command names the one check |
| DIP-0044 (actor identity) | None: `--machine` is unchanged |
| DIP-0050 (cadences as duties, draft) | A late cadence is no longer escalated per cadence through the repair intake; the cadence count is one job, with one repair |

## Reference implementation

- **`2-datacore/2-projects/jobs-poc/jobcheck.py`:** 285 code lines and 31 tests.
- **A three-line change to the overnight runner:** `patches/taskrun-repair-approval.diff`.
- **Proven on three months of real verdicts:** 119 repair tasks where the old code filed 1,177, and the same verdicts as the old check on all 30 of the Mac's jobs.

It moves into the live code at fat-loss step 8, wired to nothing until the switch.
