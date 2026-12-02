# Dec 10 progress report — start here

**Due Thu Dec 10 on A2L (Avenue). 20% of the course mark. Marks are individual.**

This folder is the report. It is separate from the prototype. Nothing in here changes the code,
and working in here cannot break the app.

> **Rubric:** Dr. Chen releases the marking rubric on **Dec 3**. Until then we work from the
> template below. When it is out, it goes in `report/rubric.md` and every section gets checked
> against it.

---

## Get started (10 minutes)

1. Clone the repo, if you have not yet: `git clone https://github.com/omnisaf/lumasync.git`
2. Open the `lumasync` folder in Claude Code, Cursor or Codex.

*edit from sathvik: you can also just literally give claude code / codex the github link and ask it to connect ur github account (which will have been given write access, and then to create you a new enviroment to work out of the luma sync folder)

3. Send this first message:

   ```
   I'm <your name>, I own module <number>. I'm working on the Dec 10 report. Guide me.
   ```

The AI reads [AI-GUIDE.md](AI-GUIDE.md), catches you up, and walks you through your section one
step at a time. Ask it anything: what the project is, what your module does, what a term means,
what the template wants. You do **not** need to run the prototype to write your section.

---

## What the report must contain

From the official template ([template/](template/)). Five parts:

| Part | What goes in it | Draft file | Who |
|---|---|---|---|
| Title + names | Project title; each member's name, student ID, email | [draft/I-introduction.md](draft/I-introduction.md) | everyone adds their own line |
| **I. Introduction** | (1) project objectives, (2) the technical modules that meet them, (3) what Sections II and III contain | [draft/I-introduction.md](draft/I-introduction.md) | Sathvik drafts, everyone reviews |
| **II. Literature review** — system part | A system block diagram, how the blocks work together, which module owns each block | [draft/II-0-system-overview.md](draft/II-0-system-overview.md) | Sathvik drafts, everyone reviews |
| **II. Literature review** — one subsection per module | (1) objective, (2) specs / requirements, (3) methods reviewed from literature, (4) **comparison table (Table I style)**, (5) the method chosen and why | `draft/II-m<N>-*.md` | each module owner |
| **III. Tasks, milestones, management** | Each owner's tasks, hours per task, who, status. A link to an online milestone tracker: % done per module and overall, plus each member's hours | [draft/III-tasks-milestones.md](draft/III-tasks-milestones.md) | each owner fills their rows |
| References | IEEE style | [draft/references.md](draft/references.md) | everyone adds their own |

The course outline also says **"progress report and self-reflection"**. The self-reflection is
individual. Its format is not in the template; check the rubric on Dec 3.

## The one thing to understand

The course expected us, by now, to have **reviewed the literature and ranked technical
requirements**. We went further and already built a working prototype. That is good, but the
report still has to show the thinking that *should* come before building:

1. What does my module need to achieve? (requirements, with numbers)
2. What ways of doing it exist? (literature)
3. How do they compare against my requirements? (the table)
4. Which did we pick, and why? (justification)

For most of us, the prototype already made a choice. Your job is to **reverse-engineer the
reasoning**: find the published methods, compare them honestly, and show whether the prototype's
choice holds up. If it does not, say so. That is a valid finding.

Two guides help:
- [guides/literature-review.md](guides/literature-review.md) — how to find sources fast and how many you need.
- [guides/requirements-and-comparison.md](guides/requirements-and-comparison.md) — how to write requirements and build the comparison table.

## Keep it small

Each module has a wide scope. For this report you need **one core question per module**, three
to four methods compared, and four to five criteria. Each draft file already names a suggested
core question. Do not try to cover everything in your `MODULE.md`.

## How we work in this folder

- **Edit only your own files.** Your module file, your rows in Section III, your references.
  This means no two people edit the same lines, so no merge conflicts.
- Branch name: `<firstname>/report-...`, for example `rohan/report-m5`. Open a pull request
  when a draft is ready for the others to read.
- Cite with a **short key** in the draft, like `[Bello2005]`. Add the full IEEE entry to
  [draft/references.md](draft/references.md) under the same key. We number them [1], [2]… only
  at the end, when the Word file is put together.
- Every source must be real and opened by you. The AI checks this, but you are the one marked.

## Dates

| When | What |
|---|---|
| **Thu Dec 3** | Rubric released. Paste it into `report/rubric.md`. |
| Sun Dec 6 | Suggested: every module draft in a pull request. |
| Tue Dec 8 | Suggested: assemble into the Word template, read through together. |
| **Thu Dec 10** | Submit on A2L. |

The Dec 6 and Dec 8 dates are a suggestion. The team sets the real ones.
