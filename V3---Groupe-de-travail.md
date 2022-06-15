### exercicesDisponibles.json

- UUID
- titre
- url
- niveau
- referentiel2022 : 3G20
- tags: [amcReady, interactifReady, Pythagore...]
- date de publication
- date de modification importante


Ce json devra permettre de fabriquer le menu avec les liens vers les exercices filtrés (par niveau et chapitre, par mot-clé...)

### Rétrocompatibilité

- Cohabitation des deux moteurs ?
- Anciennes url qui pointent vers les nouvelles UUID ?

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
- displayMenu(sectionActive) => HTMLDivElement
- updateMenu(sectionActive) injecte dans le DOM les éléments nécessaires à la section, réalise une animation et affiche le menu
- updateOrdreDesExercices() met à jour l'ordre de exercicesChoisisEtParams et met à jour l'affichage

### Fonctionnement du moteur

- exercicesChoisisEtParams est une liste d'objet exerciceEtParams
- exerciceEtParams est un objet {url, seed, nbQuestions, sup, sup2, sup3, sup4, objetParametres, typeDAffichage, div}
    - objetParametres pour de futurs exercices pour avoir plus de souplesses que sup, sup2... ? À réfléchir pour le codage dans l'url
    - typeDAffichage : 'web'|'diaporama'|'latex'|'amc'...

### Idées pour l'UI

- Les paramètres et la corrections pourraient s'afficher en popup ou à la demande dessous en accordéon ou en remplacement...