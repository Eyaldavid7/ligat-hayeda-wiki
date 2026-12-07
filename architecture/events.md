---
title: Events and monitoring
parent: Architecture
nav_order: 3
---

# Events and monitoring

"Monitoring" means **recording how the game is played**, so the parent and the team can see whether the three goals are met. The parent approved it before it was built, and can switch it off.

## What is recorded

Each record is an **event**: one line that says what happened and when. Events wait in a small outbox on the device and are sent in batches.

| Event | When |
|---|---|
| `session_start` / `session_end` | The app opens / is hidden for 10+ minutes |
| `match_start` / `match_end` / `match_quit` | A match starts, reaches full time, or is left early |
| `answer` | Each answer: question id, right or wrong, first try or retry, seconds to answer |
| `explain_close` | How long the explanation card stayed open after a miss |
| `return_leg_offer` / `return_leg_take` | A return leg is offered / accepted |
| `lab_open`, `album_open`, `sticker_view` | Visits to the lab and album |
| `flag_q` | A question is flagged |
| `er_level_change`, `er_word_update` | English reading level changes and word box updates |
| `err` | Something broke |

Every event carries a schema version, a random session id, the local day and time of day, the device type (phone/tablet/desktop), the game version, the **variant (A or B)**, and the season, station, question and syllabus-point ids.

## What is never recorded

- The child's name or player code.
- Anything typed, or any free text.
- Location, IP address, contacts, camera, microphone or screen recordings.
- Device model, browser fingerprint or screen size.
- Photos of school pages.
- Any third-party analytics, advertising or tracking code.

**It is never used to** punish the child, take away screen time, show speed scores, or compare him with other children.

## Where the data lives

- Events go to a **separate store**, apart from the saves.
- Player codes are replaced by a keyed one-way hash before storing.
- A daily job joins each finished day into one file and deletes events older than 12 months.
- Reading events needs the **parent secret**.

## The analysis room

A dashboard page for the parent. Main views: overview with L / S / G cards and up to three warning lights; when he plays; seasons and "fit" points; matches and losses; explanations; question health; guessing; experiments (A vs B); notes and tests; raw events; and **"Ask an AI"**, which builds a privacy-safe export (ids hashed, exact times removed) with ready prompts.

## The key numbers

- **North Star: new "fit" points per week.** A syllabus point is *fit* when the child answers it right on the first try on **2 different days**.
- **Honesty rules for one child:** every rate with its count; no number under 5 cases; no claims of cause.

## A/B comparison

The Experiments view puts A beside B: sessions he started himself, minutes per session, matches played to full time, first-try accuracy, fit points per week, explanations read, playing on after a loss, and album/lineup visits per session. See [Version A and version B](../playing/versions.md).
