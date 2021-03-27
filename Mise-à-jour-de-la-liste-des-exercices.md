* Tous les exercices aléatoires sont définis dans un objet visible dans `/modules/dictionnaireDesExercicesAleatoires.js`


* La création automatique de ce fichier se fait grâce au script `/modules/exercices_to_json.py` qui scanne le répertoire `/exercices` à la recherche de tous les fichiers js et en recherche le titre (sauf les fichiers commençant par `_` qui sont réutilisés dans d’autres fichiers et n’ont pas vocation à être affichés).

* Tous les exercices de DNB sont définis dans `/modules/dictionnaireDNB.js` avec leurs tags.

* On peut créer des “alias” d’exercices comme c’est fait dans /modules/dictionnaireC3. On peut changer le `titre`, `sup`, `sup2` et `nb_questions`

* La liste sous forme d’accordéon est créée dans `/modules/menuDesExercicesDisponibles`, si le thème d’un exercice n’est pas créé (comme 6N1 par exemple) dans l’arborescence du menu alors l’exercice existera mais ne sera pas visible dans cet accordéon