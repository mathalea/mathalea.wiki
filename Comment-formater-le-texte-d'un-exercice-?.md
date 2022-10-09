## Texte "normal" (en dehors des $)
- `texteCentre(TEXTE)` centre le TEXTE
- `texteGras(TEXTE)` met le TEXTE en gras
- `texteEnCouleur(TEXTE)` met le TEXTE en orange
- `texteEnCouleur(TEXTE, COULEUR)` met le TEXTE en COULEUR
  - COULEUR peut être un nom de couleur en anglais ou un code hexadécimal
- `texteEnCouleurEtGras(TEXTE)` met le TEXTE en orange et en gras
- `texteEnCouleurEtGras(TEXTE, COULEUR)` met le TEXTE en COULEUR et en gras
  - COULEUR peut être un nom de couleur en anglais ou un code hexadécimal

## LateX (entre des $)
- `miseEnCouleur(TEXTE, COULEUR)` met le TEXTE en COULEUR
  - COULEUR peut être un nom de couleur en anglais ou un code hexadécimal
- `miseEnEvidence(TEXTE, COULEUR)` met le TEXTE en COULEUR et en gras
  - COULEUR peut être un nom de couleur en anglais ou un code hexadécimal
  - par exemple, si on veut juste mettre le TEXTE en gras et le garder en noir on peut faire `miseEnEvidence(TEXTE, 'black')`

## Quelles couleurs ?
COULEUR peut être un nom comme `'black'`, `'blue'`, `'brown'`, `'cyan'`, `'darkgray'`, `'gray'`, `'green'`, `'lightgray'`, `'lime'`, `'magenta'`, `'olive'`, `'pink'`, `'purple'`, `'red'`, `'teal'`, `'violet'`, `'white'` ou `'yellow'`

Ou alors un codage RGB HTML pour obtenir une couleur précise.
Par exemple `'#F15929'` pour créer une droite de couleur "orange MathALÉA"