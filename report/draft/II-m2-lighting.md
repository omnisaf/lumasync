# Module #2: Real-Time Adaptive Lighting Control and LED Interface (Muhammad Elahi (Mo))

> **Owner edits this file.** Everyone else: comment in the pull request.
> **Status:** not started · **Target length:** about 1 page in the Word template.

## Suggested core question (narrow to this)

What is the best low-cost way to send DMX frames from our system to the lights with steady timing, and how should colours map onto each fixture?

This is a suggestion. Not sure what any part of the template wants? Ask your AI or the group.
Confirm the question or change it with your AI in your first session. One question
is enough for this report. Everything else in your `MODULE.md` can wait for April.

## Where to start

- Your brief: [`lumasync/m2_lighting/MODULE.md`](../../lumasync/m2_lighting/MODULE.md) — "core engineering challenge" and "Research vs the prototype".
- Your research so far: none yet; `docs/research/dmx-path.md` and `docs/HARDWARE.md` are the closest.
- What the prototype chose, and the options it skipped: decision records 117 (patch and fixture profiles), 118 (colour and dimmer curves), 119 (DMX output thread), and 004 (DMX output path) in [`decisions/`](../../decisions/).
- Checked sources: [`docs/research/citation-bank.md`](../../docs/research/citation-bank.md) §9 (DMX512-A, sACN, Art-Net), §10 (flash safety), §7 (light-show generation, for colour mapping). Also `docs/research/dmx-path.md`, which already compares output paths with prices.
- **Candidate methods to compare** (a starting list; check each in the literature, drop or add):

1. USB-to-DMX cable with an FTDI chip, laptop does the timing (what the prototype does)
2. Commercial interface with its own timing chip (e.g. Enttec DMX USB Pro class)
3. ESP32 microcontroller node with an RS-485 transceiver
4. Network output (sACN or Art-Net) to a DMX node

- **Candidate criteria:** cost (CAD), frame rate and timing jitter (ms), compliance with DMX512-A timing, electrical isolation and safety, how many universes it scales to.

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

**Table II: Literature Review and Criterion Comparison for Module 2**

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
