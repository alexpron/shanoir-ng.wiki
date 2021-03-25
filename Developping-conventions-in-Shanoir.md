Mise en place des règles de PR

Ajout d'une page "participer au développement de Shanoir" ? + README ?

(Julien : https://github.com/fli-iam/shanoir-ng/wiki/Contribution-Workflow)

Git flow
- master => tag/release, on prod
- develop => vers master
- shanoir-issue#XXX => vers develop
- shanoir-hotfix#XXX => vers master et vers develop

XXX = issue github.
/!\ toujours lier l'issue à la PR

Une PR/branche ne doit pas rester ouverte plus de 1 semaine (normalement 1 jour)

Eventuelle utilisation de feature flags si la feature est "risquée".

DECOUPAGE des PR => important pour Accélerer le développement

Respect des coding conventions:
- Basé sur https://google.github.io/styleguide/javaguide.html

JavaDoc non obligatoire => si pertinente

- ?? Pour Angular ??
- Ajout des scripts SQL tel que spécifié dans la PR d'Anthony

Pour aide:
- SonarLint installé sur Eclipse (Fichier de config à créer)
- SonarCloud => Integration with github Actions (not possible to break the build)
- Is it necessary ? Or checkstyle / PMD / Findbug ?
- ? Code coverage ?
- SaveActions sur eclipse (impression ecran à mettre)
- Eclipse format ?

Tests unitaires

- Tout nouveau code "logique" ajouté doit être couvert d'un test unitaire => NON

On fait fonction de la pertinence du code à tester.
Passer plus de temps sur des tests d'intégration 
- Si une ancienne méthode non couverte est modifiée, on ajoute les tests
- Le test unitaire doit bien tester logiquement le code (pas de test en succès tout le temps)

Coding convention des tests unitaires ?

Test Selenium ?
-> Possibilité d'ajouter des tests selenium (simple pour les entités de base)

Code review

Toutes ces règles doivent être respectées pour pouvoir passer en code review. 

C'est aussi le role du reviewer de vérifier que celles-ci sont bien respectées. 

Le reviewer doit aussi vérifier le coté fonctionnel des nouvelles lignes rajoutées.

On ne peut pas merger sa propre PR

Une nouvelle PR crée devient "prioritaire"

- Analyse du build (sonar + tests OK)
- Analyse technique du code (coding conventions)
- Analyse logique du code (Le code est-il idéal ? Fait-il ce qu'on demande ? impacts ailleurs ?)
- Verification de la couverture du code (et validité des tests)


