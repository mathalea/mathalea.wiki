# Première opération : récupérer tous les commits qu'on a loupé en notre absence
Dans un terminal à la racine du dossier Mathalea : 

```
git pull
```

_On peut aussi utiliser Visual Studio, dans l'onglet « Contrôle de code source », après avoir basculé sur la branche master, effectuer la synchronisation._

# Deuxième opération : installer d'éventuelles nouvelles librairies
Toujours dans le terminal :

```
pnpm i
```

# Troisième opération : Créer une nouvelle branche et basculer dessus

```
git branch maNouvelleBranche

git checkout maNouvelleBranche
```

_Ces deux dernières opérations peuvent être faites via le « Contrôle de code source » de Visual Studio._