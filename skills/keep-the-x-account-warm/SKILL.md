---
name: keep-the-x-account-warm
description: Run the low-cadence X presence for @realiainreid (Origins Unknown) by post creation only: draft fresh record-based post candidates every day, let the authors pick the ones they like, and post just those, a few a week, by hand. Use when preparing, approving, or publishing the account's posts.
---

# Keep the X Account Warm

## Objective

Keep @realiainreid visibly alive with a few good posts a week while the author's focus is elsewhere (Purrnia). The method is post creation only: no SDK, no API, no scheduler, no automation tooling (author's direction, 2026-12-03). Drafts are made daily; posting is a human act.

## Required context

- The current X strategy (X Plan v2, Profile First): community integration before promotion; sell the idea-space, not a book that does not exist yet.
- The standing content rules: X work is exclusively NEW content (never republish vault-flagged backlog; the vault's publication index is stale). Explanatory posts use the Plain Account style. No em dashes in social copy. Story-adjacent drafts must read as fiction when viewed alone in a screenshot.
- The author's approval: candidates are approved individually when the authors pick them from the daily drafts, in exact final wording. Approval of one draft does not carry to any other.

## Workflow

1. Every day, draft three fresh candidates (the `x-daily-drafts` job) from the documented RV/AP record and the authors' shared reading, each self-contained and checkable, and deliver them to the authors to poke at. Check the running drafts log first so candidates do not repeat.
2. The authors poke: pick, edit, or pass. Only picked drafts, in their final approved wording, may post. A pass is not a backlog; unpicked drafts are not re-offered.
3. Post the picked drafts by hand, spaced across the week (a few a week is the cadence, not all of them): the author posts from his own signed-in session, or asks Muse to post through that session while he is active in the app. Never burst them.
4. Verify each post live after publishing (read it back on the account) and log it: date, text, post URL.
5. Note replies and notable engagement for the author; replying stays a human decision, not part of the warm-up cadence.

## Output standard

A running record the author can audit at a glance: each day's candidates, which were picked, and the live URLs of what posted.

## Guardrails

- Post creation only. No SDK, no API, no scheduler, no cookie clients, no scrapers, no browser-driving bots on this account. If a tool route is ever wanted, that is a new decision for the author, not an upgrade of this skill.
- Never post unapproved text.
- If the author's session is unavailable (phone idle, signed out), the picked draft waits. Nothing about a warm account justifies another route.
- Cadence is a few posts a week by the author's direction (2026-12-03). More is a new decision, not an optimization.

## References

- Background survey (kept for the record; the author chose not to build on its automation lanes): `~/workspace/research_notes/github-x-automation-survey-2026-12-03/report.md`.
