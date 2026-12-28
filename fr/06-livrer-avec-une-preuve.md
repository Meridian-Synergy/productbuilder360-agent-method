# 06 · Livrer avec une preuve

## La règle
Chaque livraison cite son ticket, passe par une relecture, et laisse une note pour la personne : ce qui change, ce qu'il faut faire, où cliquer pour tester. Le déploiement attend un accord explicite pour ce déploiement-là.

## Pourquoi
L'équipe doit pouvoir dire ce qui est parti, pourquoi, et comment cela a été vérifié, sans relire la conversation de l'agent.

## Comment
- Une branche et une PR par sujet et par dépôt ; jamais de poussée directe sur la branche principale.
- La ligne `Ticket: CLE-12` dans le corps de chaque PR.
- Une relecture (personne ou outil) avant la fusion, et la correction de ce qu'elle trouve.
- Une note de livraison sur le ticket (`delivery_note`) : migration à lancer, réglage nouveau, point à tester.
- S'arrêter à la fusion et attendre le go de déploiement.

## Jalon à déclarer
`reviewed` : qui ou quel outil a relu, et ce qui a été corrigé.

## Pièges
- Fusionner une PR par son numéro supposé : relire la PR, fusionner par son nom de branche.
- Une note de livraison écrite pour l'agent suivant, pas pour la personne.
- Prendre un go de développement pour un go de déploiement.
