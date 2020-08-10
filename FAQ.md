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
Le premier est l'utilisation d''algebrite.org' et son API algebrite pour les calculs (il fait moins d'erreurs et en général arrondi correctement les entiers).

Au lieu de saisir resultat= expression on va saisir resultat=calcul(expression) et confier ainsi le calcul de l'expression à algebrite.
exemple : `resultat=calcul(1/( a**2 + b**2 )*a**2)` si le résultat doit être entier (il y a peu de chance pour cela ici) alors il le sera !

Le deuxième est d'utiliser des fonctions maisons :

`egal(a,b,tolerance)` ou `egal(a,b)` retournera true si a=b (à plus ou moins la valeur de tolérance qui par défaut est 0.000001).

`superieur(a,b) inferieur(a,b) superieurouegal(a,b) inferieurouegal(a,b) estentier(a)`
fonctionnent sur le même principe et accepte un paramètre supplémentaire de tolérance (par défaut 0.000001).

exemple : on n'utilise pas `if (a/b<1) `... mais `if(inferieur(a/b,1))` ... ça évite qu'avec un `a/b=0.99999999999987` qui en fait devrait être 1 on ait une réponse affirmative.

Pour l'affichage (html et Latex) nous utilisons les fonctions maison : `tex_nombre(a)` est `tex_nombrec(expression)`

La première affiche un nombre avec la virgule comme séparateur décimal et regroupe les chiffres de la partie entière par tranche de trois chiffres.

La deuxième fait exactement la même chose mais fait appel à calcul() pour évaluer l'espression.

***
### Problème de typage des paramètres
Dans certains exercices MathAlea, il est possible de modifier certains paramètres comme le niveau de difficulté, le maximum du choix d'un nombre ...

Dans le script, cela passe par des fonctions besoin_formulaire_numerique() qui renseigne la variable sup de l'exercice.

Même si le paramètre initial this.sup est une valeur numérique (en général un entier), celui qui est retourné par la fonction besoin_formulaire_numerique() est de type String.

Dans une instruction comme 
`if (this.sup==2) ...`
il n'y a pas de problème car l'égalité est élargie du point de vue du type : "2" ou 2 seront acceptés.

Par contre dans le cas suivant :

`switch (this.sup) {
case 1 : ...
case 2 : ...
}`

Cela ne fonctionnera pas avec la valeur "2" retournée par le formulaire.!

Pour éviter ceci, on utilisera :

`switch (parseInt(this.sup)) {
case 1 : ...
case 2 : ...
}`