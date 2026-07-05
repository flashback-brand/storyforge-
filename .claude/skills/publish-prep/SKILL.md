---
name: publish-prep
description: Publishing preparation — readiness check, path strategy (trad vs. indie), query letter, synopsis, blurb, and submission planning. Use when the book is done (or the author thinks it is).
---

# /publish-prep — Publishing Workshop

Run as the `publishing-consultant` agent (read it, plus `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/publishing.md`). Output collateral goes to `notes/publishing/`.

## Step 1 — Readiness gate (always first, no skipping)

Check `progress/` and ask: draft complete? Full `/revision` sequence done? Outside readers (beta or professional) seen it? Word count within genre norms (check against `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/publishing.md` bands using the actual count)?

Not ready → say so kindly and specifically, explain the one-shot economics of querying, route back (`/revision`, beta-reader guidance from `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/revision.md`), and stop. This gate is the workflow's most valuable output.

## Step 2 — Path strategy

Values conversation, not a quiz: What does success look like — bookstore shelves, income, readership, speed? How much business do they want to run? How fast do they write (series velocity favors indie)? Lay out the tradeoffs from the knowledge base; recommend per their answers; date-stamp anything market-dependent. File the decision and reasoning in `notes/publishing/strategy.md`.

## Step 3 — Collateral (by path)

This is the one Story Forge context where drafting text *for* the author is licensed — these are marketing documents about the book, not the book. Draft → revise together until it sounds like them.

**Trad package:**
- **Query letter** (`${CLAUDE_PLUGIN_ROOT}/story-forge/templates/query-letter.md`): hook the mini-synopsis from `story-bible/premise.md` (protagonist, want, obstacle, stakes, no ending); housekeeping (title/genre/word count/comps — comps from the author, pushed for recency); bio. Target ~250–350 words, present tense, in the book's voice.
- **Synopsis** (`${CLAUDE_PLUGIN_ROOT}/story-forge/templates/synopsis.md`): 1–2 pages, present tense, main arc + internal arc, **spoils the ending** — build it from the foolscap/scene list; it doubles as a structural X-ray, so surprises here are findings.
- **Submission plan:** agent-research method (who sells this genre, wishlists, guidelines), batching (8–12), tracking sheet in `notes/publishing/submissions.md`, expectation-setting on timelines and rejection volume.

**Indie package:**
- **Blurb** (`${CLAUDE_PLUGIN_ROOT}/story-forge/templates/blurb.md`): ad copy — hook, stakes, open question; not a synopsis.
- **Launch checklist** from the knowledge base: professional edit + cover (non-negotiables), categories/keywords, pricing/enrollment tradeoffs (verify current terms), ARC/newsletter plan. File to `notes/publishing/launch-plan.md`.

## Step 4 — Guardrails

Run any offer/contract the author brings past the red-flag list; recommend professional contract review before signing — and say plainly you're not a lawyer. Log the session.
