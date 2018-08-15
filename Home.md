Bienvenu sur le Wiki csvFileToSQLServerDB !

La simulation WildLife repose sur l'utilisation d'une carte de jeu définissant un plateau avec des zones de natures différentes, simulant un espace naturel.
Le stockage de cette carte est réalisé par le biais d'un fichier .csv qui a l'avantage d'être facile à éditer avec un tableur. Mais ce stockage n'est pas sécurisé.
A terme, les différentes cartes doivent être stockées dans une base de données relationnelle. Etant donné que WildLife devrait pouvoir être déployé, et rester simple, la base de données idéale est plutôt à chercher du côté de SQLite ou Microsoft Access. Mais pour se confronter à un serveur de base de données, Microsoft SQL Server a été choisi.


***


Pour rendre simple les échanges de données entre des fichiers .csv et la base SQL Server, il est nécessaire de développer quelques outils simples. Par exemple, pour injecter une nouvelle carte de jeu dans la base.
Un ensemble d'exécutables en mode console permet de constituer une base de fonctions qui pourront être appelées depuis une application plus complète qui sera développée dans le futur.


Un ensemble d'outils dédié à l'échange de données entre fichiers CSV et une base de données SQL Server