---
type: qa-audit
status: working
date: 2026-12-01
scope: "Full-vault cleanup: four read-only audits, independent verification of every finding, then primary-agent fixes. Author direction 2026-12-01."
---

# Vault Cleanup Audit — 2026-12-01

## Method

Four read-only audits ran in parallel (links/format; structure/hygiene; canon consistency against settled decisions; status labels and cross-references), followed by two independent verification passes that re-checked every headline claim with separate tooling. Verification outcome: Audit A's and B's claims confirmed (one refinement: broken wikilinks are 12 instances across 4 targets under strict path-exact resolution, all from the 2026-11-07 asset move, not 5 across 1); Audit C's and D's ten canon/status items all confirmed, none refuted. Only verified findings were fixed. Nothing was deleted, merged, renamed, or reclassified; contradictions were aligned only where a settled author decision already governs the text.

## Headline results

- Link graph: 2,560 wikilinks scanned; 12 broken instances, 4 unique targets, one root cause (the create-seeds-images support tree moved to the author's Mac on 2026-11-07). Zero broken embeds.
- Canon: decisions 3 to 7 (Samuel's orders, $15M, refined mental-illness rule, evidence-farming attribution, Planet Two war / Planet Three replay) are clean everywhere in compiled scope. All residue sat under decisions 1 and 2 (chips, Aiden).
- Status: zero compiled notes lack a status indication entirely. The Story Development System's working artifacts (scene cards, dossiers, thread ledger, matrix, register) do not exist; only the system document and templates do.

## Fixes applied (2026-12-01)

**Mechanical (frontmatter and templates):**
- Quoted four frontmatter values that failed strict YAML parsing: this audit's predecessor (the 2026-11-21 Framework Audit `scope:`) and the `description:` of three new SKILL.md files.
- Added the missing `status` or `type` property to five `08 Story Loop/Templates/` files (critique, story-unit, draft-pipeline-run, scene-packet, sequence-packet).
- Added frontmatter (`type`, `status: working`) to the four Story Development System files that carried status only as a body line.
- Repointed the dead surface-archive-system wikilink in `03 Context/CURRENT.md` to plain text naming the Mac location, per ASSETS-MOVED.md.
- Bumped lagging `updated:` fields: CURRENT.md, OPEN-QUESTIONS.md, Decisions.md, DYNAMIC-WORKSHOP (all edited today, now 2026-12-01), Contradictions.md (to 2026-11-20, its C-044 content), The Planet.md (to 2026-09-28, its correction banner).

**Alignment with settled decisions (author decisions of 2026-11-15 and 2026-11-20 applied to files the November cleanup missed):**
- The stale Aiden sentence ("Aiden's response/decision remains unresolved," with no decided endgame in the note) fixed in six compiled notes: Konrad Fitzgerald dossier, Konrad and Samuel Criminal Ecosystems (also removed a verbatim duplicated sentence), Original Religions and Counterfeit Sacred Authority, Timeline (both occurrences; the controlling causal order now carries the exposure beat), Storyline, and Book One Outcome Presentation and Reverse Discovery. Each now states the decided beat (Aiden exposed sabotaging Sylvan to cover the breeding scandal) and bounds what is open to his response after exposure, per the Aiden dossier's own line.
- `03 Context/CAST.md`: Aiden entry rewritten from CURRENT.md's November 20 controlling direction.
- `07 Coordination/Story Completion Workflow/DYNAMIC-WORKSHOP.md`: November 20 gatekeeper direction added at the head; the November 15 section's mirror sentence and the Canon Baseline's "his own earlier run of the process" corrected; the 2026-11-15 change-log entry annotated as superseded in its mirror framing (history preserved, not rewritten).
- `05 Public/Atlas/ai.md`: the "architecture decision is still open" section rewritten to the settled position (channel implant-free per 2026-11-15; implanted interfaces rejected, not an open path; the implant-free channel's architecture remains open).
- Book One Outcome Presentation, line 152: "actual surgery/removal" removed from the discovery ladder's evidentiary list (the same file already states there were no implants and no removal).
- `03 Context/CURRENT.md` (September 19 section): the stale Aiden sentence annotated with its November 20 bound.
- `07 Coordination/Story Completion Workflow/Endgame Workshop/11 - Preserve leader agency in the attack.md`: same stale sentence in its Established section, found on the post-fix sweep (outside Audit C's original scope); fixed the same way. The DYNAMIC-WORKSHOP change-log entry retains the old mirror wording as a dated record, now annotated as superseded.
- `05 Public/Published/2026-11-15 - X Aiden Fitzgerald Exposure.md`: framing note added recording the 2026-11-20 supersession; the archive itself unchanged.
- `02 Story/Characters/Aiden Fitzgerald.md`: section heading corrected from "November 15 process mirror" to "November 20 gatekeeper revision."

**Records and indexes:**
- `07 QA/Decisions.md`: added the two missing entries, 2026-11-19 (mental illness rule refined, C-043) and 2026-09-09 (RW-01 through RW-10 accepted; terminal separation and $15 million).
- `03 Context/OPEN-QUESTIONS.md`: the CE-01 header no longer claims to be the sole next assessment; it follows FP-01, per CURRENT.md's ordering.
- Indexes completed: Visual Generation README (3 omitted notes), Coordination README (Dynamic Workshop added), Story Loop README (Development Prototype Style, Character Factory), Facebook Page README (Content Factory and Daily Research named).

**Skills improved from their forward tests:**
- `run-story-continuity-engine`: pre-flight step 0 (enumerate required artifacts; missing or template-only artifacts are structural findings; state which checks are not runnable) and a read-only mode for step 3.
- `run-critique-passes`: step 4 now branches on authority: revise ordinary drafts; for author-gated material, deliver findings with proposed fixes instead of revising.

## Left for the author (no action taken)

1. **`docs/` and `iainreiddotdev/` website trees inside the vault repo** (75 files): they hold all 60 exact-duplicate file sets in the repo, and three mirrors have already diverged from their originals (DYNAMIC-WORKSHOP: 48,230 B vs 13,188 B). Decide: move out of the vault repo, or formally mark as generated mirrors.
2. **Legacy parallel trees** `current/`, `characters/`, `components/`, `sessions/` (8 orphan files duplicating 02 Story / 03 Context roles, including a stale August "current state" with superseded framing). Decide: retire (archive or delete) or keep as history.
3. **`02 Story/Systems/The Planet.md` status**: labeled `established` while its body asserts the superseded "numerous planets" map (mitigated by its 2026-09-28 correction banner; QA C-030 already flags the drift). Decide: demote the status, split the superseded passage out, or accept banner-plus-established as the house pattern.
4. **Untracked file**: `04 Research/2026-11-16 - Egypt and Prophecy Mechanics for the Religious Layer.md` (38 KB of sourced, explicitly advisory research) is the repo's only untracked file. Decide: commit it or leave it local.
5. **Broken asset links**: 11 remaining instances point into the create-seeds-images support tree moved to the Mac (the Resistance ark infographic `.png` path x5, two prompt paths, and the surface-archive-system reference in 05 Public and one session note). Decide per target: restore into git, retarget (a same-stem `.webp` exists in `docs/assets/images/` for the ark infographic), or leave as Mac pointers like CURRENT.md now does.
6. **OPEN-QUESTIONS reframes**: one item still premised on the superseded September 7 information-absence rule (September 27 staggered access governs), and the Throne question overstates what remains open after RW-10. Decide: reframe, annotate, or leave.
7. **Status vocabulary**: 15 notes use values outside the five labels (`active`, `draft`, `candidate`, `locked-development`). The two George White `locked-development` notes carry real meaning. Decide: normalize to the five labels, or formally adopt the extra values in RULES.md (with context documents possibly exempted).
8. **START HERE layer map**: omits six active top-level areas (about 178 files, including 08 Story Loop and 10 Facebook Page). Decide whether the map should list every top-level area or stay a short orientation.
9. **Heavyweight orphans**: about 9 substantial working documents have no inbound links (including the Framework Audit from the QA index). Decide: link them from their folder indexes, or mark superseded where that is true.
10. **CURRENT.md size**: 84 KB in the layer defined as "the smallest useful briefing." Noted only; any slimming is an author-shaped project, not a cleanup fix.
