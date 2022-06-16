### Objectifs

Partir d'une feuille blanche, utiliser des outils modernes (plus de SemanticUI, plus de JQuery, plus de manipulation de string d'HTML) et refaire les fonctionnalités actuelles de façon plus modulaire et plus maintenable.

Lorsque les fonctionnalités actuels seront de retour, on pourra ajouter de nouvelles fonctionnalités.

La v3 sera aussi l'occasion de moderniser l'interface utilisateur.


### ToDo

- Nouveau dépôt qui reprend exercices et modules de l'actuel
- Configuration viteJs + TypeScript
- displayExercice(exerciceEtParams) => HTMLDivElement
- displayIntroEtConsigne(exerciceEtParams) => HTMLDivElement
- displayQuestion(exerciceEtParams, numQuestion) => HTMLDivElement
- lister et gérer les exercices qui ont un affichage particulier et ceux qui attendent un event exercicesAffiches
- displayParamsExercice(exerciceEtParams) => HTMLDivElement
- updateExercice(exerciceEtParams) modifie la div de l'exercice avec ses nouveaux paramètres
- updateUrl(exercicesChoisisEtParams)
- buildJsonExercices()
- buildReferentiel()
- displayMenu(sectionActive) => HTMLDivElement
- updateMenu(sectionActive) injecte dans le DOM les éléments nécessaires à la section, réalise une animation et affiche le menu
- updateOrdreDesExercices() met à jour l'ordre de exercicesChoisisEtParams et met à jour l'affichage

### Tests

[Liste de tests créée par Cédric](https://docs.google.com/document/d/1AhNk6AbYhqVXAKAdSOog0OONtTbJMvJ4FS1guPOuGoQ/edit?usp=sharing)

### Fonctionnement du moteur

- exercicesChoisisEtParams est une liste d'objet exerciceEtParams
- exerciceEtParams est un objet {url, seed, nbQuestions, sup, sup2, sup3, sup4, objetParametres, typeDAffichage, div}
    - objetParametres pour de futurs exercices pour avoir plus de souplesses que sup, sup2... ? À réfléchir pour le codage dans l'url
    - typeDAffichage : 'web'|'diaporama'|'latex'|'amc'...

### exercicesDisponibles.json

- UUID
- titre
- tags: [amcReady, interactifReady, Pythagore...]
- date de publication
- date de modification importante

### UUIDtoUrl

- UUID
- url

### referentiel.json

- referentiel2022 : {
 3e : 
 { 3G2 : 
   {
    3G20
    UUID
 }
}


Ce json devra permettre de fabriquer le menu avec les liens vers les exercices filtrés (par niveau et chapitre, par mot-clé...)

### Rétrocompatibilité

- Cohabitation des deux moteurs ?
- Anciennes url qui pointent vers les nouvelles UUID ?


### Idées pour l'UI

- Utiliser [Quasar](https://quasar.dev) et [Pinia](https://pinia.vuejs.org) ?
- Les paramètres et la correction pourraient s'afficher en popup ou à la demande dessous en accordéon ou en remplacement...