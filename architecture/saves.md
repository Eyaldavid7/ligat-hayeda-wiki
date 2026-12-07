---
title: Saves and merging
parent: Architecture
nav_order: 2
---

# Saves and merging

## Where progress lives

1. **On the device** (browser local storage): always.
2. **In the cloud** (Netlify Blobs), when a player code is set: one copy per player code.
3. **As a transfer code** (`BL1:...`): a long text the parent can copy to another game.

## The save format (version 2)

```
{
  // the original fields, meaning frozen for ever: league data + the body season
  levels, best, history, xs, weak, trophies, pick, lineup, ...

  // added in version 2
  v: 2,
  cur: "math",                 // the season being played
  ch: {                        // one entry per other season
    "math": { u, cv, levels, best, xs, weak, history }
  },
  b: { ... }                   // version B's own data (A never reads it)
}
```

- `ch[id].u` is the time of the last change to that season; it drives the merge.
- The weak list stores only question ids and a counter, not copies of questions.
- **Loading never deletes progress.** Anything a client cannot understand is left where it is and ignored.

## Merging two devices

Two devices (a phone and a tablet) can play at the same time. The server and the browser use **the same merge rules** (shared code in `public/shared/`):

| Data | Rule |
|---|---|
| Trophies, titles, each day's play count | Keep the **larger** of the two |
| Match history | **Union** of both lists (newest 200; 60 per season) |
| A season played on only one device | Kept |
| A season played on both | The later copy is the base; matches and higher levels from the other are added |
| English words (Leitner boxes) | Highest box per word: a learned word is never lost |
| Version B data | Joined; progress only grows, settings follow the copy changed last |
| Answers given in a match that is not saved yet | Replayed on top of the merged copy, so they are not lost |

## Protecting the cloud copy

- **Write conflicts:** the server uses a version tag (ETag) and retries; the client re-sends after short waits.
- **Impossible numbers** (for example a trophy count no real play could reach) are refused.
- **Size limits:** a write that would make the stored copy too large is refused; nothing is thrown away to make room.
- **Clocks from the future:** a timestamp later than the server's clock is set to now.
- **The parent's way out** of a bad stored copy: import a good transfer code, which replaces it.
