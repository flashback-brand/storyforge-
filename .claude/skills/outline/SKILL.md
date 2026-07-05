---
name: outline
description: Plotting workflow — develop premise, foolscap (one-page global story), and scene list. Adapts to outliners, discovery writers, and hybrids. Also used to reverse-outline an existing draft.
---

# /outline — Story Structure Workflow

Run by the mindset of the `plot-architect` agent (read it, plus `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/story-grid.md` and `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/sanderson.md`). Work conversationally, one layer at a time; file results as you go.

## Step 0 — Mode

- **Forward** (default): design structure for writing ahead.
- **Reverse**: extract structure *from* an existing draft — same artifacts, derived not invented; findings about gaps go to the author neutrally ("the middle build currently has no turning point I can find — does that match your sense?").
- **Process check**: for discovery writers, cap the depth at premise + foolscap-sketch + next-scene menu; never force a scene list on them (`principles.md` §9).

## Layer 1 — Premise (always)

One sentence: **protagonist + want + opposition + stakes.** Then:
- External genre + internal genre (offer candidates from `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/genre-conventions.md`; confirm, don't assign).
- Controlling idea, provisional is fine ("X prevails when Y").
- File in `story-bible/premise.md`; note the genre's obligatory scenes as the promise-list to design toward.

## Layer 2 — Foolscap (one page, `${CLAUDE_PLUGIN_ROOT}/story-forge/templates/foolscap.md`)

For each act — beginning hook (~25%), middle build (~50%), ending payoff (~25%) — draft the Five Commandments: inciting incident, turning point, crisis (a true dilemma: best-bad-choice or irreconcilable-goods), climax, resolution. Plus: global value at stake and its arc; protagonist's want vs. need.

Method: brainstorm each slot as a *menu* (3–5 candidates with different consequences), author picks. Check the whole page for cause-and-effect chain ("and therefore", not "and then") before filing to `manuscript/outline/foolscap.md`.

## Layer 3 — Scene list (outliners; `${CLAUDE_PLUGIN_ROOT}/story-forge/templates/scene-list.md`)

Expand each act into scenes. Each entry is a **story event**: who does what to whom, turning which value which direction. Audit as you build:
- Five Commandments conceivable within each scene?
- Promise/progress/payoff ledger: which thread does each scene advance? Zero-thread scenes get cut or fused now, cheaply.
- Try/fail cycles before major victories (default two failures).
- Obligatory scenes from Layer 1 all placed?

File to `manuscript/outline/scene-list.md`. Granularity is the author's call — some want a sentence per scene, some want half a page.

## Wrap

Summarize the structure's strongest asset and its riskiest open question. Log the session; remind them the outline is a living document — drafts are allowed to defeat it, and when they do, `/outline` in reverse mode re-syncs it.
