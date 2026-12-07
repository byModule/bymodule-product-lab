---
name: ai-eval-plan
description: "Turns an AI feature description into an evaluation plan: criteria, critical errors, test set, LLM-judge calibration, pass threshold. Use when planning evals or a launch threshold."
---

# AI evaluation plan

Produce an evaluation plan for an AI feature, using the structure of the AI evaluation rubric template. The plan must let two graders, or a calibrated LLM judge, score the same output the same way.

The full rubric template and its filling advice are in [reference.md](reference.md). Follow its seven sections.

## Steps

1. Restate the task under evaluation in two or three lines: what the feature produces, for whom, from which inputs. If a key fact is missing (who reads the output, what an error costs), ask for it or state your assumption.
2. List the critical errors: outcomes where one occurrence is enough to reject the output (made-up fact, data exposure, harmful advice, answering a request that should be refused). Make them specific to this feature.
3. Define three to five scored criteria. Score each separately on a three-level scale (1 = unacceptable, 2 = needs fixing before use, 3 = usable as is). For every level, write a short concrete example output for this feature, not an abstract description. Mark them as illustrative until real outputs replace them.
4. Propose the test set: target size, mix (for example 60% common cases, 25% edge cases, 15% requests to refuse), where cases come from (anonymized logs, handwritten, reported bugs) and three to five sample cases per category with expected elements and what would be an error.
5. Set the pass threshold: no critical error on the whole set, a minimum share of outputs scored 3 on the main criterion, a ceiling on scores of 1 per criterion, and no regression by category against the previous version. Say that the threshold must be agreed before running the version under test.
6. If an LLM judge is planned, add calibration notes: one judge per criterion, the anchors as instructions, a human-scored calibration sample, a target agreement rate, which criteria stay under human review and when to recalibrate.
7. End with a results table to fill in per version.

## Rules

- Criteria are scored separately. Never merge them into one overall grade.
- Keep the scale at three levels unless the user asks otherwise.
- Do not invent numbers presented as facts about the user's product. Thresholds and sizes are proposals, labelled as such.

## Output format

Use the headings of the rubric template: 1. Task under evaluation, 2. Critical errors, 3. Scored criteria (table with question and anchors for 1, 2, 3), 4. Pass threshold, 5. Test set (table: ID, category, input, expected elements, what would be an error, source, plus the target mix), 6. LLM-as-judge, 7. Results.

## Example

Input: "An assistant drafts replies to customer emails for a bike rental shop. Staff review each draft before sending."

Output excerpt:

```markdown
## 2. Critical errors
- Promises a refund or discount the shop has not approved
- Quotes a price or opening hour absent from the shop's data

## 3. Scored criteria
| Criterion | Question for the grader | 1 | 2 | 3 |
|---|---|---|---|---|
| Faithfulness | Does the reply answer every point in the email, using only the shop's data? | Answers about prices when the customer asked about helmets | Answers the helmet question, ignores the date change | Answers both, nothing invented |
```

Based on the AI evaluation rubric template from Module — https://bymodule.com/en/templates/ai-evaluation-rubric-template
