# Modèle SKILL.md pour une skill de travail produit

Une Claude Skill est un dossier dont le cœur est un fichier `SKILL.md` : un front matter YAML avec un `name` et une `description`, puis des instructions en Markdown, lues par Claude seulement lorsque la demande en cours colle à cette description. Ce modèle est pensé pour une tâche de PM qui revient chaque semaine (revue de spec, synthèse d’entretiens, compte rendu) : il impose un livrable défini, des entrées explicites, des étapes vérifiables et un format de sortie fixe. Copiez-le, remplacez les crochets, puis testez le déclenchement.

## Le modèle

```markdown
---
# name : minuscules, chiffres et tirets, 64 caractères au plus.
# Sans les mots "anthropic" ni "claude". Donnez le même nom au dossier.
name: nom-de-votre-skill
# description : l'action de la skill + les situations qui doivent la déclencher, à la 3e personne.
# 1 024 caractères au plus, sans balises XML. Reprenez les mots de vos demandes.
description: "[Action de la skill, en une phrase]. À utiliser quand [situations et mots-clés de vos demandes, ex. relire une spec, PRD, critères d'acceptation]."
---

# [Titre lisible de la skill]

## Objectif
[Le livrable produit, pour quel lecteur, et à quoi on reconnaît qu'il est réussi.]

## Entrées attendues
- Obligatoire : [ex. le texte de la spec, collé ou joint]
- Facultatif : [ex. le contexte produit, le public visé, la date de livraison]
- Si une entrée obligatoire manque : poser une seule question qui la demande, puis attendre la réponse.

## Étapes
1. [Première action, formulée pour être vérifiable : ex. lister chaque exigence de la spec]
2. [Deuxième action : ex. confronter chaque exigence à la checklist de references/checklist.md]
3. [Troisième action : ex. classer les manques par gravité]
4. Avant de répondre : vérifier que chaque point de la sortie cite un passage de l'entrée.

## Règles
- [Ce que Claude ne ferait pas sans qu'on le lui dise : ex. ne jamais inventer de chiffre ni de décision]
- [Ce qui sort du rôle de la skill : ex. commenter la spec, ne pas la réécrire]
- [Langue, ton et longueur maximale de la sortie]

## Format de sortie
Toujours utiliser exactement cette structure :

~~~markdown
## Verdict
[Prête / À compléter / À reprendre] : [une phrase de justification]

## Points à corriger
| Gravité | Passage concerné | Problème | Question à poser |
|---|---|---|---|
| [Bloquant / Important / Mineur] | [citation] | [...] | [...] |

## Ce qui est solide
- [point fort, avec citation]
~~~

## Exemples
**Entrée :** [extrait d'une demande réelle et de son contenu]
**Sortie attendue :** [extrait de la réponse idéale, dans le format ci-dessus]

**Entrée :** [cas limite : ex. demande sans le document à relire]
**Sortie attendue :** [ex. une seule question qui demande le document, aucune analyse inventée]

## Fichiers de référence
- references/checklist.md : [contenu, et à quelle étape le lire]
- references/exemples.md : [contenu, et à quelle étape le lire]
```

## Comment le remplir

- Choisissez une tâche que vous refaites au moins chaque semaine et dont vous savez évaluer la qualité. Faites-la une fois avec Claude sans skill et notez chaque correction que vous apportez : ce sont vos futures règles.
- Écrivez la `description` en dernier, avec les mots exacts de vos demandes. Pour décider s’il charge la skill, Claude ne dispose que de deux champs : le nom et la description.
- Ne gardez dans les règles que ce que Claude ne ferait pas de lui-même. Une consigne évidente occupe du contexte sans rien changer au résultat.
- Ajoutez au moins un exemple de cas limite (demande incomplète, document absent) : il montre à Claude quoi faire quand il ne doit pas répondre directement.
- Visez moins de 500 lignes pour le corps du `SKILL.md`. Déplacez les longues checklists dans `references/`, citées directement depuis le `SKILL.md`, sur un seul niveau.
- Testez dans les deux sens : des demandes formulées de plusieurs façons qui doivent déclencher la skill, et des demandes voisines qui ne doivent pas la déclencher.

## Exemple rempli

```markdown
---
name: revue-de-spec
description: Relit une spec produit et liste ce qui manque avant le développement, classé par gravité. À utiliser quand on partage une spec, un PRD ou des user stories à relire, ou qu'on demande si une spec est prête pour l'équipe.
---

# Revue de spec avant développement

## Objectif
Une liste de manques qu'un PM peut corriger en moins d'une heure, pour que l'équipe de développement, humaine ou agent de code, n'ait aucune décision produit à deviner.

## Règles
- Chaque point cite le passage de la spec concerné.
- Ne jamais proposer de solution technique : poser la question au PM.
- Au plus 10 points, les bloquants d'abord.

## Exemples
**Entrée :** « Relis cette spec : l'utilisateur peut exporter ses factures en PDF. »
**Sortie attendue :**
## Verdict
À compléter : le périmètre de l'export n'est pas défini.

## Points à corriger
| Gravité | Passage concerné | Problème | Question à poser |
|---|---|---|---|
| Bloquant | « exporter ses factures » | Toutes les factures ou une sélection ? | Quelle période et quel volume maximal ? |
| Important | « en PDF » | Un fichier par facture ou un seul document ? | Que reçoit l'utilisateur au-delà de 50 factures ? |
```

---

[Page complète avec FAQ](https://bymodule.com/fr/modeles/modele-skill-md) · [Aller plus loin avec la formation](https://bymodule.com/fr/formations/claude-skills)
