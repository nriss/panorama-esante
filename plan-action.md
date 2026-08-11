# Plan d'action — Panorama de la e-santé en France

> **Document vivant.** Ce plan est complété et mis à jour au fur et à mesure des questions et décisions, plutôt que figé une fois pour toutes. Toute nouvelle décision de cadrage doit être ajoutée ici (avec sa date) et non gardée uniquement en mémoire de conversation.

## 1. Objectif et principes

Ce site donne une **vision globale de la politique e-santé en France** : pour chaque grand sujet, un résumé synthétique et clair, indiquant ce qui est **obligatoire** et ce qui est **optionnel**, un temps de lecture, une estimation de temps d'implémentation, et des liens vers l'approfondissement.

Trois principes non négociables :

- **Tout doit être sourcé.** Chaque affirmation s'appuie sur un lien vers un texte, un référentiel ou une page officielle. Rien n'est inventé ni extrapolé.
- **Rien d'officiel.** Le site est une initiative personnelle exploratoire (POC), pas une publication de l'ANS, de la DNS ou de tout autre organisme. Un bandeau le rappelle sur chaque page.
- **Base de connaissances incrémentale.** Le site démarre volontairement incomplet (2 sujets en v1) et se complète progressivement, sujet par sujet, dès qu'une question se pose ou qu'un nouveau besoin est identifié — pas de "grand soir" où tout serait rédigé en une fois.

## 2. Référentiel structurant : la Doctrine du numérique en santé

La taxonomie du site s'appuie sur le seul référentiel officiel identifié à ce jour pour structurer l'écosystème du numérique en santé français :

- **Doctrine du numérique en santé 2026** — ANS, mise à jour du 13 mars 2026.
  🌐 https://esante.gouv.fr/doctrine
- 35 fiches thématiques réparties en **6 catégories** :
  1. Règles socles (CI-SIS, PGSSI-S/HDS, CENS)
  2. Services socles – Identité (Carte Vitale, INS, RPPS-FINESS, Pro Santé Connect, iSC)
  3. Services socles – Offre de soins & Orientation (ROR, SI-SAMU, SAS, ViaTrajectoire)
  4. Services socles – Échange & Partage (DMP/Mon espace santé, MSSanté, Ordonnance numérique, HUB Santé, PSIG, Laboé-SI, ORCP, DRIM-M)
  5. Services métiers
  6. Services usagers / autorités sanitaires / données
- **La "Maison de la e-santé"** n'est pas un document distinct : c'est l'infographie qui matérialise cette même doctrine (mentionné explicitement sur la page doctrine). Le site n'a donc **qu'un seul référentiel structurant**, pas deux.
- ⚠️ Le **statut d'opposabilité par fiche** (obligatoire / recommandé / optionnel) n'est pas confirmé au niveau des pages de synthèse consultées — à vérifier fiche PDF par fiche PDF avant d'afficher un badge sur le site (cf. §4 et §8).

## 3. Taxonomie du site

| Catégorie Doctrine 2026 | Sujets panorama correspondants | Statut |
|---|---|---|
| Règles socles | Interopérabilité (CI-SIS) | ✅ v1 |
| Services socles – Identité | INS & RNIV | ✅ v1 |
| Services socles – Identité | ProSantéConnect | ⏳ à venir |
| Services socles – Échange & Partage | Mon Espace Santé & DMP | ⏳ à venir |
| Services socles – Offre de soins & Orientation | (ROR, SAS, ViaTrajectoire…) | ⏳ non planifié |
| Services métiers | — | ⏳ non planifié |
| Services usagers / autorités sanitaires / données | — | ⏳ non planifié |

Les catégories "à venir" ou "non planifiées" restent visibles sur le site (page d'accueil) avec leur statut affiché honnêtement, pour donner la vision globale même quand le contenu détaillé n'est pas encore rédigé.

## 4. Charte éditoriale

- **Sourçage** : chaque paragraphe factuel se termine par un ou plusieurs liens 🌐 vers la source officielle (doctrine, esante.gouv.fr, Légifrance, CI-SIS, référentiels INS/RNIV, textes réglementaires…).
- **Palette de couleurs** (convention personnelle, déjà utilisée dans `1-Projet-FRCore/ref-ins-rniv/site`) :
  - 🔵 Bleu `#e8f4f8` / bordure `#0077be` — contenu métier (professionnels de santé, chefs de projet métier).
  - ⚙️ Gris `#f0f0f0` / bordure `#666` — contenu technique (développeurs, intégrateurs).
  - 🟠 Orange `#fff9e6` / bordure `#ff9800` — contenu transversal (tous profils) : introductions, cas d'usage, bandeau non-officiel.
- **Badges obligatoire / recommandé / optionnel** : affichés **par profil** — éditeur de logiciel/DSI d'une part, établissement/professionnel de santé d'autre part — et **uniquement** quand une source précise explicitement ce statut pour ce profil. À défaut : mention "statut non précisé, se référer à la fiche officielle" (jamais de badge par défaut ou déduit).
- **Version et date** : chaque catégorie et chaque source citée affiche son numéro de version et sa date de mise à jour telle qu'indiquée par le document source (repris du pattern `doc-version` de `ref-ins-rniv/site`), pour repérer immédiatement un contenu obsolète.
- **Temps de lecture** : calcul automatique = nombre de mots du résumé ÷ 200 mots/minute (vitesse de lecture silencieuse standard en français). Formule explicitée sur une page "Méthodologie" du site.
- **Temps d'implémentation** : **estimation éditoriale**, toujours accompagnée du libellé explicite "estimation, non officielle" — jamais présentée comme une donnée sourcée ou officielle.
- **Bandeau non-officiel** : présent sur chaque page, rappelant que le site n'a aucun caractère officiel et relève d'une démarche exploratoire (POC), sur le modèle du bandeau déjà en place dans `ref-ins-rniv/site` ("Ce site reformate le contenu... en cas de doute se référer au PDF source").
- **Lien "aller plus loin" plutôt que duplication** : pour chaque sujet, un résumé sourcé propre + un lien de sortie vers la ressource détaillée existante (catalogue-interop-sante-fr pour l'interopérabilité, futur site public INS/RNIV) — pas de contenu détaillé dupliqué dans ce repo.
- **Vue d'accueil synthétique et graphique** : la page d'accueil ne se limite pas à une liste textuelle des sujets — elle propose une représentation visuelle des 6 catégories de la Doctrine (grille de cartes ou schéma, avec statut disponible/à venir/non planifié par couleur). Cette vue est une **réinterprétation originale** du site, pas une reproduction de l'infographie officielle "Maison de la e-santé" de l'ANS (droits de réutilisation de cette image non vérifiés) — seule la structure texte des 6 catégories, elle-même publique et sourcée, est reprise.

## 5. Cartographie des acteurs (workstream séparé)

Une page transversale listera les principaux acteurs de la e-santé française et leurs responsabilités (ANS, DNS, CNAM/Assurance Maladie, ARS, GIE SESAM-Vitale, industriels/éditeurs, CNIL, HAS…).

⚠️ **À documenter avant rédaction** : contrairement aux sujets techniques (interop, INS/RNIV) déjà bien sourcés dans les projets locaux, cette cartographie nécessite une recherche sourcée dédiée (pages gouvernance / "qui sommes-nous" d'esante.gouv.fr, site de la DNS, textes constitutifs) avant toute rédaction. Ne pas inventer ou déduire des responsabilités par analogie.

## 6. Architecture technique

- **Stack** : site statique HTML/CSS/JS, sans générateur (cohérent avec `catalogue-interop-sante-fr` et `ref-ins-rniv/site`).
- **Base de style** : réutilisation et adaptation du gabarit CSS/JS de `1-Projet-FRCore/ref-ins-rniv/site/assets/` (palette déjà conforme, bandeau non-officiel déjà présent, callouts `.exigence`/`.citation-loi` réutilisables).
- **Hébergement** : GitHub Pages, repo **https://github.com/nriss/panorama-esante**.
- Pas de build step nécessaire dans un premier temps (HTML/CSS/JS servi directement).

## 7. Feuille de route par phases

- **Phase 0 — Initialisation** : ✅ repo GitHub confirmé existant, `git init` sur `main`, premier commit (plan-action.md, CLAUDE.md) poussé sur `https://github.com/nriss/panorama-esante`.
- **Phase 1 — Page d'accueil** : bandeau non-officiel, présentation de la Doctrine du numérique en santé / Maison de la e-santé, **vue synthétique et graphique** des 6 catégories (grille de cartes ou schéma coloré par statut disponible/à venir/non planifié — cf. §4), adaptation du gabarit CSS/JS de `ref-ins-rniv/site`.
- **Phase 2 — Interopérabilité** : résumé sourcé + lien vers `catalogue-interop-sante-fr`.
- **Phase 3 — INS & RNIV** : résumé sourcé + lien vers le futur site détaillé (actuellement non publié — cf. §8).
- **Phase 4 — Cartographie des acteurs** : ✅ recherche sourcée (via GNIUS notamment) et page `acteurs.html` publiées — ANS, DNS, CNAM, ARS, GIE SESAM-Vitale, CNIL, HAS, GNIUS, avec mention explicite des points non confirmés par les sources (rôle exact CNAM/INSi, rôle ARS dans les décisions RNIV).
- **Phase 5 (itération suivante)** : ProSantéConnect, Mon Espace Santé & DMP, puis autres fiches de la doctrine selon les besoins.

## 8. Points de vigilance / dépendances

- Le statut d'opposabilité (obligatoire/recommandé/optionnel) doit être vérifié **fiche par fiche** dans la Doctrine avant d'afficher un badge — ne jamais le déduire.
- Le site détaillé INS/RNIV (`1-Projet-FRCore/ref-ins-rniv/site`) n'est pas encore publié publiquement : le lien "aller plus loin" de la page INS/RNIV devra afficher un état "à venir" tant que ce site n'a pas d'URL publique. Sa publication est un projet distinct, hors périmètre de panorama-esante.
- Toute opération git (init, remote, push, création de repo) nécessite une confirmation explicite du repo et de la branche avant exécution.
