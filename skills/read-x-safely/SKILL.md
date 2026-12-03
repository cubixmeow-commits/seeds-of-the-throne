---
name: read-x-safely
description: Read X content for research (posts, threads, timelines, search) without putting the author's account at risk: no-login readers, the author's own signed-in session, and billed API reads used narrowly. Use when gathering X material for research or community work.
---

# Read X Safely

## Objective

Get the X material a research task needs (a post, a thread, an account's recent posts, a search) while exposing the author's account to zero automation risk.

## Required context

- What exactly is needed: specific posts/threads, an account's recent output, or a topic search. Named targets first; open-ended sweeps are where risk and API cost grow.
- Which surface the work is for, so captures are filed correctly (see `capture-web-research`).

## Workflow

1. First choice, no account involved: **x-tweet-fetcher** (ythx-101/x-tweet-fetcher, MIT) reads tweets, replies, timelines, search, and lists with no login and no API keys, falling back across FxTwitter, a Nitter instance, and a browser driver. Expect dependency fragility (public Nitter instances are unreliable; self-hosting is the stable form).
2. Second choice, the author's own session: read through the author's signed-in browser session as a human would (the current working route for @realiainreid research). Read-only; no tooling acts on the account.
3. Third choice, API reads: use the official API narrowly (specific post/user ids), remembering reads are billed per returned resource (see `post-to-x-via-official-api`). Cache what you fetch; do not re-read the same timeline repeatedly.
4. File captures with source URLs and dates. Quote sparingly and attribute; a capture is evidence, not copy.

## Output standard

The requested material as a dated capture with working source links, and a note of which route produced it and anything that could not be retrieved.

## Guardrails

- Never run account-pool scrapers (twscrape, Scweet) or cookie clients against the author's account or with the author's cookies. Their own READMEs assume accounts will be locked; that trade is never worth it for @realiainreid (see `guard-x-account-automation-risk`).
- snscrape's X module and twint are dead; do not spend a session reviving them.
- A failed read is a failed read: report it and use another safe route or the author's session. Failure never justifies escalating to a riskier tool mid-task.

## References

- Upstream: ythx-101/x-tweet-fetcher (MIT). Risk context: vladkens/twscrape (MIT), Altimis/Scweet (MIT). Survey: `~/workspace/research_notes/github-x-automation-survey-2026-12-03/report.md`.
