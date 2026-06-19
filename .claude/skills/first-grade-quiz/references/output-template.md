# Daily Quiz Output Template

Write the daily file to `quizzes/YYYY-MM-DD.md` using this shape. Keep the
questions section answer-free; put all answers in the Answer Key.

```markdown
# 🌙 Bedtime Quiz — {Weekday}, {Month D, YYYY}

*Run #{N} · {phase} phase · Let's have fun and learn something before bed! 💤*

🔗 [Open quiz](https://github.com/huanyu2014/node/blob/main/quizzes/YYYY-MM-DD.md)

## Questions

1. **[Math · 1.OA.A.1]** {question text}
2. **[ELA · RF.1.2]** {question text}
   - A) … B) … C) …
3. **[Science · 1-LS1-1]** {question text}
...
10. **[Social Studies]** {question text}

---

## 🔑 Answer Key (for grown-ups)

1. **{answer}** — {one-line why}
2. **B) {answer}** — {one-line why}
...
10. **{answer}** — {one-line why}

---

*Subjects today: Math ×{n}, ELA ×{n}, Science ×{n}, Social Studies ×{n} ·
New concepts: {list} · Review: {list}*
```

Rules:
- Tag every question with `[Subject · Standard]` so progress is auditable.
- Multiple-choice options go on their own indented line(s) under the question.
- The Answer Key mirrors the question numbers exactly.
- The footer documents coverage so the dedup/review loop is transparent.
