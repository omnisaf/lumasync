# Module #4: Superposition of Inputs and Latency Optimization (Sathvik Chandrasekaran)

> **Owner edits this file.** Everyone else: comment in the pull request.
> **Status:** not started · **Target length:** about 1 page in the Word template.

## Suggested core question (narrow to this)

How should several inputs (audio base show, MIDI controls, song presets, mood) be blended into one light output, and how is the sound-to-light delay kept under the threshold people notice?

This is a suggestion. Confirm it or change it with your AI in your first session. One question
is enough for this report. Everything else in your `MODULE.md` can wait for April.

## Where to start

- Your brief: [`lumasync/m4_superposition/MODULE.md`](../../lumasync/m4_superposition/MODULE.md) — "core engineering challenge" and "Research vs the prototype".
- Your research so far: none yet; the decision records 111–116 hold the options.
- What the prototype chose, and the options it skipped: decision records 111 to 116 (blending model, colour space, song state and transitions, flash cap, latency budget, reactive looks), and 006 (flash-rate cap) in [`decisions/`](../../decisions/).
- Checked sources: [`docs/research/citation-bank.md`](../../docs/research/citation-bank.md) §8 (human–AI co-control: who wins when a person and the system disagree), §10 (flash safety). Audio-visual sync tolerance needs a new source: look for ITU-R BT.1359 and perception studies on audio-visual asynchrony.
- **Candidate methods to compare** (a starting list; check each in the literature, drop or add):

1. Weighted linear sum of every layer
2. Per-parameter merge rules from lighting consoles (HTP for intensity, LTP for colour)
3. Strict priority stack (highest-priority layer wins)
4. Confidence-weighted blending with hysteresis on song changes

- **Candidate criteria:** end-to-end delay (ms), graceful behaviour when a layer drops out, visual stability (changes per second), flash-cap compliance, complexity to explain and test.

---

## (1) Objective

TODO — two or three sentences. What this module does for the whole system, in plain words.

## (2) Specifications and requirements (ranked)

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

**Table IV: Literature Review and Criterion Comparison for Module 4**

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
