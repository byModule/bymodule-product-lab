# Modèle de plan de tracking : événements, propriétés, recette

Un plan de tracking est la liste partagée des événements que votre produit envoie à votre outil d’[analytics produit](https://bymodule.com/fr/glossaire/analytics-produit) : leur nom, leurs propriétés, le moment exact où ils partent et qui en est responsable. Ce modèle part des questions à trancher, fixe une convention de nommage, puis décrit chaque événement assez précisément pour qu’un développeur l’implémente sans vous demander et qu’une recette le vérifie. Il inclut les règles sur les données personnelles.

## Le modèle

```markdown
# Plan de tracking : [produit ou périmètre]

| | |
|---|---|
| Responsable du plan | [Prénom Nom] |
| Outil d'analytics | [nom de l'outil, projet ou environnement] |
| Version | [v1.0, JJ/MM/AAAA] |

## 1. Questions à trancher
| Question produit | Indicateur | Événements nécessaires |
|---|---|---|
| [ex. Où les nouveaux comptes abandonnent-ils la configuration ?] | [taux de passage par étape] | [compte_cree, etape_configuration_terminee] |

## 2. Convention de nommage
- Événements : [objet_verbe au passé, snake_case, en français ou en anglais mais une seule langue : ex. projet_cree, facture_exportee]
- Propriétés : [snake_case, unité dans le nom si besoin : duree_secondes, montant_centimes]
- Interdit : [majuscules, espaces, noms d'écran dans le nom de l'événement, valeurs variables dans le nom]

## 3. Propriétés communes (envoyées avec chaque événement)
| Propriété | Type | Exemple | Description |
|---|---|---|---|
| user_id | texte | [u_8f2a] | [identifiant interne, jamais l'e-mail] |
| account_id | texte | [a_19c] | [compte ou organisation] |
| plateforme | liste | [web / ios / android] | [...] |
| version_app | texte | [4.12.0] | [...] |

## 4. Événements
| Événement | Déclencheur exact | Propriétés (type, valeurs possibles) | Côté | Responsable | Statut |
|---|---|---|---|---|---|
| [objet_verbe] | [ex. après la réponse 200 du serveur, pas au clic] | [nom (type) : valeurs] | [client / serveur] | [équipe ou personne] | [À faire / En recette / En prod] |
| [...] | [...] | [...] | [...] | [...] | [...] |

## 5. Identité
- Avant connexion : [identifiant anonyme, durée de conservation]
- À la connexion : [comment l'identifiant anonyme est rattaché au user_id]
- Comptes à plusieurs utilisateurs : [propriété ou groupe utilisé]

## 6. Vie privée
- Données interdites dans les propriétés : [e-mail, nom, téléphone, texte libre saisi par l'utilisateur, données de santé]
- Consentement : [événements envoyés avant consentement ou non, outil de gestion du consentement]
- Conservation : [durée, suppression sur demande]

## 7. Recette
- [ ] Chaque événement apparaît une seule fois par action dans l'outil de débogage
- [ ] Les propriétés ont le bon type et aucune valeur vide inattendue
- [ ] Les événements serveur et client ne font pas doublon
- [ ] Aucune donnée personnelle dans les propriétés
- [ ] Les indicateurs de la section 1 se calculent à partir des données de recette

## 8. Historique des changements
| Date | Changement | Raison | Impact sur les tableaux de bord |
|---|---|---|---|
| [...] | [...] | [...] | [...] |
```

## Comment le remplir

- Partez des questions de la section 1, pas d’une liste d’écrans. Un événement qui ne sert aucune question coûte du temps de développement et pollue les analyses.
- Décrivez le déclencheur au moment près : « au clic » et « après confirmation du serveur » produisent des chiffres différents. Pour un paiement ou une création de compte, préférez l’événement côté serveur.
- Mettez les variations dans les propriétés, pas dans le nom : `export_lance` avec `format: pdf` plutôt que `export_pdf_lance`. Sinon, chaque nouveau format crée un événement et casse vos [entonnoirs](https://bymodule.com/fr/glossaire/entonnoir-de-conversion).
- Donnez à chaque propriété un type et une liste de valeurs possibles quand elle est fermée. La recette peut alors détecter « PDF », « pdf » et « Pdf » avant qu’ils ne coupent vos chiffres en trois.
- Faites relire la section 6 par la personne en charge des données personnelles avant l’implémentation, pas après la mise en production.
- Tenez l’historique des changements : quand un indicateur décroche, c’est le premier endroit où chercher.

## Exemple rempli

```markdown
# Plan de tracking : onboarding

Produit fictif : Tablo, outil de suivi de projets pour agences de communication.

## 1. Questions à trancher
| Question produit | Indicateur | Événements nécessaires |
|---|---|---|
| Combien de nouveaux comptes créent un premier projet le jour même ? | Taux d'activation J0 | compte_cree, projet_cree |
| Le modèle de projet proposé est-il utilisé ? | Part des projets créés depuis un modèle | projet_cree (propriété source) |

## 4. Événements
| Événement | Déclencheur exact | Propriétés | Côté | Responsable | Statut |
|---|---|---|---|---|---|
| compte_cree | Compte enregistré en base, après vérification de l'e-mail | methode (liste : email, google, sso) | serveur | Équipe Accès | En prod |
| projet_cree | Réponse 201 de l'API de création de projet | source (liste : vide, modele, import), nb_taches (entier) | serveur | Équipe Projets | En recette |
| invitation_envoyee | Invitation enregistrée, une fois par personne invitée | role_invite (liste : admin, membre, client) | serveur | Équipe Accès | À faire |

## 6. Vie privée
L'adresse de la personne invitée n'est jamais envoyée : seul son rôle l'est. Aucun nom de projet dans les propriétés, il peut contenir le nom d'un client de l'agence.
```

---

[Page complète avec FAQ](https://bymodule.com/fr/modeles/plan-de-tracking) · [Aller plus loin avec la formation](https://bymodule.com/fr/formations/analytics-produit)
