# Modèle de roadmap orientée résultats (Now / Next / Later)

Une [roadmap orientée résultats](https://bymodule.com/fr/glossaire/roadmap-orientee-resultats) range le travail par changement attendu chez les utilisateurs ou dans le business, pas par fonctionnalité à livrer. Ce modèle l’organise en trois horizons, Now, Next et Later, avec pour chaque résultat un indicateur, les paris envisagés et un niveau de confiance. Il se termine par la liste de ce que l’équipe a choisi de ne pas faire, la partie que les parties prenantes lisent en premier.

## Le modèle

```markdown
# Roadmap [Équipe ou produit] : [période couverte]

| | |
|---|---|
| Responsable | [Prénom Nom, PM] |
| Objectif de l'entreprise auquel elle contribue | [ex. objectif annuel, OKR de niveau supérieur] |
| Dernière revue | [JJ/MM/AAAA] |
| Prochaine revue | [JJ/MM/AAAA, chaque trimestre au minimum] |

## Indicateur principal
[L'indicateur que toute la roadmap doit faire progresser. Valeur aujourd'hui : [...]. Source : [...].]

## Now : en cours (engagé, travail démarré)
| Résultat visé | Indicateur : actuel → cible | Paris en cours | Confiance | Signal d'arrêt |
|---|---|---|---|---|
| [Changement de comportement, formulé sans solution : ex. les nouveaux comptes invitent un collègue la première semaine] | [x % → y %] | [1 à 3 paris, ex. invitation proposée après la première action réussie] | [Forte / Moyenne / Faible] : [preuve] | [ce qui nous ferait arrêter ou changer de pari] |

## Next : prochain (problème compris, solution ouverte)
| Résultat visé | Indicateur | Pistes à explorer | Confiance | Ce qu'il faut apprendre d'abord |
|---|---|---|---|---|
| [...] | [...] | [pistes, pas des engagements] | [...] | [question de discovery, test à mener] |

## Later : plus tard (opportunité repérée)
| Problème ou opportunité | Pourquoi c'est important | Ce qui le ferait remonter |
|---|---|---|
| [...] | [preuve, taille estimée] | [signal, dépendance levée] |

## Ce que nous ne ferons pas
| Demande ou idée | Qui l'a portée | Pourquoi pas maintenant | Quand la réexaminer |
|---|---|---|---|
| [...] | [équipe, client, direction] | [...] | [date ou condition] |

## Engagements à date
[Uniquement les dates réellement contraintes : contrat, réglementation, événement. Pour chacune : ce qui est promis, à qui, et ce qui peut bouger.]

## Hypothèses et dépendances
- [Hypothèse dont dépend un résultat, et comment on la vérifiera]
- [Dépendance à une autre équipe, avec le contact]
```

## Comment le remplir

- Formulez chaque résultat comme un changement de comportement mesurable, sans la solution dedans. « Lancer l’onboarding guidé » est un pari ; « les nouveaux comptes atteignent la première action utile en moins d’un jour » est un résultat.
- Limitez Now à deux ou trois résultats par équipe. Si tout est prioritaire, la roadmap ne sert plus à arbitrer.
- Notez la confiance avec sa preuve : « Forte : 12 entretiens et un test d’accès anticipé » se discute, « Forte » tout court ne se discute pas.
- Remplissez la section « Ce que nous ne ferons pas » avec de vraies demandes refusées, nommez leur porteur et une date de réexamen. Cela évite de rejouer le même débat à chaque comité.
- Ne mettez des dates qu’aux engagements réellement contraints. Pour le reste, l’horizon suffit, et la revue trimestrielle déplace les lignes selon ce que les indicateurs ont montré.
- Reliez l’indicateur principal à votre [North Star Metric](https://bymodule.com/fr/glossaire/north-star-metric) ou à un [OKR](https://bymodule.com/fr/glossaire/okr) existant, pour que la roadmap ne crée pas un objectif de plus.

## Exemple rempli

```markdown
# Roadmap Activation : premier semestre

Produit fictif : Planbord, outil de planning pour les équipes d'aide à domicile.

## Indicateur principal
Part des nouvelles structures qui publient un premier planning complet dans les 7 jours : 34 % aujourd'hui (tableau d'activation, cohortes mensuelles).

## Now
| Résultat visé | Indicateur | Paris en cours | Confiance | Signal d'arrêt |
|---|---|---|---|---|
| Les coordinateurs importent leurs intervenants sans aide | Imports réussis au premier essai : 41 % → 70 % | Import depuis un tableur avec correction guidée des colonnes | Moyenne : 9 appels support sur 10 concernent l'import | Moins de 50 % après 6 semaines : revoir le pari |
| Le premier planning est publié dès la première semaine | 34 % → 50 % | Modèle de planning pré-rempli selon la taille de la structure | Faible : idée issue de 4 entretiens | Pas d'effet sur deux cohortes |

## Next
| Résultat visé | Pistes | Ce qu'il faut apprendre d'abord |
|---|---|---|
| Les intervenants consultent leur planning sur mobile | Notifications, vue jour | Combien d'intervenants ont un smartphone professionnel ? |

## Ce que nous ne ferons pas
| Demande | Qui l'a portée | Pourquoi pas maintenant | Réexamen |
|---|---|---|---|
| Module de paie | Deux clients grands comptes | Hors du problème d'activation, marché couvert par des outils spécialisés | Revue de juillet |
```

---

[Page complète avec FAQ](https://bymodule.com/fr/modeles/roadmap-orientee-resultats) · [Aller plus loin avec la formation](https://bymodule.com/fr/formations/roadmap-resultats)
