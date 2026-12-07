---
title: Version A and version B
parent: Playing the game
nav_order: 4
---

# Version A and version B

The game has **two versions of the football layer**, tested against each other with one child (an A/B test).

![Version B's home screen offers the child his own player](../assets/screens/version-b-home.jpg){: width="300" }

## What is different

| | Version A (the original) | Version B (the redesign) |
|---|---|---|
| Starting eleven | Mostly decoration | Tells the story: forwards score, midfielders assist, a man of the match names the skill |
| New players | Unlocked by trophy totals | Arrive from events he earns; he picks 1 of 3 visible cards |
| Big title prize | A large trophy jackpot | A small prize, a dated cup in the cabinet, and a choice of a legend card |
| Scoreboard | The result text can disagree with the score | The words match the score ("lost 3:5, 1 cup for the fight") |
| Lost a cup match | Wait for next week | A short review of what he missed, then an immediate replay |
| Players and topics | No link | Players become **topic specialists**, with a frame that only rises |
| Album | One long list | Season pages, plus the old full view |
| "My player" | A default star | A nickname-based card of his own (offered once) |

The questions, seasons and learning rules are **the same** in both versions.

## The rules of the test

- **Per device, not per player.** The version is chosen in the parent area (A, B, or "alternate weeks") or by opening `/a/` or `/b/`. Default: A.
- **Same save.** Both versions use the same progress and the same cloud copy. B keeps its own extras in a separate part of the save, so switching never loses anything.
- **Every recorded event says which version** it came from, so the analysis room can compare them.
- **Honest with one child:** alternate whole weeks (A, B, A, B), run at least 4 weeks, and decide only on a clear difference that holds in both B weeks. Otherwise keep the simpler version.
- **Stop at once** if the child complains twice, a warning light comes on, or something breaks: set every device back to A.

See [Events and monitoring](../architecture/events.md) for what is compared.
