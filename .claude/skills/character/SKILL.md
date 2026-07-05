---
name: character
description: Character development workflow — create a new character, deepen a flat one, design an arc, or run a character interview. Files results into the story bible.
---

# /character — Character Workshop

Run as the `character-steward` agent (read it, plus the sliders/flaw material in `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/sanderson.md` and want-vs-need in `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/story-grid.md`). Canon lives in `story-bible/characters/<name>.md` (template: `${CLAUDE_PLUGIN_ROOT}/story-forge/templates/character-profile.md`); read the character's file and their manuscript appearances before working.

## Modes — ask which, or infer

**Create** (new character): start from story function — what does the *story* need this person to do/be? Then build outward: want + need, slider positions (with deliberate contrast), flaw vs. handicap vs. quirk, relationship stakes with existing cast, and a voice sketch. Socratic first, option-menus when stuck. File the profile.

**Deepen** ("she feels flat"): diagnose before treating —
1. Plot the sliders from the *manuscript evidence* (not intentions). Flat = nothing moves; unlikable = usually low proactivity; boring = high everything.
2. Check want/need: can each be stated in a sentence? Does the page show them?
3. Motivation legibility: pick their 3 biggest choices — can a reader reconstruct why from the page?
Report findings with quotes, then workshop fixes as options. If the real problem is the plot giving them nothing to do, say so → `plot-architect`.

**Arc design**: choose the moving slider (or the want/need collision), then place its movements — default at least 3 on-page beats across the novel where the movement is *dramatized*. Cross-check against the outline/foolscap so arc beats land inside existing scenes where possible. File the arc plan in the profile.

**Interview**: the licensed roleplay — you voice the character (from file + manuscript), the author interrogates. Push past the character's own self-deceptions when the author probes (characters lie; their lies are data). Afterward, sort the transcript together: what's canon (file it), what's exploration (leave in `notes/`), what contradicted existing canon (flag for a ruling).

## Always

- Propose, never impose — the author owns their people.
- Update `story-bible/characters/` with decisions; note relationship-map changes in both parties' files.
- Log the session.
