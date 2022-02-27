# Fonctions utilisées
- `Number(nombre).toLocaleString()` permet de formater le nombre en fonction de la syntaxe locale, donc avec le séparateur décimal et les séparateur de classe.
- `Number(nombre).toFixed(n)` permet de convertir le nombre à virgule flottante en un nombre à décimale fixe avec n chiffres dans la partie décimale.

# Exemples
## Nombres entiers
### Calculer avec des nombres entiers
``` js
1 + 2 // 3 <- un nombre entier
```
### Afficher des nombres entiers
``` js
Number(12345678).toLocaleString() // '12 345 678' <- une chaîne de caractères
```

## Nombres décimaux jusqu'à 13 chiffres significatifs
### Calculer avec des nombres décimaux jusqu'à 13 chiffres significatifs
``` js
Number(0.1+0.2).toFixed(1) // 0.3 <- un nombre avec un point comme séparateur décimal
```
### Afficher des nombres décimaux jusqu'à 13 chiffres significatifs
``` js
Number(12345.6789).toLocaleString() // `'12 345,6789'` <- une chaîne de caractères avec une virgule comme séparateur décimal et un espace séparateur de classe dans la partie entière
```
### Calculer et afficher en une seule ligne des nombres décimaux jusqu'à 13 chiffres significatifs
``` js
Number(0.1+0.2).toLocaleString('FR-fr', {maximumFractionDigits: 1}) // `'0,3'` <- une chaîne de caractères avec une virgule comme séparateur décimal avec 1 chiffre dans la partie décimale
```

## Nombres décimaux de plus de 13 chiffres significatifs
Là c'est du sérieux, on ne va plus utiliser des nombres mais on va utiliser des instances d'une bibliothèque externe appelée Decimal qu'il faut commencer par importer en faisant : 
``` js
import {Decimal} from 'decimal.js'
Decimal.precision = 30 // si on veut 30 chiffres significatifs
```
(ne fonctionne pas encore au moment où j'écris ces lignes).

Celle-ci s'initialise avec une chaîne de caractères et utilise des opérateurs spécifiques pour réaliser des opérations entre ces nombres.

### Calculer avec des nombres décimaux de plus de 13 chiffres significatifs
``` js
x = new Decimal('2_147_483_647') // On peut utiliser des _ pour plus de clarté
x.plus(0.123456789) // '2147483647.123456789'
x.minus(0.12) // '2147483647.003456789'
x.times(10) // '21474836470.03456789'
x.dividedBy(100) // '214748364.7003456789'
```
### Afficher des nombres décimaux de plus de 13 chiffres significatifs
``` js
x.toString().replace('.', ',') // '214748364,7003456789'
```
Je n'ai pas trouvé de solution simple pour les séparateurs de classe.