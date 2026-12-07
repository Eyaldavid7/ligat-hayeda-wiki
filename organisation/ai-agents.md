---
title: AI agents
parent: Organisation
nav_order: 4
---

# AI agents

Most of the hands-on work is done by AI agents (Claude). They have **no persona**; they follow written instructions.

| Agent | Job | Rules |
|---|---|---|
| **Founder-facing assistant** | The main session that talks to the founder. Gives the final "go" for a deploy after the team leader's gate. | Plain, short English; one decision at a time. |
| **AI builder agents** | Write code from a ticket, one ticket each. | Touch only the files the ticket names (or explain why). Small diffs. Parallel only where files do not overlap. |
| **QA agent** | Tests independently: full suite, phone checks, both variants. | Never the agent that built the feature. |
| **`/new-chapter` agent** | Turns photos of school pages into a chapter, with the parent's approval at every step. | Only what is in the material; never guess; data only, no code changes. See [The /new-chapter command](../content/new-chapter.md). |
| **Daily English agent** | Scheduled cloud agent: daily report and new English content. | Add, never retype; dry run first; never upload a pack it is not sure about. See [Daily AI content refresh](../content/daily-refresh.md). |
| **Advisory and research agents** | Played the advisory boards: researched, argued, brainstormed. | Their advice is for the founder to approve; nothing is built from it automatically. |

## Instructions builders get

Written instructions with file names, functions, expected texts and the exact test command. Never "make it work".
