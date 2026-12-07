---
title: Organisation
nav_order: 8
has_children: true
permalink: /organisation/
---

# Organisation

ליגת הידע is built by **one founder** (a parent, not a programmer) working with **AI agents**. To keep the work consistent across many sessions, the AI roles have names, personalities and written rules. The company name chosen at the strategy offsite is **GoalEd (גולאד)**; ליגת הידע is its first game.

{: .important }
Every team member below is a **fictional AI character** with an invented name and background. Their "past jobs" are invented. The photos are AI-generated illustrations.

## Org chart

```mermaid
flowchart TD
  F[Founder<br/>parent, final say, can always say stop]
  A[Founder-facing assistant<br/>talks to the founder, gives the release go]
  PM[Gal Avrahami<br/>Product manager: what and why]
  TL[Michal Oren<br/>Team leader: process, review, release gate]
  TECH[Eitan Shapira<br/>Tech lead: technical design and review, data contracts]
  BLD[AI builder agents<br/>one ticket each]
  QA[QA agent<br/>independent, never tests its own code]
  ZB[Zanzibar team<br/>strategy board]
  AB1[First advisory board<br/>learning and subjects]
  AB2[Second advisory board<br/>the football game]
  CA[Content agents<br/>/new-chapter and the daily English agent]
  LAW[Lawyer<br/>legal review, outside the team]

  F --- A
  A --> TL
  F <--> PM
  PM <--> TL
  TL --> BLD
  TL --> QA
  TL <--> TECH
  TECH -. reviews .-> BLD
  ZB -. advises .-> F
  AB1 -. advises .-> F
  AB2 -. advises .-> F
  ZB -. chose .-> TL
  F --> CA
  LAW -. legal gate .-> PM
```

## Who is who

| Who | Role | Page |
|---|---|---|
| **The founder** | A parent who had the idea and approves everything | [Roles and decisions](decisions.md) |
| **Michal Oren** | Team leader | [Team leader](team-leader.md) |
| **Gal Avrahami** | Product manager | [Product manager](product-manager.md) |
| **Eitan Shapira** | Tech lead | [Tech lead](tech-lead.md) |
| AI builders, QA agent, content agents | Build, test and refresh content | [AI agents](ai-agents.md) |
| **The Zanzibar team** | Seven-person strategy board | [The Zanzibar team](zanzibar.md) |
| **First and second advisory boards** | Learning experts and game experts | [Advisory boards](advisory-boards.md) |
