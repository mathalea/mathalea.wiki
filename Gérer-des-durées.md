``` js
minToHoraire (minutes) // Renvoie un horaire sous le format '23h59'
minToHoraire (127) // '2h07'
minToHoraire (35) // '0h35'
```
``` js
minToHour (minutes) // Renvoie un horaire sous le format '23 h 59' ou juste '35 min' le cas échéant
minToHour (127) // '2 h 07'
minToHour (35) // '35 min'
```
``` js
minToHeuresMinutes (minutes) // Renvoie un tableau donnant comme premier élément le nombre d'heures et comme second élément le nombre de minutes
minToHeuresMinutes (127) // [2, 7]
```