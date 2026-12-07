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

## Recommended skills from other authors

Skills and plugins I use or recommend alongside these, grouped by job. They belong to their authors: check each repository's license and install instructions.

| Job | Skill or plugin | What it does |
| --- | --- | --- |
| Plan and think | [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) (Matt Pocock) | Interviews you relentlessly until a plan is fully understood. |
| Write skills | [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) (Anthropic) | Anthropic's skill for creating and improving skills. |
| Work with a coding agent | [ponytail](https://github.com/DietrichGebert/ponytail) | Makes the agent write the least code that works. |
| | [caveman](https://github.com/JuliusBrussee/caveman) | Terse output, fewer tokens. |
| | [i-have-adhd](https://github.com/ayghri/i-have-adhd) | Stops the agent from burying the answer. |
| | [claude-mem](https://github.com/thedotmack/claude-mem) | Keeps context across sessions by capturing and compressing what the agent did. |
| | [floorplan](https://github.com/haydenschmitty/floorplan) | Draws a plain-English map of your codebase. |
| | [agent-browser](https://github.com/vercel-labs/agent-browser) (Vercel) | Browser automation command line for AI agents. |
| Design and UI | [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) (Vercel) | Reviews UI code against web interface guidelines. |
| | [hallmark](https://github.com/Nutlope/hallmark) | Keeps generated interfaces from looking machine-made. |
| | [anti-slop](https://github.com/miqdadbadjuber/anti-slop) | Rules against generic AI output in UI, text and code. |
| | [unslop](https://github.com/heydamir/unslop) | Turns an AI-looking interface into a designed one. |
| | [canvas-design](https://github.com/anthropics/skills/tree/main/skills/canvas-design) (Anthropic) | Creates posters and visuals (PNG, PDF) from a design philosophy. |
| | [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) | Logo principles and process, with SVG output. |
| | [pixelfx](https://github.com/patch-gg/pixelfx) | Pixel-art effects, plus a skill to make your own. |
| | [Astryx](https://github.com/meta/astryx) (Meta) | An open-source design system built to be used by agents (not a skill). |
| Marketing and SEO | [marketingskills](https://github.com/coreyhaines31/marketingskills): [seo-audit](https://github.com/coreyhaines31/marketingskills/tree/main/skills/seo-audit), [ai-seo](https://github.com/coreyhaines31/marketingskills/tree/main/skills/ai-seo), [content-strategy](https://github.com/coreyhaines31/marketingskills/tree/main/skills/content-strategy) | Technical and on-page SEO audit, getting cited by AI search, content strategy. |
| Video | [brag](https://github.com/latent-spaces/brag) | Turns a project you built into a short launch video. |
| | [rea-video](https://github.com/JuneYaooo/rea-video) | Breaks a video down shot by shot and explains how to remake it. |
| | [video-use](https://github.com/browser-use/video-use) | Edits videos with a coding agent. |

## Sources

Checked against Anthropic's documentation: [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview), [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills), [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [Extend Claude with skills](https://code.claude.com/docs/en/skills). Menu names can change; follow those pages if they differ.

## License

The skills are documentation, licensed under [CC BY 4.0](../../LICENSE) like the rest of this repository. You can adapt them; credit Module and link to the template page named at the end of each `SKILL.md`.
