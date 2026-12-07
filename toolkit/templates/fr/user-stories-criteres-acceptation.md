# Modèle de user story avec critères d’acceptation

Une [user story](https://bymodule.com/fr/glossaire/user-story) dit qui a besoin de quoi et pourquoi ; ses [critères d’acceptation](https://bymodule.com/fr/glossaire/criteres-d-acceptation) disent ce qui doit être vrai pour la considérer comme livrée. Ce modèle réunit les deux, avec les règles métier, les cas limites et une définition de terminé. Il est écrit pour être relu en affinage par l’équipe, puis confié tel quel à un développeur ou à un agent de code, absent de cette discussion.

## Le modèle

```markdown
# [ID-123] [Titre court : verbe + objet, ex. Exporter ses factures en PDF]

## Story
**En tant que** [rôle précis, pas « utilisateur » : ex. gérant d'une boutique avec 2 à 10 salariés]
**je veux** [action, sans solution technique]
**afin de** [bénéfice observable pour cette personne]

## Contexte
- Pourquoi maintenant : [preuve : verbatim, ticket support, chiffre]
- Lien : [PRD, maquette, discussion]
- Hors périmètre : [ce que cette story ne fait pas, et la story qui s'en charge si elle existe]

## Règles métier
- R1 : [règle vérifiable, ex. seules les factures payées sont exportables]
- R2 : [limite chiffrée, ex. 200 factures maximum par export]
- R3 : [droits : qui peut faire l'action, qui ne peut pas]

## Critères d'acceptation
### CA1 : [cas nominal]
- **Étant donné** [état de départ précis : données, rôle, écran]
- **Quand** [une seule action de l'utilisateur]
- **Alors** [résultat observable : ce qui s'affiche, ce qui est enregistré, ce qui est envoyé]

### CA2 : [variante ou règle R1]
- **Étant donné** [...]
- **Quand** [...]
- **Alors** [...]

### CA3 : [erreur : donnée manquante, droit insuffisant, service indisponible]
- **Étant donné** [...]
- **Quand** [...]
- **Alors** [message affiché, mot pour mot si possible, et état du système inchangé]

## Cas limites
| Situation | Comportement attendu |
|---|---|
| [liste vide] | [...] |
| [volume maximal atteint ou dépassé] | [...] |
| [double clic, action répétée] | [...] |
| [connexion perdue pendant l'action] | [...] |
| [caractères spéciaux, autre langue, fuseau horaire] | [...] |

## Données et suivi
- Événement analytics : [nom_evenement, propriétés]
- Données créées ou modifiées : [table ou objet, champ]

## Définition de terminé
- [ ] Tous les critères d'acceptation passent, avec un test automatisé pour chacun quand c'est possible
- [ ] Cas limites vérifiés
- [ ] Textes relus (libellés, messages d'erreur)
- [ ] Événement analytics visible en recette
- [ ] Revue de code faite, déployé en recette
- [ ] [Critère propre à l'équipe : accessibilité, documentation, feature flag]

## Questions ouvertes
- [Question] → [qui tranche, avant quand]
```

## Comment le remplir

- Écrivez une seule action dans chaque « Quand ». Si un critère en contient deux, il teste deux comportements : coupez-le en deux critères.
- Rédigez chaque « Alors » comme quelque chose qu’on peut constater sans vous demander : un texte affiché, une valeur enregistrée, un e-mail reçu. « Ça fonctionne correctement » ne se vérifie pas.
- Commencez par le cas nominal, puis, pour chaque règle métier, décrivez le comportement attendu quand elle est enfreinte. Les erreurs sont les critères que les agents de code inventent le plus souvent à votre place.
- Gardez la story assez petite pour être livrée en quelques jours. Au-delà de six ou sept critères, il y a souvent deux stories.
- Quand la story part chez un agent de code, ajoutez les fichiers concernés et les commandes de test : il les cherchera sinon, et pas toujours au bon endroit. Le guide [écrire une spec pour agent IA](https://bymodule.com/fr/guides/spec-agent-ia) détaille ce complément.
- Distinguez les critères d’acceptation, propres à la story, de la [définition de terminé](https://bymodule.com/fr/glossaire/definition-of-done), commune à toutes les stories de l’équipe. Ne recopiez pas la seconde dans les premiers.

## Exemple rempli

```markdown
# [FAC-212] Exporter ses factures en PDF

Produit fictif : Comptoir, logiciel de caisse pour commerçants.

## Story
**En tant que** gérant d'une boutique qui prépare sa déclaration de TVA
**je veux** télécharger en un seul fichier les factures d'une période
**afin de** les transmettre à mon expert-comptable sans les ouvrir une par une

## Règles métier
- R1 : seules les factures au statut « payée » ou « avoir » sont exportées.
- R2 : 200 factures maximum par export.
- R3 : les rôles Gérant et Comptable peuvent exporter ; le rôle Vendeur ne voit pas le bouton.

## Critères d'acceptation
### CA1 : export d'une période
- **Étant donné** un gérant avec 48 factures payées en mars
- **Quand** il choisit « Mars » et clique sur « Exporter en PDF »
- **Alors** il télécharge un fichier « factures-mars.pdf » de 48 pages, triées par date croissante

### CA2 : limite dépassée
- **Étant donné** 260 factures payées sur la période choisie
- **Quand** il clique sur « Exporter en PDF »
- **Alors** le message « 260 factures sélectionnées, 200 au maximum par export. Réduisez la période. » s'affiche et aucun fichier n'est généré

## Cas limites
| Situation | Comportement attendu |
|---|---|
| Aucune facture sur la période | Bouton désactivé, texte « Aucune facture payée sur cette période » |
| Double clic sur le bouton | Un seul fichier généré |
```

---

[Page complète avec FAQ](https://bymodule.com/fr/modeles/user-stories-criteres-acceptation) · [Aller plus loin avec la formation](https://bymodule.com/fr/formations/specs-devs-agents)
