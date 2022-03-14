# Afficher des nombres jusqu'à 15 chiffres significatifs
## Les fonctions
``` js
texNombre(nb, precision) // en LateX (entre des $ $)
stringNombre(nb, precision) // en texte brut (en dehors des $ $)
```
- **nb** correspond au nombre qu'on veut afficher
- **precision** correspond au nombre de décimales maximum qu'on veut afficher (le nombre sera arrondi si besoin)
- **Remarque importante :** Si le nombre de chiffres significatifs est supérieur à 15, cela déclenche une erreur. Gardez cela en tête lorsque vous décidez des valeurs que peuvent prendre vos variables (le nombre de décimales est fixé par le paramètre **precision** mais le nombre de chiffres de la partie entière est de votre ressort)

## Exemples
``` js
stringNombre (12345.6789) // '12 345,678 9'
stringNombre (77777.7777, 2) // '77 777,78'
texNombre (12345.6789) // '12\\thickspace 345{,}678\\thickspace 9' qui, après interprétation par KateX donnera un beau '12 345,678 9'
texnombre (77777.7777, 2) // '77\\thickspace 777{,}78' -> '77 777,78' -> deux décimales
```
# D'autres fonctions utiles
## Pour ne pas écrire 1 x quand la variable est égale à 1
Utiliser `rienSi1(nb)`.
``` js
rienSi1(1) + 'x' // 'x'
rienSi1(3) + 'x' // '3x'
rienSi1(-1) + 'x' // '-x'
```