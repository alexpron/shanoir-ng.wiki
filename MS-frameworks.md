# Available frameworks
* Dropwizard
* Spring Boot
* Vert.x
* Play
* Spark

## Dropwizard
Latest release: 1.0.0
Assemblage de composants spécialisés parmi les meilleurs de l’écosystème Java :
* Jetty, un serveur HTTP et un moteur de servlet compacts et très performants 
* Jersey, l’implémentation de référence de la spécification JAX-RS (web services REST) 
* Jackson, une librairie de sérialisation/dé-sérialisation JSON 
* Guava, une librairie d’utilitaires Google
* Hibernate Validator, l’implémentation de référence de l’API Bean Validation (JSR 303) 
* SLF4J et Logback pour la gestion des traces
* Metrics pour le monitoring
* jDBI pour l’interfaçage rapide à une base de données relationnelle. Cette librairie est de bien plus bas niveau que JPA ou Hibernate et présente peu d’abstraction ce qui rend sa prise en main aisée
Ajout des librairies « dropwizard-* » pour charger les modules utilisation +++ des annotations
Peut être préféré à Dropwizard pour des composants simples. Maintenance un peu plus compliquée que SB
DI : dépendance tiers requise (ex : Google Guice)
Persistance : Hibernate ORM Framework seulement
Le serveur peut encaisser entre 30 000 et 50 000 requêtes par seconde.

## Spring Boot
Latest release: 1.3.6
Project based on Spring.
Could be preferred to DW for complex components.
DI : Spring
Persistence : Spring Data JPA (could use other ORM than hibernate)

## Vert.x
Latest release: 3.3.0
Allows to develop MS with different languages (Java, Javascript, Scala, Ruby, Python, Clojure)
Asynchronous : don't wait server processing to send response.

## Play
Latest release: 2.5.4
Play Framework makes it easy to create, build, and deploy web applications with Java & Scala. It is built on Akka, based on a lightweight and stateless architecture. It should be used for highly-scalable applications needing minimal CPU and memory resource consumption.

## Spark
Latest release: 2.5
Should be used for prototypes or small projects.

# Comparison
## DW vs SB
	Spring Boot	Dropwizard
HTTP	Tomcat (default), Jetty, Undertow	Jetty
REST API
Spring (default), JAX-RS	Jersey
Metrics	Spring	Dropwizard Metrics
JSON	Jackson, GSON, jason-simple	Jackson
Health Checks	Spring	Dropwizard
Logging	Logback, Log4j, Log4j2, Slf4j, Apache Commons logging	Logback, Slf4j
Official Integrations	Multiple starter POMs for official integrations	Hibernate Validator, Guava, Apache HTTP Client, Jersey client, JDBI, Liquibase, Mustache, Freemarker, Joda time
