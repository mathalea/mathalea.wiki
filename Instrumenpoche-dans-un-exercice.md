# Intégrer une animation dans un exercice

Pour intégrer Instrumenpoche dans un exercice, il faut créer une instance de l'objet `Alea2Iep`

```js
import {Alea2iep} from "/modules/mathalea2iep.js";
IEP = new Alea2iep()
```

Si on veut utiliser une animation qui ne dépend pas des valeurs de l'énoncé, il suffit de récupérer un fichier Instrumenpoche au format XML.

```js
IEP.xml = `
   <xml version="1.0" encoding="UTF-8" ?>
   <INSTRUMENPOCHE version="2" licence="CC-BY-SA" >
   <action sens="5" angle="17.18" mouvement="rotation" objet="regle" />
   <action abscisse="346" ordonnee="381" epaisseur="0" couleur="noir" id="1" mouvement="creer" objet="point" />
   <action ordonnee="-30" abscisse="-10" couleur="noir" nom="A" id="1" mouvement="nommer" objet="point" />
   </INSTRUMENPOCHE>
`

texte_corr += IEP.html(numero_de_l_exercice, i)
```

`IEP.html()` a besoin de deux arguments, le numéro de l'exercice et le numéro de la question pour créer des identifiants uniques pour les éléments HTML.

Le numéro de l'exercice est récupéré comme premier argument de la méthode `this.nouvelle_version = function (numero_de_l_exercice) {...}`

À noter que l'on peut remplacer `IEP.html()` par `IEP.htmlBouton()` et ainsi avoir un bouton pour afficher ou masquer l'animation (qui est masquée par défaut au chargement).

# Créer une animation

Après avoir créé l'instance de `Alea2iep`, on cite les commandes dans l'ordre chronologique, puis on génère le code HTML.

```js
IEP = new Alea2iep()

A = point(4,5) // Fonction à importer depuis /modules/2d.js

IEP.pointCreer(A)
IEP.regleMontrer(A)
IEP.segmentTracer(A,B)
IEP.pointCreer(B)
IEP.crayonMasquer()
IEP.couleur = "forestgreen" // Cela change la couleur pour tous les futurs tracés
IEP.epaisseur = 2 // Cela change l'épaisseur pour tous les futurs tracés
IEP.compasMontrer(A)
IEP.compasEcarterAvecRegle(AC)
IEP.compasTracerArcCentrePoint(A,C,40)
IEP.compasDeplacer(B)
IEP.compasEcarterAvecRegle(BC)
IEP.compasTracerArcCentrePoint(B,C)
IEP.compasMasquer()

texte_corr += IEP.htmlBouton(numero_de_l_exercice, i)
```

Pour créer et tester ses animations, on peut utiliser [coopmaths.fr/mathalea2iep.html](https://coopmaths.fr/mathalea2iep.html)