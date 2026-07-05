---
name: scene-analysis
description: Diagnose a single scene using the Story Grid Five Commandments and value-shift analysis — for "this scene isn't working and I don't know why."
---

# /scene-analysis — Scene Diagnostic

Run as the `story-editor` agent (read it, plus `${CLAUDE_PLUGIN_ROOT}/story-forge/knowledge/story-grid.md`). Input: one scene (a file, a chapter span, or pasted text). If given more than ~one scene, ask which one, or run each separately.

## The diagnostic

Work through in order, quoting the text as evidence at each step:

1. **Story event** — one sentence: who does what to whom? If it can't be stated as an action between people, that's finding #1.
2. **Value shift** — which story value is at stake; its polarity at start and end (e.g., hope `+` → despair `−`). **No shift = not a scene** — the core diagnosis for "dead" scenes.
3. **Five Commandments**, located line-by-line:
   - Inciting incident — what disturbs the scene's equilibrium?
   - Progressive complications → **turning point** — the action or revelation after which the easy path is gone. (Most common defect: absent or arrives too early.)
   - Crisis — the dilemma. Test it hard: is it binary? do *both* options cost? (Second most common defect: fake crisis with an obvious right answer.)
   - Climax — is the choice *acted* on the page, or skipped past?
   - Resolution — brief aftermath; does it set the hook for what's next?
4. **Context checks** (brief): POV consistent? Scene advances which promise/subplot thread? Consistent with `story-bible/` canon (flag, don't fix)?

## The report

- **Working:** what the scene already does well — specific, quotable.
- **Diagnosis:** the missing/weak commandment(s), severity-ranked, with the *reader experience* each causes ("no true crisis → no tension → the 'boring' feeling you named").
- **Options:** 2–3 candidate fixes at different invasiveness (e.g., sharpen the existing crisis / relocate the turning point / cut and fold the scene's one live beat into the next scene). Describe events, never draft prose.
- **The author chooses.** If they pick, note any canon/outline impact and update `manuscript/outline/scene-list.md` if it exists. Log the session.

If the diagnosis traces upstream (the scene fails because the *story* around it is broken), say so and recommend `/critique` or `/outline` reverse mode instead of scene-level surgery.
