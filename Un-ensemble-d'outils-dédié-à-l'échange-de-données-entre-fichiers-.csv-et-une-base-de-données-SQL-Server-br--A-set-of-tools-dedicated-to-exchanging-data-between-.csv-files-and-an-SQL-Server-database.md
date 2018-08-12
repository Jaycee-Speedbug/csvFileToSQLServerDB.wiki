Bienvenu dans le Wiki de csvFileToSQLServerDB !!

# Cahier des charges

## Préambule
La simulation WildLife repose sur l'utilisation d'une carte de jeu définissant un plateau avec des zones de nature différente simulant un espace naturel.
Le stockage de cette carte est réalisé par le biais d'un fichier .csv qui a l'avantage d'être facile à configurer avec Microsoft Excell. Mais ce stockage n'est pas sécurisé.
A terme, les différentes cartes doivent être stockées dans une base de données relationnelle. Etant donné que WildLife devrait pouvoir être déployé, et rester simple, la base de données idéale est plutôt à chercher du côté de SQLite ou Microsoft Access. Mais pour se confronter à un serveur de base de données, Microsoft SQL Server a été choisi.

## Objectif

Il faut réaliser un set d'outils simples pour alimenter la base de données wildlife avec les cartes existant sous forme de fichier csv.
Le premier qui vient à l'esprit est un outil en mode console, qui reçoit comme paramètre de ligne de commande le nom d'un fichier csv contenant une carte. Ce sera le premier outil : csvFileToSQLServerDB

Le développement sera réalisé en Python 3



