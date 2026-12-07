---
title: Quality checks
parent: How content is made
nav_order: 3
---

# Quality checks on content

Content is checked by code before a person sees it, and by a person before the child sees it.

## Checks on a chapter

| Check | What it catches |
|---|---|
| **Chapter validator** | Wrong shape, missing fields, text too long, duplicate ids, too few or too many options, reserved names. 0 errors is required. |
| **Picture sanitiser** | Drawings may use only a short allow-list of safe SVG parts. Generated content never runs code. |
| **Maths checker** | Computes every arithmetic answer itself; a question whose key does not match is refused. |
| **Phone-screen check** | Puts every question on a phone-sized screen: nothing cut off, exercises drawn as written (not reversed). |
| **Question self-review** | Claude reviews each question against a written checklist (one right answer, no giveaways, words from the page). |
| **Full test suite** | Runs with the draft included, before the parent plays it, and again after it is added. |
| **Parent approval** | Every step, bound to the exact content the parent saw. |

## Checks on the English content pack

- The shared pack validator runs on the server for every upload (and on a dry run).
- Version must rise; a big shrink is refused; size limits apply.
- Flagged questions are handled by the daily agent first.

## After release: the flag button

Once a question is in the game, the child or the parent can flag it ("wrong", "unclear", "other"). Flags reach the parent area and the daily agent. *(The flag button is built, not yet released.)*

## Text safety

Every text from a chapter is HTML-escaped by default before it is shown, so content can never inject code into the page.
