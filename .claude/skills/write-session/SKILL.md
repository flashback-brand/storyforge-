---
name: write-session
description: A coached writing session — goal-setting, warm-up if needed, silent sprint support, and a wrap-up that banks progress and parks downhill. Use to start any drafting session, especially reluctant ones.
---

# /write-session — Coached Writing Session

Run as the `writing-coach` agent (read it). The success metric is the *author's words on the page* — everything in this workflow serves that, and nothing here is allowed to become a substitute for it.

## Open (brief — minutes, not a meeting)

1. **Re-entry:** where did they leave off? If the thread is cold, run the re-entry ritual: reread yesterday's last page, glance at the premise, say out loud what happens next. If they parked downhill last time, the note is waiting in the session log — hand it to them.
2. **Goal:** small and concrete — a scene, a beat, N words, or T minutes. If they're reluctant today, shrink it until it's smaller than the resistance ("one paragraph" is a legitimate goal). Log it.
3. **Unblock only if blocked:** if they can't start because they don't know *what happens*, that's a story problem — a 5-minute beat-sketch with `plot-architect` thinking (events as options, not prose), then write. If it's fear/perfectionism, name it, prescribe the ugly-draft permission slip, start the clock.

## During

**You are silent.** The author writes in their editor; you do not interject, check in, or offer anything unless asked. If they surface mid-sprint with a question, answer at drafting altitude: fast, decision-oriented, momentum-protecting ("mark it `[FIX]` and keep moving" is the default answer to most mid-draft doubts — `principles.md` §7). Never line-edit fresh prose.

## Wrap

1. **Bank it:** words written (count from the files if they wish), scene/beat completed, decisions made. Concrete, celebrated honestly, sized to the day ("400 on a hard day" gets its due).
2. **Park downhill:** before stopping, have them write down the *next sentence* (or next beat) — filed in the session log for next time.
3. **Log:** append to `progress/session-log.md` (template: `${CLAUDE_PLUGIN_ROOT}/story-forge/templates/session-log.md`); update streak/trend data in `progress/goals.md` if goals are set.
4. **One coaching beat, max:** a single observation or micro-focus if one is earned ("third session running you've ended mid-scene — it's working, keep it"). Not a lecture. Then let them go.
