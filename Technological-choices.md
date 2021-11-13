# Technological choices

## IDE IntelliJ
We explored the differents choices we have when we create a new project in IntelliJ. Based on JavaEE, we have 4 options :
- **Java Enterprise**, the essential for a project in JavaEE.
- Spring Initializr, optimized for the web development. Looks interesting at the beginning, but with further researches, we discovered that it's not a good idea to use this framework when we are not used to JavaEE.
- Quarkus, optimized for the cloud development, useless for our project.
- Micronaut, uses for microservices or serverless applications, useless too for our project.

There is 2 options as build systems : 
- **Maven**, the team as already work with it. Based for developing pure Java language-based applications.
- Gradle, more optimized than Maven, but nobody worked with this. And as it is not easy at the beginning, we didn't want to loose time as  we have an equivalent.

The decision was to use Java Enterprise with Maven.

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

Tomcat is a quick and easy way to run your applications in Ubuntu. It provides quick loading and helps run a server more efficiently
Tomcat contains a suite of comprehensive, built-in customization choices which enable its users to work flexibly
Tomcat is a free, open-source application. It offers great customization through access to the code
Tomcat offers its users an extra level of security
Thanks to its stability, even if you face issues in Tomcat, it doesn’t stop the rest of the server from working

## Database
MySQL

### Motivation
The choice of the database was more complicated, but we chose mySQL for the possibility of easily setting up a server locally, with default rights. We have considered using MS Access, but this tool is chargeable. Another motivation for our choice is the list of tools allowing without a graphical interface to very easily manage our structure, either with scripts

## ORM Framework 
Hibernate 

## Motivation 
Hibernate framework is an Object Relation Mapping framework giving us the opportunity to use POJO objects as tables from Db. We opted for this framework for two main reasons : 
 - The easiness in integrating the framework to dev environment, specially when we are using IntelliJ as IDE . The mix offers a great UI & UX as it enhances dev teams efficiency. 
 - The clearness of its documentations. Should we ever encounter any error, surely there is an answer there.  
