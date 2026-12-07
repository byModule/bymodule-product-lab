# Modèle de CLAUDE.md pour un dépôt produit avec Claude Code

Le fichier CLAUDE.md, placé à la racine du dépôt, est lu par [Claude Code](https://bymodule.com/fr/glossaire/claude-code) à l’ouverture de chaque session ; vous y écrivez ce que le code ne lui apprend pas. Ce modèle est pensé pour un dépôt produit sur lequel une équipe travaille avec Claude Code : résumé du produit, commandes, conventions, zones à ne pas toucher, façon de vérifier un changement et règles de revue. Gardez-le court, versionnez-le avec le code et complétez-le chaque fois que Claude refait la même erreur.

## Le modèle

```markdown
# [Nom du produit]

## Le projet en bref
[Une ou deux phrases : ce que fait le produit, pour qui.]
- Utilisateurs : [qui, et ce qui compte pour eux : ex. fiabilité des montants, rapidité sur mobile]
- Stack : [langage, framework, base de données, hébergement]
- Organisation du dépôt : [dossier] = [rôle], [dossier] = [rôle]

## Commandes
- Installer : `[commande]`
- Lancer en local : `[commande]`
- Tests : `[commande]` (un seul fichier : `[commande + chemin]`)
- Lint et types : `[commande]`
- Build : `[commande]`

## Conventions
- [Règle vérifiable, ex. composants en PascalCase, un composant par fichier]
- [Où placer les tests : ex. à côté du fichier testé, suffixe .test]
- [Gestion des erreurs : ex. jamais d'erreur avalée en silence, message utilisateur en français]
- [Textes visibles : ex. tous dans les fichiers de traduction, jamais en dur]
- Messages de commit : [format, ex. type: description courte]

## Ne pas toucher sans demande explicite
- [Dossier ou fichier : ex. migrations déjà appliquées, fichiers générés, configuration de facturation]
- [Données : ex. ne jamais lire ni afficher le contenu des fichiers .env]
- [Dépendances : ne pas en ajouter sans le signaler et expliquer pourquoi]

## Façon de travailler
- Pour une tâche de plus de [quelques fichiers] : proposer un plan avant de coder.
- Poser une question plutôt que deviner une règle métier.
- Rester dans le périmètre demandé : signaler les autres problèmes repérés, sans les corriger.

## Vérifier avant de rendre la main
1. [Commande de tests] passe.
2. [Commande lint et types] ne signale rien.
3. [Vérification manuelle : ex. l'écran modifié s'affiche sur mobile]
4. Résumer : fichiers modifiés, ce qui a été vérifié, ce qui ne l'a pas été.

## Revue et Git
- Travailler sur une branche dédiée, jamais directement sur [branche principale].
- Ne pas fusionner, ne pas pousser sans demande.
- Chaque changement fait l'objet d'une [pull request], relue par [qui].

## Pièges connus
- [ex. Les montants sont stockés en centimes : ne jamais utiliser de nombres décimaux]
- [ex. Les dates sont en UTC en base et converties à l'affichage]

## Pour aller plus loin
- Règles métier détaillées : @[docs/regles-metier.md]
- Architecture : @[docs/architecture.md]
```

## Comment le remplir

- Lancez `/init` pour obtenir un premier brouillon tiré du code, puis réécrivez-le avec ce que seule l’équipe sait : règles métier, pièges, zones sensibles. Le brouillon décrit le dépôt ; votre version dit comment y travailler.
- Écrivez des règles vérifiables. « Montants en centimes, jamais de nombres décimaux » est suivi ; « Faire attention aux montants » ne change rien au résultat.
- Visez moins de 200 lignes : c’est le plafond que conseille Anthropic dans sa documentation de Claude Code. Déplacez les détails dans des fichiers à part, importés avec la syntaxe `@chemin/fichier.md`, ou dans un CLAUDE.md propre à un sous-dossier.
- Considérez CLAUDE.md comme une consigne, pas comme un verrou : Claude la suit presque toujours, mais pas à chaque fois. Les interdits absolus (secrets, commandes destructrices) se règlent avec les permissions et les hooks, comme l’explique le guide [Claude Code pour Product Manager](https://bymodule.com/fr/guides/claude-code-product-manager).
- Ajoutez une ligne chaque fois que vous corrigez deux fois la même erreur, et retirez celles qui ne servent plus. Des règles contradictoires sont pires que pas de règle.
- Versionnez le CLAUDE.md de projet pour que toute l’équipe en profite, et gardez vos préférences personnelles dans un `CLAUDE.local.md` exclu de Git ou dans `~/.claude/CLAUDE.md`.

## Exemple rempli

```markdown
# Ménage+

## Le projet en bref
Application web qui permet aux agences de ménage de planifier les interventions et de facturer leurs clients particuliers.
- Utilisateurs : gérants d'agence (bureau) et intervenants (mobile, souvent en mauvaise connexion).
- Stack : TypeScript, React, API Node, PostgreSQL.
- Organisation : apps/web = interface, apps/api = API, packages/facturation = calcul des factures.

## Commandes
- Tests : `pnpm test` (un fichier : `pnpm test apps/api/src/factures.test.ts`)
- Lint et types : `pnpm check`

## Ne pas toucher sans demande explicite
- packages/facturation : toute modification est relue par la comptable de l'équipe.
- Les migrations du dossier apps/api/migrations déjà en production.

## Vérifier avant de rendre la main
1. `pnpm test` et `pnpm check` passent.
2. Pour un écran intervenant : vérifier l'affichage en largeur 375 px et le comportement hors connexion.

## Pièges connus
- Une intervention peut chevaucher minuit : toujours calculer la durée à partir des horodatages, jamais des heures affichées.
- Les montants sont en centimes, TVA comprise.
```

---

[Page complète avec FAQ](https://bymodule.com/fr/modeles/claude-md-projet) · [Aller plus loin avec la formation](https://bymodule.com/fr/formations/claude-code-projet)
