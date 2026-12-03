---
name: schedule-x-posts
description: Choose and run a self-hosted scheduler for X posts (Postiz, Shoutrrr, TryPost, or a cron-driven API call), all on official-API rails. Use when approved posts need to go out at set times without a human at the keyboard.
---

# Schedule X Posts

## Objective

Get author-approved posts published at chosen times through a self-hosted scheduler, with the queue visible, pausable, and auditable by the author at any moment.

## Required context

- The author's own X developer app credentials for whichever scheduler is chosen (every official-API scheduler needs them; see `post-to-x-via-official-api` for enrollment and billing).
- The approved queue: exact texts, media, and times. A scheduler posts what it is fed; it does not approve anything.

## Workflow

1. Pick the tool by install weight and need:
   - **Shoutrrr** (coollabsio/shoutrrr, Apache-2.0): lightest, one Docker container, SQLite; queue with recurring slots, thread-splitting, analytics. The default pick for a single account at low cadence.
   - **Postiz** (gitroomhq/postiz-app, AGPL-3.0): the full Buffer alternative, 30+ platforms, calendar, MCP server, agent CLI. Heaviest install (PostgreSQL, Redis, Temporal). Pick when other platforms join X.
   - **TryPost** (trypostit/trypost, AGPL-3.0): agent-oriented, MCP server with 80+ tools, no locked tiers self-hosted. Pick when an agent drives the queue directly.
   - **Cron + xurl/XDK**: no new platform at all; pick when cadence is a few posts a week and the queue is a file.
2. Install self-hosted, connect the X account by OAuth through the author's own developer app, and set the account's timezone explicitly.
3. Load only approved posts. Verify one test post end to end before trusting a queue.
4. Review the queue weekly with the batch (see `keep-the-x-account-warm`); clear stale items whenever direction changes.
5. Verify each scheduled post live after its slot and log the URL.

## Output standard

A queue the author can read at a glance: what will post, when, through which tool, plus the live URLs of what already went out.

## Guardrails

- The scheduler is a publishing mechanism, not an approval. Nothing enters the queue unapproved.
- Pausing means pausing: when the author stops a lane, empty or disable the queue in the same action, and verify nothing remains scheduled.
- Mixpost's free repo is Lite (X, Facebook Pages, Mastodon only) with an uncertain maintenance cadence; check before adopting. Socioboard, Huginn's Twitter agents, rss2twitter, and openPublish are legacy or dead for X; do not build on them.
- Keep the author's API spending limit set; a scheduler retry loop against a billed API is a cost bug, not a reliability feature.

## References

- Upstream: gitroomhq/postiz-app (AGPL-3.0), coollabsio/shoutrrr (Apache-2.0), trypostit/trypost (AGPL-3.0), inovector/mixpost (MIT). Survey: `~/workspace/research_notes/github-x-automation-survey-2026-12-03/report.md`.
