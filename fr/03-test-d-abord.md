# 03 · Écrire le test d'abord, et le voir échouer

## La règle
Pour un comportement nouveau ou un défaut, l'agent écrit d'abord le test qui le décrit, le lance, et constate qu'il échoue pour la bonne raison. Il écrit ensuite le code qui le fait passer.

## Pourquoi
Un test qui n'a jamais échoué ne prouve rien : il peut passer parce qu'il ne regarde pas le bon endroit. Le voir échouer, puis passer, montre qu'il protège vraiment le comportement.

## Comment
- Écrire le test le plus petit qui décrit le comportement attendu.
- Le lancer et lire le message d'échec : il doit parler du comportement manquant, pas d'une erreur de syntaxe ou d'import.
- Écrire le code minimal qui le fait passer, puis nettoyer.
- Pour un garde ajouté après coup : casser exprès la bonne ligne du code et vérifier que le garde échoue, puis remettre le code.

## Jalon à déclarer
`failing_test_seen` : le nom du test et le message d'échec lu, avant la correction.

## Pièges
- Un garde qui lit du texte et trouve sa cible dans un commentaire : il passe sans rien vérifier.
- Un faux (mock) écrit d'après l'hypothèse : il valide l'hypothèse, pas le système réel.
- Un test trop large qui échoue pour une autre raison que celle visée.
