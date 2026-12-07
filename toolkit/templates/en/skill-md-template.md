# SKILL.md template for a product work skill

A Claude Skill is a folder built around a `SKILL.md` file: YAML front matter holding two fields, `name` and `description`, followed by Markdown instructions Claude reads only once a request fits that description. This template is designed for a PM task you repeat every week (spec review, interview synthesis, meeting notes): it forces a defined deliverable, explicit inputs, checkable steps and a fixed output format. Copy it, replace the brackets, then test when it triggers.

## The template

```markdown
---
# name: lowercase letters, numbers and hyphens, 64 characters max.
# Must not contain "anthropic" or "claude". Give the folder the same name.
name: your-skill-name
# description: the skill's action + the situations that should trigger it, third person.
# 1,024 characters max, no XML tags. Reuse the words of your requests.
description: "[What the skill does, in one sentence]. Use when [situations and keywords of your requests, e.g. review a spec, PRD, acceptance criteria]."
---

# [Readable skill title]

## Goal
[The deliverable, for which reader, and how you can tell it is good.]

## Expected inputs
- Required: [e.g. the spec text, pasted or attached]
- Optional: [e.g. product context, target audience, delivery date]
- If a required input is missing: ask one question that requests it, then wait for the answer.

## Steps
1. [First action, phrased so it can be checked: e.g. list every requirement in the spec]
2. [Second action: e.g. check each requirement against references/checklist.md]
3. [Third action: e.g. rank the gaps by severity]
4. Before answering: check that every point in the output quotes a passage from the input.

## Rules
- [What Claude would not do unless told: e.g. never invent a number or a decision]
- [What is outside the skill's job: e.g. comment on the spec, do not rewrite it]
- [Language, tone and maximum length of the output]

## Output format
Always use exactly this structure:

~~~markdown
## Verdict
[Ready / Needs work / Rewrite]: [one-sentence reason]

## Issues to fix
| Severity | Passage | Problem | Question to ask |
|---|---|---|---|
| [Blocker / Major / Minor] | [quote] | [...] | [...] |

## What is solid
- [strength, with a quote]
~~~

## Examples
**Input:** [excerpt of a real request and its content]
**Expected output:** [excerpt of the ideal answer, in the format above]

**Input:** [edge case: e.g. a request without the document to review]
**Expected output:** [e.g. one question asking for the document, no made-up analysis]

## Reference files
- references/checklist.md: [what it holds, and at which step to read it]
- references/examples.md: [what it holds, and at which step to read it]
```

## How to fill it in

- Pick a task you repeat at least every week and whose output quality you can assess. Do it once with Claude without a skill and note every correction you make: those are your future rules.
- Write the `description` last, using the exact words of your requests. Until the skill is loaded, Claude knows just two of its fields: the name and the description.
- Keep only the rules Claude would not follow on its own. An obvious instruction takes up context without changing the result.
- Add at least one edge-case example (incomplete request, missing document): it shows Claude what to do when it should not answer directly.
- Aim for fewer than 500 lines in the body of `SKILL.md`. Move long checklists to `references/`, linked directly from `SKILL.md`, one level deep.
- Test both ways: requests worded in several ways that must activate it, and related requests that must leave it idle.

## Filled-in example

```markdown
---
name: spec-review
description: Reviews a product spec and lists what is missing before development, ranked by severity. Use when someone shares a spec, a PRD or user stories to review, or asks whether a spec is ready for the team.
---

# Spec review before development

## Goal
A list of gaps a PM can fix in under an hour, so that a developer or a coding agent has no product decision left to guess.

## Rules
- Every point quotes the passage of the spec it is about.
- Never suggest a technical solution: ask the PM instead.
- 10 points at most, blockers first.

## Examples
**Input:** "Review this spec: users can export their invoices as PDF."
**Expected output:**
## Verdict
Needs work: the export scope is not defined.

## Issues to fix
| Severity | Passage | Problem | Question to ask |
|---|---|---|---|
| Blocker | "export their invoices" | All invoices or a selection? | Which period, and what maximum volume? |
| Major | "as PDF" | One file per invoice or a single document? | What does the user get above 50 invoices? |
```

---

[Full page with FAQ](https://bymodule.com/en/templates/skill-md-template) · [Go further with the course](https://bymodule.com/en/courses/master-claude-skills)
