# 04 · Chercher la cause avant de corriger la conséquence

## La règle
Devant un défaut, l'agent mesure et trace jusqu'à la cause avant de corriger. Une explication écrite dans un commit, une PR ou un commentaire est un fait prouvé, jamais une hypothèse.

## Pourquoi
Corriger le symptôme (allonger un délai, ajouter une condition) cache le défaut, qui revient ailleurs. Une cause inventée trompe ceux qui liront l'historique.

## Comment
- Reproduire le défaut, de façon fiable.
- Instrumenter (journaux temporaires, temps, état) pour voir ce qui se passe réellement.
- Formuler une hypothèse, la tester, garder ou jeter.
- Corriger la cause ; si l'on corrige aussi la conséquence, dire pourquoi.
- Retirer l'instrumentation temporaire.

## Jalon à déclarer
Aucun jalon propre : la cause trouvée et sa preuve vont dans le fil du ticket, et le test qui la couvre dans `failing_test_seen`.

## Pièges
- Conclure à une absence après un coup d'œil (« ce n'est pas là ») sans avoir cherché partout.
- Une recherche qui échoue en silence et se lit comme « rien trouvé ».
- S'arrêter à la première explication plausible.
