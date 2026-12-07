# Modèle de prompt et 10 prompts prêts pour Product Manager

Ce modèle contient une structure de [prompt](https://bymodule.com/fr/glossaire/prompt) en six blocs, puis dix prompts prêts à l’emploi pour les tâches qu’un Product Manager répète chaque semaine : synthèse d’entretiens, revue de PRD, critères d’acceptation, notes de version, question de données traduite en SQL. Chaque prompt précise le contexte à fournir, le format de sortie et ce que le modèle doit faire quand une information manque. Remplacez les crochets, collez vos documents, puis vérifiez la sortie avant de la réutiliser.

## Le modèle

```markdown
# Structure de prompt réutilisable

1. Rôle et contexte : Tu aides [rôle] chez [entreprise, produit en une phrase, utilisateurs].
2. Tâche : [verbe d'action + livrable précis].
3. Matériau : Voici [document, données, notes], entre les balises <source> et </source>.
4. Règles : Appuie-toi uniquement sur le matériau fourni. Si une information manque, écris « À confirmer » au lieu de la supposer. [Autres règles : ton, langue, longueur.]
5. Format de sortie : [structure exacte : titres, tableau, liste, nombre d'éléments maximum].
6. Exemple : [un exemple court de bonne sortie, si vous en avez un].

# Prompts prêts à l'emploi

## 1. Synthèse d'entretiens utilisateurs
Voici [n] transcriptions anonymisées d'entretiens avec [segment] sur [thème]. Liste les comportements observés chez au moins deux personnes, avec pour chacun le nombre de personnes concernées et une citation exacte par personne. Sépare les faits des opinions. Ne propose aucune solution.

## 2. Revue de PRD avant la réunion d'équipe
Relis ce PRD comme un développeur senior sceptique. Liste les 10 questions qu'il poserait, classées par risque pour la livraison, en citant le passage concerné. Termine par les sections manquantes.

## 3. Critères d'acceptation
À partir de cette user story et de ces règles métier, rédige les critères d'acceptation en Étant donné / Quand / Alors : cas nominal, chaque règle, au moins deux cas d'erreur. Liste à part les questions que la story laisse ouvertes.

## 4. Notes de version
Voici la liste des changements livrés ce [sprint, mois] : [liste ou titres de tickets]. Rédige des notes de version pour [utilisateurs finaux / équipe commerciale] : 5 points maximum, chacun commence par le bénéfice pour l'utilisateur, aucun jargon technique. Ignore les changements invisibles pour eux.

## 5. Veille concurrentielle
Voici [pages, notes de version, avis] de [concurrent]. Résume dans un tableau : changement, date, public visé, ce que cela dit de leur stratégie, impact possible pour [notre produit]. Indique pour chaque ligne la source exacte. N'ajoute aucune information extérieure au matériau fourni.

## 6. Question de données vers SQL
Voici le schéma des tables : [tables, colonnes, types]. Écris une requête SQL ([moteur]) qui répond à : [question]. Explique chaque étape en une ligne, puis liste les hypothèses que tu as faites sur les données.

## 7. Analyse des retours clients
Voici [n] retours clients (tickets, avis, réponses à une enquête). Regroupe-les en 5 à 8 thèmes, en indiquant combien de retours chacun regroupe, plus deux citations. Signale les retours qui ne rentrent dans aucun thème.

## 8. Préparation d'un arbitrage
Je dois choisir entre [option A] et [option B] pour [objectif]. Contexte : [contraintes, données]. Présente les arguments pour et contre chaque option, les informations qui manquent pour décider et la question à poser à [décideur].

## 9. Message aux parties prenantes
Rédige un point d'avancement de 150 mots maximum pour [public] sur [projet] : ce qui est fait, ce qui bloque, la décision attendue d'eux, la prochaine étape. Ton factuel, sans enjoliver.

## 10. Guide d'entretien
Prépare un guide d'entretien de 30 minutes avec [segment] pour comprendre [comportement]. Seulement des questions ouvertes, portant sur des situations vécues, aucune question qui suggère une solution, et trois relances génériques.
```

## Comment le remplir

- Commencez par le bloc « Matériau » : la qualité de la sortie tient d’abord au matériau collé. Un prompt précis sur un contexte vide produit un texte plausible et inutile.
- Gardez la règle « À confirmer » dans tous vos prompts. Elle réduit les [réponses inventées](https://bymodule.com/fr/glossaire/hallucination-llm) et signale les points à vérifier.
- Ajoutez un exemple de bonne sortie dès que vous en avez un : c’est souvent plus efficace qu’un paragraphe de consignes. Le glossaire explique le [few-shot prompting](https://bymodule.com/fr/glossaire/few-shot-prompting).
- Retirez noms, e-mails et données clients avant de coller des transcriptions ou des tickets, et vérifiez la politique de votre entreprise sur les outils autorisés.
- Vérifiez systématiquement chiffres et citations dans le document d’origine, et exécutez la requête SQL sur un petit échantillon avant de partager un résultat.
- Quand un prompt revient chaque semaine, enregistrez-le dans les instructions permanentes de votre assistant ou transformez-le en skill, avec vos corrections habituelles intégrées.

## Exemple rempli

```markdown
## Prompt 6 rempli : question de données vers SQL

Produit fictif : Fourchette, application de commande de repas pour cantines d'entreprise.

Tu aides la PM de Fourchette, application de commande de repas utilisée par les salariés de 120 entreprises clientes.

Voici le schéma des tables (PostgreSQL) :
- commandes (id, salarie_id, entreprise_id, cree_le timestamp, statut texte : payee, annulee, remboursee, montant_centimes)
- entreprises (id, nom, date_debut_contrat date)

Écris une requête SQL qui répond à : « Pour chaque entreprise, quelle part des commandes du mois dernier a été annulée ? » Explique chaque étape en une ligne, puis liste les hypothèses que tu as faites sur les données.

## Extrait de la sortie attendue

1. On filtre les commandes du mois dernier sur cree_le.
2. On compte, par entreprise, toutes les commandes et celles au statut annulee.
3. On divise et on trie de la part la plus élevée à la plus faible.

Hypothèses à confirmer :
- Les commandes remboursees ne sont pas comptées comme annulées.
- « Mois dernier » s'entend en heure de Paris, alors que cree_le est peut-être en UTC.
- Une entreprise sans commande ce mois-là n'apparaît pas dans le résultat.
```

---

[Page complète avec FAQ](https://bymodule.com/fr/modeles/prompts-product-manager) · [Aller plus loin avec la formation](https://bymodule.com/fr/formations/apprendre-a-prompter)
