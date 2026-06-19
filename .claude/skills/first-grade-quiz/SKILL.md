---
name: first-grade-quiz
description: >-
  Generate a daily 10-question bedtime quiz for a child entering U.S. First Grade
  (~age 6). Use for the nightly quiz routine, or whenever asked to create
  first-grade practice questions. Questions are all in English and align to
  Common Core (Math & ELA), NGSS (Science), and Grade-1 Social Studies. The
  skill dedupes against question history, builds in spaced review of related
  concepts, scores candidate questions with a separate grader agent, keeps only
  the best 10, archives them to the repo, and sends a push-notification summary.
---

# First Grade Bedtime Quiz

A self-contained, autonomous pipeline that produces **10 high-quality English quiz
questions** every night for a child who is about to start **U.S. First Grade**.
Designed to be run unattended by a scheduled Routine (nightly, ~8:00 PM US Central
Time), but also works when invoked manually in a session.

The tone is a **bedtime quiz with a parent**: warm, playful, low-pressure, and
short. The goal is *exposure and confidence*, not testing under stress.

## What "good" looks like

- Exactly **10** questions, all in **English**.
- A balanced mix of subjects and question types (see step 4).
- Every question maps to a real **Grade-1 standard** (see `references/standards.md`).
- **No repeats** of recently-asked questions, but deliberate **spaced review** of
  earlier concepts to reinforce learning.
- Every question passed a **grader agent** with a high score (see step 6).
- Output is **committed to the repo** and a **push notification** summarizes it.

---

## Pipeline (run these steps in order)

### Step 1 — Load context and history

1. Read `data/history.json` (the question bank + concept-coverage log). If it does
   not exist, treat it as a fresh start (`totalQuizzes: 0`, empty `questions`,
   empty `concepts`).
2. Read `data/config.json` for tunables (subject mix, difficulty pacing, child
   info). If missing, use the defaults documented in that file's comments / in
   step 4 below.
3. Compute today's date in **US Central Time** and the run number
   (`totalQuizzes + 1`). Determine the **difficulty phase** from the calendar:
   - Before the school start month (`config.startMonth`, default `2026-08`):
     **Readiness phase** — gentle, mostly kindergarten-review + early Grade-1
     warm-ups. Keep it encouraging.
   - On/after the start month: **Grade-1 phase** — ramp difficulty gradually as
     `totalQuizzes` grows.

### Step 2 — Decide today's coverage (the relatedness loop)

This is the "Loop" the requirements ask for: decide *what to ask* so it reinforces
prior learning instead of being random.

1. From `data/history.json.concepts`, identify:
   - **New concepts** not yet covered (pull from `references/standards.md`).
   - **Due-for-review concepts**: ones covered before but not recently. Use simple
     spaced repetition — a concept becomes "due" again after roughly
     1 → 3 → 7 → 16 days since it was last covered.
2. Build today's plan: about **70% new** concepts, **30% spaced review**. When you
   review a concept, vary the surface (different numbers, different wording, a
   different question type) so it is recognition of the *idea*, not memorization of
   the *item*.
3. Try to connect ~2 of today's questions to each other (e.g. an addition question
   and a "true/false equation" question on the same number family) so the set has
   internal coherence.

### Step 3 — Generate a candidate pool (over-generate)

Generate **~20–24 candidate questions** (about 2x the final count) following the
coverage plan and the rules in `references/question-design.md`. Over-generating is
required so the grader (step 6) has real choices to filter from.

**Mandatory variety sweep before writing candidates:** scan the last 7 days of
`history.json` and note every animal, object, character name, and sentence-opening
pattern used. Actively avoid repeating any of them. Pick fresh scenarios
(e.g. if apples appeared recently, use balloons or fossils; if a dog appeared,
use a penguin or octopus).

**Story-wrapped quota:** at least **8 of the 20–24 candidates** must use the
narrative / story-wrapped format (mini scene + question). See `question-design.md`
for examples. The story should introduce one real-world fact the child learns
*through* answering, not just as decoration.

For every candidate, produce this structure:

```json
{
  "subject": "Math | ELA | Science | Social Studies",
  "standard": "e.g. 1.OA.A.1",
  "concept": "short human label, e.g. addition within 20 (word problem)",
  "type": "true_false | multiple_choice | open_ended",
  "stem": "the question text, child-friendly English",
  "choices": ["A) ...", "B) ...", "C) ..."],   // omit for non-MC
  "answer": "the correct answer",
  "explanation": "1-sentence kid-friendly why, for the parent",
  "fun_hook": "playful framing / theme",
  "difficulty": 1
}
```

### Step 4 — Enforce balance and the no-repeat check (dedup loop)

1. **Dedup:** for each candidate, build a normalized fingerprint (lowercased stem
   with numbers/names abstracted, plus subject+concept). Compare against
   `history.json.questions`. Drop any candidate that is the same item as one asked
   in the **last 21 days**, or that is a near-duplicate fingerprint of *any* prior
   question. Regenerate replacements if the pool drops below ~16.
   Also drop any candidate that reuses the same animal, character, or core object
   from any question in the **last 3 days** — surface variety matters as much as
   concept variety.
2. **Subject balance** (defaults; override from `config.json`): aim for roughly
   - Math: 3–4
   - ELA / Reading: 3
   - Science: 2
   - Social Studies: 1–2
3. **Type balance:** include at least one of each — `true_false`,
   `multiple_choice`, and `open_ended`.
4. **Difficulty curve:** order easy → harder; start and end on an easy/fun one so
   bedtime begins and ends positively.

### Step 5 — (Loop) self-check before grading

Re-read the pool. Fix or replace any candidate that:
- Is ambiguous or has more than one defensible answer.
- Uses words too advanced for a 6-year-old.
- Duplicates another candidate's concept.
- Feels like a worksheet (bare "5+3=?" with no story or context).
- Reuses an animal, character, or scenario from the last 3 days.
- Doesn't teach the child at least one real fact they likely don't already know.

Also verify: at least 3 of the final candidates are story-wrapped and at least 2
require a moment of real thought (not instant recall). Repeat until the pool is
clean. Only then proceed.

### Step 6 — Grade and select with a separate agent

Quality control is done by a **second, independent agent** so generation and
judging are separated.

1. Launch a grading sub-agent with the **`Agent` tool** (subagent_type
   `general-purpose`). Pass it the full candidate pool and the rubric in
   `references/grading-rubric.md`. Instruct it to:
   - Score each candidate on every rubric dimension (1–5).
   - Compute the weighted total.
   - **Reject** any candidate with a hard-fail (wrong/ambiguous answer, off-grade,
     unsafe/scary, biased, or any dimension scored 1).
   - Return strict JSON: every candidate with its per-dimension scores, total,
     `verdict` (`pass`/`reject`), and a one-line reason.
2. From the returned **passing** candidates, select the final **10** that best
   satisfy the subject balance, type balance, and difficulty curve from step 4.
   Prefer higher totals; break ties toward variety and the day's coverage plan.
3. If fewer than 10 candidates pass, go back to step 3 and generate more
   (this is the quality loop — never pad the set with rejected questions).

### Step 7 — Write the daily quiz file

Write `quizzes/YYYY-MM-DD.md` (Central-Time date) using
`references/output-template.md` as the format. It must contain:
- A short, warm intro line.
- The 10 numbered questions (with choices for MC), **no answers** in this section.
- A clearly separated **Answer Key** with the answer + 1-line explanation per
  question (for the parent).
- A footer line: run number, subject counts, and which concepts are *review* vs
  *new*.

### Step 8 — Update history (so tomorrow dedupes correctly)

Update `data/history.json`:
- Append each of the 10 questions to `questions[]` with `id`, `date`, `subject`,
  `standard`, `concept`, `type`, `fingerprint`, `stem`, `timesAsked` (increment if
  it was a review), and `lastAsked`.
- Update `concepts{}`: bump `timesCovered` and set `lastCovered` for each concept
  used today.
- Increment `totalQuizzes` and set `lastRunDate`.

### Step 9 — Archive (commit & push)

Commit `quizzes/YYYY-MM-DD.md` and the updated `data/history.json` to the working
branch and push. Use a clear message like
`quiz: add bedtime quiz for YYYY-MM-DD (run N)`. Do **not** open a pull request
unless asked.

### Step 10 — Notify

Construct the direct link to today's quiz file on GitHub:
`https://github.com/huanyu2014/node/blob/main/quizzes/YYYY-MM-DD.md`
(substitute the actual date).

Send a **push notification** that includes:
- Date, run number, and subject counts
- A fun one-liner
- The direct link to the quiz file (so the parent can tap to open it)

Search for a push-notification tool (e.g. `PushNotification`) with `ToolSearch`
and use it. If no push tool is available in this run, skip silently — the
committed file in `quizzes/` is the reliable archive and primary deliverable.

---

## Guardrails

- **All English.** No Chinese in the questions themselves.
- **Age 6.** Sentences short, vocabulary concrete, nothing scary, nothing that
  needs reading a long passage. A non-reader should be able to do it with a parent
  reading aloud.
- **One correct answer** for true/false and multiple choice. Open-ended questions
  must have a clear "good answer" noted in the key.
- **Encouraging tone.** This is a bedtime game, not an exam.
- Reference files live in `references/`. Read them as needed; do not inline their
  full content into every run.
