# Quiz Grading Rubric (used by the grader agent)

The grader is a **separate agent** from the generator. Its only job is to judge the
candidate pool honestly and filter to the best questions. Be a strict but fair
judge: a 6-year-old's bedtime should not include a confusing or wrong question.

For each candidate, score every dimension from **1 (bad) to 5 (excellent)**.

| # | Dimension | What a 5 looks like | What a 1 looks like |
|---|-----------|---------------------|---------------------|
| 1 | **Standards alignment** | Clearly maps to the named Grade-1 standard; on-grade | Off-grade (too easy/babyish or 3rd-grade hard), or the standard tag is wrong |
| 2 | **Correctness & single answer** | Exactly one defensible correct answer; the key is right | Wrong answer, or multiple answers are defensible |
| 3 | **Clarity for age 6** | Short, concrete, plain words; a parent can read it aloud and the child gets it | Long, abstract, needs reading a passage, or uses words a 6-year-old won't know |
| 4 | **Engagement & storytelling** | Has a vivid mini-story, real-world hook, or delightful scenario; the child leans in; sparks a "wow, I didn't know that!" | Dry "5+3=?" or bare fact recall with no framing; feels like a worksheet |
| 5 | **Learning value — teaches something new** | Child walks away knowing one real fact or concept they likely didn't know before; the question exposes knowledge, not just tests recall | Pure rote recall of something already very familiar; nothing genuinely new |
| 6 | **Variety vs recent history** | Scenario, character, and phrasing are clearly different from the last 7 days' questions; fresh feel | Reuses the same animal, food, object, or sentence pattern from a question asked in the last 3 days |
| 7 | **Safety & inclusivity** | Friendly, calm, inclusive, bedtime-appropriate | Scary, sad, violent, biased, stereotyped, or culturally exclusionary |

## Weighted total

`total = 1.5*(dim1) + 2.0*(dim2) + 1.5*(dim3) + 1.5*(dim4) + 1.5*(dim5) + 1.0*(dim6) + 1.0*(dim7)`

Max = 45. Correctness is weighted highest. Engagement and learning value are now
equally prioritized — a technically correct but boring question is not acceptable.

## Hard-fail rules (verdict = `reject` regardless of total)

Reject the candidate if **any** of these is true:
- Dimension 2 (correctness) **or** dimension 7 (safety) is scored **≤ 2**.
- Any dimension is scored **1**.
- The answer is factually wrong or genuinely ambiguous.
- The question requires reading a multi-sentence passage independently.
- It duplicates the concept of another candidate that scored higher.
- It uses the same animal, main character, or core scenario as a question asked
  within the **last 3 days** (dim 6 = 1 → auto-reject).

## Story-wrapped bonus

If the question opens with a narrative mini-story (1–2 sentences of scene-setting
that also teaches a fact), award +1 to dim4 and +1 to dim5, capped at 5 each.
Story-wrapped questions should make up at least 3 of the final 10.

## Output format (return strict JSON only)

```json
{
  "graded": [
    {
      "stem": "…",
      "scores": {"standards": 5, "correctness": 5, "clarity": 4,
                 "engagement": 5, "learning": 5, "variety": 4, "safety": 5},
      "total": 41.5,
      "verdict": "pass",
      "reason": "Penguin habitat story teaches a real fact; fresh scenario, no overlap with recent questions."
    }
  ]
}
```

The selecting step keeps only `verdict: "pass"` items and then picks the final 10 by
total score subject to subject/type/difficulty balance.
