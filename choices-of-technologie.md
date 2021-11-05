# Choix des technologie utilisées
Ce document mettra en évidence les application utilisées pour le développement d'un site de e-commerce dès le 1er sprint
## IDE
IntelliJ
### Motivation
Configuration aisée de l'outils
Intégration de différents outils aisée à l'aide de plugin
Les membres de l'équipes connaissent déjà cet outils, et évite un temps de formation
Cet outil est recommandé pour le développement java
## Gestion des dépendance
Maven
### Motivation
Nous avons été formé au préalable avec Maven, et l'utilisation de gradle complexifierait le projet 
## Serveur applicatif
TomCat
### Motivation
Lors de l'installation en local, nous avons essayé d'intégrer l'autre grand concurant de Tomcat, soit Glassfish, mais malgrès 1 heure de tentative, nous n'avons pas réussi à le mettre en place avec intelliJ, donc pour des raisons de gains de temps, et une documentation complète de TomCat disponible, le choix s'est avéré facile
## Base de donnée
MySQL
### Motivation 
Le choix de la base de donnée a été plus compliqué, mais nous avons choisi mySQL pour la plossibilité de facilement mettre en place en local un serveur, avec des droits par défauts. Nous avons envisager l'utilisatipon de MS Access, mais cet outils est payant. 
Une autre motivation de notre choix est la liste d'outils permettant sans interface graphique de gérer très facilement notre structure, soit avec des scripts