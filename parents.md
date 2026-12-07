---
title: For parents
nav_order: 4
---

# For parents

The parent's time is tiny, so every parent task should take **under 3 minutes**. *"If a parent needs to read instructions, we already lost."*

## Player and progress

| Situation | What happens |
|---|---|
| **No player code** | The game works; progress is saved only in this browser on this device. |
| **With a player code** (👤 שחקן → create a code) | Progress is also saved in the cloud and can continue on any device. Type the code once on each device. |
| **Several children** | Each child gets their own code on the same site. |
| **Moving progress** | A long transfer code (starting with `BL1:`) copies all progress from one game to another. Importing *replaces* the progress on that device and code. |

{: .warning }
Anyone who knows a player code can open that progress. Do not share it.

The line at the top of the screen always says the truth about saving, for example "☁️ נשמר בענן" (saved in the cloud) or "💾 נשמר במכשיר הזה בלבד" (saved on this device only).

## The parent area (🔒 מעקב הורים)

At the bottom of the home screen, behind a short parent lock. It shows:

- **The whole league**, then **each season separately:** what is strong, what is weak, and which questions keep coming back.
- **Advice per weak topic** (for example what to practise at dinner).
- **Play recording** on/off, and the **A/B version** setting (A, B, or alternate weeks) for this device.

Designed additions (built, not yet released; see [Helpers](playing/helpers.md)):

- **Test date** per season, with a countdown and practice that tapers before the test.
- **Flagged questions**, to decide what needs fixing.
- **Then vs now**: the topics where the child improved most.
- **Family fan link**: a read-only highlights page for grandparents (trophies, wins, goals; never answers or weak spots). It can be revoked.
- **Choose your sport**: football or basketball.

## The analysis room

A separate page that reads the recorded play and answers three questions: *is he learning, does he like the subject, does he like the game?* It needs the **parent secret** (set once on the server by the parent; never shared). Read more in [Events and monitoring](architecture/events.md).

Honesty rules for one child: every rate is shown with its count ("7/12"), and under 5 cases the page says "not enough data yet".

## The daily English report

**Planned, not running yet.** For the English reading season, an AI agent will run once a day and write a short report for the parent:

- what the child played yesterday and how it went, per track;
- the current reading and vocabulary levels;
- words learned, words in progress, and words he struggles with;
- what new passages and words were added for tomorrow, and anything that went wrong.

The agent sees only ids and numbers, never the child's name.

## Making a new season

You photograph the school pages, put them in a folder, and run `/new-chapter` in Claude Code. You approve each step in a web page. Nothing reaches the child without your approval. See [The /new-chapter command](content/new-chapter.md).

## What the child is told

One line in Hebrew on his profile: the game remembers which questions were easy and hard, so the parent can make the game better, and only the family sees it. If he asks to stop the recording, it stops.
