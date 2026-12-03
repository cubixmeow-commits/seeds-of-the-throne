---
name: guard-x-account-automation-risk
description: The risk register for automating an X account the author cares about: what the unofficial routes are, how accounts get locked and suspended, and the rules that keep @realiainreid on official rails. Read before proposing or building any X automation.
---

# Guard X Account Automation Risk

## Objective

Keep a valuable X account (@realiainreid, the monetization-goal account) from being locked, challenged, or suspended by automation choices, while keeping the useful knowledge from the unofficial ecosystem documented and available for accounts that can afford the risk.

## The risk picture (survey, 2026-12-03)

- Unofficial write routes replay the account's web session (cookies) or drive a real browser. Both sit outside X's automation rules. The documented failure ladder: rate-limit locks, then login challenges and captchas, then temporary locks, then permanent suspension.
- A session cookie (`auth_token` + `ct0`) is full account control, equivalent to being logged in. Anything that asks for it is asking for the account.
- Password-based automated login is the most lock-prone pattern; maintained projects have dropped it (twifork is cookies-only because X retired the password LoginFlow). Tools still built on credential login carry the worst profile.
- The unofficial layer breaks constantly: twikit was reported broken against live X from ~March 2026 with a fork as the fix; elizaOS/agent-twitter-client was deleted from GitHub; twint is archived; snscrape's X module has been dead since 2023. Anything built there needs a maintenance plan and a tolerance for sudden death.
- The ecosystem's own words: twikit and twifork ship account-protection docs; Scweet's README says use dedicated accounts, never your personal one; one reply-bot README says to use "an account you can afford to lose."

## Rules for @realiainreid

1. Official rails only: the author's signed-in browser session (human-paced), the official API, or a scheduler on the official API. See `post-to-x-via-official-api` and `schedule-x-posts`.
2. Every post is author-approved before it can go out, individually or as an approved batch (see `keep-the-x-account-warm`).
3. No cookies, passwords, or session exports of this account go into any third-party tool, repo, or script. Ever.
4. Research reads follow `read-x-safely`: no-login readers first, the author's session second, narrow API reads third.
5. If any tool or route produces a lock warning, captcha wall, or unusual-activity notice on this account, stop all automation on it and tell the author the same day.

## If unofficial automation is ever proposed (for a different, expendable account)

- Prefer the designs with human-in-the-loop controls: XActions (nirholas/XActions, Apache-2.0) offers approval-gated draft writes and persistent daily caps, the strongest safety shape found in the survey.
- Budget for breakage and locks from day one; keep volumes at or below the platform's published human-scale limits; never let an expendable-account experiment share credentials, cookies, or infrastructure identity with the real account.

## References

- Survey: `~/workspace/research_notes/github-x-automation-survey-2026-12-03/report.md` (full repo inventory with licenses and activity).
- Upstream risk sources: d60/twikit and PawiX25/twifork (MIT), Altimis/Scweet (MIT), nirholas/XActions (Apache-2.0).
