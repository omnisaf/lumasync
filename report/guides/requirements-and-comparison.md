# Requirements and the comparison table

## Step 1 — write your requirements (with numbers)

A requirement says what your module must do, and how you would know it does. It needs a number.

| Weak | Strong |
|---|---|
| Fast | Adds less than 10 ms of delay per audio block |
| Accurate beat tracking | Beat F-measure ≥ 0.8 on our 5 test tracks (±70 ms window) |
| Cheap | Hardware under CAD $60 |
| Safe | No more than 3 flashes in any 1 s period [WCAG22] |

Where the numbers come from:
- **The project's limits.** End-to-end budget ≈ 45 ms from sound to light (`docs/ARCHITECTURE.md`).
  Audio blocks are 1024 samples at 44.1 kHz ≈ 23 ms (`lumasync/contract.py`). Laptop CPU only.
  Low cost is the whole point of the project.
- **Standards.** DMX512-A timing [E1.11], flash limits [WCAG22].
- **The literature.** What good systems in your area achieve.

Aim for **4–5 requirements**. Rank them: which matter most for *our* system? Say why in one line
each. This ranking is the "technical requirements ranking" the course asked for.

## Step 2 — turn requirements into criteria

Each requirement becomes a **column** in your table. "Adds < 10 ms" becomes "Delay (ms)".

## Step 3 — pick 3–4 methods

The **rows**. Get them from:
- the survey you read (it lists the main families);
- the options in the prototype's decision record for your module (`decisions/1xx-*.md`);
- at least one simple baseline and one "best but heavy" method. The contrast shows judgement.

## Step 4 — fill the table

The template's format (Table I). Each cell holds a value **and** a source. Colour each cell:
green = in favour, red = not in favour.

| Method | Delay (ms) | Accuracy | Needs whole song? | CPU on a laptop |
|---|---|---|---|---|
| Method A [Key2005] | 23 🟩 | 0.78 [Key2005] 🟥 | No 🟩 | Low 🟩 |
| Method B [Key2016] | 46 🟥 | 0.91 [Key2016] 🟩 | No 🟩 | High 🟥 |
| Method C [Key2007] | — 🟥 | 0.85 [Key2007] 🟩 | Yes 🟥 | Low 🟩 |

(Values above are placeholders.) In markdown use 🟩 / 🟥. In the Word file, shade the cells.

## Step 5 — choose and justify

Two to four sentences. Name the winner, the requirement that decided it, and the trade-off you
accepted. If the prototype uses something else, say whether you will change it.

> We adopt Method A. Our top-ranked requirement is delay (< 10 ms per block), which rules out
> Method B, and Method C needs the full song, which a live system does not have. We accept lower
> accuracy and will raise it with an adaptive threshold (Section III, task M3-2).

## Checklist before you open the pull request

- [ ] 4–5 requirements, each with a number, ranked, with one line of reasoning each
- [ ] 3–4 methods, each with a real, checked source
- [ ] Every number in the table has a source or says "our measurement"
- [ ] Cells coloured green / red
- [ ] Final choice names the deciding requirement and the trade-off
- [ ] Every key is in `report/draft/references.md`
