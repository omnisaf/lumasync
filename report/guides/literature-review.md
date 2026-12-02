# How to do the literature review (fast, and enough)

## What "literature review" means here

The template does not want an essay on everything ever written. For your module it wants:

1. The **methods** people have used to solve your core question.
2. **Numbers** from those papers, so the methods can be compared.
3. A comparison table, then your choice.

So you are not reading to learn the whole field. You are reading to **fill a table**.

## How many sources

- **1 survey or tutorial** — it names the main methods for you and saves the most time.
- **1 paper per method** you compare (3–4 methods).
- **0–2 others** — a dataset, a standard, or a paper with a useful measurement.

That is 5–8 sources per module. More is not better if they are not in your table.

## Where to look, in order

1. **`docs/research/citation-bank.md`** — 36 sources already checked. Your draft file says which
   section is yours. Start here.
2. **Your module's research doc** in `lumasync/m<N>_*/research/`, if one exists.
3. **Google Scholar** (scholar.google.com). Search the method name plus "survey" or "tutorial".
   Click "Cited by" on a good paper to find newer ones.
4. **IEEE Xplore** through the McMaster library (library.mcmaster.ca → databases → IEEE Xplore).
   Off campus, sign in with your MacID to get full text.
5. **Field-specific archives** (free, full text):
   - Music and audio: **ISMIR** proceedings (ismir.net), **DAFx** proceedings (dafx.de).
   - Standards: ESTA (DMX512-A, sACN), ITU, W3C.

## How to read a paper in 10 minutes

You need four things from each paper. Read the abstract, then jump to find them:

| Find | Usually in |
|---|---|
| What the method does, in one sentence | Abstract, introduction |
| Its numbers (accuracy, delay, cost, speed) | Results table |
| What it needs (data, compute, the whole song?) | Method section |
| Its weakness | Discussion, conclusion, or the *next* paper that beat it |

Write these four lines in your draft's notes block. Ask the AI to explain any part you do not
follow.

## Rules

- **Only cite what is real and what you opened.** AI tools can invent papers that sound right.
  Every new source gets a DOI or proceedings link, checked.
- **Numbers need a source.** If a paper gives no number for a criterion, say "not reported" or
  measure it yourself on the prototype.
- **IEEE format** in `report/draft/references.md`. The AI can format it; you check it.

## A good sentence to aim for

> Spectral flux [Bello2005] detects 85% of onsets on the reference set with a 23 ms frame, while
> the CNN detector [Schluter2014] reaches 90% but needs a GPU to run in real time. Because our
> system runs on a laptop CPU within a 45 ms budget, we chose…

Method, number, source, trade-off, link to *our* requirement. That is the whole pattern. (The
numbers in this example are made up to show the shape; do not copy them.)
