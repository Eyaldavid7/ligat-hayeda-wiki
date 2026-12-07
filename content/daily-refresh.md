---
title: Daily AI content refresh
parent: How content is made
nav_order: 2
---

# Daily AI content refresh

{: .note }
**Status: built, not running yet.** The scheduled agent is set up but cannot reach the game yet (a network setting is pending). New texts will need the parent's approval before the child sees them.

The English reading season is designed to get new content every day from a **scheduled cloud AI agent** (Claude). It runs once a day with a fixed written prompt and no access to the code.

## What the agent does, in order

```mermaid
flowchart TD
  A[1. Fetch yesterday's summary and the current pack] --> B[2. Write the daily report for the parent]
  B --> C[3. Handle flagged questions]
  C --> D[4. Write only NEW passages and words]
  D --> E[5. Dry run on the server: every check, nothing stored]
  E -->|passes| F[6. Upload the new pack]
  E -->|fails| R[Stop; the game keeps the pack it has]
  F --> G[7. Record audio for the new items]
  G --> H[8. Finish the report]
```

1. **Read the play summary**: a compact summary with ids and numbers only (levels, accuracy per track, words learned and struggling). It needs the parent secret.
2. **Write the daily report** for the parent.
3. **Fix flagged questions** first: check "wrong" answer keys against the passage; rewrite "confusing" ones.
4. **Add, never retype.** The agent writes only the new items; a script merges them into the current pack, so nothing the child has not seen yet is lost.
5. **Dry run.** The server runs every check without storing anything.
6. **Upload.** The server checks again, archives the previous version, and stores the new one.
7. **Record audio** for new passages and words (optional; skipped on failure, the game then uses the device voice).

## Safety rules on the server

- The pack must pass the shared validator (the same code the game uses).
- The version number must go **up**.
- A pack that **shrinks** by more than 20% is refused (only a person can override this).
- Size limits on packs and audio files.
- The newest 7 versions are kept, and any of them can be restored (**rollback**).

**The agent's golden rule:** never upload a pack you are not sure about. The game keeps working with the pack it has.
