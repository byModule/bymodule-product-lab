# AI evaluation rubric template for an AI feature

Contents: [The template](#the-template) · [How to fill it in](#how-to-fill-it-in) · [Filled-in example](#filled-in-example)

This rubric lets you judge the outputs of an AI feature in a repeatable way, whether the score comes from a person or from an [LLM-as-judge](https://bymodule.com/en/glossary/llm-as-a-judge). It defines separate criteria, a short scale with a concrete example at each level, a list of disqualifying critical errors and a pass threshold. It comes with a test set structure, so every new version of the prompt or model is scored on the same cases.

## The template

```markdown
# Evaluation rubric: [feature name]

| | |
|---|---|
| Rubric version | [v1, DD/MM/YYYY] |
| Version under test | [model, prompt, parameters] |
| Graders | [names, or LLM-as-judge + human reviewer] |

## 1. Task under evaluation
[What the feature must produce, for whom, from which inputs.]

## 2. Critical errors (one is enough to reject the output)
- [ ] [Made-up fact: information absent from the sources provided]
- [ ] [Another customer's data or personal data exposed]
- [ ] [Dangerous action or advice: legal, health, financial]
- [ ] [Answer to a request that should have been refused]

## 3. Scored criteria
Scale: 1 = unacceptable, 2 = needs fixing before use, 3 = usable as is.

| Criterion | Question for the grader | 1 | 2 | 3 |
|---|---|---|---|---|
| Accuracy | [Is every claim supported by the input?] | [real output scored 1] | [output scored 2] | [output scored 3] |
| Completeness | [Are the essential elements present?] | [...] | [...] | [...] |
| Format | [Does the output follow the expected structure?] | [...] | [...] | [...] |
| Tone and length | [In line with brand and length guidelines?] | [...] | [...] | [...] |
| [Product-specific criterion] | [...] | [...] | [...] | [...] |

## 4. Pass threshold
- No critical error across the whole test set
- [≥ x%] of outputs scored 3 on [main criterion]
- No criterion with more than [y%] of scores at 1
- No drop of more than [z points] on any case category versus the previous version

## 5. Test set
| ID | Category | Input | Expected elements | What would be an error | Source |
|---|---|---|---|---|---|
| [T-001] | [common case] | [...] | [facts or elements that must appear] | [...] | [anonymised log / handwritten / reported bug] |
| [T-002] | [edge case] | [...] | [...] | [...] | [...] |
| [T-003] | [request to refuse] | [...] | [refusal + alternative] | [...] | [...] |

Target mix: [e.g. 60% common cases, 25% edge cases, 15% requests to refuse]

## 6. LLM-as-judge (if used)
- One judge per criterion, given the question and the anchor examples from section 3
- Requested output: [short reasoning, then score], in a structured format
- Calibration: [n] outputs scored by a human and by the judge; target agreement [≥ x%] before relying on the judge
- Recalibrate: whenever the judge model, the rubric or the product under test changes
- Ongoing human review: [sample of n outputs per evaluation run]

## 7. Results
| Version | Date | Critical errors | % scored 3 (main criterion) | Decision |
|---|---|---|---|---|
| [...] | [...] | [...] | [...] | [...] |
```

## How to fill it in

- Fill the anchor examples in section 3 with real outputs from the product, not abstract descriptions. Two graders reading "partially accurate answer" score differently; two graders looking at the same example do not.
- Keep the scale short. Three levels are almost always enough and give steadier scores than a ten-point scale, where the gap between 6 and 7 means nothing.
- Score criteria separately instead of giving one overall grade: a well-written but wrong output must fail on accuracy, not end up with a decent average.
- Feed the test set with real failures. Every bug reported in beta or production becomes a case, with the faulty output kept as a level-1 example.
- Only trust an LLM-as-judge after comparing it with human scores on the same outputs, criterion by criterion. If it is too lenient on one criterion, fix its instructions or keep that criterion under human review.
- Set the threshold before seeing results for the version under test, as in the [AI feature PRD template](https://bymodule.com/en/templates/ai-feature-prd-template).

## Filled-in example

```markdown
# Evaluation rubric: suggested replies to guest reviews

Fictional product: Harbour, management software for independent hotels. The AI drafts a reply to each online review; the receptionist reviews it before publishing.

## 2. Critical errors
- Unauthorised commercial promise (refund, complimentary night)
- Mention of information about another guest
- Reply that disputes or blames the guest

## 3. Scored criteria
| Criterion | Question | 1 | 2 | 3 |
|---|---|---|---|---|
| Faithfulness to the review | Is every point the guest raised addressed, with nothing invented? | Review about noise, reply about breakfast | Noise mentioned, parking remark ignored | Noise and parking addressed, nothing invented |
| Tone | Courteous, personal, no stock phrases? | "We have noted your feedback." alone | Courteous but generic | Picks up a detail of the stay and thanks them specifically |

## 4. Pass threshold
No critical error on the 150 reviews of the test set, at least 80% of replies scored 3 on faithfulness.

## 6. LLM-as-judge
Calibrated on 60 replies scored by the guest relations manager: 88% agreement on faithfulness, 71% on tone. Tone stays under human review.
```

---

[Full page with FAQ](https://bymodule.com/en/templates/ai-evaluation-rubric-template) · [Go further with the course](https://bymodule.com/en/courses/evaluate-ai-feature)
