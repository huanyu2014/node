# 🌙 First Grade Bedtime Quiz

A Claude Code **Skill + Routine** that, every night at **8:00 PM US Central Time**,
generates **10 fun English quiz questions** for a child entering U.S. **First
Grade**, scores them for quality, archives them here, and pushes a summary to your
phone.

It's built to be a warm, low-pressure **bedtime game** — exposure and confidence,
not a test.

## What it does each night

1. **Plans coverage** using a spaced-review loop — mostly new concepts, plus
   timely review of earlier ones, so learning is reinforced (not random).
2. **Generates ~22 candidate questions** across Math, Reading/ELA, Science, and
   Social Studies, in true/false, multiple-choice, and open-ended formats.
3. **Dedupes** against everything asked before (`data/history.json`).
4. **Grades** the candidates with a *separate* agent on a 6-point rubric and keeps
   only the best 10 (balanced subjects + difficulty curve).
5. **Archives** the quiz to `quizzes/YYYY-MM-DD.md` (questions + parent answer key)
   and commits it.
6. **Pushes a notification** to your phone with the summary.

## Standards it follows

All questions map to real U.S. Grade-1 standards:

- **Math & ELA:** Common Core State Standards (CCSS) — the basis of the i-Ready /
  NWEA MAP / DIBELS diagnostics schools use.
- **Science:** Next Generation Science Standards (NGSS) Grade 1.
- **Social Studies:** C3 Framework + typical state Grade-1 standards.
- **Developmental fit:** NAEYC Developmentally Appropriate Practice (age 6).

> First grade has no high-stakes national exam; districts use readiness/diagnostic
> assessments. Aligning to CCSS/NGSS is the right reading of "national standards."

The full standards map is in `.claude/skills/first-grade-quiz/references/standards.md`.

## Repo layout

```
.claude/skills/first-grade-quiz/
  SKILL.md                     # the nightly pipeline (10 steps)
  references/
    standards.md               # Grade-1 CCSS / NGSS / Social Studies map
    grading-rubric.md          # the grader agent's scoring rubric
    question-design.md         # how to write age-6-friendly questions
    output-template.md         # the daily quiz file format
data/
  config.json                  # tunables (subject mix, pacing, timezone)
  history.json                 # question bank + concept coverage (dedup + review)
quizzes/
  YYYY-MM-DD.md                # one file per night (questions + answer key)
```

A sample quiz for **2026-06-16** is already included so you can see the format.

---

## ⚙️ One-time setup: schedule it for 8 PM Central

The nightly schedule is configured through Claude Code **Routines** (not in code —
the time is bound to your account/timezone). Two ways:

### Option A — from the CLI (easiest)

In any Claude Code session, run:

```
/schedule daily at 8:00 PM, run the first-grade-quiz skill for tonight
```

Claude will ask which repo (pick this one) and confirm. Times are entered in your
**local zone and converted automatically**, so enter 8:00 PM while on Central Time.

### Option B — from the web

1. Go to **claude.ai/code/routines** → **New routine**.
2. **Prompt:** paste the routine prompt below.
3. **Repository:** select this repo.
4. **Trigger:** *Schedule* → *Daily* → **8:00 PM** (your Central-Time wall clock).
5. **Connectors:** keep any push-notification connector; remove ones you don't need.
6. **Create.** Use **Run now** to test it immediately.

### The routine prompt to use

```
Run the "first-grade-quiz" skill to produce tonight's bedtime quiz.
Follow every step in its SKILL.md: plan coverage with spaced review, generate a
candidate pool, dedupe against data/history.json, grade the candidates with a
separate agent and keep only the best 10, write quizzes/<today-in-Central-Time>.md,
update data/history.json, commit and push to the working branch, then send a push
notification summarizing the quiz. Do not open a pull request.
```

> Notes
> - The minimum routine interval is 1 hour; daily is fine.
> - Runs may start a few minutes after 8:00 PM due to scheduling stagger.
> - Routines run autonomously with no approval prompts.

## Push notifications

The skill sends a phone push at the end of each run (step 10 of `SKILL.md`). On the
Claude mobile app, make sure notifications are enabled. If a given run has no push
tool available, it skips silently — the committed file in `quizzes/` is always the
reliable archive.

## Tuning it

Edit `data/config.json` to change the subject mix, questions per night, the
no-repeat window, or the spaced-review intervals. The skill picks these up
automatically. As your child grows, the `startMonth` flips the difficulty from the
gentle *Readiness phase* to the on-grade *Grade-1 phase* in August 2026.

## Run it by hand anytime

In a session: **"run the first-grade-quiz skill for tonight"**. Great for testing
or for an extra quiz on a weekend.
