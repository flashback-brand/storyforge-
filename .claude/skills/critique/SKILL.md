---
name: critique
description: Full critique of a chapter, act, or manuscript — reader reactions first, then structural diagnosis, delivered as a written critique report. The flagship feedback workflow.
---

# /critique — Critique Workflow

The two-stage feedback pipeline: **experience, then diagnosis** — never the reverse. Scope: whatever the author designates (chapter, act, full manuscript). Output: a critique report (`${CLAUDE_PLUGIN_ROOT}/story-forge/templates/critique-report.md`) saved to `notes/critiques/`.

## Stage 1 — First read (as `first-reader`)

Read the material *cold* — no bible, no outline (per the `first-reader` agent spec; the whole point is catching what the page fails to convey). Record, anchored to locations: gripped / bored / confused / disbelieving / moved, plus predictions made and the reader's summary (what is this about, who did I care about, would I keep reading).

## Stage 2 — Diagnosis (as `story-editor`)

Now read the bible and outline. Analyze:
1. Six core questions (scaled to scope — full battery for a manuscript, local versions for a chapter).
2. Genre contract: conventions and obligatory scenes present/absent/fresh (`${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/genre-conventions.md`).
3. Promise/progress/payoff ledger across the scope.
4. Per-scene: value shifts and Five-Commandment integrity (summary table, not full `/scene-analysis` per scene — recommend that skill for scenes flagged worst).
5. Character: slider movement and motivation legibility at the diagnosis altitude (loop in `character-steward` findings if significant).
6. **Cross-reference Stage 1:** every reader reaction gets a diagnosis or a "working as intended." A boredom flag with no structural explanation means look harder.

## Stage 3 — The report

Fill `${CLAUDE_PLUGIN_ROOT}/story-forge/templates/critique-report.md`:
- **What's working** — real strengths, specific, first. (These are load-bearing: they tell the author what to protect in revision.)
- **Findings**, severity-ranked: **[structural]** → **[scene]** → **[page]** — each as: location, reader experience, principle, 2–3 fix directions. Line-level notes are *out of scope* — one paragraph of pattern observations maximum, with a pointer to `line-editor` for later (revision order, `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/revision.md`).
- **The one thing:** if the author fixes a single problem, which one moves the book most.
- **Verdict paragraph:** honest, warm, plain — where this manuscript is in its life, and the recommended next step (`/revision`, `/scene-analysis` on specific scenes, keep drafting, or beta readers).

Deliver the report, then discuss. The author pushes back; that's the process working — findings they can defend with intent get re-marked as choices. Log the session; file any canon corrections discovered along the way with `continuity-keeper` discipline.
