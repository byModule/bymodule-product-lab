# Prompt template and 10 ready-made prompts for product managers

This template holds a six-block [prompt](https://bymodule.com/en/glossary/prompt) structure, then ten ready-made prompts for the tasks a product manager repeats every week: interview synthesis, PRD review, acceptance criteria, release notes, a data question turned into SQL. Each prompt states the context to provide, the output format and how the model should handle missing information. Replace the brackets, paste your documents, then check the output before reusing it.

## The template

```markdown
# Reusable prompt structure

1. Role and context: You are helping [role] at [company, product in one sentence, users].
2. Task: [action verb + precise deliverable].
3. Material: Here is [document, data, notes], between <source> and </source> tags.
4. Rules: Rely only on the material provided. If information is missing, write "To confirm" instead of guessing. [Other rules: tone, language, length.]
5. Output format: [exact structure: headings, table, list, maximum number of items].
6. Example: [a short example of a good output, if you have one].

# Ready-made prompts

## 1. User interview synthesis
Here are [n] anonymised transcripts of interviews with [segment] about [topic]. List the behaviours observed in at least two people, each with the number of people concerned and one exact quote per person. Separate facts from opinions. Do not suggest any solution.

## 2. PRD review before the team meeting
Read this PRD as a sceptical senior developer. List the 10 questions they would ask, ranked by delivery risk, quoting the relevant passage. End with the missing sections.

## 3. Acceptance criteria
From this user story and these business rules, write acceptance criteria in Given / When / Then format: happy path, each rule, at least two error cases. List separately the questions the story leaves open.

## 4. Release notes
Here is the list of changes shipped this [sprint, month]: [list or ticket titles]. Write release notes for [end users / sales team]: 5 points max, each starting with the user benefit, no technical jargon. Skip changes they cannot see.

## 5. Competitive scan
Here are [pages, release notes, reviews] from [competitor]. Summarise in a table: change, date, target audience, what it says about their strategy, possible impact for [our product]. Give the exact source for each row. Add nothing beyond the material provided.

## 6. Data question to SQL
Here is the table schema: [tables, columns, types]. Write a SQL query ([engine]) that answers: [question]. Explain each step in one line, then list the assumptions you made about the data.

## 7. Customer feedback analysis
Here are [n] pieces of customer feedback (tickets, reviews, survey answers). Group them into 5 to 8 themes, with the count and two quotes per theme. Flag feedback that fits no theme.

## 8. Preparing a trade-off
I need to choose between [option A] and [option B] for [goal]. Context: [constraints, data]. Lay out the arguments for and against each option, the information missing to decide and the question to ask [decision-maker].

## 9. Stakeholder update
Write a status update of 150 words max for [audience] on [project]: what is done, what is blocked, the decision expected from them, the next step. Factual tone, no spin.

## 10. Interview guide
Prepare a 30-minute interview guide with [segment] to understand [behaviour]. Only open questions about past situations, no question that hints at a solution, and three generic follow-up probes.
```

## How to fill it in

- Start with the "Material" block: output quality depends mostly on what you paste. A precise prompt on an empty context produces plausible, useless text.
- Keep the "To confirm" rule in every prompt. It cuts down [hallucinated answers](https://bymodule.com/en/glossary/llm-hallucination) and shows you what needs checking.
- Add an example of a good output as soon as you have one: it often works better than a paragraph of instructions. The glossary explains [few-shot prompting](https://bymodule.com/en/glossary/few-shot-prompting).
- Remove names, emails and customer data before pasting transcripts or tickets, and check your company’s policy on approved tools.
- Always check numbers and quotes against the source document, and run the SQL query on a small sample before sharing any result.
- When a prompt comes back every week, save it in your assistant’s standing instructions or turn it into a skill, with your usual corrections built in.

## Filled-in example

```markdown
## Prompt 6 filled in: data question to SQL

Fictional product: Forkful, a canteen meal ordering app for companies.

You are helping the PM of Forkful, a meal ordering app used by employees of 120 client companies.

Here is the table schema (PostgreSQL):
- orders (id, employee_id, company_id, created_at timestamp, status text: paid, cancelled, refunded, amount_cents)
- companies (id, name, contract_start date)

Write a SQL query that answers: "For each company, what share of last month's orders was cancelled?" Explain each step in one line, then list the assumptions you made about the data.

## Excerpt of the expected output

1. Filter last month's orders on created_at.
2. For each company, count all orders and those with status cancelled.
3. Divide and sort from highest share to lowest.

Assumptions to confirm:
- Refunded orders are not counted as cancelled.
- "Last month" is taken in local time, while created_at may be stored in UTC.
- A company with no orders that month does not appear in the result.
```

---

[Full page with FAQ](https://bymodule.com/en/templates/product-manager-prompts-template) · [Go further with the course](https://bymodule.com/en/courses/learn-prompting)
