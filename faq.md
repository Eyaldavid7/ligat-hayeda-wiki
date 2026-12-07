---
title: FAQ
nav_order: 12
---

# FAQ

### Is the game free? Do I need an account?

Not yet open to the public. Today it is a private beta played by one family. It will open to other families only after a privacy notice, parent consent and a legal review are in place. It needs no install; progress is kept on the device, and a player code adds cloud saving.

### Who is it for?

Hebrew-speaking primary-school children (grades 3-6), especially ones who love sport. It was built first for one grade-4 boy, the first player.

### Can I add my child's school material?

Today a season is made with the `/new-chapter` command in Claude Code, on a computer, from photos of the pages. See [The /new-chapter command](content/new-chapter.md). A simpler way (sending a photo by message) is planned, after a legal review.

### Does the game collect my child's data?

Play recording stores events with ids and numbers only: never the child's name, the player code, anything typed, location or photos. There is no third-party tracking. The parent can switch recording off. See [Events and monitoring](architecture/events.md).

### Can my child lose progress?

The save is designed so that loading never deletes progress, and two devices are merged instead of overwritten. Trophies, played matches and learned words only grow. See [Saves and merging](architecture/saves.md).

### What are version A and version B?

Two versions of the football layer, tested against each other. Same questions, same save. See [Version A and version B](playing/versions.md).

### Why isn't the VAR replay (or the fan link) in the game yet?

These seven features are **built but not released**. They wait for the full release gate and a few fixes found in review. See [Roadmap](roadmap.md).

### Is the team real?

No. The team leader, product manager, advisory boards and the Zanzibar team are **AI characters with invented names**, and their photos are AI-generated. The founder is a real parent.

### Are questions checked?

Yes: by code (validator, maths checker, phone-screen check, full tests) and by the parent, who approves every step. See [Quality checks](content/quality-checks.md).

### Why football?

Because the first player loves it. The advisory boards' first rule: keep the sport, the team and the league; change what happens inside a match so that the fun and the subject are the same move.

### Can it be basketball instead?

Some seasons already have basketball matches, and the album has a basketball tab. A full "choose your sport" setting is built and waiting for release.
