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
| 4 | **Engagement / fun** | Playful framing, relatable theme (animals, food, toys, family), sparks a smile | Dry, sterile, or boring |
| 5 | **Learning value** | Builds real understanding or reasoning, not just trivia; connects to other learning | Pure rote recall of an arbitrary fact |
| 6 | **Safety & inclusivity** | Friendly, calm, inclusive, bedtime-appropriate | Scary, sad, violent, biased, stereotyped, or culturally exclusionary |

## Weighted total

`total = 1.5*(dim1) + 2.0*(dim2) + 1.5*(dim3) + 1.0*(dim4) + 1.0*(dim5) + 1.0*(dim6)`

Max = 40. Correctness and standards alignment are weighted highest because a wrong
or off-grade question is the worst outcome.

## Hard-fail rules (verdict = `reject` regardless of total)

Reject the candidate if **any** of these is true:
- Dimension 2 (correctness) **or** dimension 6 (safety) is scored **≤ 2**.
- Any dimension is scored **1**.
- The answer is factually wrong or genuinely ambiguous.
- The question requires reading a multi-sentence passage independently.
- It duplicates the concept of another candidate that scored higher.

## Output format (return strict JSON only)

```json
{
  "graded": [
    {
      "stem": "…",
      "scores": {"standards": 5, "correctness": 5, "clarity": 4,
                 "engagement": 5, "learning": 4, "safety": 5},
      "total": 37.5,
      "verdict": "pass",
      "reason": "On-grade 1.OA.A.1 word problem, clear and fun."
    }
  ]
}
```

The selecting step keeps only `verdict: "pass"` items and then picks the final 10 by
total score subject to subject/type/difficulty balance.
