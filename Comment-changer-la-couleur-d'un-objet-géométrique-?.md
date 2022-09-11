Si je suis le programmeur d'un exo utilisant un objet 2d, que je crée la droite (AB) que j'ai envie de la mettre en rouge :

1ère possibilité :
``` js
const AB = droite(A, B, '(AB)', 'red')
```
2ème possibilité :
``` js
const AB = droite(A, B)
AB.color = colorLatexOrHTML('red')
```
Par contre, si je fais `AB.color = 'red'` alors boum ! j'ai tout faux !

**Remarques :**

- Bien sûr, on peut utiliser d'autres couleurs que `'red'`, en fait on peut utiliser tout plein de noms ! La liste complète est disponible sur [w3schools](https://www.w3schools.com/cssref/css_colors.asp)
- On peut aussi utiliser un codage RGB HTML pour obtenir une couleur précise.
Par exemple, pour créer une droite de couleur "orange MathALÉA" : 
``` js
const AB = droite(A, B, '(AB)', '#F15929')
```