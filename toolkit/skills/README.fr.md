# Skills

*English version: [README.md](README.md)*

Trois Agent Skills pour les Product Managers, chacune construite sur un modèle du [dossier des modèles](../templates/README.fr.md). Une skill est un dossier qui contient un fichier `SKILL.md` : Claude lit sa description et ne charge les instructions que lorsqu'une demande y correspond. Chaque skill contient aussi un `reference.md`, copie du modèle qu'elle suit.

Les fichiers des skills sont en anglais. Claude les applique aussi à des documents en français et répond dans la langue de la demande.

| Skill | Ce qu'elle fait | Modèle suivi |
| --- | --- | --- |
| [ai-prd-review](ai-prd-review/SKILL.md) | Relit un PRD de fonctionnalité IA et renvoie les manques bloquants, les points à améliorer et les sections correctes. Elle ne réécrit pas le PRD. | [PRD pour fonctionnalité IA](../templates/fr/prd-fonctionnalite-ia.md) |
| [ai-eval-plan](ai-eval-plan/SKILL.md) | Transforme la description d'une fonctionnalité IA en plan d'évaluation : critères avec exemples par niveau, erreurs critiques, composition du jeu de test, calibrage du LLM-juge, seuil de passage. | [Grille d'évaluation IA](../templates/fr/grille-evaluation-ia.md) |
| [user-story-writer](user-story-writer/SKILL.md) | Transforme un brief en user stories avec critères d'acceptation Given/When/Then, cas limites et definition of done. | [User stories et critères d'acceptation](../templates/fr/user-stories-criteres-acceptation.md) |

## Installer dans Claude (claude.ai et l'application de bureau)

Les noms de menus ci-dessous sont ceux de l'interface en anglais, tels que la documentation d'Anthropic les donne.

1. Activez l'exécution de code : Settings > Capabilities > « Code execution and file creation ». Les skills en ont besoin.
2. Compressez le dossier de la skill en zip (le fichier d'instructions doit s'appeler exactement `SKILL.md`), le dossier lui-même à la racine de l'archive : par exemple `ai-prd-review.zip` contenant `ai-prd-review/SKILL.md` et `ai-prd-review/reference.md`. Gardez un nom de dossier identique au champ `name`.
3. Allez dans Customize > Skills, cliquez sur « + », choisissez « Upload a skill », et sélectionnez le zip.
4. La skill apparaît dans votre liste, où vous pouvez l'activer ou la désactiver.

## Installer dans Claude Code

Copiez le dossier de la skill dans l'un de ces répertoires :

- `~/.claude/skills/` pour une skill personnelle, disponible dans tous vos projets ;
- `.claude/skills/` à la racine d'un dépôt pour une skill de projet, partagée avec toute l'équipe.

```bash
cp -r ai-prd-review ~/.claude/skills/
```

Claude Code prend en compte les nouvelles skills sans redémarrage. Formulez une demande qui correspond à la description (« relis ce PRD de fonctionnalité IA ») ou appelez la skill par son nom : `/ai-prd-review`.

## Skills recommandées d'autres auteurs

Skills et plugins que j'utilise ou que je recommande en complément, classés par usage. Ils appartiennent à leurs auteurs : vérifiez la licence et les instructions d'installation de chaque dépôt.

| Usage | Skill ou plugin | Ce qu'elle fait |
| --- | --- | --- |
| Cadrer et réfléchir | [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) (Matt Pocock) | Vous interroge sans relâche jusqu'à ce qu'un plan soit entièrement clair. |
| Écrire des skills | [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) (Anthropic) | La skill d'Anthropic pour créer et améliorer des skills. |
| Travailler avec un agent de code | [ponytail](https://github.com/DietrichGebert/ponytail) | Pousse l'agent à écrire le moins de code possible qui marche. |
| | [caveman](https://github.com/JuliusBrussee/caveman) | Réponses brèves, moins de tokens. |
| | [i-have-adhd](https://github.com/ayghri/i-have-adhd) | Empêche l'agent de noyer la réponse. |
| | [claude-mem](https://github.com/thedotmack/claude-mem) | Garde le contexte d'une session à l'autre en capturant et en résumant ce que l'agent a fait. |
| | [floorplan](https://github.com/haydenschmitty/floorplan) | Dessine une carte de votre code en langage courant. |
| | [agent-browser](https://github.com/vercel-labs/agent-browser) (Vercel) | Ligne de commande d'automatisation de navigateur pour agents IA. |
| Design et interface | [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) (Vercel) | Relit le code d'interface au regard des bonnes pratiques web. |
| | [hallmark](https://github.com/Nutlope/hallmark) | Évite aux interfaces générées l'air « fait par une machine ». |
| | [anti-slop](https://github.com/miqdadbadjuber/anti-slop) | Règles contre les sorties IA génériques, pour l'interface, le texte et le code. |
| | [unslop](https://github.com/heydamir/unslop) | Transforme une interface à l'air généré en interface designée. |
| | [canvas-design](https://github.com/anthropics/skills/tree/main/skills/canvas-design) (Anthropic) | Crée affiches et visuels (PNG, PDF) à partir d'une philosophie de design. |
| | [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) | Principes et démarche de création de logo, avec sortie SVG. |
| | [pixelfx](https://github.com/patch-gg/pixelfx) | Effets pixel art, et une skill pour créer les vôtres. |
| | [Astryx](https://github.com/meta/astryx) (Meta) | Un design system open source pensé pour les agents (ce n'est pas une skill). |
| Marketing et SEO | [marketingskills](https://github.com/coreyhaines31/marketingskills) : [seo-audit](https://github.com/coreyhaines31/marketingskills/tree/main/skills/seo-audit), [ai-seo](https://github.com/coreyhaines31/marketingskills/tree/main/skills/ai-seo), [content-strategy](https://github.com/coreyhaines31/marketingskills/tree/main/skills/content-strategy) | Audit SEO technique et on-page, être cité par les moteurs IA, stratégie de contenu. |
| Vidéo | [brag](https://github.com/latent-spaces/brag) | Transforme un projet que vous avez construit en courte vidéo de lancement. |
| | [rea-video](https://github.com/JuneYaooo/rea-video) | Décortique une vidéo plan par plan et explique comment la refaire. |
| | [video-use](https://github.com/browser-use/video-use) | Monte des vidéos avec un agent de code. |

## Sources

Vérifié dans la documentation d'Anthropic (en anglais) : [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview), [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills), [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) et [Extend Claude with skills](https://code.claude.com/docs/en/skills). Les noms de menus peuvent changer : suivez ces pages en cas d'écart.

## Licence

Les skills sont de la documentation, sous licence [CC BY 4.0](../../LICENSE) comme le reste du dépôt. Vous pouvez les adapter ; citez Module et le lien vers la page du modèle indiquée à la fin de chaque `SKILL.md`.
