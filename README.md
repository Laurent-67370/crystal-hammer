# Prism Smash — version web

Casse-briques rétro jouable dans le navigateur, sur téléphone comme sur ordinateur : 60 tableaux de prismes répartis en six mondes à thème, 10 bonus, des boss, des vers et des formes 3D (cube, pyramide, octaèdre, prisme) à abattre ou à écraser, et quatre modes de jeu : Classique (3 difficultés), Chrono, Survie et Défi du jour, chacun avec son top 20. Un éditeur de tableaux et 14 succès complètent le tout.

**Jouer** : https://laurent-67370.github.io/crystal-hammer/ (version actuelle : **1.34.0**)

Tout tient dans `index.html` (JavaScript et Canvas, sans dépendance ni connexion) : ouvrir le fichier suffit, ou publier le dépôt avec GitHub Pages.

- **Toucher** : glisser pour piloter, toucher pour lancer ou tirer (trois modes dans les réglages) ; un second doigt tire sans lâcher le pilotage. On glisse de préférence dans la zone en bas de l'écran (le pupitre), pour que le doigt ne cache pas le vaisseau : le tutoriel et une astuce le rappellent.
- **Clavier** : flèches ou A / D pour piloter, Espace ou Entrée pour lancer et tirer, P pour la pause, Échap pour revenir.
- **Manette** : croix ou stick, A / X pour lancer et tirer, START pour la pause.
- Français et anglais ; sons synthétisés ; musique originale de style Amiga (« Prism Drive », un module ProTracker lu par un lecteur intégré) ; musique personnelle possible, y compris les modules `.mod` (le fichier reste sur l'appareil).
- **Six mondes à thème** de dix tableaux, chacun avec son paysage et sa musique originale : Grottes de cristal (« Prism Drive »), Abysses, Désert au crépuscule, Ville néon, Volcan et Nébuleuse. En Classique et en Chrono, la musique change en fondu, sans coupure, en entrant dans un nouveau monde ; une musique personnelle n'est jamais remplacée.
- **10 bonus** (dont la balle de feu et le bouclier) et des **cristaux explosifs et trésors** (Défi du jour, Survie, éditeur : lettres `h` et `i` dans les liens).
- **14 succès**, un **boss** tous les dix tableaux du mode Classique, et un **éditeur de tableaux** : on dessine son tableau, on le joue et on le partage par un lien (`?tableau=…`, même format que `LevelCode.kt` de la version Android).
- **Installable comme une application** (icône sur l'écran d'accueil, plein écran, jouable hors connexion) : sur Android, menu de Chrome → « Installer l'application » ; sur iPhone et iPad, Safari → Partager → « Sur l'écran d'accueil » (une bannière l'explique sur l'accueil, trois visites au plus ; l'app installée a sa propre icône, un écran de démarrage et demande à garder la sauvegarde) ; sur ordinateur, icône d'installation dans la barre d'adresse. Le jeu se met à jour tout seul à la visite suivante.
- Série du Défi du jour 🔥 : jours consécutifs avec un défi joué jusqu'au bout, affichée sur l'accueil, en fin de défi et dans le score partagé.
- Partage du score en fin de partie (panneau de partage du système, sinon copie du message), avec un lien qui ouvre le jeu sur le même mode : `?mode=classique`, `chrono`, `survie` ou `defi`.
- **Décor au choix** (Réglages → Affichage) : motifs, atténué (par défaut, plus reposant pour les yeux) ou uni.
- **Six raquettes** (Réglages → Raquettes), purement visuelles (même largeur, mêmes rebonds) : le Vaisseau et le Chat paresseux (qui entrouvre un œil quand la balle arrive, bâille avec l'élargissement et miaule au rebond) dès le départ ; la Disquette, la Chenille de cristal et la Banane en battant les boss des tableaux 10, 20 et 30 du mode Classique ; le Traîneau, édition limitée, en terminant un Défi du jour pendant les fêtes. Comme dans l'application Android ; le choix et les raquettes gagnées font partie de la sauvegarde.
- **Ambiance de Noël** (Réglages → Affichage : auto, oui, non) : du 1er décembre au 6 janvier en automatique, neige, cristaux enneigés, balle en boule de neige, grelots, bonnet sur le vaisseau et le boss, vers en écharpe, et formes 3D déguisées (cadeau, sapin, cristal de glace, sucre d'orge).
- **Défi de Noël** : pendant les fêtes, les trois tableaux du Défi du jour sont des figures de Noël (sapin, bonhomme de neige, cadeau, sucres d'orge, cloche, étoile), trois différentes chaque jour, exactement les mêmes que dans l'application Android.
- Scores, progression et réglages sont enregistrés dans le navigateur ; aucune donnée n'est envoyée.

**Prism Smash est aussi sur le Google Play Store** (application Android, avec les classements mondiaux Google Play Jeux) : https://play.google.com/store/apps/details?id=io.github.laurent67370.prismsmash. Le bouton « Classements mondiaux · Play Store » de l'accueil du jeu web y mène. Les fichiers APK de chaque version restent sur https://github.com/Laurent-67370/prism-smash.

**Version iPhone et iPad (en test)** : le dépôt https://github.com/Laurent-67370/prism-smash-ios embarque cette version web dans une application iOS (Capacitor), jouable hors ligne. En attendant, sur iPhone ou iPad, le jeu s'installe depuis Safari (Partager → « Sur l'écran d'accueil »).
