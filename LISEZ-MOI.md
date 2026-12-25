# Watchlist

Appli de suivi d'animés, séries et films.

## La mettre en ligne (GitHub Pages)
1. Crée un dépôt public sur GitHub, par exemple `watchlist`.
2. Ajoute tous les fichiers de ce dossier à la racine du dépôt.
3. Settings, puis Pages : choisis la branche `main` et le dossier `/ (root)`.
4. Ouvre l'adresse donnée, puis « Ajouter à l'écran d'accueil ».

## Les affiches et les sorties
Elles arrivent toutes seules, sans clé : AniList pour les animés, TVmaze pour les séries, Wikipédia pour les films.
La première fois, laisse l’appli ouverte environ 5 minutes. Ensuite elle revérifie chaque titre à son rythme : 1 jour (diffusion ou suite annoncée), 3 jours (en cours), 7 jours (le reste), 30 jours (films sortis). Bouton en haut à droite : « Tout revérifier sur internet ».
Une affiche est fausse ? Ouvre la fiche, puis « Mauvaise affiche ou mauvais titre ? ».
Avec une clé TMDB gratuite (Réglages), les affiches passent en français.

## Relier PC et téléphone
Dans l'appli : bouton en haut à droite, puis « Relier mes appareils ». Colle la même clé GitHub sur chaque appareil.
La clé reste dans le navigateur. Ne l'écris jamais dans ces fichiers.

## Relier l'extension Autoplay
Autoplay 2.29.32 (PC) ou 2.31.29 (téléphone), ou plus récent : Options, « Relier à Watchlist », même clé GitHub. Relie l'appli en premier.
Chaque épisode vu à 90 % est noté dans le Gist. L'appli le lit et avance toute seule.

## Mes sites
Réglages, puis « Mes sites » : tes sites pour les animés, les séries et les films, avec un préféré pour chaque type.
Un site a changé d'adresse ? « Remplacer », colle la nouvelle, et tous ses titres suivent. Si tu regardes un épisode à la nouvelle adresse avec Autoplay, l'appli te le propose toute seule.
Dans la fenêtre d'Autoplay, « utiliser ce site pour » ajoute le site ouvert et en fait le préféré.
Les adresses restent dans ton navigateur et ton Gist, jamais dans ces fichiers.

## Ce que l'extension Autoplay écrit dans le Gist
Fichier `pc.json` (Chrome) ou `telephone.json` (Firefox) :

    { "updatedAt": 1798000000000,
      "items": [ { "title": "Dr. Stone", "type": "anime", "s": 4, "ep": 9,
                   "url": "https://…/9", "next": "https://…/10", "at": 1798000000000 } ],
      "sites": [ { "url": "https://…", "type": "anime", "at": 1798000000000 } ] }

`type` : anime, serie ou film. Les dates sont en millisecondes.
