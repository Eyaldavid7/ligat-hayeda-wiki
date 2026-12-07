---
title: The /new-chapter command
parent: How content is made
nav_order: 1
---

# The `/new-chapter` command

`/new-chapter` is a command (a "skill") for **Claude Code**, the AI coding assistant. It turns photos of a child's school material into a new season of the game, step by step. After every step it **stops and waits for the parent's approval in a web page**.

It needs no extra API key and no paid service beyond Claude Code itself. Nothing leaves the computer: no upload, no web search for content.

## Before you start

1. Photograph the school pages (good light, straight).
2. Put the photos in a folder `materials/<chapter-name>/` in the project. iPhone HEIC photos are converted automatically.
3. Open Claude Code in the project folder and type `/new-chapter <chapter-name>`.

## The five steps

```mermaid
flowchart LR
  P[Photos of school pages] --> S1[1. Syllabus]
  S1 --> S2[2. Stations and questions]
  S2 --> S3[3. The picture]
  S3 --> S4[4. Parent plays the draft]
  S4 --> S5[5. Add to the game]
  S1 -. parent approves .-> S2
  S2 -. parent approves .-> S3
  S3 -. parent approves .-> S4
  S4 -. parent approves .-> S5
```

| Step | What Claude does | What the parent does |
|---|---|---|
| **0. Where do we stand?** | Checks whether this chapter already exists and continues from there. | Nothing. |
| **1. Syllabus** | Reads every photo and writes what the material teaches, as topics and points. Lists anything unreadable as a question. | Reads the syllabus page, answers questions, chooses "for a test" or "for practice", approves. |
| **2. Stations and questions** | One station per topic. Writes questions from the pages only (multiple choice, true/false, order, match). Checks every question itself first. | Reads the questions page, asks for changes in their own words, approves. |
| **3. The picture** | Draws a simple picture of the chapter and adds "tap the part" questions. | Approves the picture. |
| **4. Play the draft** | Runs the **full test suite** with the draft included, and checks every question on a phone-sized screen. | Opens the chapter in the real game on the computer (the child's progress is not touched) and approves. |
| **5. Add to the game** | After a clear "yes", adds the chapter to the game's chapter list and runs all tests again. | Uploads the site. The child sees a new season. |

## Rules that are never broken

1. **Stop after every step.** Only a press on "מאשר" (approve) or a clear "yes" counts. Silence or "looks good, but..." is not approval.
2. **An approval is an approval of what the parent saw.** If even one word changes after approval, that step is marked *changed after approval* and must be approved again. The page shows only what changed.
3. **Only what is in the material.** In a practice chapter, and only if the parent allowed it, new exercises of the same kind may be added.
4. **Never guess, never overwrite silently.**
5. **Check before you show.** The parent should never be the one who finds a broken question.
6. **Never remove another chapter to "fix" a failing test.**

## Two modes

| Mode | When | What is allowed |
|---|---|---|
| **For a test** | The child has a test on this material | Strictly the pages' own content and wording |
| **For practice** | Extra practice | The parent may allow new exercises of the same kind as the pages |

## Later changes

- **Fix a question** in a season that is already in the game: run `/new-chapter <name>` again and say what to fix. The child's progress is kept.
- **Hide** a season (nothing is deleted), **show** it again, or **remove** it, with one helper command each.
