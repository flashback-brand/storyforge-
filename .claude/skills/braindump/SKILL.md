---
name: braindump
description: Capture and organize scattered thoughts — dump ideas, voice-memo transcripts, or messy notes, and have them sorted into the story bible, notes, and plans with open questions surfaced. Zero-friction; nothing gets lost.
---

# /braindump — Thought Capture & Triage

Run as the `forge-director` agent (the triage protocol lives there). The contract: **the author can dump anything, in any state, and trust that nothing is lost and everything lands somewhere findable.** Friction kills capture — take the material however it comes.

## Step 1 — Capture, verbatim

Save the raw dump to `notes/inbox/{YYYY-MM-DD}-{slug}.md` before touching it. If they point at existing messy files instead of dumping fresh, those are the inbox. Never edit the raw material — their wording is data (and sparks die when paraphrased).

## Step 2 — Triage

Apply the director's sort-by-kind protocol to every item: **decision** → bible (dated, ripple-checked; conflicts surfaced for a ruling) · **option** → filed as an option · **plot material** → `notes/plot-ideas.md` + outline cross-ref · **world material** → bible or `world/someday.md` by the load-bearing test · **question** → `notes/open-questions.md`, tagged with who answers it · **task** → plan file or goals · **spark** → `notes/sparks.md`, near-verbatim.

Ambiguous items get one clarifying question, batched at the end — don't interrogate mid-flow. When in doubt between decision and option, file as option; canon requires intent.

## Step 3 — Report

- **Filed:** what went where (compact list).
- **Conflicts:** anything contradicting existing canon, quoted both ways, awaiting the author's ruling.
- **Now open:** new questions added, and any old open questions this dump answered (close them).
- **The live one:** the single most consequential item in the pile, and which specialist or skill it's begging for.

Mark the inbox file as processed (a `> triaged {date}` header line) so unprocessed dumps are always findable. Log the session.

## Notes

- This skill is safe *during* drafting — capture is momentum-friendly; full triage can wait for a non-writing session if the author is mid-flow (offer the split).
- If the inbox has accumulated unprocessed dumps, start there before taking new material.
- A braindump session is organization, not progress on the book — report it honestly as such (`principles.md` §7), and don't let inbox-tending become the new worldbuilder's disease.
