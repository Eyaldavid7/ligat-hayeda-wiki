---
title: History
nav_order: 10
---

# History

From a one-file prototype to a multi-season game in about a week, by one parent and AI agents. Dates are from the project's git log.

## Before the project

**ליגת הגוף** ("the body league"): a single web page with a script of about 2,100 lines, made for one grade-4 science unit. The first player loved it, and asked to play it.

## Timeline

| Date (2026) | What happened |
|---|---|
| **30 Nov** | The original game kit is imported exactly as shipped. Tests are added first (browser tests and unit tests) so nothing can change unnoticed. |
| **30 Nov** | **Milestone 1: the split.** Step by step, the one big script becomes an engine of small modules; the body chapter becomes data; the 3D lab becomes the body chapter's plugin. The game behaves identically after every step. QA: 90/100. |
| **1 Dec** | **Milestone 2: the chapter format.** A chapter validator, a safe SVG drawing format, new question types (order, match), and a deliberately hostile test chapter. QA: 88/100. |
| **1 Dec** | **Milestone 3: one shared league.** The season picker, one league across all seasons, save format version 2, and safe merging of two devices. QA: 82 → 88. |
| **1 Dec** | **Milestone 4: `/new-chapter`.** Make a chapter from photos with approval in web pages; the plants demo; strict maths checks. QA: 76 → 81 → 86. |
| **1 Dec** | The league gets its new name: **ליגת הידע**. |
| **2 Dec** | The **maths** and **English homework** seasons are added. Final report of the rebuild: 401 unit and 187 browser tests passing. |
| **2 Dec** | **First advisory board:** how to make him learn, love the subject and love the game. |
| **2 Dec** | **Monitoring:** play recording, the server endpoints, and the analysis room on real data. A publish check confirms it is safe to publish. |
| **2 Dec** | **Second advisory board** on the football layer, and **version B** built as an A/B test on the same save. |
| **3 Dec** | A money-skills season ("כסף חכם") is built, then removed by the parent's decision. |
| **6 Dec** | **English reading & vocabulary** season: adaptive levels, spaced repetition, a content API, a recorded voice and a daily AI refresh. |
| **7 Dec** | Reading now starts at level 3, matching the first player's class. |
| **7 Dec** | **Strategy offsite** in Zanzibar: the company name GoalEd, vision, SWOT and a six-month plan. |
| **7 Dec** | Seven features (VAR, test date, return leg, then-vs-now, flag, fan link, sport) are built; 524 unit and 229 browser tests pass. The premature-deploy and VAR lessons lead to the new release rules. |
| **7 Dec** | **Michal Oren** is chosen as team leader; she and the product manager review every ticket. |

## By the numbers (end of the first week)

- 68 commits.
- Five seasons in the game.
- Over 750 automated tests.
