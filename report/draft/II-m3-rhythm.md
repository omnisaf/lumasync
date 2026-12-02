# Module #3: Rhythm, Tempo and Transient Detection (Remsha Akbar Hussain)

> **Owner edits this file.** Everyone else: comment in the pull request.
> **Status:** not started · **Target length:** about 1 page in the Word template.

## Suggested core question (narrow to this)

Which onset and beat-tracking method can follow the beat live, using only past audio, and predict the next beat early enough to hide the system's delay?

This is a suggestion. Not sure what any part of the template wants? Ask your AI or the group.
Confirm the question or change it with your AI in your first session. One question
is enough for this report. Everything else in your `MODULE.md` can wait for April.

## Where to start

- Your brief: [`lumasync/m3_rhythm/MODULE.md`](../../lumasync/m3_rhythm/MODULE.md) — "core engineering challenge" and "Research vs the prototype".
- Your research so far: `lumasync/m3_rhythm/research/rhythm-tempo-transient-research.md`.
- What the prototype chose, and the options it skipped: decision records 105 (onset detection), 106 (tempo and beat tracking), 107 (energy trend and drop) in [`decisions/`](../../decisions/).
- Checked sources: [`docs/research/citation-bank.md`](../../docs/research/citation-bank.md) §1 (onset, beat and tempo tracking) and §2 (analysis software).
- **Candidate methods to compare** (a starting list; check each in the literature, drop or add):

1. Spectral flux with an adaptive (median) threshold, then tempo by autocorrelation (close to the prototype)
2. Dynamic-programming beat tracker (the one inside librosa; offline)
3. Real-time cumulative-score tracker (BTrack)
4. Neural network beat and downbeat tracker (madmom)

- **Candidate criteria:** beat F-measure on test tracks, causal (live) or offline, detection delay (ms), CPU on a laptop, half/double tempo errors.

---

## (1) Objective

TODO — two or three sentences. What this module does for the whole system, in plain words.

## (2) Specifications and requirements (ranked)

**Optional table.** The template asks for the requirements, not for a table. Use the table, or
write 4–5 ranked requirements as sentences.

| Rank | Requirement | Target (number) | Why it matters for us | Source |
|---|---|---|---|---|
| 1 | TODO | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |

## (3) Literature and methods reviewed

TODO — one short paragraph per method: what it does, its key number, its weakness. Cite with keys
like `[Bello2005]` and add each to [references.md](references.md).

## (4) Comparison

**Table III: Literature Review and Criterion Comparison for Module 3**

| Method | Criterion A | Criterion B | Criterion C | Criterion D |
|---|---|---|---|---|
| Method 1 [Key] | | | | |
| Method 2 [Key] | | | | |
| Method 3 [Key] | | | | |

🟩 in favour · 🟥 not in favour. Every value needs a source or "our measurement".

## (5) Method adopted and justification

TODO — the winner, the requirement that decided it, the trade-off accepted. Say whether the
prototype already uses it.

---

## My notes

Your own reasoning, in your own words, goes here in `>` quotes. The AI builds the section above
from it, never the other way round.

> 
