# Modèle de post-mortem pour un incident de fonctionnalité IA

Ce modèle sert à analyser un incident sur une fonctionnalité IA : réponses fausses ou inappropriées, coût qui s’emballe, latence, fuite de données, agent qui agit hors de son périmètre. Il suit le principe du post-mortem « sans blâme », centré sur le système et pas sur les personnes, et ajoute ce que les incidents IA ont de particulier : une cause qui peut venir du modèle, des données, du prompt ou de l’infrastructure, et des erreurs qui passent souvent inaperçues faute de [garde-fous](https://bymodule.com/fr/glossaire/garde-fous-ia) et de signal d’alerte.

## Le modèle

```markdown
# Post-mortem : [titre factuel, ex. réponses en anglais pour les clients francophones]

| | |
|---|---|
| Date de l'incident | [JJ/MM/AAAA, heure de début → heure de fin] |
| Gravité | [S1 / S2 / S3, selon votre échelle] |
| Rédaction | [Prénom Nom] |
| Relecture | [équipes concernées] |
| Statut | [Brouillon / Revu / Actions closes] |

## 1. Résumé
[3 à 5 phrases : ce qui s'est passé, qui a été touché, combien de temps, comment c'est résolu.]

## 2. Impact
- Utilisateurs touchés : [nombre ou part, segments]
- Sorties concernées : [nombre de réponses, actions ou documents produits pendant l'incident]
- Conséquences : [erreurs transmises à des clients, actions exécutées à tort, coût supplémentaire, données exposées]
- Ce qui a été fait pour les personnes touchées : [correction, message, geste commercial]

## 3. Chronologie
| Heure | Événement | Source |
|---|---|---|
| [hh:mm] | [changement déployé : prompt, modèle, données, code] | [déploiement, journal de modifications] |
| [hh:mm] | [premier signe : alerte, ticket, message interne] | [...] |
| [hh:mm] | [incident reconnu, responsable désigné] | [...] |
| [hh:mm] | [mesure d'atténuation : désactivation, retour à la version précédente] | [...] |
| [hh:mm] | [retour à la normale vérifié] | [...] |

## 4. Détection
- Comment l'incident a été repéré : [alerte automatique / évals en continu / signalement client / par hasard]
- Délai entre le début et la détection : [...]
- Ce qui aurait permis de le voir plus tôt : [...]

## 5. Causes
| Couche | Question | Constat |
|---|---|---|
| Modèle | [Changement de version, de fournisseur ou de paramètres ?] | [...] |
| Prompt | [Modification de consigne, d'exemple, de format de sortie ?] | [...] |
| Données | [Source de contexte modifiée, obsolète, mal indexée, contenu malveillant ?] | [...] |
| Infrastructure | [Délai d'attente, limite de débit, cache, coupure d'un service ?] | [...] |
| Produit | [Cas d'usage non prévu, garde-fou absent, validation humaine contournée ?] | [...] |
| Évaluation | [Le jeu de test couvrait-il ce cas ? Pourquoi n'a-t-il rien vu ?] | [...] |

Cause principale : [une phrase]
Facteurs aggravants : [...]

## 6. Ce qui a bien fonctionné
- [ex. le coupe-circuit a permis de désactiver la fonctionnalité en 4 minutes]

## 7. Actions
| Action | Type | Responsable | Échéance | Suivi |
|---|---|---|---|---|
| [ajouter les cas de l'incident au jeu d'évaluation] | Prévention | [...] | [...] | [ticket] |
| [alerte sur la langue des réponses] | Détection | [...] | [...] | [...] |
| [retour arrière du prompt en un clic] | Atténuation | [...] | [...] | [...] |

## 8. Enseignements
- [Ce que l'équipe fera différemment, au-delà des actions ci-dessus]
```

## Comment le remplir

- Écrivez la chronologie à partir des traces et des messages horodatés, pas de mémoire. Les écarts entre « ce qu’on croyait » et « ce qui s’est passé » sont souvent la partie la plus utile.
- Décrivez les décisions sans nommer de coupable : « le prompt a été déployé sans passer le jeu d’évaluation » plutôt que « X a déployé sans tester ». La question est pourquoi le système l’a permis.
- Parcourez toutes les lignes de la section 5, même quand la cause semble évidente. Un incident IA combine souvent deux couches, par exemple un changement de données et un jeu d’évaluation qui ne couvrait pas ce cas.
- Mesurez l’impact en sorties concernées, pas seulement en minutes d’indisponibilité : une fonctionnalité IA peut rester disponible tout en produisant des [réponses inventées](https://bymodule.com/fr/glossaire/hallucination-llm).
- Donnez à chaque action un responsable, une échéance et un ticket. Prévoyez au moins une action de détection : la plupart des incidents IA sont repérés trop tard.
- Ajoutez systématiquement les cas de l’incident au jeu d’évaluation, pour que la même erreur fasse échouer la prochaine version avant sa mise en production.

## Exemple rempli

```markdown
# Post-mortem : l'assistant de réservation annonce des créneaux déjà pris

Produit fictif : Cabinet Plus, logiciel d'agenda pour cabinets de kinésithérapie. Un assistant répond aux patients par messagerie et propose des créneaux.

## 1. Résumé
Pendant 5 h 20, l'assistant a proposé des créneaux déjà réservés dans 18 cabinets. 64 patients se sont présentés à un rendez-vous inexistant ou ont reçu une annulation. La fonctionnalité a été désactivée puis rétablie après correction du cache.

## 3. Chronologie
| Heure | Événement |
|---|---|
| 08:10 | Mise en production d'un cache sur l'outil de lecture des agendas |
| 10:42 | Premier ticket d'un cabinet : « deux patients au même créneau » |
| 13:05 | Troisième ticket, incident déclaré |
| 13:30 | Assistant désactivé pour tous les cabinets |

## 5. Causes
| Couche | Constat |
|---|---|
| Infrastructure | Le cache gardait l'agenda 6 heures au lieu de 60 secondes |
| Produit | L'assistant confirmait le créneau sans revérifier sa disponibilité au moment de la réservation |
| Évaluation | Les scénarios de test utilisaient un agenda figé, jamais modifié pendant le test |

## 7. Actions
| Action | Type | Responsable | Échéance |
|---|---|---|---|
| Vérification de disponibilité juste avant chaque confirmation | Prévention | Équipe Agenda | 2 semaines |
| Alerte si plus de 2 conflits de réservation par heure | Détection | Équipe Plateforme | 1 semaine |
```

---

[Page complète avec FAQ](https://bymodule.com/fr/modeles/post-mortem-incident-ia) · [Aller plus loin avec la formation](https://bymodule.com/fr/formations/production-monitoring-ia)
