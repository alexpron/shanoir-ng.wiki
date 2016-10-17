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

« dropwizard-* » librairies could be added to load modules => big use of annotations

Could be preffered to SB for simple components. Maintenance more complex than SB

DI : third part needed (ex : Google Guice)

Persistence : Hibernate ORM Framework only

30.000 to 50.000 requests by second.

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
HTTP
* SB: Tomcat (default), Jetty, Undertow
* DW: Jetty

REST API
* SB: Spring (default), JAX-RS
* DW: Jersey

Metrics
* SB: Spring
* DW: Dropwizard Metrics

JSON
* SB: Jackson, GSON, jason-simple
* DW: Jackson

Health Checks
* SB: Spring
* DW: Dropwizard

Logging
* SB: Logback, Log4j, Log4j2, Slf4j, Apache Commons logging
* DW: Logback, Slf4j

Official Integrations
* SB: Multiple starter POMs for official integrations
* DW: Hibernate Validator, Guava, Apache HTTP Client, Jersey client, JDBI, Liquibase, Mustache, Freemarker, Joda time

# Selected framework
We choose SpringBoot because:
* Based on Spring, a stable, mature and very known technology
* Easy to implement
* A lot of examples and documentations on the web
