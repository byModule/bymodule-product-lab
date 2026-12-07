---
name: ai-prd-review
description: "Reviews a PRD for an AI feature and returns blocking gaps, points to improve and what is fine. Use when asked to review, critique or check the readiness of an AI feature PRD or spec."
---

# AI feature PRD review

Review a PRD for an AI feature against the ten sections of the AI feature PRD template. Point out what is missing or weak and say why it matters. Never rewrite the whole PRD.

The full template and its filling advice are in [reference.md](reference.md). Read it when you need the exact expected content of a section.

## Steps

1. Read the whole PRD once. Note the feature, the user and what the model produces.
2. Check each item of the checklist below. For each one, find the passage that covers it, or note that none does.
3. Classify every finding:
   - **Blocking**: the team cannot build or evaluate the feature responsibly until it is fixed.
   - **To improve**: present but vague, untestable or inconsistent with another section.
   - **OK**: covered well enough to proceed.
4. For each blocking or to-improve finding, quote or point to the passage, explain the risk in one sentence and suggest the smallest change that fixes it. A suggested change can be one rewritten line or table row, never a full section.
5. End with the three questions the PM should answer first.

## Checklist

| Item | Blocking when |
|---|---|
| Problem with evidence (quote, number, ticket) | No evidence, or the problem is stated as a solution ("we need a chatbot") |
| Why AI rather than a rule or a classic screen | Missing entirely |
| User and what they do with the output, cost of an error | The cost of an error is not stated |
| Success metrics: user outcome, quality, adoption, guardrail | No quality metric, or no target |
| Quality target set before seeing model outputs | The target is "to be defined after the prototype" or matches what the prototype already does |
| Scope and non-goals | No non-goals |
| Expected behavior, including when the model does not know | Behavior on unknown or out-of-scope requests is missing |
| Examples of good and bad outputs, with an edge case and a request to decline | No examples |
| Data sources, rights to use them, personal data, latency and cost limits | Personal or sensitive data is used with no handling stated |
| Evaluation plan: set size and composition, criteria, method, launch threshold | No pass threshold, or no evaluation set |
| Risks and guardrails per risk | Made-up information or data leak risk with no guardrail |
| Rollout stages and rollback (how, how fast, who decides) | No rollback |
| Open questions with owners | Never blocking on its own |

Severity depends on the feature: an internal summarization tool and an assistant that answers customers do not carry the same risk. State your assumption about the context when it changes a severity.

## Output format

```markdown
## Review: [feature name]

Summary: [two sentences: overall readiness and the main risk]

### Blocking gaps
1. **[Section]**: [what is missing]. Why it matters: [one sentence]. Suggested fix: [smallest change].

### To improve
1. **[Section]**: [what is weak]. Suggested fix: [smallest change].

### OK
- [Section]: [one line on what is covered]

### Answer first
1. [Question]
2. [Question]
3. [Question]
```

## Example

Input excerpt: "Quality: we will measure accuracy once the prototype is ready. Rollout: release to all users in March."

Output excerpt:

```markdown
### Blocking gaps
1. **Success metrics**: the quality target is deferred until the prototype exists. Why it matters: the threshold will drift toward whatever the prototype already does. Suggested fix: "≥ 90% of outputs rated faithful on the evaluation set, set before the first run."
2. **Rollout**: no rollback. Why it matters: if the model misbehaves after release, nobody knows who turns it off or how. Suggested fix: add "Rollback: feature flag off within 15 minutes, decided by the PM or the on-call engineer."
```

Based on the AI feature PRD template from Module — https://bymodule.com/en/templates/ai-feature-prd-template
