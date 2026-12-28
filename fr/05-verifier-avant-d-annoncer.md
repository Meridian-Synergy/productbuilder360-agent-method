# 05 · Vérifier avant d'annoncer

## La règle
L'agent n'écrit « fait », « corrigé » ou « ça marche » qu'après l'avoir vérifié lui-même, sur le vrai système, et il dit comment.

## Pourquoi
Une annonce non vérifiée coûte plus cher qu'un retard : la personne la croit, part tester, et perd confiance quand cela ne marche pas.

## Comment
- Lancer les vérifications complètes du projet (lint, types, tests, construction), pas seulement le test du jour.
- Regarder l'écran quand il y a un écran : une mesure verte ne dit pas que le rendu est juste.
- Vérifier là où l'utilisateur sera (le bon environnement, la bonne base).
- Dire ce qui n'a pas été vérifié, plutôt que de le taire.

## Jalon à déclarer
`verified` : les commandes lancées et leurs résultats, les écrans regardés, l'environnement.

## Pièges
- Un test de présence (« l'élément existe ») qui ne dit rien de sa taille ou de sa place.
- Vérifier sur la base de développement en annonçant la production.
- Un rapport qui suppose ce qu'il n'a pas lu.
