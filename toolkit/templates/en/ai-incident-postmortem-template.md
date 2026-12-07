# AI incident postmortem template

This template is for analysing an incident on an AI feature: wrong or inappropriate answers, runaway costs, latency, data exposure, an agent acting outside its scope. It follows the blameless postmortem principle, focused on the system rather than on people, and adds what is specific to AI incidents: a cause that can sit in the model, the data, the prompt or the infrastructure, and failures that often go unnoticed for lack of [guardrails](https://bymodule.com/en/glossary/ai-guardrails) and alerting.

## The template

```markdown
# Postmortem: [factual title, e.g. replies in English to French-speaking customers]

| | |
|---|---|
| Incident date | [DD/MM/YYYY, start time → end time] |
| Severity | [S1 / S2 / S3, per your scale] |
| Author | [First Last] |
| Reviewed by | [teams involved] |
| Status | [Draft / Reviewed / Actions closed] |

## 1. Summary
[3 to 5 sentences: what happened, who was affected, for how long, how it was resolved.]

## 2. Impact
- Users affected: [number or share, segments]
- Outputs affected: [number of answers, actions or documents produced during the incident]
- Consequences: [errors passed on to customers, actions wrongly executed, extra cost, data exposed]
- What was done for those affected: [correction, message, goodwill gesture]

## 3. Timeline
| Time | Event | Source |
|---|---|---|
| [hh:mm] | [change deployed: prompt, model, data, code] | [deploy, change log] |
| [hh:mm] | [first sign: alert, ticket, internal message] | [...] |
| [hh:mm] | [incident acknowledged, owner assigned] | [...] |
| [hh:mm] | [mitigation: feature disabled, rollback] | [...] |
| [hh:mm] | [recovery confirmed] | [...] |

## 4. Detection
- How the incident was spotted: [automatic alert / continuous evals / customer report / by chance]
- Time from start to detection: [...]
- What would have caught it sooner: [...]

## 5. Causes
| Layer | Question | Finding |
|---|---|---|
| Model | [Version, provider or parameter change?] | [...] |
| Prompt | [Change to instructions, examples, output format?] | [...] |
| Data | [Context source changed, stale, badly indexed, malicious content?] | [...] |
| Infrastructure | [Timeout, rate limit, cache, service outage?] | [...] |
| Product | [Unexpected use case, missing guardrail, human approval bypassed?] | [...] |
| Evaluation | [Did the test set cover this case? Why did it miss it?] | [...] |

Main cause: [one sentence]
Contributing factors: [...]

## 6. What went well
- [e.g. the kill switch disabled the feature in 4 minutes]

## 7. Actions
| Action | Type | Owner | Due | Tracking |
|---|---|---|---|---|
| [add the incident cases to the eval set] | Prevention | [...] | [...] | [ticket] |
| [alert on reply language] | Detection | [...] | [...] | [...] |
| [one-click prompt rollback] | Mitigation | [...] | [...] | [...] |

## 8. Lessons
- [What the team will do differently, beyond the actions above]
```

## How to fill it in

- Build the timeline from logs and timestamped messages, not from memory. The gaps between "what we thought" and "what happened" are often the most useful part.
- Describe decisions without naming a culprit: "the prompt was deployed without running the eval set" rather than "X deployed without testing". The question is why the system allowed it.
- Go through every row of section 5, even when the cause looks obvious. AI incidents often combine two layers, for instance a data change and an eval set that did not cover that case.
- Measure impact in affected outputs, not just minutes of downtime: an AI feature can stay up while producing [hallucinated answers](https://bymodule.com/en/glossary/llm-hallucination).
- Give each action an owner, a due date and a ticket. Include at least one detection action: most AI incidents are caught too late.
- Always add the incident cases to the eval set, so the same failure breaks the next version before it reaches production.

## Filled-in example

```markdown
# Postmortem: the booking assistant offered slots already taken

Fictional product: ClinicDesk, appointment software for physiotherapists. An assistant answers patients by chat and offers time slots.

## 1. Summary
For 5 hours 20 minutes, the assistant offered already booked slots in 18 clinics. 64 patients turned up for a non-existent appointment or received a cancellation. The feature was disabled, then restored once the cache was fixed.

## 3. Timeline
| Time | Event |
|---|---|
| 08:10 | Cache released on the calendar-reading tool |
| 10:42 | First ticket from a clinic: "two patients in the same slot" |
| 13:05 | Third ticket, incident declared |
| 13:30 | Assistant disabled for all clinics |

## 5. Causes
| Layer | Finding |
|---|---|
| Infrastructure | The cache kept calendars for 6 hours instead of 60 seconds |
| Product | The assistant confirmed slots without rechecking availability at booking time |
| Evaluation | Test scenarios used a frozen calendar that never changed during the test |

## 7. Actions
| Action | Type | Owner | Due |
|---|---|---|---|
| Availability check right before every confirmation | Prevention | Calendar team | 2 weeks |
| Alert above 2 booking conflicts per hour | Detection | Platform team | 1 week |
```

---

[Full page with FAQ](https://bymodule.com/en/templates/ai-incident-postmortem-template) · [Go further with the course](https://bymodule.com/en/courses/production-monitoring-ia)
