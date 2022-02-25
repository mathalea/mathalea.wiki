# Présentation de la résolution

* Remplacer les formes à l'infinitif ? soustraire -> soustraction
* _Version Latex_ : Présentation en lignes plutôt qu'en colonnes ?
* _Version Html_ avec des folders comme [ici](https://evykassirer.github.io/mathsteps-website/) ?
* Internationaliser ?
* La fonction resoudre() doit-elle proposer plus d'outils de mise en forme ?

# Le code
Faut-il poursuivre le développement avec une fonction ou bien passer à un objet equation ?

```Javascript
equation = new Equation('3*x+7=6*x-8')
equation.color = blue // couleur des changements
equation.presentation = 'colonnes' //
equation.substeps = true | false
equation.distribute = true | false
equation.comment = true | false
equation.reduceSteps = true | false
console.log(equation.steps) // donne les étapes de la résolution retournées par Mathsteps
console.log(equation.steps.toTex()) // renvoie les mêmes équations mais avec une mise en forme LaTex des deux membres de chaque égalité
console.log(equation.resolution)
```