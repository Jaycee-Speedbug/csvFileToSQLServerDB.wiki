# Objectif

Il faut réaliser un set d'outils simples pour alimenter la base de données SQL Server WildLife avec des cartes sous forme de fichier csv.
csvFileToSQLServerDB est le premier mis en chantier. C'est un outil en mode console, qui reçoit comme paramètres de ligne de commande le nom d'un fichier csv contenant une carte. Le développement sera réalisé en Python 3.

# Fonctions à développer

## Fichiers à prendre en charge

En entrée, les données seront tirées d'un fichier CSV ayant les caractéristiques suivantes:
* Séparateur ;
* Une ligne du fichier correspond à une ligne de cellules de la carte.
* Chaque élément de la ligne correspond à l'ID du biome de la cellule.

Les biomes seront définis dans un autre fichier CSV


## Authentification

La connexion à la base de données peut passer par une authentification Windows et donc éviter de devoir passer le nom d'utilisateur et le password par la ligne de commande. Mais il faut aussi prévoir de passer par l'authentification SQL Server.


## Paramètres de la ligne de commande

* uri du fichier csv de la carte

* uri du fichier csv de définition des biomes

* Les paramètres de connexion à la base
-u username:password


## Nom de la carte

La carte portera le nom du fichier, duquel on a retiré l'extension .csv


## Validation

Une fois validé, les caractéristiques de la carte sont insérées dans la base de données SQL Server wildlife






