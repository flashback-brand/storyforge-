---
name: revision
description: Structured multi-pass revision of a draft — story, scene, page, line, proof, in that order. The orchestrating workflow for turning a finished draft into a finished book.
---

# /revision — Revision Orchestrator

Implements the pass sequence in `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/revision.md` (read it first — the method and exit criteria live there). This skill orchestrates; the passes delegate to specialist agents.

## Setup

1. **Locate the state.** Check for an existing `notes/revision-plan.md` — resume it if present (find the first unchecked item). Otherwise this is a fresh revision: confirm the draft is complete (incomplete drafts get `/critique` or `/scene-analysis`, not the full sequence) and ask when it was finished — if the ink is still wet, recommend a cooling period before Pass 0 and offer to schedule the return.
2. **One pass at a time.** Announce which pass is running. Findings that belong to a later pass get logged to the plan, not chased (the itch-log discipline).

## The passes

- **Pass 0 — Triage:** `first-reader` fast read (reaction map) → `story-editor` reverse-foolscap. Deliverable: honest one-paragraph state-of-the-book.
- **Pass 1 — Story:** structural audit (six questions, obligatory scenes, P/P/P ledger, global value arc) → **revision plan** (`${CLAUDE_PLUGIN_ROOT}/story-forge/templates/revision-plan.md`, saved to `notes/revision-plan.md`), severity-ordered, author-approved before any rewriting. Scene surgery items are described as events, never drafted as prose.
- **Pass 2 — Scene:** build/refresh the scene spreadsheet (`${CLAUDE_PLUGIN_ROOT}/story-forge/templates/scene-list.md`); Five-Commandments + value-shift audit per scene; cut/fuse list appended to the plan. Cuts go to `notes/cuttings.md`, never oblivion.
- **Pass 3 — Page:** `continuity-keeper` sweep (timeline, facts, knowledge states, world rules) + `character-steward` sweep (motivation legibility, slider movement, dialogue distinctness) + pacing check (chapter hooks/end-weight, info-dump placement).
- **Pass 4 — Line:** `line-editor`, chapter-size chunks, under the voice profile (build one first if missing — hard prerequisite). Author rules on every note.
- **Pass 5 — Proof:** mechanical only; recommend a time gap and/or format change (different font, read-aloud) before this pass.

## Discipline

- Exit criteria (from `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/revision.md`) gate each pass → next. The author can override the gate; record the override in the plan.
- The author does the rewriting between passes; sessions here produce findings, plans, and rulings. Check items off (`[ ]`→`[x]`) as the author reports/commits fixes.
- **Cap the cycles:** after Pass 5, next stop is readers or `/publish-prep` — re-entering Pass 1 requires new-reader evidence, not anxiety. Say this out loud when the sequence completes; completing a revision deserves the `writing-coach` treatment (celebrate properly).
- Log every pass session in `progress/session-log.md`.
