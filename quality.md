---
title: Quality & release
nav_order: 7
---

# Quality & release process

The child trusts the game because a parent made it. A wrong question, a giveaway or a data leak breaks that trust. So every change passes the same gates.

## The tests

| Kind | Tool | What it checks |
|---|---|---|
| **Unit tests** | `node --test` | Merge rules, save upgrade, chapter validator, SVG sanitiser, pack validator, event schema, server functions |
| **Full-game browser tests (e2e)** | Playwright, on a phone and a desktop screen | Every question type, every season, saves and cloud sync, version A and B, the parent area |

Run everything with `npm test` (about five minutes). At the last count: **524 unit tests and 229 browser tests passing**.

## Rules for running tests

1. **One test run at a time.** Never two suites in parallel on the same machine or server port. Parallel runs gave false results.
2. **Read the tool's own exit code.** Exit code 0 is green. A line that "looks green", a filtered output or a partial run is not. *"Green on part of the suite is not green."*
3. **The full suite before any release:** unit and e2e, phone and desktop, in one run. Report the counts.

## The release gate

```mermaid
flowchart LR
  T[Ticket with acceptance criteria] --> B[AI builder writes code]
  B --> R[Team leader reviews the diff]
  R --> G1{Full suite green?}
  G1 -->|no| B
  G1 -->|yes| Q{Independent QA passed?}
  Q -->|no| B
  Q -->|yes| GO{Assistant's go?}
  GO -->|yes| D[One deploy]
  D --> P[Check on a phone, in A and B]
```

**No deploy without all three:**

1. the full test suite is green;
2. an **independent QA agent** passed it (never the agent that built it);
3. the founder-facing assistant gave an explicit **go**. The founder can always say stop.

**One release = one deploy.** After the deploy, the live site is opened on a phone (or phone emulation) and every changed feature is checked in **variant A and variant B**.

### QA gates during the big rebuild

Each milestone had an independent QA score out of 100, with a second or third pass after fixes:

| Milestone | QA scores |
|---|---|
| 1. Engine and body chapter split | 90 |
| 2. Chapter format, question types, drawings | first pass, then 88 |
| 3. Season picker, shared league, save upgrade | 82 → 88 |
| 4. `/new-chapter` command, approval pages, maths support | 76 → 81 → 86 |

## Every ticket must say

Goal (in the child's or parent's words) · status truth · the flow with the exact Hebrew texts · acceptance criteria including the smallest, empty, first-day, no-network and old-save cases · variants A and B · saved data · events · server behaviour · privacy · tests · fun check ("would a 9-year-old want to do this again?") · definition of done.

## Lessons learned

### The deploy incident

Seven new features went out in **five deploys in one morning**, before a full green run, before independent QA, and before the go. Nothing was lost, but work was called "Done" that was not checked.

**The rule that prevents it:** one release = one deploy, only after all three gates. The live site went back to the last verified version; the seven features went live again later. From now on each deploy gets one line in a release log: date, version, test numbers, who did QA, who said go, and what was checked on a phone.

### The VAR giveaway

The VAR replay was specified for "3 or more options". With 3 options, the child's wrong pick plus one crossed-out hint left only the right answer: a free goal and no learning. Green tests did not catch it, because the mistake was in the spec.

**The rule that prevents it:** every "help" mechanic gets a test for its smallest case, written into the ticket before code. VAR now needs 4 or more options.

### Misleading green

Parallel and partial test runs looked green when they were not. **The rule:** one run at a time, read the exit code.

## Rollback

| What went wrong | How to go back |
|---|---|
| A bad site deploy | Netlify keeps earlier deploys; publish the last verified one again. |
| A bad new season | Hide it with one command (nothing is deleted) and upload the site. |
| A bad English content pack | Restore an earlier pack version (the last 7 are kept). |
| A bad cloud copy of progress | Import a good transfer code; it replaces the stored copy. |
| Version B upsets the child | Set every device back to version A. Nothing is lost. |

Rollback does not undo a data leak. That is why privacy is checked **before** release, not after.

## Privacy rules for children

- No child name, player code, email or phone in any event. Events carry ids, not people.
- Nothing about the child is reachable without a secret.
- Public links show only achievements, never answers, accuracy or weak spots.
- Every link or token can be revoked, and revoke is verified by the server's answer.
- Free-text fields (nicknames) say "not a real name" next to them.
- Anything that needs legal review does not start building before a legal review is done.
