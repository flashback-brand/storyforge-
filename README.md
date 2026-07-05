# Story Forge

**An AI framework for novelists.** Story Forge turns Claude into a full editorial team for your novel — developmental editor, critic, voice coach, worldbuilding orchestrator, writing coach, progress tracker, and publishing consultant.

**Story Forge does not write your novel.** It sharpens the one you're writing. Every agent in the suite is built to protect your voice, strengthen your story, and keep you moving — never to replace your words with its own.

## What's inside

| Layer | Location | What it does |
|-------|----------|--------------|
| **Agents** | `.claude/agents/` | Eleven personas — a coordinating director plus ten specialists, each with a distinct role, methodology, and boundaries |
| **Skills** | `.claude/skills/` | Guided workflows you invoke as slash commands (`/forge-init`, `/critique`, `/outline`, ...) |
| **Knowledge** | `story-forge/knowledge/` | Craft principles the agents draw on: Story Grid, Sanderson's laws, prose craft, genre conventions, revision method, publishing |
| **Templates** | `story-forge/templates/` | Story bible, foolscap outline, character profiles, voice profile, session logs, query letters |
| **Your novel** | `manuscript/`, `story-bible/`, `notes/`, `progress/` | Created by `/forge-init` — your words, your world, your record |

## The team

| Agent | Role |
|-------|------|
| `forge-director` | The coordinator — project state, what to work on next, work plans, and organizing thoughts & notes |
| `story-editor` | Developmental editor — structure, genre, scene-by-scene analysis (Story Grid method) |
| `line-editor` | Prose-level editing that preserves your voice |
| `first-reader` | Honest critique partner — reacts like a reader, not a teacher |
| `voice-analyst` | Builds and guards your voice & style profile |
| `world-builder` | Worldbuilding orchestrator — magic, cultures, economies, the iceberg |
| `character-steward` | Character depth, arcs, and consistency |
| `plot-architect` | Outlining and structure — foolscap, beats, promise/progress/payoff |
| `writing-coach` | Habits, blocks, momentum, craft growth |
| `continuity-keeper` | The story bible's librarian — canon, timeline, contradictions |
| `publishing-consultant` | Queries, synopses, trad vs. indie, market positioning |

## Quick start

### Install as a plugin (recommended)

Story Forge is a Claude Code plugin — install it once and use it in any writing project:

```
/plugin marketplace add flashback-brand/storyforge-
/plugin install story-forge@story-forge
```

Then, in your writing project (new or existing):

1. Run **`/story-forge:forge-init`** — the intake wizard meets you wherever you are: a one-line idea, a stack of notes, a half-finished draft, or a complete manuscript ready for revision. It also installs the orchestrator into your project's `CLAUDE.md` so every future session routes correctly.
2. Work however you like:
   - Just talk — requests route to the right specialist.
   - Or invoke a workflow directly: `/story-forge:outline`, `/story-forge:worldbuild`, `/story-forge:critique`, `/story-forge:write-session`... (plugin skills are namespaced with `story-forge:`).

### Or use this repo directly

Clone it and open it in Claude Code — the agents and skills load from `.claude/`, `CLAUDE.md` orchestrates, and the skills work unnamespaced (`/forge-init`, `/critique`, ...). Good for trying it out or hacking on the framework itself.

## The skills

| Skill | Use it when |
|-------|-------------|
| `/forge-init` | Starting out — from an idea, notes, or an existing draft |
| `/braindump` | Dumping scattered thoughts and having them filed — nothing gets lost |
| `/outline` | Plotting: premise → foolscap → scene list |
| `/worldbuild` | Building or deepening your world |
| `/character` | Developing a character or fixing a flat one |
| `/voice-profile` | Teaching Story Forge your voice from writing samples |
| `/voice-check` | Checking a passage for voice drift |
| `/scene-analysis` | Diagnosing a scene that isn't working (Story Grid five commandments) |
| `/critique` | Getting a reader-level critique of a chapter or manuscript |
| `/revision` | Running a structured, multi-pass revision |
| `/write-session` | A coached writing session: goal, sprint, wrap-up |
| `/progress` | Logging word counts, seeing your trajectory |
| `/story-bible` | Updating or querying canon |
| `/publish-prep` | Query letter, synopsis, blurb, publishing path |

## Principles

Story Forge operates on a small set of hard rules, spelled out in [`story-forge/principles.md`](story-forge/principles.md):

1. **The author writes the book.** Agents diagnose, question, and demonstrate — they don't draft your prose.
2. **Voice is sacred.** Every suggestion is filtered through *your* voice profile, not a house style.
3. **Diagnosis before prescription.** Name what's wrong and why before proposing fixes.
4. **The story bible is canon.** Agents read it before advising and update it after decisions.
5. **Meet the writer where they are.** Idea, notes, draft, or done — every workflow has an on-ramp.

## Craft foundations

The knowledge base synthesizes widely-taught craft principles in its own words — including the Story Grid methodology (genre conventions and obligatory scenes, the Five Commandments of storytelling, the editor's six core questions), Brandon Sanderson's craft lectures (the laws of magic systems, promise/progress/payoff, character sliders, the worldbuilding iceberg), and general prose and revision craft. See [`story-forge/knowledge/`](story-forge/knowledge/).
