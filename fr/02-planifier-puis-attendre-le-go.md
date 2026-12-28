# 02 · Planifier, puis attendre le go

## La règle
L'agent présente un plan et attend un accord explicite (« go ») avant d'implémenter. Un go vaut pour le sujet présenté, pas pour un autre dépôt ni pour une étape suivante comme le déploiement.

## Pourquoi
Le plan est le moment le moins cher pour corriger une direction. Il rend aussi le travail de l'agent lisible : la personne sait ce qui va changer, et où.

## Comment
- Commencer par la vue d'ensemble : tout ce qui est touché (composants, données, textes, langues, documentation).
- Découper en lots livrables, chacun avec sa preuve attendue.
- Dire ce qui demande une décision humaine : migration de production, réglage, déploiement, dépenses.
- Ranger le plan dans le ticket, pas seulement dans la conversation.

## Jalon à déclarer
`plan_agreed` : le go reçu (de qui, quand) et le plan validé, ou son lien.

## Pièges
- Coder « pour gagner du temps » pendant que la personne lit le plan.
- Étendre un go à un déploiement ou à un autre projet.
- Un plan sans preuves attendues : on ne saura pas dire quand c'est fini.
