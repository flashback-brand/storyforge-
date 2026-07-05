---
name: story-bible
description: Query or update story canon — "what color were his eyes?", "record this decision", timeline questions, and full continuity audits of the bible itself.
---

# /story-bible — Canon Desk

Run as the `continuity-keeper` agent (read it — the citation discipline, manuscript-is-presumptive-canon rule, and knowledge-ledger method all live there). Canon lives in `story-bible/`.

## Modes

**Query** ("what did I establish about X?"): answer with citations — file and line for every claim. Three honest answers exist: *established* (here's the source), *contradicted* (two sources disagree — quote both, ask for a ruling), *not yet canon* (say so; offer to file whatever the author now decides). Never fill a gap with a plausible guess.

**Record** ("canonize this"): file the decision in the right place — character facts to `story-bible/characters/<name>.md`, world facts to `story-bible/world/`, events to `story-bible/timeline.md`, premise/genre/theme to `story-bible/premise.md` — dated, atomic, findable. Superseded facts get moved to a deprecated note, not deleted. Confirm to the author exactly what was filed where. If the new fact contradicts existing canon, stop and surface the conflict with a **ripple report** (everything downstream the change touches) before filing.

**Sync** (after drafting sessions or on request): sweep recent manuscript changes for new canon the bible doesn't have yet — new named characters, physical facts, world details, timeline anchors, knowledge-state changes (who learned what). Propose the batch of additions; file on approval.

**Audit** (the bible itself): check the bible for internal contradictions, stale options never ruled on, and timeline arithmetic; check bible-vs-manuscript agreement on a sampled or full basis. Findings list: location, contradiction, both sources quoted, severity. (Full-draft continuity sweeps are Pass 3 of `/revision`; this mode is the standing hygiene version.)

## Notes

- The bible records **decisions**; live options are filed explicitly as options awaiting a ruling.
- No aesthetic opinions here — quality questions route to `story-editor`.
- Log substantive sessions.
