# Java
## Coding rules
Pour le java, tout nouveau code doit respecter le codeStyle de google: https://google.github.io/styleguide/javaguide.html

Principales caractéristiques:
- Utilisation du camelCase
- Présence de la javadoc détaillées sur chaque méthode et classe (non obligatoire sur les attributs)
- Utilisation intelligente des espaces et accolades pour une meilleure compréhension du code.
- Il est vital de commenter son code de manière utile et parcimonique. Le code doit être lui suffisamment clair pour ne pas avoir à commenter chaque ligne.

De manière générale, il est intéressant d'utiliser des outils tels que sonar (SonarLint est un outil intégrable sur la plupart des éditeurs) ou checkstyle.
On peut aussi utiliser les save-actions (par exemple sur eclipse).

## Tests unitaires
* OBLIGATOIRE: Chaque nouvelle ligne de code doit être fonctionnellement couverte par un test unitaire.
* RECOMMANDE: Il est possible de rajouter des tests selenium pour valider les écrans.

Les tests unitaires doivent tous passer avant de commit un changement sur la base de code.

## Code review
Toutes ces règles doivent être respectées pour pouvoir passer en code review. C'est aussi le role du reviewer de vérifier que celles-ci sont bien respectées.
Le reviewer doit aussi vérifier le coté fonctionnel des nouvelles lignes rajoutées.

# Angular

TODO:
Ask Julien Louis.

# Dockerfile
[Best practices](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/)

# Git flow
We follow a git flow development:
![](https://blog.axosoft.com/wp-content/uploads/2017/01/gitflow-diagram-768x973.png)

Branch naming:
- shanoir-issue#XXX with XXX the github issue number

When comiting, always describe precisely what is done in the comit.

