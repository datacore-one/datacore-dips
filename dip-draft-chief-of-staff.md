# DIP-XXXX: Chief of Staff

| Field | Value |
|-------|-------|
| **DIP** | XXXX (number given at ratification) |
| **Title** | Chief of Staff |
| **Author** | Datacore Team |
| **Type** | Core |
| **Status** | Draft, ratified in substance by the owner on 9 December 2026; rewritten whole on 13 December with his decisions of that day. The owner merges. |
| **Created** | 2026-12-06 |
| **Tags** | `chief-of-staff`, `briefing`, `approvals`, `inbox`, `model-routing`, `deployment` |
| **Affects** | the chief-of-staff module; its jobs in `lib/jobs/manifest.yaml` and the pod definition; the desktop app's imports of the module; the chat gateway's plugin; four core tools that send Telegram text |
| **Specs** | `2-datacore/2-projects/cos-poc/SPEC.md` (the target); the implementation is `cos/` in the chief-of-staff module |
| **Depends** | [DIP-0034](DIP-0034-event-ledger-substrate.md) (task ledger), [DIP-0035](DIP-0035-job-contracts.md) (job health), [DIP-0037](DIP-0037-grounded-briefings.md) (grounded briefings), [DIP-0032](DIP-0032-egress-enforcement.md) (egress), [DIP-0050](DIP-0050-cadences-as-assigned-duties.md) (cadences), and two drafts of the same date: Delegation and Sync |
| **Supersedes** | the module's own `docs/DIP-0030-chief-of-staff-orchestration.md`. No ratified DIP governs this module today. |

## Summary

The chief of staff is the one agent the owner talks to. Its module does four things:
1. **The morning.** One briefing, on the journal page, spoken and opened in the owner's chat, done by 09:00 his time.
2. **The day's routine.** The inboxes, the research digest, the evening review and the weekly plan, run unattended.
3. **Approvals.** One store, one door, one rule for who may decide.
4. **Its own upkeep.** It runs from a checkout updated by pull, on every machine, and its own code edits go to review.

Anything else belongs to another part of Datacore.

## Motivation

On 6 December 2026 the module was 10,034 code lines.
- An uncommitted edit by the agent froze the machine 51 commits behind.
- The briefing finished after 09:00 on about 16 of 26 November mornings.
- The evening review had not been able to run its command since 29 November.
- Its nightly merge tool had had nothing to merge since August.
- Two of its checkers repeated the core job verifier.
- Every rewrite of the journal page could delete the page's title.

The rebuild gives the same answers on real data where the old code was right.

## Specification

### 1. The morning

- **Order:** sync and news; wait for the owner's health reading; write the briefing; mail section; journal page; the text briefing in the owner's chat; voice message; opener.
- **Delivered** means both: the text briefing and the voice message each reached the owner's chat today, and each is recorded.
- **The wait** starts no earlier than 08:15 and ends at 08:45 local. A reading that lands later replaces the health section once, with one note.
- **Done by 09:00 local.** On time matters more than never twice. The run records its own process start, so a restart is recognised at once. The catch-up runs it again until 09:00, at most twice, and then says once that it was missed.
- **Nothing old is sent as today's.** A briefing counts only if this run made it and it records which model wrote it.
- **The page** starts with one date title, `# <Weekday>, <Month D, YYYY>`, the weekday computed. It has one `## Daily Briefing` block, replaced and never appended; every section inside is level 3, and a heading the model wrote is demoted. No line the page owns is ever inside it. The owner's `### Updates since briefing` is carried over.
- **Plain words on the page.** The Fleet section names at most three still-broken promises by their own sentence, then how many more and where the full list is; never test names or paths. An item listed more than once in a section is shown once with a count.
- **The morning check** reads the routing file, what the briefing recorded, the page and the two delivery records. It never reads env files, so a setting nobody uses cannot turn it red.
- **Mail** that was not triaged is said to be not triaged, never clean.

### 2. The day's jobs

- **One wrapper.** A failed run sends nothing, raises one alert, records "failed" and ends in a `FATAL:` line. A good run sends one summary.
- **No job commits.** The space sync does, file by file.
- **The inbox:** finished entries are archived in code. The model does the knowledge work and answers one decision per capture; code applies it through the task tools, in the same space only. The chief of staff decides what it is sure about; only the rest is marked for the owner. Every capture is afterwards in the inbox, its archive or the task ledger.

### 3. Models

- **The routing file decides** which provider and model a task uses, in one line per task (the briefing: OpenRouter first, owner, 13 December). The generator passes that route and its one fallback to the writing step, whatever any env file says; env copies are never a second source.
- **One fallback, on the other paying path.** Never a metered key. The answer says when it fell back.
- **The plan is called with the safety guards, or not at all.** A limit or payment message is a failure, never an answer.

### 4. Approvals and questions

- **One door** writes the store. A request past its time reads as expired; nothing writes that.
- **Who may decide:** the owner through his own channels, a person in the roster, or the chief of staff (found by role) on another agent's request. Never on its own. No other agent decides.
- **A question** is asked once with two buttons, repeated once after 7 days, and parked after 14. A dismissed one never returns.

### 5. Code on every machine

- **A checkout updated by pull, the box host too.** One check is red when no pull has reached a checkout for 2 hours, when it holds staged or changed files, when it is off main, or when a copy stands where a link belongs. Taking updates moves to the Sync draft's one door when that ships.
- **An agent's own edit** is committed at the end of its run to a pushed `winston/<date>-<topic>` branch; then the live checkout returns to main. What cannot be committed is reported by name.
- **Merging:** only where a case is defined, one by one, and never into `development` or `main`. It may consolidate reviewed changes into one bigger pull request to `development`, which waits for that repository's merge gate. No case is defined yet.

### 6. The box host

Two duties run on the host, because a pod that is down cannot say so: is every promised machine there, and is the host in order (login, firewall, checkout, and each agent's newest backup read to its end).

## What it must not do

Send mail; post outside the owner's chat and the alert group; approve its own requests; sign as the owner; merge outside a defined case; stash, reset, rebase or force; commit another writer's file; keep a second checker of something the job verifier judges.

## Left out, and where it went

| Part | Where |
|---|---|
| nightly delegation review | the Delegation draft |
| merge tool for overnight branches | dropped: no such branches since 11 August |
| morning verifier, health digest, token check | the job verifier [DIP-0035]; two checks move into the briefing job's entry (mail section present, opener delivered) |
| backup and restore-check jobs | `host-verify` reads the fleet backups |
| cadence triage from the old runner's records | core's cadence judge |

## Conformance

`python3 -m pytest tests/rebuild` in the module and `docs/rebuild-live-jobs.json`: every live job has a door, or is kept, handed over or dropped with its evidence.

## Rollout

- **Moved in wired to nothing**, with an independent review (13 December).
- **The switch, all parts at once** (owner, 13 December, replacing one part at a time with a day side by side): the morning, the day's jobs, the questions and the upkeep check. Each old entry script hands its run to the new door while that part's marker exists (`~/.datacore/cos/switch/<part>`); removing the marker puts the part back.
- **Before the switch,** the comparison tool runs once on real data and shows no unexplained difference. **After it,** it runs daily; a difference nobody has explained removes that part's marker and says so in the alert group.
- **Deleting the old code** follows in one change, on the owner's word, after the daily comparison has stayed clean. Fifty promise test files name the old files; they move only on the owner's word.
