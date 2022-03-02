# Jusqu'à 15 chiffres significatifs
## Les fonctions
**Remarques importantes :** Actuellement, un bug empêche le deuxième paramètre de texNombre de fonctionner et le deuxième paramètre de stringNombre est inexistant ! Mais on y travaille ;)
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

## Plus de 15 chiffres significatifs
Là c'est du sérieux, on ne va plus utiliser des nombres mais on va utiliser des instances d'une bibliothèque externe appelée Decimal qu'il faut commencer par importer en faisant : 
``` js
import {Decimal} from 'decimal.js'
Decimal.precision = 30 // si on veut 30 chiffres significatifs
```
(mais ça ne fonctionne pas encore au moment où j'écris ces lignes).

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