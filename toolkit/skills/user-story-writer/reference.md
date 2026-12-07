# User story template with acceptance criteria

Contents: [The template](#the-template) · [How to fill it in](#how-to-fill-it-in) · [Filled-in example](#filled-in-example)

A [user story](https://bymodule.com/en/glossary/user-story) states who needs what and why; its [acceptance criteria](https://bymodule.com/en/glossary/acceptance-criteria) state what must be true before it counts as shipped. This template puts both together, along with business rules, edge cases and a definition of done. It is written to be discussed in refinement, then handed as is to a developer or a coding agent who was not in the room.

## The template

```markdown
# [ID-123] [Short title: verb + object, e.g. Export invoices as PDF]

## Story
**As a** [specific role, not "user": e.g. owner of a shop with 2 to 10 staff]
**I want to** [action, with no technical solution]
**so that** [observable benefit for that person]

## Context
- Why now: [evidence: quote, support ticket, number]
- Links: [PRD, mockup, discussion]
- Out of scope: [what this story does not do, and which story covers it if any]

## Business rules
- R1: [checkable rule, e.g. only paid invoices can be exported]
- R2: [numeric limit, e.g. 200 invoices max per export]
- R3: [permissions: who can do it, who cannot]

## Acceptance criteria
### AC1: [happy path]
- **Given** [precise starting state: data, role, screen]
- **When** [a single user action]
- **Then** [observable result: what is displayed, stored or sent]

### AC2: [variant or rule R1]
- **Given** [...]
- **When** [...]
- **Then** [...]

### AC3: [error: missing data, insufficient rights, service unavailable]
- **Given** [...]
- **When** [...]
- **Then** [message shown, word for word if possible, and system state unchanged]

## Edge cases
| Situation | Expected behaviour |
|---|---|
| [empty list] | [...] |
| [maximum volume reached or exceeded] | [...] |
| [double click, repeated action] | [...] |
| [connection lost mid-action] | [...] |
| [special characters, other language, time zone] | [...] |

## Data and tracking
- Analytics event: [event_name, properties]
- Data created or changed: [table or object, field]

## Definition of done
- [ ] Every acceptance criterion passes, with an automated test for each where possible
- [ ] Edge cases checked
- [ ] Copy reviewed (labels, error messages)
- [ ] Analytics event visible in staging
- [ ] Code reviewed, deployed to staging
- [ ] [Team-specific item: accessibility, docs, feature flag]

## Open questions
- [Question] → [who decides, by when]
```

## How to fill it in

- Put a single action in each "When". If a criterion holds two, it tests two behaviours: split it into two criteria.
- Write each "Then" as something anyone can observe without asking you: text on screen, a stored value, an email received. "It works correctly" cannot be checked.
- Start with the happy path, then ask of every business rule what happens when it is broken. Error cases are the criteria coding agents most often make up on your behalf.
- Keep the story small enough to ship in a few days. Past six or seven criteria, you usually have two stories.
- When the story goes to a coding agent, add the files involved and the test commands: otherwise it will hunt for them, not always in the right place. The guide [writing a spec for an AI agent](https://bymodule.com/en/guides/ai-agent-spec) covers that extra layer.
- Keep acceptance criteria, which belong to one story, apart from the [definition of done](https://bymodule.com/en/glossary/definition-of-done), which applies to every story the team ships. Do not copy the latter into the former.

## Filled-in example

```markdown
# [INV-212] Export invoices as PDF

Fictional product: Counter, point-of-sale software for small retailers.

## Story
**As a** shop owner preparing my quarterly VAT return
**I want to** download the invoices for a period as one file
**so that** I can send them to my accountant without opening them one by one

## Business rules
- R1: only invoices with status "paid" or "credit note" are exported.
- R2: 200 invoices max per export.
- R3: Owner and Accountant roles can export; the Cashier role does not see the button.

## Acceptance criteria
### AC1: export a period
- **Given** an owner with 48 paid invoices in March
- **When** they pick "March" and click "Export as PDF"
- **Then** they download "invoices-march.pdf", 48 pages sorted by date, oldest first

### AC2: limit exceeded
- **Given** 260 paid invoices in the selected period
- **When** they click "Export as PDF"
- **Then** the message "260 invoices selected, 200 max per export. Shorten the period." appears and no file is generated

## Edge cases
| Situation | Expected behaviour |
|---|---|
| No invoices in the period | Button disabled, text "No paid invoices in this period" |
| Double click on the button | Only one file generated |
```

---

[Full page with FAQ](https://bymodule.com/en/templates/user-stories-acceptance-criteria-template) · [Go further with the course](https://bymodule.com/en/courses/specs-devs-agents)
