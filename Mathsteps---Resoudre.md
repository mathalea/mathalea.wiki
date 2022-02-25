* [betaEquations,s=140](http://localhost:8080/mathalea.html?ex=betaEquations,s=140,n=1,cd=1&serie=uAXn&z=1&v=ex)
```Javascript
 // Résoudre une équation
 exercice = resoudre('3*x+6=5*x-2')
```
* [betaEquations,s=141](http://localhost:8080/mathalea.html?ex=betaEquations,s=141,n=1,cd=1&serie=uAXn&z=1&v=ex)
```Javascript
  // Résoudre une équation en affichant les commentaires
  exercice = resoudre('3*x+6=5*x-2', { comment: true })
```
* [betaEquations,s=142](http://localhost:8080/mathalea.html?ex=betaEquations,s=142,n=1,cd=1&serie=uAXn&z=1&v=ex)
```Javascript
  // Résoudre une équation en affichant toutes les étapes et les commentaires
  exercice = resoudre('3*x+6=5*x-2', { comment: true, reduceSteps: false })
```
* [betaEquations,s=143](http://localhost:8080/mathalea.html?ex=betaEquations,s=143,n=1,cd=1&serie=uAXn&z=1&v=ex)
```Javascript
  // Résoudre une équation en affichant toutes les étapes, les sous-étapes et les commentaires
  exercice = resoudre('3*x+6=5*x-2', { comment: true, reduceSteps: false, substeps: true })
  break
}
```
* [betaEquations,s=144](http://localhost:8080/mathalea.html?ex=betaEquations,s=144,n=1,cd=1&serie=uAXn&z=1&v=ex)

```Javascript
  // Résoudre une équation avec un développement
  exercice = resoudre('3*(x+6)=5*x-2')
```
* [betaEquations,s=145](http://localhost:8080/mathalea.html?ex=betaEquations,s=145,n=1,cd=1&serie=uAXn&z=1&v=ex)

```Javascript
  // Résoudre une équation avec un développement détaillé
  // Pour cela on demandera les sous-étapes en précisant dans le tableau changeType celles à détailler
  exercice = resoudre('3*(x+6)=5*x-2', { substeps: true, changeType: ['DISTRIBUTE'] })
```
* [betaEquations,s=146](http://localhost:8080/mathalea.html?ex=betaEquations,s=146,n=1,cd=1&serie=uAXn&z=1&v=ex)
```Javascript
  // Résoudre une équation avec un développement détaillé
  // Pour cela on demandera les sous-étapes en précisant dans le tableau changeType celles à détailler
  exercice = resoudre('3*(x+6)=5*x-2', { verifications: true })
```
* [betaEquations,s=147](http://localhost:8080/mathalea.html?ex=betaEquations,s=147,n=1,cd=1&serie=uAXn&z=1&v=ex)
```Javascript
  // Produits en croix
  exercice = resoudre('2/x=3/(x-7)', { substeps: true, produitsencroix: true, comment: true, changeType: ['DISTRIBUTE'], verifications: true })
```