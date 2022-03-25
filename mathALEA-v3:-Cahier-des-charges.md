**Propositions qui devront surement être réorganisées:**
Il y a des numéros pour pouvoir référencer facilement chaque point.
# Fonctionnalités :
1. Proposer des corrigés différents pour une même question.
2. Internalisation des contenus et de l'interface utilisateur

# Choix des outils
1. Généraliser l'utilisation d'une extension comme codeStream
# Choix techniques :
1. Passage de webpack à viteJS
2. Suppression de SemanticUI et de JQuery
3. Une fonction displayExercice doit pouvoir créer trois HTMLElement, un avec l’exercice, un autre avec la correction et un 3e avec les paramètres possibles
4. Un exercice sera dans un template HTML, quand il est rendu dans un div, on pourra déplacer cette div, la mettre en plein écran... sans recalculer le contenu
5. Reprendre la fonction exerciceToContenu pour créer des HTMLElement et non du texte
6. Utiliser VueJS pour faire un design reactif et avoir un design de type component/plugin pour une meilleure réutilisation des dits composants
7. On change un paramètre, ça ne recalcule que le div de l’exercice concerné et pas tout le reste
8. On change l’ordre des exercices, ça déplace les div sans tout recalculer
9. La liste des exercices disponibles sera gérée par des templates et des modifications du DOM avec VueJS
10. Fusionner le mode liste et le mode recherche. Le champ de recherche pourrait être toujours visible et lorsqu’on commence à saisir une recherche l’affichage des résultats remplace la liste.
Scénarios de tests avec PlayWright
11. Reprise du code du site statique en Go Hugo pour réorganiser le dépôt FTP et automatiser les mises en ligne
12. Un exercice pourra être codé en JS ou TS (aucun problème puisque TS est un sur ensemble de JS donc du JS est du TS)
13. Un exercice aura une url unique qui ne changera pas au changement de référentiel
14. Le chronomètre pourra être paramétré exercice par exercice
15. Écrire tout en TS
