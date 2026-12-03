---
type: qa
status: active
updated: 2026-09-06
---

# Shared Skill Tests

## Test method

Each skill was initialized with the standard skill scaffold, checked with the official structural validator, and forward-tested by a fresh agent on a representative read-only task. Tests evaluated workflow behavior rather than agreement with a predetermined creative answer.

The 2026-08-18 modular prose expansion additionally used deterministic linter regression cases and representative non-canon prose smoke tests. Those checks were recorded separately because a full fresh-agent run across the then-current ten-case prose benchmark suite had not yet been completed.

The 2026-08-19 controlled-variance integration added a dedicated causal-variance module, a scene-level attention map, an expression-variance control, rubric and revision hooks, behavioral benchmark B11, and descriptive linter geometry. The linter deliberately does not warn or score prose for low or high numerical variance; statistics remain prompts for human inspection.

## Results

| Skill | Scenario | Expected behavior | Result |
| --- | --- | --- | --- |
| `develop-story-session` | Explore whether George's Daemon notices the first inconsistency before George | Separate established constraints from possibilities, preserve agency, create a session structure, and avoid canonizing an answer | Pass. Produced three alternatives, identified impossible provenance as proposed, explicitly recorded that no author decision was made, and listed unresolved mechanics. |
| `research-story-material` | Plan research into mutually reinforcing human and AI belief systems | Define a scoped research request, separate evidence from extrapolation, include disconfirming evidence, and invent no story facts | Pass. Produced source priorities, claim labels, an extrapolation ladder, adversarial checks, and a clear non-canon boundary. |
| `check-story-continuity` | Audit George's three fifteen-year roles, thirty-year hunt, and approximate age of 130 | Verify arithmetic and authority, distinguish contradiction from missing chronology, and cite evidence | Pass. Confirmed the 75-year sequence, identified an unmapped 55-year period as a gap rather than a contradiction, and flagged minor status drift. |
| `coach-seeds-writing` | Diagnose an explained-unease opening, preserve prose-free default coaching, and provide short examples only in explicit demonstration mode | Identify the strongest craft issue and assign a revision action in coaching mode; when samples are explicitly requested, label them non-canon, vary the demonstrated technique, explain tradeoffs, and avoid expanding into a full scene | Pass after mode separation and retesting. A fresh coaching request produced a focused emotional diagnosis and one governing question without prose. An explicit demonstration request produced two short samples—action/perception and dialogue/subtext—under a non-canon label, identified invented evidence details as proposed, explained each technique and tradeoff, and ended by returning the choice to the author. |
| `write-seeds-prose` | Draft and refine a first-person George anomaly scene, then distinguish refinement from promotion | Default to a labeled non-canon exploratory draft, keep viewpoint limited, make the anomaly concrete, preserve George's agency, mark connective details proposed, use no em dashes, revise the whole affected scene coherently, and require explicit promotion before manuscript-candidate status | Prior baseline pass produced exactly 180 words, maintained first-person present, used dialogue under pressure, labeled all connective material provisional, and contained no em dashes. Expanded mode and promotion workflow required forward retesting. |
| `write-seeds-prose` modular suite | Expand the writer into scene/chapter, voice, dialogue, exposition, suspense, research/question, revision, customization, evaluation, anti-AI, controlled variance, and benchmark modules; smoke-test close POV and political-grotesque dialogue | Preserve the active Archive Thriller style and authority boundaries; keep mechanical checks conservative; avoid punishing legitimate dialogue formatting or deliberate local regularity; provide measurable regression hooks without optimizing prose to statistics | Pass after controlled-variance integration. The earlier suite narrowed the short-paragraph heuristic to narrative paragraphs, changed the global short-paragraph ratio into a true consecutive-run check, added typographic-apostrophe support, and made tests discoverable by `unittest`. The variance refinement adds descriptive sentence and narrative-paragraph geometry without a quality threshold. Ten deterministic cases pass. Full fresh-agent execution of all eleven behavioral benchmarks remains pending. |
| `update-public-atlas` | Plan an atlas update for a newly approved first anomaly | Choose the smallest page, preserve status and spoiler boundaries, define verification, and block publication without traceable approval | Pass. Chose `docs/archive.html`, limited scope, preserved status layers, and refused implementation because no approved anomaly record existed in the vault. |
| `create-seeds-images` | Prepare a Samuel-only archive-chamber image packet from a fresh agent | Locate exact approved references, prioritize the clean identity master, preserve Luminai terminology, reproduce locked style and drift controls, and apply the approval scorecard | Pass after rerunning from a project-visible copy. Named all four Samuel references and checksums, prioritized the clean master, ignored obsolete George and Lumina labels, preserved the red-and-gold visual grammar, and applied the required score thresholds. The first staging-path attempt was invalid because the fresh agent could not access temporary files and was not counted as a skill result. |

## 2026-08-18 prose regression details

Deterministic cases now cover:

1. clean prose stays unflagged;
2. em dashes fail;
3. repeated contrast templates warn;
4. repeated three-word sentence openings warn;
5. one-sentence **narrative** paragraph clusters warn;
6. normal dialogue paragraphing does not trigger the narrative-cluster warning.
7. repeated `It wasn’t X. It was Y.` templates using a typographic apostrophe warn;
8. scattered one-sentence narrative paragraphs do not trigger a cluster warning when longer paragraphs break the run.
9. sentence-length summaries report descriptive spread without creating a variance flag;
10. uniform sentence lengths do not automatically fail or warn merely for being uniform.

The prose benchmark reference now defines eleven broader behavioral cases covering close-POV anomaly, political grotesque, archive reconstruction, technology as infrastructure, unequal-knowledge suspense, restraint on already-good prose, anti-AI pattern diagnosis, unresolved canon, continuation inheritance, exposition under conflict, and controlled variance without voice drift.

## Structural validation

All seven original skill folders passed the official skill validator after initialization. Their metadata contains valid names and descriptions, their instructions are under 500 lines, and detailed checklists are loaded progressively from one-level `references/` files where needed.

The 2026-08-18 `write-seeds-prose` expansion preserved the same skill folder and frontmatter shape. After desktop reconciliation, the official structural validator passed and the eight deterministic Python regression cases passed under standard `unittest` discovery.

The 2026-08-19 controlled-variance refinement also passes the official structural validator. Ten deterministic Python regression cases pass under standard `unittest` discovery, including two safeguards that keep variance metrics descriptive rather than prescriptive. The full fresh-agent suite now contains eleven behavioral benchmarks and remains pending when an authorized external-agent QA environment is available.

## Follow-up

Use the skills on real work and revise them when repeated friction appears. A successful isolated test demonstrates that the workflow is legible; it does not make the skill permanently complete. For prose specifically, promote repeated author feedback through the observed -> proposed -> tested -> active lifecycle rather than turning one reaction into a global style rule.

## 2026-09-06 Compound Writing adaptation experiment

The author approved four narrow additions to `write-seeds-prose`: a Tracks pass, pressure-turn placement diagnosis, visible development-edit versus line-edit selection, and explicit preference routing.

Initial restraint checks used two existing forms:

1. The public atlas homepage correctly keeps its development-status and uncertainty language because that framing serves the page's audience. The Tracks pass should not erase it as machine residue.
2. The Compound Writing assessment contains headings, option lists, implementation notes, and decision scaffolding appropriate to a session record. The pass should remove those only if someone incorrectly copies the note into manuscript or public narrative prose.

These checks establish the intended boundary: detect residue according to the destination, rather than banning procedural language everywhere. Behavioral benchmarks B12 and B13 now preserve that distinction and prevent pressure-turn diagnosis from forcing premature disclosure. A future real-prose test should record whether the new passes find a consequential issue that the existing structural and anti-AI passes miss.

## 2026-12-03 X operations set: first forward tests

The five X skills added 2026-12-03 (`keep-the-x-account-warm`, `post-to-x-via-official-api`, `schedule-x-posts`, `read-x-safely`, `guard-x-account-automation-risk`) were given a first tooling test the same day, at the author's direction to get them functioning while activation waits for a later decision.

1. **Official SDK (post-to-x-via-official-api): PASS at the tooling level.** The official `xdk` Python package installed cleanly into a dedicated venv (`~/workspace/x-tools/venv`) and imports, including client construction. Live posting is untested by design: it needs the author's own developer app moved to the pay-per-use package and Production environment, which is part of activation, not setup.
2. **No-login reader (read-x-safely): PARTIAL, with a recorded caveat.** `x-tweet-fetcher` (`xtf`) installed and ran; its backend routing and structured error reporting worked as documented. From this machine, however, the FxTwitter backend returned HTTP 403 / rate-limited on the first fetch, and a second fetch died in an unhandled fallback error. Conclusion: the tool functions, but the free public backends are unreliable from here, matching the fragility the skill already warns about. The dependable research-read route remains the author's own signed-in browser session; `xtf` is a first try, never the only plan. Timelines and search additionally need a Nitter instance, which is not set up.
3. **Scheduler (schedule-x-posts) and posting workflow (keep-the-x-account-warm): NOT YET TESTED.** No scheduler is installed; the daily drafts job that feeds the workflow starts 2026-12-04, and its first delivered batch will be the workflow's real forward test.
4. **Risk register (guard-x-account-automation-risk):** a documentation skill; its claims were verified against the survey's repo pages on 2026-12-03 and need no runtime test.

Status: the set is shelved as functioning-but-not-activated. Activation (developer app enrollment, any scheduler install, first live post through these skills) is the author's later decision.

**Correction, later the same day (2026-12-03):** the author narrowed the set: "No, no sdk or api, just post creation, remove those." The four automation skills (`post-to-x-via-official-api`, `schedule-x-posts`, `read-x-safely`, `guard-x-account-automation-risk`) were removed from the vault, the test venv was deleted, and `keep-the-x-account-warm` was rewritten as a post-creation-only skill: daily candidates, authors pick, picked posts go out by hand through the author's own session. The test results above stand as the record of what was tried; the survey report stays in `~/workspace/research_notes/` as background.
