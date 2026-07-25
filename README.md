# ELPA21 Practice

Original ELPA21-aligned practice modules for K–12 English learners, built against the
published operational blueprint. Static HTML — no build step, no dependencies, no tracking.

**Live:** https://radan55.github.io/elpa21/

| | |
|---|---|
| `index.html` | Landing page |
| `k12.html` | K–12 module, all six grade bands |
| `hs.html` | Grades 9–12 at full blueprint strength (31 tasks, 116 points) |

## Blueprint

From the ELPA21 Assessment Framework, Table 5.1. Read as *tasks / score points*.

| Band | Listening | Reading | Speaking | Writing | Total |
|---|---|---|---|---|---|
| K | 15 / 28 | 13 / 23 | 6 / 27 | 13 / 21 | 99 |
| 1 | 14 / 24 | 21 / 29 | 5 / 25 | 14 / 21 | 99 |
| 2–3 | 14 / 24 | 16 / 34 | 5 / 25 | 14 / 24 | 107 |
| 4–5 | 16 / 33 | 11 / 28 | 5 / 30 | 11 / 30 | 121 |
| 6–8 | 19 / 34 | 8 / 33 | 4 / 27 | 6 / 28 | 122 |
| 9–12 | 12 / 26 | 9 / 35 | 4 / 27 | 6 / 28 | 116 |

Current build: **96 of 261 tasks** in the K–12 module; the 9–12 form is complete at 31/31 and 116/116.

## Modes

- **Practice — mastery gated.** A missed item returns with its choices reordered until it is right.
  A constructed response below the 60% cut returns for revision. No path forward except through.
- **Form.** Tasks in test order, no feedback until the end, then item-by-item review with rationales
  and rubric scoring. "Send misses to Practice" loads everything missed into the gated queue.

## Scoring

Domain level (1–5) comes from score points earned on **first attempts**. The overall determination
follows ELPA21's conjunctive rule — set by the weakest domain, not the average. Proficient requires
Level 4+ in all four.

## Notes

- ELPA21 is **untimed**. The 9–12 form has an optional pacing clock, off by default.
- Listening uses browser speech synthesis, which requires HTTPS. GitHub Pages provides it.
  Send the URL, not the file — `file://` will not work.
- 59 original drawings (20 scenes, 3 charts, 36 icons), all with `aria-label` text.
- No storage: a refresh clears the session by design.

## Editing

- Blueprints: the `BANDS` array (K–12 module) or `BP` object (9–12 form).
- Items: the `FORMS` object, keyed by band. Each entry is one task; `it:[…]` holds its items.
- Artwork: `SC` (scenes), `CH` (charts), `ICO` (icons).

---

*Midnight Executive / EL Publishing — Many Voices · One Storm*
