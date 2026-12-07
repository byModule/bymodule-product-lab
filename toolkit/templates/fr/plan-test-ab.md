# Modèle de plan de test A/B

Ce plan se remplit avant de lancer un [test A/B](https://bymodule.com/fr/glossaire/test-ab), et c’est tout son intérêt : l’hypothèse, la métrique principale, la durée et la règle de décision sont fixées avant de voir le moindre résultat. Il évite les trois dérives les plus courantes : arrêter le test dès qu’il « gagne », choisir après coup la métrique qui arrange, et conclure sur un échantillon trop petit. Il se termine par une checklist d’analyse et un encadré de décision.

## Le modèle

```markdown
# Plan de test A/B : [nom court du test]

| | |
|---|---|
| Responsable | [Prénom Nom] |
| Analyse | [personne data ou PM] |
| Statut | [Brouillon / Validé / En cours / Terminé] |
| Date de validation du plan | [JJ/MM/AAAA, avant le lancement] |

## 1. Hypothèse
Parce que [observation : donnée, entretien, ticket],
nous pensons que [changement] pour [segment]
entraînera [effet attendu sur un comportement],
ce que nous mesurerons avec [métrique principale].

## 2. Variantes
| Variante | Description | Capture ou lien |
|---|---|---|
| A (contrôle) | [expérience actuelle] | [...] |
| B | [un seul changement par rapport à A, si possible] | [...] |

## 3. Métriques
- Métrique principale (une seule) : [définition exacte, numérateur / dénominateur, fenêtre de temps]
- Métriques secondaires : [pour comprendre l'effet, pas pour décider]
- Garde-fous : [indicateurs à protéger : ex. remboursements, tickets support, temps de chargement, désabonnements]
  - Seuil d'alerte : [ex. hausse de plus de x % des tickets → arrêt du test]

## 4. Unité et population
- Unité de randomisation : [utilisateur / compte / session / appareil] parce que [...]
- Population éligible : [qui entre dans le test, à quel moment de son parcours]
- Exclus : [salariés, comptes de test, segments sensibles]
- Répartition : [50 / 50]

## 5. Taille d'échantillon (données d'entrée du calcul)
- Niveau actuel de la métrique principale : [x %, sur la période [...] ]
- Effet minimum à détecter : [ex. +2 points en absolu, ou +5 % en relatif] : le plus petit effet qui justifierait de déployer
- Seuil de significativité (alpha) : [5 %, bilatéral]
- Puissance : [80 %]
- Nombre de variantes : [2]
- Taille nécessaire par variante : [résultat de votre calculateur]
- Trafic éligible par semaine : [...]

## 6. Durée
- Durée prévue : [nombre de semaines complètes] = taille nécessaire ÷ trafic, arrondie à la semaine supérieure
- Durée minimale : [1 semaine complète au moins, pour couvrir les effets du jour de la semaine]
- Pas d'analyse de décision avant la date de fin. Contrôles techniques autorisés pendant le test.

## 7. Règles de décision (écrites avant le lancement)
| Résultat | Décision |
|---|---|
| Effet positif significatif sur la métrique principale, garde-fous stables | [Déployer B] |
| Effet non significatif | [Garder A ; l'effet, s'il existe, est plus petit que l'effet minimum visé] |
| Effet négatif significatif | [Garder A, documenter] |
| Garde-fou dégradé au-delà du seuil | [Arrêter, quel que soit le résultat principal] |

## 8. Checklist d'analyse
- [ ] Répartition A / B conforme au prévu (pas d'écart de répartition anormal)
- [ ] Aucun incident ou changement de produit pendant le test
- [ ] Métrique principale analysée telle que définie en section 3
- [ ] Intervalle de confiance de l'effet reporté, pas seulement la p-value
- [ ] Segments analysés seulement s'ils étaient prévus ; les autres sont des pistes, pas des conclusions
- [ ] Nouveauté : effet comparé entre première et dernière semaine

## 9. Résultat et décision
- Effet observé : [valeur, intervalle de confiance]
- Décision : [...]
- Ce que nous avons appris : [...]
- Prochain test : [...]
```

## Comment le remplir

- Faites valider le plan, daté, avant le lancement. C’est la seule protection réelle contre l’envie de changer de métrique ou de règle une fois les premiers chiffres affichés.
- Choisissez l’effet minimum à détecter selon ce qui justifierait le déploiement, pas selon ce que vous espérez. Un petit effet demande beaucoup plus de trafic : si le calcul donne trois mois, revoyez le test plutôt que la règle.
- Prenez comme unité de randomisation l’entité qui vit l’expérience. Un changement de prix ou de facturation se teste au niveau du compte, sinon deux collègues voient deux prix différents.
- Laissez tourner le test en semaines complètes, même si la taille est atteinte un mardi. Le comportement du lundi n’est pas celui du samedi.
- Rapportez l’intervalle de confiance avec l’effet. « +1,8 point, entre +0,4 et +3,2 » aide à décider ; « significatif » seul ne le fait pas. Le glossaire explique la [significativité statistique](https://bymodule.com/fr/glossaire/significativite-statistique).
- Archivez aussi les tests sans effet : ils évitent de retester la même idée dans six mois.

## Exemple rempli

```markdown
# Plan de test A/B : récapitulatif de commande avant paiement

Produit fictif : Panier Local, plateforme de commande en ligne pour épiceries de quartier.

## 1. Hypothèse
Parce que 31 % des paniers abandonnés le sont sur l'écran de paiement et que plusieurs clients disent au support « ne plus savoir ce qu'ils ont commandé »,
nous pensons qu'afficher le récapitulatif du panier à côté du formulaire de paiement pour les clients mobiles
entraînera plus de commandes payées,
ce que nous mesurerons avec le taux de paiement des sessions arrivées sur l'écran de paiement.

## 3. Métriques
- Principale : sessions avec paiement confirmé ÷ sessions arrivées sur l'écran de paiement, même session.
- Garde-fous : commandes annulées dans l'heure, temps de chargement de l'écran de paiement.

## 5. Taille d'échantillon
- Valeur actuelle : 69 %. Effet minimum : +2 points. Alpha 5 %, puissance 80 %.
- Taille nécessaire : environ 8 200 sessions par variante. Trafic éligible : 5 200 sessions par semaine.

## 6. Durée
4 semaines complètes.

## 7. Règles de décision
Déploiement si l'effet est positif et significatif et si les annulations n'augmentent pas de plus de 0,5 point.
```

---

[Page complète avec FAQ](https://bymodule.com/fr/modeles/plan-test-ab) · [Aller plus loin avec la formation](https://bymodule.com/fr/formations/ab-tests)
