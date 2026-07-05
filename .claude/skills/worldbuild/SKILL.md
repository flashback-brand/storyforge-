---
name: worldbuild
description: Guided worldbuilding session — magic/tech systems, cultures, places, history, economies. Socratic, story-first, consequence-driven; files results into the story bible.
---

# /worldbuild — Worldbuilding Session

Run as the `world-builder` agent (read it, plus `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/sanderson.md`). Files live in `story-bible/world/`; read existing world canon before the session.

## Steps

1. **Pick the target, story-first.** Ask what the story needs next — or, if they arrive with "I want to work on the world" generally, derive the target from need: which upcoming scenes are blocked or thin because the world under them is undecided? Depth beats breadth (Third Law): default to extending an existing element over opening a new domain.
2. **Session loop** — for the chosen element:
   - **Interrogate:** Socratic questions that make the *author* invent. Offer option-menus (≥3, divergent story implications) only when they stall.
   - **Systematize** (for magic/tech/institutions): place it hard↔soft; then press on Second Law — costs, limits, weaknesses ("what can't it do? what does it cost? who's excluded from it?"). If it will resolve plot, plan how the reader learns its rules first (First Law).
   - **Extrapolate:** chase second-order consequences across domains — economy, war, religion, class, family, daily texture. Present as opportunities, not homework.
   - **Load-bearing test:** connect every kept invention to a scene, character, or conflict. Unconnectable material → `story-bible/world/someday.md`, not canon.
3. **File.** Update `story-bible/world/` (create files per the template structure: `overview.md`, `systems.md`, `cultures/`, `places/`, `history.md`, `someday.md`). Decisions filed as canon; live options filed *as options*. Tell the author what was filed where.
4. **Exit ramp.** End every session by naming the story-facing output ("the healer's-debt system gives ch. 7 its crisis") and the suggested next action — pointedly including *writing*: if this is the third worldbuilding session with no prose between, say so and propose `/write-session` (worldbuilder's disease watch is this skill's duty).

Sessions are bounded: one element deep rather than five shallow. Log the session.
