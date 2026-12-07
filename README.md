# Simulateur trading

Appli d'entraînement au trading sur ton modèle : OTE Fibonacci, FVG, order blocks 1m / 15m, profil de volume (POC / VAH / VAL), RSI 14 ou Ultimate RSI.

Marchés : or (XAUUSD), forex (EURUSD, GBPUSD, USDJPY), indices (NAS100, US30, GER40), Bitcoin (BTCUSD) et pétrole (USOIL). Chaque marché a sa volatilité, ses mèches, ses séances, ses news, son spread, ses unités (pips ou points) et sa taille de contrat. Les distances de tes règles sont réglées en points de l'or et s'adaptent à chaque marché.

## Ce qu'elle fait

- **Choix du marché** en touchant le symbole en haut à gauche (ou au hasard selon Réglages › Marchés).
- **Graphique façon TradingView** (sombre ou clair), unités 1m / 5m / 15m, zoom (seul le graphique zoome, pas la page), déplacement, indicateurs à afficher ou masquer.
- **Croix et mesure** : appui long sur le graphique pour la croix prix / temps, puis glisse pour mesurer (écart, %, pips / pts, bougies, durée, R). Sur PC : Maj + glisser.
- **Replay bougie par bougie** : lecture, pause, +1 bougie, vitesse ×1 à ×8, arrêt au point de décision.
- **Prise de trade comme sur TV** : Vendre / Acheter, ordre au marché, limite ou stop, outil position longue / courte sur le graphique. Chaque ligne (Entrée, SL, TP1, TP2) a sa poignée et bouge seule, le cadre déplace tout ; prix tapés ou réglés avec − / +. Lots calculés sur un capital fictif et un risque en %.
- **Gestion en direct** : pendant le replay, glisse le SL ou les TP (et l'entrée tant que l'ordre attend).
- **Après validation** : la suite défile, pauses aux moments clés (+1 R touché, TP1, près de l'objectif) avec SL → BE / Clôturer / Laisser courir, avance rapide.
- **Notation règle par règle** (ta décision, pas le résultat) et **note de ta gestion** comparée à « laisser faire », « BE dès +1 R » et « tout fermer au TP1 ». La correction analyse le trade que tu as pris (même dans l'autre sens que le setup prévu), tient compte d'un SL remonté au BE, note le TP2 et dit s'il a été atteint, atteint après ta sortie ou manqué.
- **Pas de trade** (noté) et **Passer** (sans note).
- **Journal** (revoir le graphique, rejouer, note), **stats** par règle, par setup, courbe du résultat, gestion.
- **Graphiques réels** : import CSV MT5, MT4 ou TradingView (M1 conseillé), marché reconnu d'après le nom du fichier. Les fichiers restent sur l'appareil.
- **Réglages** : toutes les valeurs du modèle, fréquence des setups, compte fictif, spread, pauses, replay.
- **Synchro Google Sheets** du journal et des réglages entre téléphone et PC, avec la même connexion Google que Mes Finances.

## Mise en ligne sur GitHub Pages

1. Sur github.com (compte petitpied23), crée un dépôt public nommé `simulateur-trading`.
2. « Add file › Upload files » : dépose tous les fichiers de ce dossier (index.html, manifest.webmanifest, sw.js, les 4 icônes, ce README), puis « Commit changes ».
3. « Settings › Pages » : Source « Deploy from a branch », branche `main`, dossier `/ (root)`, « Save ».
4. Après une minute, l'appli est sur **https://petitpied23.github.io/simulateur-trading/**
5. Téléphone : ouvre ce lien dans Safari (iPhone) ou Chrome (Android), puis « Sur l'écran d'accueil » / « Installer l'application ».

## Google Sheets

L'appli est sur la même adresse que Mes Finances (petitpied23.github.io) : l'identifiant client Google est repris tout seul s'il est enregistré dans Mes Finances sur le même appareil, et l'origine est déjà autorisée dans Google Cloud.

1. Réglages › Google Sheets › **Créer** (ou colle le lien d'un tableau existant).
2. **Se connecter et synchroniser**. Ensuite le bouton ↻ en haut à droite synchronise, et l'envoi est automatique après chaque exercice tant que la connexion est active.
3. Sur l'autre appareil : même lien de tableau, puis synchroniser. Le journal est fusionné (rien n'est écrasé), les suppressions suivent.

Onglets du tableau : « Journal » (une ligne lisible par exercice + une colonne Données) et « Réglages ».

## Mettre à jour

Remplace les fichiers dans le dépôt (Upload files). Si tu changes une icône ou le manifeste, augmente le numéro `CACHE` dans sw.js.
