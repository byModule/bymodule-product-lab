# A/B test plan template

You fill in this plan before launching an [A/B test](https://bymodule.com/en/glossary/ab-test), and that is the whole point: hypothesis, primary metric, duration and decision rule are set before you see a single result. It guards against the three usual failures: stopping the test as soon as it "wins", picking the convenient metric after the fact, and drawing conclusions from too small a sample. It ends with an analysis checklist and a decision box.

## The template

```markdown
# A/B test plan: [short test name]

| | |
|---|---|
| Owner | [First Last] |
| Analysis | [data person or PM] |
| Status | [Draft / Approved / Running / Done] |
| Plan approved on | [DD/MM/YYYY, before launch] |

## 1. Hypothesis
Because [observation: data, interview, ticket],
we believe that [change] for [segment]
will cause [expected effect on a behaviour],
which we will measure with [primary metric].

## 2. Variants
| Variant | Description | Screenshot or link |
|---|---|---|
| A (control) | [current experience] | [...] |
| B | [a single change from A, if possible] | [...] |

## 3. Metrics
- Primary metric (only one): [exact definition, numerator / denominator, time window]
- Secondary metrics: [to understand the effect, not to decide]
- Guardrails: [what must not get worse: e.g. refunds, support tickets, load time, unsubscribes]
  - Alert threshold: [e.g. tickets up more than x% → stop the test]

## 4. Unit and population
- Randomisation unit: [user / account / session / device] because [...]
- Eligible population: [who enters the test, at which point of their journey]
- Excluded: [employees, test accounts, sensitive segments]
- Split: [50 / 50]

## 5. Sample size (calculator inputs)
- Baseline of the primary metric: [x%, over the period [...] ]
- Minimum detectable effect: [e.g. +2 points absolute, or +5% relative]: the smallest lift worth shipping
- Significance level (alpha): [5%, two-sided]
- Power: [80%]
- Number of variants: [2]
- Required size per variant: [output of your calculator]
- Eligible traffic per week: [...]

## 6. Duration
- Planned duration: [number of full weeks] = required size ÷ traffic, rounded up to the week
- Minimum duration: [at least 1 full week, to cover day-of-week effects]
- No decision analysis before the end date. Technical checks are allowed while it runs.

## 7. Decision rules (written before launch)
| Result | Decision |
|---|---|
| Significant positive effect on the primary metric, guardrails stable | [Ship B] |
| Not significant | [Keep A; any real effect is smaller than the target minimum] |
| Significant negative effect | [Keep A, document] |
| Guardrail degraded past the threshold | [Stop, whatever the primary result] |

## 8. Analysis checklist
- [ ] A / B split matches the plan (no sample ratio mismatch)
- [ ] No incident or product change during the test
- [ ] Primary metric analysed exactly as defined in section 3
- [ ] Confidence interval of the effect reported, not only the p-value
- [ ] Segments analysed only if planned; others are leads, not conclusions
- [ ] Novelty: effect compared between first and last week

## 9. Result and decision
- Observed effect: [value, confidence interval]
- Decision: [...]
- What we learned: [...]
- Next test: [...]
```

## How to fill it in

- Get the plan approved, with a date, before launch. It is the only real protection against the urge to switch metric or rule once the first numbers show up.
- Set the minimum detectable effect from what would justify shipping, not from what you hope for. A small effect needs far more traffic: if the calculation says three months, rethink the test rather than the rule.
- Randomise on the entity that experiences the change. A pricing or billing change is tested at account level, otherwise two colleagues see two different prices.
- Run the test in full weeks, even if you hit the sample size on a Tuesday. Monday behaviour is not Saturday behaviour.
- Report the confidence interval with the effect. "+1.8 points, between +0.4 and +3.2" helps you decide; "significant" alone does not. The glossary explains [statistical significance](https://bymodule.com/en/glossary/statistical-significance).
- Archive the tests with no effect too: they stop the same idea from being retested six months later.

## Filled-in example

```markdown
# A/B test plan: order summary next to payment

Fictional product: Corner Basket, an online ordering platform for neighbourhood grocers.

## 1. Hypothesis
Because 31% of abandoned baskets drop out on the payment screen and several customers told support they "lost track of what they ordered",
we believe that showing the basket summary next to the payment form for mobile customers
will lead to more paid orders,
which we will measure with the payment rate of sessions reaching the payment screen.

## 3. Metrics
- Primary: sessions with confirmed payment ÷ sessions reaching the payment screen, same session.
- Guardrails: orders cancelled within the hour, payment screen load time.

## 5. Sample size
- Current value: 69%. Minimum effect: +2 points. Alpha 5%, power 80%.
- Required size: about 8,200 sessions per variant. Eligible traffic: 5,200 sessions per week.

## 6. Duration
4 full weeks.

## 7. Decision rules
Ship if the effect is positive and significant and cancellations do not rise by more than 0.5 points.
```

---

[Full page with FAQ](https://bymodule.com/en/templates/ab-test-plan-template) · [Go further with the course](https://bymodule.com/en/courses/ab-testing)
