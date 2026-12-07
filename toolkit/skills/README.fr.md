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

## Sources

Vérifié dans la documentation d'Anthropic (en anglais) : [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview), [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills), [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) et [Extend Claude with skills](https://code.claude.com/docs/en/skills). Les noms de menus peuvent changer : suivez ces pages en cas d'écart.

## Licence

Les skills sont de la documentation, sous licence [CC BY 4.0](../../LICENSE) comme le reste du dépôt. Vous pouvez les adapter ; citez Module et le lien vers la page du modèle indiquée à la fin de chaque `SKILL.md`.
