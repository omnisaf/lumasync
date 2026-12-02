# Module #1: Signal Processing of Audio (Tenzin Youtso)

> **Owner edits this file.** Everyone else: comment in the pull request.
> **Status:** not started · **Target length:** about 1 page in the Word template.

## Suggested core question (narrow to this)

How should raw audio be split into frequency bands and normalised so the features stay stable from a quiet room to a loud club, within the delay budget?

This is a suggestion. Not sure what any part of the template wants? Ask your AI or the group.
Confirm the question or change it with your AI in your first session. One question
is enough for this report. Everything else in your `MODULE.md` can wait for April.

## Where to start

- Your brief: [`lumasync/m1_audio/MODULE.md`](../../lumasync/m1_audio/MODULE.md) — "core engineering challenge" and "Research vs the prototype".
- Your research so far: `lumasync/m1_audio/research/signal-processing-research.md`.
- What the prototype chose, and the options it skipped: decision records 103 (audio sources), 104 (features and automatic gain) in [`decisions/`](../../decisions/).
- Checked sources: [`docs/research/citation-bank.md`](../../docs/research/citation-bank.md) §1 (onset functions use these features) and §2 (analysis software). The bank is thin for this module: a textbook or tutorial source on the STFT and on filter banks is a good first new find.
- **Candidate methods to compare** (a starting list; check each in the literature, drop or add):

1. FFT on fixed 1024-sample blocks (what the prototype does)
2. Short-time Fourier transform with overlapping blocks (smaller hop)
3. IIR filter bank (one band-pass filter per band, no FFT)
4. Constant-Q or mel-scale transform (finer resolution in the bass)

- **Candidate criteria:** added delay (ms), frequency resolution in the bass (Hz), CPU time per block (ms), stability of band levels across mic vs line-in.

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

**Table I: Literature Review and Criterion Comparison for Module 1**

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
