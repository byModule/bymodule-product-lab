# Modèle de PRD pour une fonctionnalité IA

Ce modèle de PRD sert à cadrer une fonctionnalité qui repose sur un modèle d’IA : résumé, classement, recommandation, assistant. Il garde les sections d’un PRD classique et ajoute les trois qui manquent presque toujours pour l’IA : des **exemples de bonnes et de mauvaises sorties**, un **plan d’évaluation** avec le score à atteindre avant le lancement, et des **garde-fous**. Remplissez-le avant le premier prototype, quand le problème est identifié et que l’équipe doit s’accorder sur ce qui compte comme « assez bon ».

## Le modèle

```markdown
# PRD : [Nom de la fonctionnalité IA]

| | |
|---|---|
| Responsable | [Prénom Nom, PM] |
| Équipe impliquée | [Design, tech, data, juridique, support] |
| Statut | [Brouillon / En revue / Validé] |
| Dernière mise à jour | [JJ/MM/AAAA] |

## 1. Problème
[Quel problème utilisateur, observé où, à quelle fréquence. Au moins une preuve : verbatim, chiffre, extrait de ticket.]
- Situation actuelle : [comment les utilisateurs s'en sortent aujourd'hui]
- Pourquoi l'IA : [ce qu'une règle fixe ou un écran classique ne sait pas faire ici]
- Si on ne fait rien : [coût, risque ou opportunité perdue]

## 2. Utilisateurs et contexte d'usage
- Utilisateur principal : [rôle, niveau d'expertise, moment où il utilise la fonctionnalité]
- Ce qu'il fait du résultat : [le lit / le corrige / le valide / l'envoie tel quel]
- Ce que lui coûte une erreur : [temps perdu, argent, confiance, conformité]

## 3. Indicateurs de succès
| Type | Indicateur | Valeur actuelle | Cible | Source de mesure |
|---|---|---|---|---|
| Résultat utilisateur | [ex. temps de traitement d'un dossier] | [x] | [y] | [requête, outil analytics] |
| Qualité | [ex. part des sorties jugées correctes sur le jeu d'évaluation] | — | [≥ z %] | [plan d'évaluation, section 7] |
| Adoption | [ex. part des sorties gardées sans réécriture] | — | [cible] | [événement analytics] |
| Garde-fou | [ex. signalements, coût par requête, latence p95] | — | [plafond] | [monitoring] |

## 4. Périmètre
**Inclus :** [cas d'usage couverts, langues, types de contenus, segments d'utilisateurs]

**Non-objectifs :** [ce que cette version ne fera pas, et pourquoi]

## 5. Comportement attendu
- Entrée : [ce que reçoit le modèle : texte saisi, fichiers, données du compte, historique]
- Sortie : [format, longueur, ton, langue, structure]
- Quand le modèle ne sait pas : [il le dit / il pose une question / il ne répond pas]
- Contrôle laissé à l'utilisateur : [modifier, régénérer, signaler, désactiver]

### Exemples de sorties
| Entrée | Bonne sortie | Mauvaise sortie | Pourquoi |
|---|---|---|---|
| [cas courant] | [...] | [...] | [...] |
| [cas limite] | [...] | [...] | [...] |
| [demande à refuser] | [refus clair + alternative] | [réponse inventée] | [...] |

## 6. Données et contraintes
- Sources de données : [lesquelles, fraîcheur, droit de les utiliser]
- Données personnelles ou sensibles : [lesquelles, traitement, durée de conservation]
- Contraintes : [latence maximale, coût maximal par requête, hébergement, langues]
- Approche envisagée : [prompt seul / RAG / fine-tuning / règles + modèle], à confirmer avec la tech

## 7. Plan d'évaluation
- Jeu d'évaluation : [nombre de cas, origine, part de cas limites et de demandes à refuser]
- Critères : [exactitude, complétude, ton, format, refus quand il le faut]
- Méthode : [relecture humaine / LLM-juge calibré sur une relecture humaine / tests automatiques]
- Seuil de mise en production : [ex. ≥ z % de sorties correctes et aucune erreur critique]
- Suivi après lancement : [échantillon relu chaque semaine, signalements, indicateurs de la section 3]

## 8. Risques et garde-fous
| Risque | Exemple concret | Probabilité | Impact | Garde-fou |
|---|---|---|---|---|
| Information inventée | [...] | [faible / moyenne / forte] | [...] | [citer la source, ne pas répondre sans source] |
| Fuite de données | [...] | [...] | [...] | [cloisonnement par compte, filtrage] |
| Usage détourné | [...] | [...] | [...] | [limites d'usage, modération] |
| Coût qui dérive | [...] | [...] | [...] | [quota, alerte] |

## 9. Déploiement
1. [Test interne : qui, pendant combien de temps]
2. [Bêta : quel segment, quelle part du trafic]
3. [Ouverture : condition de passage, indicateur à surveiller]

- Retour arrière : [comment couper la fonctionnalité, en combien de temps, qui décide]
- Ce que voit l'utilisateur : [mention de l'IA, moyen de signaler une erreur]

## 10. Questions ouvertes
| Question | Responsable | Échéance |
|---|---|---|
| [...] | [...] | [...] |
```

## Comment le remplir

- Commencez par la section 1, puis écrivez tout de suite les exemples de la section 5. Si vous ne savez pas décrire une bonne et une mauvaise sortie, le besoin n’est pas encore assez clair pour lancer un prototype.
- Fixez la cible de qualité (section 3) avant d’avoir vu le moindre résultat du modèle. Sinon, le seuil finit par s’aligner sur ce que le prototype sait déjà faire.
- Écrivez les non-objectifs aussi précisément que le périmètre : c’est là que se glissent les demandes « tant qu’on y est » qui doublent le travail d’évaluation.
- Remplissez les sections 6 et 7 avec la tech et la data. Coût, latence et jeu d’évaluation sont des engagements partagés, pas des hypothèses de PM.
- Décidez du retour arrière avant le lancement : qui coupe la fonctionnalité, comment, et à partir de quel signal.
- Faites vivre le document : après chaque série d’évaluations, ajoutez les erreurs observées aux exemples et ajustez le seuil si l’équipe l’a décidé.

## Exemple rempli

```markdown
# PRD : Résumé des tickets longs pour l'agent qui reprend le dossier

Produit fictif : Relais, logiciel de support client pour PME.

## 1. Problème
Quand un ticket change de main (relève d'équipe, escalade), l'agent qui le reprend relit en moyenne 14 messages avant de répondre. Sur les 30 derniers jours, 22 % des tickets repris ont reçu une première réponse qui reposait une question déjà réglée dans le fil.
- Pourquoi l'IA : un fil mélange messages du client, notes internes et pièces jointes ; aucune règle fixe ne sait en tirer l'état du dossier.

## 3. Indicateurs de succès
| Type | Indicateur | Valeur actuelle | Cible |
|---|---|---|---|
| Résultat utilisateur | Délai avant la première réponse sur un ticket repris | 11 min | 6 min |
| Qualité | Résumés jugés fidèles sur le jeu d'évaluation | — | ≥ 90 % |
| Garde-fou | Résumés contenant un fait absent du fil | — | 0 sur le jeu d'évaluation |

## 4. Périmètre
**Non-objectifs :** rédiger la réponse au client. Le résumé informe l'agent, il n'est jamais envoyé au client.

### Exemples de sorties
| Entrée | Bonne sortie | Mauvaise sortie |
|---|---|---|
| Fil de 18 messages, remboursement accordé au message 12 | « Remboursement accordé par Inès le 3 mars, virement en attente. Le client demande la date d'arrivée. » | « Le client demande un remboursement. » (la décision est oubliée) |
| Fil avec une note interne sur un litige | La note est reprise et marquée « interne » | Note interne et message client sont mélangés |

## 7. Plan d'évaluation
120 fils réels anonymisés, dont 30 avec escalade et 20 avec notes internes. Deux agents seniors classent chaque résumé : fidèle, incomplet ou faux. Passage en bêta si au moins 90 % sont fidèles et qu'aucun n'est faux.
```

---

[Page complète avec FAQ](https://bymodule.com/fr/modeles/prd-fonctionnalite-ia) · [Aller plus loin avec la formation](https://bymodule.com/fr/formations/specs-devs-agents)
