Javascript gère très mal les nombres décimaux par défaut, lorsque nous aurons besoin d'utiliser des nombres décimaux, nous allons utiliser la bibliothèque decimal.js.

### **Vidéos d'explication :**
- [Pourquoi utiliser Decimal ?](https://coopmaths.slack.com/archives/CS1R03YS0/p1652617034738149)
- [Exemple d'application](https://coopmaths.slack.com/archives/CS1R03YS0/p1652731553040799)

### 1. Commencer par importer la bibliothèque decimal.js
Ajouter en haut du fichier :
``` js
import Decimal from 'decimal.js'
```
### 2. Créer un nombre décimal a qui vaut un nombre aléatoire (entier) entre 1 et 9 (par exemple)
``` js
let a = new Decimal(randint(1, 9))
```
**Remarque importante :**

Quand on crée un `Decimal`, il faut faire très attention à ne pas le créer à partir d'un nombre décimal "nature" !

Par exemple, faire `let a = new Decimal(randint(1, 9) / 10)` est à proscrire absolument !

Si on fait ça, notre nombre décimal sera déjà vérolé à la source !

Il faut plutôt faire :
``` js
let a = new Decimal(randint(1, 9)).div(10)
```
De cette façon, on aura un nombre décimal "propre"

### 3. Manipuler des nombres décimaux
Vous trouverez ci-dessous des exemples des fonctions les plus couramment utilisées, la liste complète étant accessible à [cette adresse](https://mikemcl.github.io/decimal.js/).

a désigne un `Decimal` et b désigne `Decimal` ou un `number` ou une `string`.
#### Opérations
``` js
a.add(b)              // pour faire a + b
a.plus(b)             // pour faire a + b
a.minus(b)            // pour faire a - b
a.sub(b)              // pour faire a - b
a.mul(b)              // pour faire a * b
a.times(b)            // pour faire a * b
a.div(b)              // pour faire a / b
a.dividedBy(b)        // pour faire a / b
a.pow(b)              // pour faire a puissance b
a.mod(b)              // pour faire a modulo b
a.modulo(b)           // pour faire a modulo b
a.exp()               // renvoie exp(a)
a.ln()                // renvoie ln(a)
a.sqrt()              // renvoie la racine carrée de a
a.sqrt()              // renvoie la racine carrée de a
a.negated()           // renvoie -a
a.neg()               // renvoie -a
```
#### Valeurs approchées
``` js
a.toFixed(n)          // renvoie une chaîne de caractère contenant un arrondi de a avec n décimales
a.round()             // pour arrondir a à l'unité près
a.abs()               // pour avoir la valeur absolue de a
a.floor()             // pour avoir la valeur plancher de a (approchée par défaut à l'unité près)
a.ceil()              // pour avoir la valeur plafond de a (approchée par excès à l'unité près)
```
#### Comparaisons
``` js
a.equals(b)               // renvoie true si a = b, false sinon
a.eq(b)                   // renvoie true si a = b, false sinon
a.greaterThan(b)          // renvoie true si a > b, false sinon
a.greaterThanOrEqualTo(b) // renvoie true si a >= b, false sinon
a.lessThan(b)             // renvoie true si a < b, false sinon
a.lessThanOrEqualTo(b)    // renvoie true si a <= b, false sinon
a.comparedTo(b)           // renvoie 1 si a > b, 0 si a = b et -1 si a < b
a.isPositive()            // renvoie true si a >= 0
a.isPos                   // renvoie true si a >= 0
a.isNegative()            // renvoie true si a <= -0 (le zéro a un signe pour les Decimal)
a.isNeg                   // renvoie true si a <= -0 (le zéro a un signe pour les Decimal)
a.isZero()                // renvoie true si a = 0 ou a = -0
Decimal.max(a, b)         // renvoie le maximum de a et b (le nombre d'arguments n'est pas limité, on peut ajouter c, d, e, f etc.)
Decimal.min(a, b)         // renvoie le minimum de a et b (le nombre d'arguments n'est pas limité, on peut ajouter c, d, e, f etc.)
a instance of Decimal     // renvoie true si a est bien un Decimal
a.isInteger               // renvoie true si a est un nombre entier
a.isInt                   // renvoie true si a est un nombre entier
a.isNaN                   // renvoie true si a n'est pas un nombre (Not a Number)
```
#### Bonus
``` js
pi = Decimal.acos(-1)
```