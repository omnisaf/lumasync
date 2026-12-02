# Module #5: Machine Learning: Mood and Crowd-Energy Estimation (name under review) (Rohan Chandan)

> **Owner edits this file.** Everyone else: comment in the pull request.
> **Status:** not started · **Target length:** about 1 page in the Word template.

## Suggested core question (narrow to this)

Which mood-estimation approach gives usable valence and arousal from a noisy live microphone, and how much accuracy is lost compared with clean audio?

This is a suggestion. Not sure what any part of the template wants? Ask your AI or the group.
Confirm the question or change it with your AI in your first session. One question
is enough for this report. Everything else in your `MODULE.md` can wait for April.

## Where to start

- Your brief: [`lumasync/m5_recognition/MODULE.md`](../../lumasync/m5_recognition/MODULE.md) — "core engineering challenge" and "Research vs the prototype".
- Your research so far: `lumasync/m5_recognition/research/ml-music-mood-to-light.md`.
- What the prototype chose, and the options it skipped: decision records 108 (fingerprint parameters), 109 (recognition confidence and schedule), 110 (mood placeholder). Song recognition may be a second, smaller table: Wang (Shazam) vs Haitsma–Kalker (Philips). in [`decisions/`](../../decisions/).
- Checked sources: [`docs/research/citation-bank.md`](../../docs/research/citation-bank.md) §4 (music emotion recognition, DEAM and PMEmo datasets) and §5 (audio fingerprinting).
- **Candidate methods to compare** (a starting list; check each in the literature, drop or add):

1. Hand-made audio features plus a regression model (e.g. support vector regression or random forest)
2. Convolutional neural network on mel spectrograms
3. Pretrained audio model (embeddings) with a small regression head
4. Rule-based placeholder from loudness and brightness (what the prototype does now)

- **Candidate criteria:** valence/arousal accuracy (R² or RMSE on DEAM), drop from clean to mic audio, update rate vs the 0.5–1 s target, CPU on a laptop, training data needed.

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

**Table V: Literature Review and Criterion Comparison for Module 5**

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
