---
title: Server functions and APIs
parent: Architecture
nav_order: 4
---

# Server functions and APIs

All server code is in `netlify/functions/`. Each function declares its own path. Data is stored in **Netlify Blobs** (a simple key-value store). Secrets are set as environment variables in Netlify and are never in the code or in this wiki.

| Function | Path | Who may call it | What it does |
|---|---|---|---|
| `progress.mjs` | `/api/progress` | Anyone with the player code | Reads and writes a player's save; merges with the stored copy (see [Saves and merging](saves.md)) |
| `events.mjs` | `/api/events` | The game | Receives batches of play events; checks them against the event schema |
| `events-maintenance.mjs` | (no address; runs daily) | Scheduler | Daily upkeep: joins each day's event batches, deletes events older than 12 months |
| `monitor.mjs` | `/api/monitor` | Parent secret only | Reads events for the analysis room; a compact English-reading summary for the daily agent |
| `content.mjs` | `/api/content/english-read` | Read: public. Write, history, rollback: parent secret only | Serves the English content pack; validates and stores new versions; keeps the last 7 |
| `audio.mjs` | `/api/audio/<key>` | Read: public. Write: parent secret only | Serves recorded MP3s, cached for a year |
| `fan.mjs` | `/api/fan` | Create/revoke: parent. View: anyone with the link | The family fan link *(built, not released)* |

## The English content pack

- **Loading order in the game:** the server's pack (cached 5 minutes) → the last pack cached on the device → the starter pack built into the game.
- **Upload checks:** shared validator, rising version, no big shrink, size limit. A *dry run* runs every check and stores nothing.
- **Rollback:** list the stored versions and restore one. Only the parent (or the agent, with the secret) can do this.

## Recorded audio

- Each recording is named by a short hash of the voice settings and the text. The same text always maps to the same file.
- The game tries the static file first, then the audio store, then the device's own voice.

## Designed but not built

A server-side chapter store, a parent "manager" screen in the browser, and generating chapters with the Claude API on the server are designed in the architecture document but **deferred**. Today `/new-chapter` runs on the parent's computer instead.
