# Shared AI Skills

This folder contains reusable methods for any AI agent working in the *Seeds of the Throne* vault. Skills may guide writing style, research, story development, continuity review, public-site updates, or other repeatable work.

Skills are tool-neutral. An agent may use its own tools, but it should preserve the workflow, constraints, and output standards defined by the skill.

## How agents discover skills

1. Review the catalog below.
2. Match the current request to a skill description.
3. Read that skill's complete `SKILL.md` before acting.
4. Read only the referenced materials needed for the current task.
5. Follow the author's request and root `AGENTS.md` if either conflicts with a skill.

Do not load every skill automatically. Progressive loading keeps the working context focused.

## Folder standard

```text
skills/
  skill-name/
    SKILL.md
    references/    optional detailed guidance
    scripts/       optional repeatable automation
    assets/        optional templates or output resources
```

Each skill name uses lowercase hyphenated words. Each `SKILL.md` begins with YAML frontmatter containing only `name` and `description`.

## Skill catalog

- [`develop-story-session`](develop-story-session/SKILL.md): explore story ideas, preserve alternatives, record decisions, and update memory deliberately.
- [`research-story-material`](research-story-material/SKILL.md): investigate real-world mechanisms with sourced uncertainty and no automatic canon.
- [`check-story-continuity`](check-story-continuity/SKILL.md): audit chronology, character knowledge, causality, systems, terminology, and status.
- [`coach-seeds-writing`](coach-seeds-writing/SKILL.md): coach fiction craft by default and provide short, non-canon demonstrations when the author explicitly asks for samples.
- [`write-seeds-prose`](write-seeds-prose/SKILL.md): modular story-writing system for scenes and chapters, including character voice, dialogue, exposition, suspense, controlled human variance, development and line editing, development-residue cleanup, pressure-turn diagnosis, preference routing, anti-AI checks, research/question triage, customizable style controls, a 100-point evaluation rubric, and regression benchmarks while preserving author and canon authority.
- [`update-public-atlas`](update-public-atlas/SKILL.md): publish approved developments to the static story atlas and verify the result.
- [`create-seeds-images`](create-seeds-images/SKILL.md): create, evaluate, and store consistent character art and story imagery through a model-neutral visual registry and approved reference library.
- [`design-seeds-site`](design-seeds-site/SKILL.md): design, prototype, implement, and visually review the story atlas and Project Explorer through an author-gated coded-prototype workflow.
- [`format-vault-markdown`](format-vault-markdown/SKILL.md): format vault notes with correct Obsidian-flavored markdown: wikilinks, embeds, callouts, and properties.
- [`capture-web-research`](capture-web-research/SKILL.md): turn a web page into clean, dated markdown for research notes, claim checking, and factory source engines.
- [`convert-documents-to-markdown`](convert-documents-to-markdown/SKILL.md): convert handed-over documents (PDF, Word, EPUB, and more) into clean markdown locally for research intake.
- [`run-story-continuity-engine`](run-story-continuity-engine/SKILL.md): deterministic continuity checks (dead characters, payoffs before setups, stale knowledge) logged as QA findings for the author.
- [`run-critique-passes`](run-critique-passes/SKILL.md): structured second-pass critique in separate lanes: continuity against settled canon, craft, and a cold reader.
- [`verify-claims`](verify-claims/SKILL.md): verify load-bearing claims against primary sources and label each with the factory claim scorecard before anything ships.
- [`package-vault-for-research`](package-vault-for-research/SKILL.md): pack a scoped slice of the vault into one AI-readable file for research runs, with a mandatory secret check.
- [`dedupe-idea-bank`](dedupe-idea-bank/SKILL.md): semantic duplicate checks at Idea Bank intake, so the same topic in new words dies at entry.
- [`harvest-peer-media`](harvest-peer-media/SKILL.md): harvest peer posts, metadata, and subtitles with yt-dlp for the factory's outlier analysis.
- [`align-narration-timing`](align-narration-timing/SKILL.md): word-level narration timings via WhisperX for karaoke captions and script-match verification.
- [`keep-the-x-account-warm`](keep-the-x-account-warm/SKILL.md): run the low-cadence X presence for @realiainreid: draft a small weekly batch of new record-based posts, get the author's approval, post spaced across the week, verify each live.
- [`post-to-x-via-official-api`](post-to-x-via-official-api/SKILL.md): post through the official X API (XDKs, xurl): pay-per-use enrollment, OAuth, media upload, threads by reply-chaining, rate-limit handling.
- [`schedule-x-posts`](schedule-x-posts/SKILL.md): choose and run a self-hosted X scheduler (Postiz, Shoutrrr, TryPost, or cron plus the API) on official rails, with an auditable queue.
- [`read-x-safely`](read-x-safely/SKILL.md): read X for research without risking the author's account: no-login readers first, the author's own session second, narrow billed API reads third.
- [`guard-x-account-automation-risk`](guard-x-account-automation-risk/SKILL.md): the X automation risk register: unofficial routes, lock and suspension patterns, and the rules keeping @realiainreid on official rails.

The initial story-workflow set was structurally validated and forward-tested on 2026-08-11. The image system was added and validated on 2026-08-12. The coaching skill was added on 2026-08-15. The prose skill was expanded into a modular writing and regression-testing system on 2026-08-18 and refined with controlled human variance on 2026-08-19. The coded website-design skill was added on 2026-09-08 after the author rejected a prose-and-mockup-led visual implementation. Test results are recorded in `07 QA/Shared Skill Tests.md`.

A general-methods set was added on 2026-12-01, adapted from a verified survey of free, open-source agent skills and utilities (each skill's References names its upstream source and license): vault formatting and web capture (Obsidian skills, Trafilatura), document conversion (MarkItDown), a deterministic story continuity engine (story-skills), critique passes (creative-writing-skills, selectively), claim verification (daymade fact-checker), and factory utilities (Repomix, SemHash, yt-dlp, WhisperX). These are methods only; none carries story authority, and each still needs a forward test on a real task before it is treated as dependable.

An X operations set was added on 2026-12-03, adapted from a verified three-lane survey of GitHub repositories for X posting and automation (official API clients, self-hosted schedulers, unofficial and agent routes; full report in `~/workspace/research_notes/github-x-automation-survey-2026-12-03/report.md`). The set is sized to the author's direction that day: @realiainreid stays on official rails at a few approved posts a week while the focus is on Purrnia. Each skill still needs a forward test on a real task before it is treated as dependable.

## Creating a skill

Copy `skill-template.md` into `skills/<skill-name>/SKILL.md`, replace every placeholder, and keep the instructions concise. Put long examples or detailed domain material in `references/` and link them directly from `SKILL.md`.

Test a new skill on a realistic task before treating it as dependable.
