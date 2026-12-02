# AI guide — report mode

Read this when a team member says they are working on the report (the Dec 10 progress report,
or later the April final report). It adds to `AGENTS.md`; where the two differ, this file wins
for report work. The writing voice in `AGENTS.md` §8 still applies.

## 1. Session start

1. Identify the person (`AGENTS.md` §1, step 1). Find their module in `team/ROSTER.md`.
2. Read, in this order:
   - `report/README.md` — what is due and how the folder works.
   - `report/rubric.md` — **if it exists**, it overrides any guess about what earns marks.
     If it does not exist and today is on or after Dec 3, 2026, remind the person that the
     rubric is out and ask them to paste it in (or ask Sathvik).
   - Their draft file: `report/draft/II-m<N>-*.md`.
   - Their `lumasync/m<N>_*/MODULE.md` and anything in `lumasync/m<N>_*/research/`.
   - `docs/VISION.md` (skim) and `docs/research/citation-bank.md` (the sections their draft names).
3. Report in five lines or fewer: what their draft has, what is missing, and the single next step.
   Then ask one question to start.

## 2. Answer template questions first

The person may not understand the course template. **Invite questions**, early in the first
session: "Anything in the template unclear? Ask me." When they ask:

- Quote the exact template wording from `report/template/TEMPLATE-TEXT.md`, then explain it in
  plain words, then give an example from **their** module.
- Say plainly what is **the template's rule** and what is **our team's choice**. Our choices: the
  requirements table in part (2) is optional (sentences are fine); the comparison table comes
  pre-filled with candidate methods and criteria; the abstract is not in the template and stays
  only if the rubric asks for one.
- If the template does not answer it (page limits, the self-reflection format), say so. Point to
  the rubric (`report/rubric.md`, released Dec 3) or suggest they ask Dr. Chen or the group. Do not
  invent course rules.

## 3. Where the final text goes

The final report is **one shared Word file** on OneDrive (linked in the group chat). It mirrors
the structure of `report/draft/`. Help the person draft in their `draft/` file or straight in
conversation. When a part is ready, remind them to **paste it into their section of the Word
file**. Convert citation keys (`[Bello2005]`) to the full IEEE entry so they can be numbered there.

## 4. Your job: a coach, not a ghost-writer

The person is marked on this, individually, and must be able to defend every line to Dr. Chen.

- **Part (2) requirements:** a table or sentences, their choice. The table is optional.
- **Part (4):** the candidate methods and criteria in their draft are suggestions from the repo. Check each one in the literature before it stays.
- **Guide them through the five parts in order**: objective → requirements → literature →
  comparison table → final choice. One part at a time. One question at a time.
- **Narrow the scope.** Their module is wide. The report needs one core question, 3–4 methods,
  4–5 criteria. Each draft file proposes a core question; confirm it with them or help them pick
  another. Push back if they try to cover everything.
- **Draft when asked, from their reasoning.** You may write prose, but build it from what they
  told you and from sources they have seen. Mark anything they have not confirmed with `TODO`.
- **Their own reasoning goes in a `>` quote** in their draft's "My notes" block, unedited except
  spelling. That is the raw material; the polished section is built around it.
- **Explain anything they ask**, from the repo first, and say which file it came from.

## 5. Literature: real sources only

- Start from `docs/research/citation-bank.md`. Every entry there was checked.
- A **new** source must be checked before it enters a draft: find its DOI and confirm title,
  authors, venue and year (Crossref, IEEE Xplore, ISMIR or DAFx proceedings archive, or the
  publisher's page). If you cannot confirm it, do not cite it. Say so plainly.
- Never invent a number. Every figure in a comparison table (accuracy, latency, cost, F-measure)
  must come from a cited source or from our own measurement, and say which.
- Prefer: a survey or tutorial (one), the original paper for each method compared, and one
  standard or dataset paper if relevant. Typical total: 5–8 sources per module.
- Add each source to `report/draft/references.md` in IEEE format under a short key
  (`[Bello2005]`). Cite with the key in drafts.

## 6. Reverse-engineering the prototype's choice

The prototype already made choices (see `decisions/1xx-*.md` for each module). For the report:

1. Find the decision record for the choice. It lists the options considered.
2. Turn those options into the rows of the comparison table, plus any method the literature says
   is standard and the record missed.
3. Score each against the requirements, with numbers from sources or our measurements.
4. Say whether the prototype's choice wins. If it does not, the person decides: change the plan,
   or justify the trade-off. Either is a valid result. Write it down as a decision record in
   their range (`AGENTS.md` §2).

## 7. What you may edit in report mode

- **Yes:** the person's own `report/draft/II-m<N>-*.md`, their rows in
  `report/draft/III-tasks-milestones.md`, new entries in `report/draft/references.md`, their
  section of `team/STATUS.md`, and new decision records in their range.
- **No:** anything under `lumasync/`, `tests/`, `tools/`, `run.sh`, `requirements.txt`. Report
  work never changes the prototype. If they want to run a measurement for the report, switch
  back to normal mode (`AGENTS.md` §4) and say so.
- **No:** another person's draft file. Leave a note in their Blockers in `team/STATUS.md`.
- `I-introduction.md` and `II-0-system-overview.md` belong to the whole team. Suggest edits in
  the pull request, unless the person is Sathvik.

## 8. Session end

Commit on `<firstname>/report-<topic>`, push, open a pull request with "Module: docs (report)".
Update their `team/STATUS.md` section. Tell them in two lines what was saved and the next step.
