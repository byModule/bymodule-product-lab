# Tracking plan template (events and properties)

A tracking plan is the shared list of events your product sends to your [product analytics](https://bymodule.com/en/glossary/product-analytics) tool: their name, their properties, the exact moment they fire and who owns them. This template starts from the questions to answer, sets a naming convention, then describes each event precisely enough for a developer to implement it without asking you and for QA to verify it. It also covers personal data rules.

## The template

```markdown
# Tracking plan: [product or scope]

| | |
|---|---|
| Plan owner | [First Last] |
| Analytics tool | [tool name, project or environment] |
| Version | [v1.0, DD/MM/YYYY] |

## 1. Questions to answer
| Product question | Metric | Events needed |
|---|---|---|
| [e.g. Where do new accounts drop out of setup?] | [step-by-step completion rate] | [account_created, setup_step_completed] |

## 2. Naming convention
- Events: [object_verb in past tense, snake_case, one language only: e.g. project_created, invoice_exported]
- Properties: [snake_case, unit in the name when needed: duration_seconds, amount_cents]
- Not allowed: [capitals, spaces, screen names in the event name, variable values in the name]

## 3. Common properties (sent with every event)
| Property | Type | Example | Description |
|---|---|---|---|
| user_id | string | [u_8f2a] | [internal ID, never the email] |
| account_id | string | [a_19c] | [account or organisation] |
| platform | enum | [web / ios / android] | [...] |
| app_version | string | [4.12.0] | [...] |

## 4. Events
| Event | Exact trigger | Properties (type, allowed values) | Side | Owner | Status |
|---|---|---|---|---|---|
| [object_verb] | [e.g. after the server returns 200, not on click] | [name (type): values] | [client / server] | [team or person] | [To do / In QA / Live] |
| [...] | [...] | [...] | [...] | [...] | [...] |

## 5. Identity
- Before login: [anonymous ID, retention period]
- At login: [how the anonymous ID is linked to user_id]
- Multi-user accounts: [property or group used]

## 6. Privacy
- Never in properties: [email, name, phone, user-typed text, health data]
- Consent: [events sent before consent or not, consent management tool]
- Retention: [period, deletion on request]

## 7. QA checklist
- [ ] Each event appears once per action in the debugging view
- [ ] Properties have the right type and no unexpected empty values
- [ ] Server-side and client-side events do not duplicate each other
- [ ] No personal data in properties
- [ ] The metrics in section 1 can be computed from staging data

## 8. Change log
| Date | Change | Reason | Dashboard impact |
|---|---|---|---|
| [...] | [...] | [...] | [...] |
```

## How to fill it in

- Start from the questions in section 1, not from a list of screens. An event that answers no question costs development time and clutters every analysis.
- Describe the trigger down to the moment: "on click" and "after server confirmation" give different numbers. For a payment or a sign-up, prefer the server-side event.
- Put variations in properties, not in the name: `export_started` with `format: pdf` rather than `pdf_export_started`. Otherwise each new format creates a new event and breaks your [funnels](https://bymodule.com/en/glossary/conversion-funnel).
- Give every property a type, and a list of allowed values when it is closed. That is what lets QA catch "PDF", "pdf" and "Pdf" before they split your numbers three ways.
- Have whoever handles personal data review section 6 before implementation, not after release.
- Keep the change log up to date: when a metric suddenly drops, it is the first place to look.

## Filled-in example

```markdown
# Tracking plan: onboarding

Fictional product: Boardly, project tracking software for creative agencies.

## 1. Questions to answer
| Product question | Metric | Events needed |
|---|---|---|
| How many new accounts create a first project on day one? | Day-0 activation rate | account_created, project_created |
| Is the suggested project template used? | Share of projects created from a template | project_created (source property) |

## 4. Events
| Event | Exact trigger | Properties | Side | Owner | Status |
|---|---|---|---|---|---|
| account_created | Account stored in the database, after email verification | method (enum: email, google, sso) | server | Access team | Live |
| project_created | Project creation API returns 201 | source (enum: blank, template, import), task_count (integer) | server | Projects team | In QA |
| invite_sent | Invite stored, once per invited person | invited_role (enum: admin, member, client) | server | Access team | To do |

## 6. Privacy
The invitee's email address is never sent: only their role is. No project names in properties, since they may contain the name of one of the agency's clients.
```

---

[Full page with FAQ](https://bymodule.com/en/templates/tracking-plan-template) · [Go further with the course](https://bymodule.com/en/courses/instrument-product-analytics)
