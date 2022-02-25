Ici on apporte des réponses à quelques problèmes récurents dans le développement d'exercices. 
***
### Problème des calculs avec Javascript
## Introduction :
Il y a essentiellement deux types de nombres dans MathAlea : les entiers et les décimaux.
Tant qu'on travaille sur des entiers, les ordinateurs savent faire, et ils le font bien, mais quand on entre dans le monde des décimaux, l'informatique a créé un type appelé nombre à virgule flottante. Je les appellerai les flottants pour faire court.

Dans des séquences de calcul sur des entiers, javascript (comme à peu près tous les langages informatiques) peut considérer que le résultat est un flottant et le convertir.

Cela n'a pas grande importance dans les calculs, mais à l'affichage, on a souvent des surprises comme :
3 x ( 1/3) = 0.999999999987 ou encore 8/4=2.00000000001 !

c'est embêtant... encore plus embêtant si le résultat sert dans un test :

(monresultat==1) donnera false avec monresultat=3 x (1/3) !

## Pour contourner le problème nous avons mis en place des paliatifs :

Pour les tests, on peut prévoir ce genre d'erreurs en utilisant des fonctions de comparaison avec tolérance :
`egal(a,b,tolerance)` ou `egal(a,b)` retournera true si a=b (à plus ou moins la valeur de tolérance qui par défaut est 0.000001).

`superieur(a,b) inferieur(a,b) superieurouegal(a,b) inferieurouegal(a,b) estentier(a)`
fonctionnent sur le même principe et accepte un paramètre supplémentaire de tolérance (par défaut 0.000001).

exemple : on n'utilise pas `if (a/b<1) `... mais `if(inferieur(a/b,1))` ... ça évite qu'avec un `a/b=0.99999999999987` qui en fait devrait être 1 on ait une réponse affirmative.

Pour l'affichage (html et Latex) nous utilisons la fonction maison : `texNombre(a, precision)`

texNombre formatte un nombre avec la virgule comme séparateur décimal et regroupe les chiffres de la partie entière par tranche de trois chiffres en n'affichant au plus que precision chiffres après la virgule. C'est au programmeur de l'exercice qu'il appartient de définir cette precision. Sans valeur de precision, la valeur par défaut sera de 8. L'affichage ne conservera pas les zéros inutiles.
Attention cependant : Le nombre total de chiffres significatifs du nombre ne peut dépasser 15, sans quoi, les erreurs d'arrondis de conversion seront visibles.

***
