---
name: user-story-writer
description: "Turns a feature brief into user stories with Given/When/Then acceptance criteria, edge cases and a definition of done. Use when asked for user stories or dev-ready tickets."
---

# User story writer

Turn a feature brief into one or more user stories that follow the user story template with acceptance criteria. Each story must be testable by someone who was not in the room.

The full template and its filling advice are in [reference.md](reference.md). Use its sections in that order.

## Steps

1. Read the brief. Identify the user role (specific, never just "user"), the action and the observable benefit.
2. Split the brief into stories small enough to ship in a few days. Past six or seven acceptance criteria, split again. Say how you split and why.
3. For each story, write:
   - **Story**: As a [specific role], I want to [action, no technical solution], so that [observable benefit].
   - **Context**: why now (evidence from the brief, if any), links, out of scope.
   - **Business rules**: numbered, checkable (limits, permissions, states).
   - **Acceptance criteria**: start with the happy path, then one criterion per business rule that can be broken, then errors. Each criterion has one Given (precise starting state), one When (a single user action) and one Then (an observable result: text on screen, stored value, message sent).
   - **Edge cases**: a table of situations and expected behavior (empty list, limits reached, repeated action, connection lost, special characters or time zones when relevant).
   - **Data and tracking**: analytics event and data changed, when the brief implies them.
   - **Definition of done**: the team checklist, kept separate from the acceptance criteria.
   - **Open questions**: what the brief does not settle, with who should decide.
4. When the story is meant for a coding agent, add a short "For implementation" section listing the files or modules involved and the test command, if the user provides them. Never invent file paths.
5. Do not fill gaps silently. If the brief does not say what happens in an error case, write the most reasonable behavior and add it to Open questions.

## Rules

- One action per When. Two actions mean two criteria.
- Every Then must be observable without asking the author. "Works correctly" is not acceptable.
- Write error messages word for word when the brief gives them; otherwise mark them as proposed copy.

## Output format

One Markdown block per story, using the template headings: title `[ID] Verb + object`, Story, Context, Business rules, Acceptance criteria (AC1, AC2…), Edge cases, Data and tracking, Definition of done, Open questions.

## Example

Brief: "Shop owners should be able to export their paid invoices as a PDF."

Output excerpt:

```markdown
### AC2: unpaid invoices are excluded (R1)
- **Given** an owner whose selection holds 3 paid and 2 unpaid invoices
- **When** they click "Export PDF"
- **Then** the PDF contains the 3 paid invoices and the message "2 unpaid invoices were not exported" is shown
```

Based on the user story template with acceptance criteria from Module — https://bymodule.com/en/templates/user-stories-acceptance-criteria-template
