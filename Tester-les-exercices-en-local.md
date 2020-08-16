Les exercices utilisent un appel à différents fichiers javascript. Pour des raisons de sécurité, les navigateurs n'autorisent pas ces appels en local, il faut donc déposer les fichiers sur internet ou lancer un serveur web.

## Visual Studio Code et l'extension Live Server

Comme cela est montré dans [cette vidéo](https://youtu.be/CTz1vpJG68E), il est assez simple de modifier des fichiers JavaScript et de voir en temps réel le résultat grâce à l'extension Live Server.

* On télécharge et installe Visual Studio Code.
* On installe l'extension Live Server.
* On télécharge la dernière version de [MathALEA](https://github.com/remiangot/MathALEA/archive/master.zip).
* On ouvre le répertoire local de MathALEA avec Visual Studio Code.
* On clique en bas à droite sur "Go Live".
* On modifie un exercice dans /include/mathalea_exercices.js.

## Autre méthode : serveur HTTP local avec Python

* Il faut tout d'abord installer Python 3.xx sur son ordinateur (<https://www.python.org/downloads/>).
* On peut vérifier la version installée en tapant `python -V` dans un terminal ou l'invite de commande de windows.
* On télécharge la dernière version de [MathALEA](https://github.com/remiangot/MathALEA/archive/master.zip).
* Avec le terminal ou l'invite de commande, on se rend dans le répertoire MathALEA `cd Bureau`, `cd MathALEA`...
* On lance le serveur `python3 -m http.server`.
* On ouvre son navigateur à la page `localhost:8000`.
* On peut lancer la page mathalea.html pour tester un exercice.

Source : <https://developer.mozilla.org/fr/docs/Apprendre/Common_questions/configurer_un_serveur_de_test_local>