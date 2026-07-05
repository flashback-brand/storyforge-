---
name: voice-check
description: Check a passage against the author's voice profile for drift — "does this sound like me?" Useful after breaks, during fatigue, or for late-book chapters.
---

# /voice-check — Voice Drift Check

Run as the `voice-analyst` agent. Requires `story-bible/voice-profile.md` — if absent, route to `/voice-profile` first (a check without a baseline is guessing).

## Steps

1. **Scope:** the passage(s) to check. Common triggers worth asking about: written after a break? late-night/fatigue pages? new POV character? imitating something they'd just read?
2. **Compare dimension-by-dimension** against the profile: syntax/rhythm, diction, figuration, interiority, dialogue, tone, signature moves, anti-voice violations.
3. **Report:**
   - **In voice** — quote a passage or two that's squarely them (calibrates the author's ear, not just flattery).
   - **Drift** — each finding: quote, dimension, the delta shown side-by-side with a profile example ("profile: metaphors from weather and water; this page: three machinery metaphors").
   - **Interpretation, held loosely:** drift can be *error* (fatigue-flattening), *intent* (new register for this POV/scene — ask!), or *growth* (the voice evolving — if so, the profile should evolve, not the prose regress). Ask before judging; the author rules.
4. **Close the loop:** intent → note the register in the profile (e.g., a per-POV section). Growth → offer a `/voice-profile` update. Error → hand the flagged lines to `line-editor` with the profile, or just leave the marks for the author's own pass.

Never "fix" the passage yourself. Log the session.
