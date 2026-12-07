# Skills

*Version française : [README.fr.md](README.fr.md)*

Three Agent Skills for Product Managers, each built on a template from the [templates folder](../templates/README.md). A skill is a folder with a `SKILL.md` file: Claude reads its description, and loads the instructions only when a request matches it. Each skill also holds a `reference.md`, a copy of the template it follows.

| Skill | What it does | Template it follows |
| --- | --- | --- |
| [ai-prd-review](ai-prd-review/SKILL.md) | Reviews a PRD for an AI feature and returns blocking gaps, points to improve and sections that are fine. It does not rewrite the PRD. | [AI feature PRD](../templates/en/ai-feature-prd-template.md) |
| [ai-eval-plan](ai-eval-plan/SKILL.md) | Turns the description of an AI feature into an evaluation plan: criteria with anchors, critical errors, test set mix, LLM-as-judge calibration, pass threshold. | [AI evaluation rubric](../templates/en/ai-evaluation-rubric-template.md) |
| [user-story-writer](user-story-writer/SKILL.md) | Turns a feature brief into user stories with Given/When/Then acceptance criteria, edge cases and a definition of done. | [User story with acceptance criteria](../templates/en/user-stories-acceptance-criteria-template.md) |

## Install in Claude (claude.ai and the desktop app)

1. Turn on code execution: Settings > Capabilities > "Code execution and file creation". Skills need it.
2. Zip the skill folder (the instructions file must be named exactly `SKILL.md`) so that the folder itself is at the root of the archive, for example `ai-prd-review.zip` containing `ai-prd-review/SKILL.md` and `ai-prd-review/reference.md`. Keep the folder name identical to the `name` field.
3. Go to Customize > Skills, click "+", choose "Upload a skill", and select the zip.
4. The skill appears in your skills list, where you can turn it on or off.

## Install in Claude Code

Copy the skill folder into one of these directories:

- `~/.claude/skills/` for a personal skill, available in all your projects;
- `.claude/skills/` at the root of a repository for a project skill, shared with everyone who works on it.

```bash
cp -r ai-prd-review ~/.claude/skills/
```

Claude Code picks up new skills without a restart. Ask for a task that matches the description ("review this AI feature PRD"), or call the skill by name: `/ai-prd-review`.

## Sources

Checked against Anthropic's documentation: [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview), [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills), [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [Extend Claude with skills](https://code.claude.com/docs/en/skills). Menu names can change; follow those pages if they differ.

## License

The skills are documentation, licensed under [CC BY 4.0](../../LICENSE) like the rest of this repository. You can adapt them; credit Module and link to the template page named at the end of each `SKILL.md`.
