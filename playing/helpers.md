---
title: "Helpers: VAR, return leg, test date, sports"
parent: Playing the game
nav_order: 3
---

# Helpers: VAR, return leg, test date, sports

These seven features came from the advisory boards and the strategy offsite. They are **built but not yet released** to the live game: they wait for the full release gate (see [Quality & release](../quality.md)). The text below describes how they are designed to work.

{: .note }
Status words used in this wiki: *plan only* → *built, not released* → *released* → *released and checked on a phone*.

## VAR replay

- After a **wrong** multiple-choice answer, a "VAR check" banner appears, like a video referee in football.
- One clearly wrong option is crossed out as a hint, and the child tries again.
- Right on the second try: the opponent's goal is cancelled (partial credit).
- **Only on questions with 4 or more options.** With 3 options, one wrong pick plus one crossed-out option leaves only the right answer: a free goal and no learning. This was found and fixed during review (see [Quality & release](../quality.md#lessons-learned)).

## Return leg

- If the child loses a topic match badly (0 or 1 cups), the same opponent comes back **2-5 days later** as a "return leg" card on the home screen.
- At most two return legs are offered at a time.
- This is spaced practice dressed as football drama.

## Test date ("Test on Thursday")

- A parent sets the date of a real school test for a season, in the parent area.
- The home screen and the test-review station show a countdown.
- The advice changes as the test comes closer: a full review two days before, a light review the evening before, "good luck" on the day.

## Flag a question

- A small flag button on the answer card: "this question is weird".
- The child (or parent) picks a reason: wrong answer, unclear, other.
- Flags show up in the parent area. For the English reading season, the daily content refresh fixes or rewrites flagged questions.

## Then vs now (parent area)

- Shows the topics where the child improved the most: "a month ago: 45%, today: 85%".
- Only topics with enough matches and a clear improvement are shown.

## Family fan link

- A read-only link for grandparents and family, with weekly highlights: trophies, wins, goals.
- No weak spots, no answers, no accuracy, no personal data. A nickname is optional and must not be a real name.
- The link is unguessable, expires, and can be revoked by the parent.

## Choose your sport

- A per-device setting: football (default) or basketball.
- Texts, icons and celebrations change. The game rules stay the same.
- Some seasons already have basketball matches of their own (the maths season, for example).
