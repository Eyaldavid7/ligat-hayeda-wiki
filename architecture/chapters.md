---
title: Chapters
parent: Architecture
nav_order: 1
---

# Chapters

## The chapter list

`public/chapters/index.js` lists every season. **Adding a chapter is one entry here plus its folder**; no engine file changes. Each entry has:

- `id` (for example `math`), and `info`: title, subject, grade, icon and version, shown in the season picker without loading the chapter;
- `load`: how to load the chapter module when the child opens it;
- optional flags: `demo`, and `legacySave` for the body season, whose progress lives in the original top-level save fields.

Chapters made by `/new-chapter` sit between two marker lines and are written only by the chapter tool (`list`, `hide`, `show`, `remove`).

## The chapter format

A chapter is one object:

```
chapter
├── id, title, subject, grade, icon, version
├── stations[]           exam (optional) · topics (2-8) · final (exactly one, last)
│   └── questions[]      mc · tf · order · match · tap
│       ├── id           stable for ever (progress is keyed by it)
│       ├── t            tier (difficulty)
│       ├── exam         on the test?
│       └── x            explanation: the answer, "remember", "did you know?"
└── visual               SVG scene, or a plugin (the body 3D lab)
```

| Rule | Why |
|---|---|
| Ids are stable for ever and never reused | Levels, history and the "needs practice" list are keyed by them |
| A higher `version` is a later publish | Old weak-question ids are cleaned up only when a newer version loads |
| Text lengths are limited | Everything must fit a phone screen |
| SVG uses an allow-list | Generated drawings can never run code |

## Version check

When the server's engine number is newer than the page the child has open, the home screen shows "יש גרסה חדשה של המשחק" with a refresh button. HTML, JS and CSS are served with `no-cache`, so a page and its modules always come from the same deploy.
