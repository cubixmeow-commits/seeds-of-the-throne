---
name: keep-the-x-account-warm
description: Run the low-cadence X presence for @realiainreid (Origins Unknown): draft a small weekly batch of new record-based posts, get the author's approval, post them spaced across the week through an approved route, and verify each one live. Use when preparing, approving, or publishing the account's weekly posts.
---

# Keep the X Account Warm

## Objective

Keep @realiainreid visibly alive with a few good posts a week while the author's focus is elsewhere (Purrnia). The account is a long-term asset (the monetization goal), so warmth never comes at the price of account risk or off-strategy content.

## Required context

- The current X strategy (X Plan v2, Profile First): community integration before promotion; sell the idea-space, not a book that does not exist yet.
- The standing content rules: X work is exclusively NEW content (never republish vault-flagged backlog; the vault's publication index is stale). Explanatory posts use the Plain Account style. No em dashes in social copy. Story-adjacent drafts must read as fiction when viewed alone in a screenshot.
- The author's approval: candidates are approved individually when the authors pick them from the daily drafts, in exact final wording. Approval of one draft does not carry to any other.

## Workflow

1. Every day, draft three fresh candidates (the `x-daily-drafts` job) from the documented RV/AP record and the authors' shared reading, each self-contained and checkable, and deliver them to the authors to poke at. Check the running drafts log first so candidates do not repeat.
2. The authors poke: pick, edit, or pass. Only picked drafts, in their final approved wording, may post. A pass is not a backlog; unpicked drafts are not re-offered.
3. Post the picked drafts spaced across the week (a few a week is the cadence, not all of them) through an approved route only (see `post-to-x-via-official-api`, `schedule-x-posts`, and the author's own signed-in browser session, which is the current working route). Never burst them.
4. Verify each post live after publishing (read it back on the account) and log it: date, text, route, post URL.
5. Note replies and notable engagement for the author; replying stays a human decision, not part of the warm-up cadence.

## Output standard

A weekly batch record: the approved texts, the posting days, the live URLs once verified, and a one-line engagement note. The author can audit the whole week from this record alone.

## Guardrails

- Official rails only for this account. No cookie clients, scrapers, or browser-driving bots on @realiainreid (see `guard-x-account-automation-risk`).
- Never post unapproved text, and never let a scheduling tool post from a stale queue after the author has changed direction.
- If a route fails (session expired, API error, lock warning), stop and report; do not fall back to a riskier route.
- Cadence is a few posts a week by the author's direction (2026-12-03). More is a new decision, not an optimization.

## References

- Survey: `~/workspace/research_notes/github-x-automation-survey-2026-12-03/report.md`.
- Pairs with `post-to-x-via-official-api`, `schedule-x-posts`, `read-x-safely`, and `guard-x-account-automation-risk`.
