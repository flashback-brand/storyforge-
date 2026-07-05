---
name: forge-init
description: Story Forge intake wizard — sets up a novel project starting from anything the author has (a bare idea, notes, a partial or complete draft). Run this first in any new project.
---

# /forge-init — Project Intake

Set up the author's novel project, meeting them exactly where they are (`principles.md` §5). This is a conversation, not a form — one question at a time, skip what their material already answers.

## Step 1 — Find the on-ramp

Ask what they're arriving with, and look around: check for existing prose/notes files in the project. Four on-ramps:

- **A. Bare idea** — a premise, an image, a what-if.
- **B. Working notes** — worldbuilding, characters, fragments, no sustained draft.
- **C. Partial draft** — chapters exist, book unfinished.
- **D. Complete draft** — finished manuscript, here for revision/publishing.

## Step 2 — Create the scaffold

First, install the orchestrator: if the project's `CLAUDE.md` doesn't already contain the `STORY FORGE ORCHESTRATOR` marker, append the full contents of `${CLAUDE_PLUGIN_ROOT}/story-forge/templates/project-claude.md` to it (create `CLAUDE.md` if absent). This gives every future session the routing table and standing behaviors. (Skip when working inside the Story Forge framework repo itself — its `CLAUDE.md` already orchestrates.)

Then create (don't overwrite anything existing):

```
manuscript/           # chapters/scenes; plus manuscript/outline/ when outlining starts
story-bible/          # premise.md, characters/, world/, timeline.md, voice-profile.md
notes/                # freeform; notes/cuttings.md for revision cuts
progress/             # session-log.md, goals.md
```

Seed files from `${CLAUDE_PLUGIN_ROOT}/story-forge/templates/` (premise, session-log, goals) with placeholders marked `TBD`.

## Step 3 — Intake by on-ramp

**A (idea):** Capture the idea verbatim in `notes/`. Then develop just enough premise to file: protagonist, want, opposition, stakes (one sentence); genre instinct (external + internal — explain briefly, see `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/genre-conventions.md`); the image/scene/question that sparked it (protect this — it's the book's live wire). File `story-bible/premise.md`. Offer next steps: `/outline` (plot-first), `/character` (character-first), `/worldbuild` (world-first), or `/write-session` (just start writing — valid!).

**B (notes):** Read all their material first. Reflect back what you see ("you have deep world material, two character sketches, and no plot spine yet"). Sort it *with* them into the bible structure — their words, your filing. Identify the strongest existing asset and the biggest gap; recommend the skill that addresses the gap.

**C (partial draft):** Read the draft. Reverse-engineer and confirm: premise, genre, where in the global structure the draft has reached. File the bible from the *manuscript as ground truth* (characters, world facts, timeline so far — this is a `continuity-keeper` job). Ask the key question: keep drafting forward, or is something upstream bothering them? Route accordingly (`/write-session` vs. `/scene-analysis` or `/critique`). If ≥1,000 words exist, offer `/voice-profile` now — it makes every future agent better.

**D (complete draft):** Congratulate properly — finishing a draft is the hard thing. File the bible from the manuscript (as in C). Build the voice profile. Then route to `/revision` Pass 0 (triage read) — and set the expectation of the pass sequence (`${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/revision.md`). If they believe revision is done, route to `/critique` for an audit before `/publish-prep`.

## Step 4 — Establish working preferences

Brief, skippable: outliner/discovery/hybrid instinct? Experience level (calibrates every agent's register)? Goals and cadence (file in `progress/goals.md` — target date? words/week? which days?). Anything they *don't* want (e.g., "never comment on my prose until I ask").
File preferences in `progress/goals.md` under `## Working preferences`.

## Step 5 — Hand off

Summarize: what was created, what was filed, the single recommended next action (one, not a menu — the menu lives in README). Log the session in `progress/session-log.md`.
