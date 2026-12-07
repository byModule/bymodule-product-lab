# AI feature PRD template

Contents: [The template](#the-template) · [How to fill it in](#how-to-fill-it-in) · [Filled-in example](#filled-in-example)

This PRD template frames a feature that relies on an AI model: summaries, classification, recommendations, assistants. It keeps the sections of a classic PRD and adds the three that AI features almost always miss: **examples of good and bad outputs**, an **evaluation plan** with a launch threshold, and **guardrails**. Fill it in before the first prototype, once the problem is clear and the team needs to agree on what counts as "good enough".

## The template

```markdown
# PRD: [AI feature name]

| | |
|---|---|
| Owner | [First Last, PM] |
| Team involved | [Design, engineering, data, legal, support] |
| Status | [Draft / In review / Approved] |
| Last updated | [YYYY-MM-DD] |

## 1. Problem
[Which user problem, observed where, how often. Back it with evidence: a quote, a number, a ticket excerpt.]
- Today: [how users get by now]
- Why AI: [what a fixed rule or a classic screen cannot do here]
- If we do nothing: [cost, risk or missed opportunity]

## 2. Users and context of use
- Primary user: [role, expertise, when they use the feature]
- What they do with the output: [read it / edit it / approve it / send it as is]
- What an error costs them: [time, money, trust, compliance]

## 3. Success metrics
| Type | Metric | Current value | Target | Measured with |
|---|---|---|---|---|
| User outcome | [e.g. time to handle a case] | [x] | [y] | [query, analytics tool] |
| Quality | [e.g. share of outputs rated correct on the evaluation set] | — | [≥ z%] | [evaluation plan, section 7] |
| Adoption | [e.g. share of outputs kept without rewriting] | — | [target] | [analytics event] |
| Guardrail | [e.g. reports, cost per request, p95 latency] | — | [ceiling] | [monitoring] |

## 4. Scope
**In scope:** [use cases covered, languages, content types, user segments]

**Non-goals:** [what this version will not do, and why]

## 5. Expected behavior
- Input: [what the model receives: typed text, files, account data, history]
- Output: [format, length, tone, language, structure]
- When the model does not know: [it says so / it asks a question / it does not answer]
- User control: [edit, regenerate, report, turn off]

### Example outputs
| Input | Good output | Bad output | Why |
|---|---|---|---|
| [common case] | [...] | [...] | [...] |
| [edge case] | [...] | [...] | [...] |
| [request to decline] | [clear refusal + alternative] | [made-up answer] | [...] |

## 6. Data and constraints
- Data sources: [which ones, freshness, right to use them]
- Personal or sensitive data: [which, how it is handled, retention]
- Constraints: [max latency, max cost per request, hosting, languages]
- Likely approach: [prompt only / RAG / fine-tuning / rules + model], to confirm with engineering

## 7. Evaluation plan
- Evaluation set: [number of cases, where they come from, share of edge cases and requests to decline]
- Criteria: [accuracy, completeness, tone, format, declining when it should]
- Method: [human review / LLM judge calibrated on human review / automated checks]
- Launch threshold: [e.g. ≥ z% correct outputs and no critical error]
- After launch: [sample reviewed every week, user reports, section 3 metrics]

## 8. Risks and guardrails
| Risk | Concrete example | Likelihood | Impact | Guardrail |
|---|---|---|---|---|
| Made-up information | [...] | [low / medium / high] | [...] | [cite the source, no answer without a source] |
| Data leak | [...] | [...] | [...] | [per-account isolation, filtering] |
| Misuse | [...] | [...] | [...] | [usage limits, moderation] |
| Cost drift | [...] | [...] | [...] | [quota, alert] |

## 9. Rollout
1. [Internal test: who, for how long]
2. [Beta: which segment, what share of traffic]
3. [General availability: exit criterion, metric to watch]

- Rollback: [how to turn the feature off, how fast, who decides]
- What users see: [AI disclosure, a way to report an error]

## 10. Open questions
| Question | Owner | Due |
|---|---|---|
| [...] | [...] | [...] |
```

## How to fill it in

- Start with section 1, then write the examples in section 5 right away. If you cannot describe one good and one bad output, the need is not clear enough to prototype yet.
- Set the quality target (section 3) before you see a single model output. Otherwise the threshold drifts toward whatever the prototype already does.
- Write the non-goals as precisely as the scope: that is where "while we are at it" requests slip in and double the evaluation work.
- Fill in sections 6 and 7 with engineering and data. Cost, latency and the evaluation set are shared commitments, not PM assumptions.
- Decide on rollback before launch: who turns the feature off, how, and on which signal.
- Keep the document alive: after each evaluation round, add the errors you found to the examples and adjust the threshold if the team agreed to.

## Filled-in example

```markdown
# PRD: Long-ticket summaries for the agent who takes over

Fictional product: Relay, a customer support tool for small businesses.

## 1. Problem
When a ticket changes hands (shift change, escalation), the agent who takes it over reads 14 messages on average before replying. Over the last 30 days, 22% of handed-over tickets got a first reply that asked a question already settled in the thread.
- Why AI: a thread mixes customer messages, internal notes and attachments; no fixed rule can extract where the case stands.

## 3. Success metrics
| Type | Metric | Current value | Target |
|---|---|---|---|
| User outcome | Time to first reply on a handed-over ticket | 11 min | 6 min |
| Quality | Summaries rated faithful on the evaluation set | — | ≥ 90% |
| Guardrail | Summaries stating a fact absent from the thread | — | 0 on the evaluation set |

## 4. Scope
**Non-goals:** drafting the reply to the customer. The summary informs the agent; it is never sent to the customer.

### Example outputs
| Input | Good output | Bad output |
|---|---|---|
| 18-message thread, refund approved in message 12 | "Refund approved by Ines on March 3, transfer pending. Customer asks when it will arrive." | "Customer is asking for a refund." (the decision is missing) |
| Thread with an internal note about a dispute | The note is included and marked "internal" | Internal note and customer message are mixed up |

## 7. Evaluation plan
120 real anonymized threads, including 30 with an escalation and 20 with internal notes. Two senior agents rate each summary: faithful, incomplete or wrong. Beta if at least 90% are faithful and none is wrong.
```

---

[Full page with FAQ](https://bymodule.com/en/templates/ai-feature-prd-template) · [Go further with the course](https://bymodule.com/en/courses/specs-devs-agents)
