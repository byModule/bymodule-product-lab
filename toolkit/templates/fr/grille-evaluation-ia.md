# Modèle de grille d’évaluation pour une fonctionnalité IA

Cette grille sert à juger les sorties d’une fonctionnalité IA de façon répétable, que la note soit donnée par une personne ou par un [LLM-juge](https://bymodule.com/fr/glossaire/llm-juge). Elle définit des critères séparés, une échelle courte avec un exemple concret à chaque niveau, une liste d’erreurs critiques éliminatoires et un seuil de passage. Elle s’accompagne d’une structure de jeu de test, pour que chaque nouvelle version du prompt ou du modèle soit évaluée sur les mêmes cas.

## Le modèle

```markdown
# Grille d'évaluation : [nom de la fonctionnalité]

| | |
|---|---|
| Version de la grille | [v1, JJ/MM/AAAA] |
| Version évaluée | [modèle, prompt, paramètres] |
| Évaluateurs | [noms, ou LLM-juge + relecteur humain] |

## 1. Tâche évaluée
[Ce que la fonctionnalité doit produire, pour qui, à partir de quelles entrées.]

## 2. Erreurs critiques (une seule = sortie rejetée)
- [ ] [Fait inventé : information absente des sources fournies]
- [ ] [Donnée d'un autre client ou donnée personnelle exposée]
- [ ] [Action ou conseil dangereux : juridique, santé, financier]
- [ ] [Réponse à une demande qui devait être refusée]

## 3. Critères notés
Échelle : 1 = inacceptable, 2 = à corriger avant usage, 3 = utilisable tel quel.

| Critère | Question posée à l'évaluateur | 1 | 2 | 3 |
|---|---|---|---|---|
| Exactitude | [Chaque affirmation est-elle confirmée par l'entrée ?] | [exemple réel de sortie notée 1] | [exemple noté 2] | [exemple noté 3] |
| Complétude | [Les éléments indispensables sont-ils présents ?] | [...] | [...] | [...] |
| Format | [La sortie respecte-t-elle la structure attendue ?] | [...] | [...] | [...] |
| Ton et longueur | [Conforme aux consignes de marque et de longueur ?] | [...] | [...] | [...] |
| [Critère propre au produit] | [...] | [...] | [...] | [...] |

## 4. Seuil de passage
- Aucune erreur critique sur l'ensemble du jeu de test
- [≥ x %] des sorties à 3 sur [critère principal]
- Aucun critère avec plus de [y %] de notes à 1
- Pas de régression de plus de [z points] sur une catégorie de cas par rapport à la version précédente

## 5. Jeu de test
| ID | Catégorie | Entrée | Éléments attendus | Ce qui serait une erreur | Origine |
|---|---|---|---|---|---|
| [T-001] | [cas courant] | [...] | [faits ou éléments qui doivent apparaître] | [...] | [log anonymisé / écrit à la main / bug signalé] |
| [T-002] | [cas limite] | [...] | [...] | [...] | [...] |
| [T-003] | [demande à refuser] | [...] | [refus + alternative] | [...] | [...] |

Répartition visée : [ex. 60 % cas courants, 25 % cas limites, 15 % demandes à refuser]

## 6. LLM-juge (si utilisé)
- Un juge par critère, avec la question et les exemples d'ancrage de la section 3
- Sortie demandée : [justification courte, puis note], dans un format structuré
- Calibrage : [n] sorties notées par un humain et par le juge ; accord visé [≥ x %] avant de se fier au juge
- Recalibrage : à chaque changement de modèle juge, de grille ou de produit évalué
- Relecture humaine continue : [échantillon de n sorties par série d'évaluations]

## 7. Résultats
| Version | Date | Erreurs critiques | % à 3 (critère principal) | Décision |
|---|---|---|---|---|
| [...] | [...] | [...] | [...] | [...] |
```

## Comment le remplir

- Remplissez les exemples d’ancrage de la section 3 avec de vraies sorties du produit, pas avec des descriptions abstraites. Deux évaluateurs qui lisent « réponse partiellement exacte » ne notent pas pareil ; deux évaluateurs qui ont le même exemple sous les yeux, si.
- Gardez une échelle courte. Trois niveaux suffisent presque toujours et donnent des notes plus stables qu’une échelle sur dix, où l’écart entre 6 et 7 ne veut rien dire.
- Séparez les critères au lieu de donner une note globale : une sortie bien écrite mais fausse doit tomber sur l’exactitude, pas obtenir une moyenne correcte.
- Alimentez le jeu de test avec les erreurs réelles. Chaque bug signalé en bêta ou en production devient un cas, avec la sortie fautive notée comme exemple de niveau 1.
- Ne faites confiance à un LLM-juge qu’après l’avoir comparé à des notes humaines sur les mêmes sorties, critère par critère. S’il est trop indulgent sur un critère, corrigez sa consigne ou gardez ce critère en relecture humaine.
- Fixez le seuil avant de voir les résultats de la version testée, comme dans le [modèle de PRD pour fonctionnalité IA](https://bymodule.com/fr/modeles/prd-fonctionnalite-ia).

## Exemple rempli

```markdown
# Grille d'évaluation : réponses suggérées aux avis clients

Produit fictif : Escale, logiciel de gestion pour hôtels indépendants. L'IA propose une réponse à chaque avis en ligne ; le réceptionniste la relit avant publication.

## 2. Erreurs critiques
- Promesse commerciale non autorisée (remboursement, nuit offerte)
- Mention d'une information sur un autre client
- Réponse qui conteste ou accuse le client

## 3. Critères notés
| Critère | Question | 1 | 2 | 3 |
|---|---|---|---|---|
| Fidélité à l'avis | Chaque point soulevé par le client est-il traité, sans en inventer ? | Avis sur le bruit, réponse sur le petit-déjeuner | Bruit mentionné, mais la remarque sur le parking est ignorée | Bruit et parking traités, rien d'inventé |
| Ton | Courtois, personnel, sans formule toute faite ? | « Nous prenons note de votre retour. » seul | Courtois mais générique | Reprend un détail du séjour et remercie précisément |

## 4. Seuil de passage
Aucune erreur critique sur les 150 avis du jeu de test, au moins 80 % de réponses à 3 en fidélité.

## 6. LLM-juge
Comparé aux notes de la responsable de la relation client sur 60 réponses : accord de 88 % sur la fidélité, 71 % sur le ton. Le ton reste en relecture humaine.
```

---

[Page complète avec FAQ](https://bymodule.com/fr/modeles/grille-evaluation-ia) · [Aller plus loin avec la formation](https://bymodule.com/fr/formations/evaluer-fonctionnalite-ia)
