---
name: post-to-x-via-official-api
description: Post to X through the official API using the current XDKs or the official xurl CLI: pay-per-use enrollment, OAuth, creating posts, media upload, threads by reply-chaining, and rate-limit handling. Use when setting up or running API posting for an account the author owns.
---

# Post to X via the Official API

## Objective

Publish posts (text, media, threads) to X through the official API v2, with the account enrolled correctly, costs visible, and failures handled without improvising riskier routes.

## Required context

- The author's own X developer app, moved to the **Pay-per-use** package and the **Production** environment (anything else fails with `client-not-enrolled`). There is no free tier; every read and write is billed. Set a spending limit in the Developer Console before the first call.
- Credentials stay in the author's secure storage or environment, never in the vault, a repo, or a chat message.
- The exact post text, approved by the author (see `keep-the-x-account-warm`).

## Workflow

1. Choose the tool: `xurl` (official CLI) for scripted one-offs and cron; the XDK Python (`xdk`) or XDK TypeScript (`@xdevplatform/xdk`) for a program; Tweepy or node-twitter-api-v2 where an existing codebase already uses them.
2. Authenticate with user-context OAuth (posting requires it). For headless machines, xurl's headless OAuth and `xurl token` output are the documented path.
3. Create the post (`POST /2/tweets`). For media, upload first (v2 chunked upload for video/large files) and attach the media id. For a thread, post sequentially, each reply carrying `in_reply_to_tweet_id` of the previous post.
4. Scheduling does not exist in the API: a scheduler or cron makes the create call at the chosen time (see `schedule-x-posts`).
5. Handle 429s by the response's reset headers / Retry-After (Tweepy's `wait_on_rate_limit=True`, the XDKs' built-in retry). Never parallel-blast writes.
6. Read the post back to verify it exists, and record its URL and cost-relevant details.

## Output standard

The live post URL, the tool and environment used, and any billing or rate-limit events from the run, logged where the task expects them.

## Guardrails

- Reads are billed per returned resource. Design reads narrowly (specific ids, cached pages) instead of sweeping timelines.
- A post containing a link is billed at a higher reported rate than a plain post; do not add links the content does not need.
- If enrollment, auth, or billing fails, stop and report the exact error class. Do not substitute an unofficial client (see `guard-x-account-automation-risk`).
- Legacy SDKs (twitter-api-typescript-sdk, twitter-api-java-sdk) are self-declared beta and superseded; do not start new work on them.

## References

- Upstream: xdevplatform/xdk-python (MIT), xdevplatform/xdk-typescript, xdevplatform/xurl (MIT), xdevplatform/xmcp, xdevplatform/samples (Apache-2.0), tweepy/tweepy (MIT), PLhery/node-twitter-api-v2 (Apache-2.0). Survey: `~/workspace/research_notes/github-x-automation-survey-2026-12-03/report.md`.
