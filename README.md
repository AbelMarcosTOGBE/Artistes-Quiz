# Projet Flutter – Mini Jeu

# Membres du groupe

- TOGBE Sènouvo Abel Marcos
- OCKEY Miracle
- ATANDA Oulphath


# Thème choisi
Artistes

Notre jeu est basé sur la reconnaissance d'artistes musicaux internationaux, notamment issus du Rap FR, de l'Afro et du R&B.


# Description du jeu

Le joueur doit cliquer sur l'image du bon artiste parmi 25 images affichées à l'écran dans une grille 5×5.

Le nom de l'artiste à trouver est affiché en haut de l'écran. Le joueur doit identifier la bonne photo avant que le chronomètre n'atteigne zéro. Après chaque réponse, la grille se mélange automatiquement et un nouvel artiste est demandé. Si le temps est écoulé, la partie se termine et le score final est affiché.

Le jeu propose trois niveaux de difficulté :
- Facile : 15 secondes par question, +10 pts par bonne réponse
- Moyen : 8 secondes par question, +15 pts par bonne réponse
- Difficile : 3 secondes par question, +20 pts par bonne réponse

Une mauvaise réponse retire 5 points au score.


# Modifications réalisées 

- Changement complet du thème visuel (fond dégradé violet/noir, couleurs néon)
- Remplacement des 9 images de base par 25 artistes musicaux
- Passage de la grille 3×3 à une grille 5×5
- Ajout d'un système de niveaux (Facile / Moyen / Difficile)
- Ajout d'un chronomètre par question avec changement de couleur (vert → orange → rouge)
- Ajout d'un écran de fin de partie avec score final
- Ajout du mélange automatique de la grille après chaque réponse
- Correction du bug d'affichage (la bordure verte ne révèle plus la réponse avant le clic)
- Ajout des messages "BRAVO" et "ERREUR" après chaque réponse
- Ajout d'un système de meilleur score par niveau
- Amélioration des textes, couleurs et organisation de l'interface
- Modification du"À propos" en y ajoutant les détails du jeu et la liste des artistes


# Difficultés rencontrées

- Gestion des images: les noms de fichiers devaient correspondre exactement aux chemins déclarés dans le code (sensibilité à la casse, caractères spéciaux comme les accents)
- Modification de la logique du jeu: adapter le code existant pour intégrer les niveaux, le chronomètre et le mélange automatique de la grille sans casser le fonctionnement de base
- Le chrono et les timers: gérer correctement l'arrêt et le redémarrage du Timer à chaque nouveau tour, notamment pour éviter les conflits entre plusieurs timers actifs en même temps


# Solutions ou apprentissages

Nous avons résolu ces difficultés principalement en faisant des tests répétés pour identifier les erreurs et comprendre leur origine. Nous avons également eu recours à l'intelligence artificielle pour nous aider à déboguer certaines parties du code et mieux comprendre certains concepts Flutter comme la gestion des Timers et la navigation entre pages.

Ce projet nous a permis d'apprendre concrètement :
- La structure d'une application Flutter multi-pages
- L'utilisation des `StatefulWidget` et `setState`
- La gestion des assets (images) dans Flutter
- L'utilisation des `Timer` 
- La navigation avec `Navigator.push` et le retour de valeurs entre pages


# Améliorations possibles

Si nous avions eu plus de temps, nous aurions aimé :
- Ajouter de la musique : jouer une musique de fond pendant la partie et des sons pour les bonnes/mauvaises réponses
- Ajouter des animations : transitions animées entre les tours, animation du chrono, effet visuel lors d'une bonne réponse
- Ajouter plus d'artistes : élargir la base à 50 artistes ou plus, avec des catégories sélectionnables par le joueur
- Sauvegarder le meilleur score : conserver le record même après fermeture de l'application grâce au stockage local
-