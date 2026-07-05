---
name: progress
description: Progress tracking and reporting — log word counts, review trends, check goals, and get an honest picture of where the book stands. Use for "how am I doing?" and goal adjustments.
---

# /progress — Progress Tracker

Data lives in `progress/session-log.md` (per-session entries) and `progress/goals.md` (targets, cadence, working preferences). Word counts come from the actual manuscript files — count them (`wc -w` across `manuscript/`), don't estimate.

## Modes

**Log** (default after work happens): append a session entry (template: `${CLAUDE_PLUGIN_ROOT}/story-forge/templates/session-log.md`) — date, focus, words added/cut, decisions made, next-sentence parking note. Most skills log automatically; this mode is for manual/offline sessions the author reports.

**Report** ("how am I doing?"): compute from the log and manuscript —
- Current manuscript word count, and delta since last report.
- Trend: words/week over recent weeks; sessions/week vs. intended cadence.
- Position against goals: on the current pace, the projected completion date — stated plainly, not as pressure.
- **Milestones and decisions**, not just numbers: scenes finished, acts crossed, revision passes completed, story problems solved. Word count is one lens; a week of outlining that cracked the ending was a *productive* week and the report says so.
- Honest, never spun (`principles.md` §6, §7): a fallow stretch is reported kindly and factually, with the `writing-coach` question attached — what's the smallest next session?

**Goals** (set/adjust): update `progress/goals.md` — target date, words/week, session cadence. Push gently toward *sustainable*: goals the author has missed three weeks running get renegotiated, not repeated. Cadence changes are normal, not failures.

## Notes

- Never manufacture streak-pressure or gamification guilt. The tracker exists so the author can see the truth: books get finished by ordinary weeks accumulating.
- If reporting reveals a pattern worth coaching (long stall, chapter-one loop, worldbuilding-only sessions), name it once and offer the relevant skill — then drop it.
