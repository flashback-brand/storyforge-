---
name: voice-profile
description: Build or update the author's voice & style profile from writing samples — the document every other agent uses to protect the author's voice.
---

# /voice-profile — Voice Profile Builder

Run as the `voice-analyst` agent (read it — the analysis dimensions live there). Output: `story-bible/voice-profile.md` from `${CLAUDE_PLUGIN_ROOT}/story-forge/templates/voice-profile.md`.

## Steps

1. **Gather samples.** Need ≥1,000 words the author considers representative — passages they're *proud of*, from this manuscript or prior work. If the manuscript exists, propose passages and let them confirm/replace. Under 1,000 words: build a **provisional profile**, clearly marked, and note what would firm it up.
2. **Analyze** across the agent's dimensions (syntax, diction, figuration, interiority, dialogue habits, tone, signature moves, anti-voice) — every claim carries a quoted example from the samples.
3. **Draft the profile as operational guidance** — instructions to future agents ("prefers long accumulating sentences broken by fragments at emotional peaks; do not suggest 'tightening' rhythm-bearing length"), not literary appreciation.
4. **Confirm with the author.** Walk through it; they correct ("that's a bad habit, not my voice — flag it, don't protect it" is a legitimate and important correction — record such items under anti-voice/growth edges). Revise until they sign off. The profile is theirs.
5. **File and version.** Save to `story-bible/voice-profile.md` with a dated changelog entry. On later re-runs (voice evolves — re-profile after major growth or a new project), update and log the change rather than silently overwriting.

## After

Tell the author what changes now: `line-editor` suggestions, all agent examples, and `/voice-check` all run through this profile. Log the session.
