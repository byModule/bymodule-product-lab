# CLAUDE.md template for a product repo using Claude Code

Placed at the root of your repo, CLAUDE.md is read by [Claude Code](https://bymodule.com/en/glossary/claude-code) whenever a session starts: it is where you tell it what the code cannot. This template is designed for a product repo a team works on with Claude Code: product summary, commands, conventions, no-go areas, how to verify a change and review rules. Keep it short, commit it with the code and add to it whenever Claude repeats the same mistake.

## The template

```markdown
# [Product name]

## Project at a glance
[One or two sentences: what the product does, for whom.]
- Users: [who, and what matters to them: e.g. accurate amounts, speed on mobile]
- Stack: [language, framework, database, hosting]
- Repo layout: [folder] = [role], [folder] = [role]

## Commands
- Install: `[command]`
- Run locally: `[command]`
- Tests: `[command]` (single file: `[command + path]`)
- Lint and types: `[command]`
- Build: `[command]`

## Conventions
- [Checkable rule, e.g. components in PascalCase, one component per file]
- [Where tests go: e.g. next to the file under test, .test suffix]
- [Error handling: e.g. never swallow errors silently, user-facing messages in plain English]
- [User-facing copy: e.g. always in translation files, never hardcoded]
- Commit messages: [format, e.g. type: short description]

## Do not touch without an explicit request
- [Folder or file: e.g. migrations already applied, generated files, billing config]
- [Data: e.g. never read or print the contents of .env files]
- [Dependencies: do not add one without flagging it and explaining why]

## How to work
- For a task touching more than [a few files]: propose a plan before coding.
- Ask a question rather than guess a business rule.
- Stay within the requested scope: report other issues you spot, do not fix them.

## Verify before handing back
1. [Test command] passes.
2. [Lint and types command] reports nothing.
3. [Manual check: e.g. the changed screen renders on mobile]
4. Summarise: files changed, what was checked, what was not.

## Review and Git
- Work on a dedicated branch, never directly on [main branch].
- Do not merge or push unless asked.
- Every change gets a [pull request], reviewed by [who].

## Known pitfalls
- [e.g. Amounts are stored in cents: never use floating-point numbers]
- [e.g. Dates are UTC in the database and converted for display]

## Further reading
- Detailed business rules: @[docs/business-rules.md]
- Architecture: @[docs/architecture.md]
```

## How to fill it in

- Run `/init` to get a first draft generated from the code, then rewrite it with what only the team knows: business rules, pitfalls, sensitive areas. The draft describes the repo; your version says how to work in it.
- Write checkable rules. "Amounts in cents, never floating-point numbers" gets followed; "Be careful with amounts" changes nothing.
- Aim for under 200 lines, as the Claude Code documentation recommends. Move details into separate files imported with the `@path/file.md` syntax, or into a CLAUDE.md inside a subfolder.
- Treat CLAUDE.md as guidance, not a lock: Claude follows it almost always, but not every time. Hard limits (secrets, destructive commands) belong in permissions and hooks, as the guide [Claude Code for product managers](https://bymodule.com/en/guides/claude-code-for-product-managers) explains.
- Add a line whenever you correct the same mistake twice, and remove lines that no longer help. Contradictory rules are worse than none.
- Commit the project-level CLAUDE.md, so the whole team benefits, and keep personal preferences in a git-ignored `CLAUDE.local.md` or in `~/.claude/CLAUDE.md`.

## Filled-in example

```markdown
# Tidyhome

## Project at a glance
Web app that lets cleaning agencies schedule visits and invoice their private clients.
- Users: agency managers (desktop) and cleaners (mobile, often on a poor connection).
- Stack: TypeScript, React, Node API, PostgreSQL.
- Layout: apps/web = interface, apps/api = API, packages/billing = invoice calculation.

## Commands
- Tests: `pnpm test` (single file: `pnpm test apps/api/src/invoices.test.ts`)
- Lint and types: `pnpm check`

## Do not touch without an explicit request
- packages/billing: every change is reviewed by the team's accountant.
- Migrations in apps/api/migrations that are already in production.

## Verify before handing back
1. `pnpm test` and `pnpm check` pass.
2. For a cleaner-facing screen: check the layout at 375 px wide and the offline behaviour.

## Known pitfalls
- A visit can run past midnight: always compute duration from timestamps, never from displayed times.
- Amounts are in cents, tax included.
```

---

[Full page with FAQ](https://bymodule.com/en/templates/claude-md-template) · [Go further with the course](https://bymodule.com/en/courses/claude-code-real-project)
