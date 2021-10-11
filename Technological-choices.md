Brouillon - notes

# Technological choices

## IDE IntelliJ

- Java Enterprise
- Spring Initializr
  - Optimisé pour le développement web -> intéressant dirais-je
- Quarkus
  - Optimisé pour le développement cloud -> pas utile
- Micronaut
  - Pour des microservices ou applications sans serveur -> pas utile

### Motivation
Easy configuration of the tools Easy integration of different tools using plugins Team members already know this tool, and avoids training time This tool is recommended for java development

## Dependency management
Maven

### Motivation
We were previously trained with Maven, and using gradle would complicate the project

## Application server
Tomcat

### Motivation
During the local installation, we tried to integrate the other big competitor of Tomcat, namely Glassfish, but despite 1 hour of attempt, we were not able to set it up with intelliJ, so for reasons time savings, and full TomCat documentation available, the choice was easy

## Database
MySQL

### Motivation
The choice of the database was more complicated, but we chose mySQL for the possibility of easily setting up a server locally, with default rights. We have considered using MS Access, but this tool is chargeable. Another motivation for our choice is the list of tools allowing without a graphical interface to very easily manage our structure, either with scripts