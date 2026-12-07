---
title: Architecture
nav_order: 6
has_children: true
permalink: /architecture/
---

# Architecture

The game is a **static website** plus a few **serverless functions**, hosted on Netlify. There is no build step and no framework: plain HTML, CSS and JavaScript modules.

## The big picture

```mermaid
flowchart LR
  subgraph Device["Child's device (browser)"]
    UI[index.html + engine modules]
    CH[Chapters: data modules]
    LS[(Local save)]
    OB[(Event outbox)]
  end
  subgraph Netlify
    ST[Static files: game, chapters, audio]
    F1[/api/progress/]
    F2[/api/events/]
    F3[/api/monitor/]
    F4[/api/content/english-read/]
    F5[/api/audio/]
    F6[/api/fan/]
    SCH[Daily maintenance job]
    B[(Netlify Blobs stores)]
  end
  AG[Daily AI agent]
  PA[Parent: analysis room]

  UI --> CH
  UI <--> LS
  UI --> OB
  ST --> UI
  UI <-->|save and merge| F1
  OB -->|batches of events| F2
  UI -->|English pack| F4
  UI -->|recorded voice| F5
  F1 & F2 & F3 & F4 & F5 & F6 <--> B
  SCH --> B
  PA -->|parent secret| F3
  AG -->|parent secret| F3
  AG -->|dry run, upload| F4
```

## Four ideas carry most of the weight

1. **A chapter is data.** The engine plays any chapter that follows the chapter format. No generated code ever runs.
2. **A picture is a plugin with one small interface.** Generated chapters get a simple drawing (SVG) drawn by trusted engine code. The body season plugs its 3D lab into the same interface.
3. **The old save is extended, never converted.** Loading never deletes progress. An old cached page can keep reading and writing without damage.
4. **Privacy by design.** Events carry ids, not people. Nothing about the child is reachable without a secret.

## Pages in this section

| Page | What it covers |
|---|---|
| [Chapters](chapters.md) | The chapter list, the chapter format, stations and question types |
| [Saves and merging](saves.md) | The save format, cloud sync, and how two devices are merged |
| [Events and monitoring](events.md) | What the game records, what it never records, the analysis room |
| [Server functions and APIs](apis.md) | Each Netlify Function, what it does and who may call it |

## Main folders

| Folder | Contents |
|---|---|
| `public/` | Everything the browser loads: `index.html`, `main.js`, `app.css` |
| `public/engine/` | The game engine, one module per screen or job (home, match, lineup, album, save, cloud, events, version B) |
| `public/chapters/` | One folder per season, plus `index.js`, the chapter list |
| `public/shared/` | Code used by both the browser and the server (merge rules, event schema, pack validator) |
| `public/league/` | League data: players, teams, the league's name |
| `netlify/functions/` | The server functions |
| `lib/`, `tools/` | Chapter tools (validate, publish, hide, screenshots), test helpers |
| `tests/` | Unit tests (`node --test`) and full-game browser tests (Playwright) |
