# CLAUDE.md — panorama-esante

Instructions spécifiques à ce projet. Voir `plan-action.md` pour le contexte, la taxonomie et la feuille de route détaillée — ce fichier ne reprend que les règles à appliquer systématiquement dans le code et le contenu.

## Base de connaissances vivante

`plan-action.md` est un document vivant : à compléter/mettre à jour dès qu'une nouvelle question de cadrage se pose, pas seulement en début de projet. Toute nouvelle décision (périmètre, méthodologie, sourçage) s'ajoute dans `plan-action.md`, datée, plutôt que de rester seulement dans l'historique de conversation.

## Règle de sourçage — non négociable

- Chaque affirmation factuelle s'appuie sur un lien 🌐 vers une source officielle (Doctrine du numérique en santé, esante.gouv.fr, Légifrance, CI-SIS, RNIV/INS, textes réglementaires…).
- Ne jamais inventer, extrapoler ou déduire une information (statut d'obligation, responsabilité d'un acteur, chiffre) qui n'est pas explicitement énoncée dans une source citée. En cas de doute : afficher "statut non précisé, se référer à la source officielle" plutôt que de deviner.
- Avant d'écrire qu'une brique est "obligatoire" ou "optionnelle", vérifier le statut d'opposabilité dans la fiche officielle correspondante de la Doctrine du numérique en santé — ne pas le déduire par analogie avec une autre brique.

## Palette de couleurs (orientation lecteur)

Convention reprise du CLAUDE.md global et déjà implémentée dans `1-Projet-FRCore/ref-ins-rniv/site/assets/style.css` :

- 🔵 Bleu `#e8f4f8` / bordure `#0077be` — contenu métier (professionnels de santé, chefs de projet).
- ⚙️ Gris `#f0f0f0` / bordure `#666` — contenu technique (développeurs, intégrateurs).
- 🟠 Orange `#fff9e6` / bordure `#ff9800` — contenu transversal (tous profils) : intros, cas d'usage, bandeau non-officiel.

## Badges obligatoire / recommandé / optionnel

- Toujours par **profil** : éditeur de logiciel/DSI d'une part, établissement/professionnel de santé d'autre part. Un badge par profil concerné, jamais un badge générique appliqué aux deux sans vérification.
- N'afficher un badge que si une source précise explicitement ce statut pour ce profil.

## Version et date

Chaque catégorie/fiche/source citée affiche son numéro de version et sa date de mise à jour telle qu'indiquée par le document source (pattern `doc-version`, cf. `ref-ins-rniv/site`). Objectif : repérer immédiatement un contenu obsolète.

## Temps affichés

- **Temps de lecture** : calcul automatique = nombre de mots du résumé ÷ 200 mots/minute. Ne jamais l'estimer "à la main".
- **Temps d'implémentation** : estimation éditoriale uniquement, toujours accompagnée du libellé explicite "estimation, non officielle". Ne jamais la présenter comme une donnée sourcée.

## Bandeau non-officiel

Présent sur **chaque page** : rappeler que le site n'a aucun caractère officiel et relève d'une démarche exploratoire (POC personnel), sur le modèle du bandeau de `ref-ins-rniv/site`.

## Lien "aller plus loin" plutôt que duplication

Pour chaque sujet : un résumé sourcé propre dans ce repo + un lien de sortie vers la ressource détaillée existante (ex. `catalogue-interop-sante-fr`, futur site INS/RNIV). Ne pas dupliquer de contenu détaillé dans ce repo. Si la ressource cible n'est pas encore publiée publiquement, afficher un état "à venir" plutôt qu'un lien mort ou local.

## Stack technique

Site statique HTML/CSS/JS, sans générateur, hébergé sur GitHub Pages (`github.com/nriss/panorama-esante`). Réutiliser/adapter le gabarit de `1-Projet-FRCore/ref-ins-rniv/site/assets/` comme base de style plutôt que de repartir de zéro.

## Git

Avant toute opération git (init, remote, push, création de repo, changement de branche) : confirmer explicitement avec l'utilisateur le repo et la branche cible. Ne jamais assumer `main` par défaut sans confirmation, même quand l'URL du repo a déjà été donnée.
