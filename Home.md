# **Welcome to the Shanoir-NG Wiki!**

The Shanoir-NG Wiki is the first source of information for developers.
From this Wiki all additional resources will be linked.
If you are interested in Shanoir in general, e.g. from an user's point
of view, please go to https://project.inria.fr/shanoir.

Some additional documentations can be found in /shanoir-ng/docs folder.
We will soon link these extra documentations to this wiki.

## Project management
see ZenHub (you have to install the GitHub plugin for that)

## Deployment and installation (administration)
What do I have to do to install Shanoir-NG on a new server?
* [Deployment, see readme.md](https://github.com/fli-iam/shanoir-ng/)
* [Deployment of shanoir-ng-dev, see installation notes](https://github.com/fli-iam/shanoir-ng/wiki/Installation-notes)

## Developer documentation
### REST-API
* [REST-Tutorial](https://github.com/fli-iam/shanoir-ng/wiki/REST-Tutorial)
* [MS Studies](https://shanoir.irisa.fr/shanoir-ng/studies/swagger-ui.html) _not working yet_
* [MS Import](https://shanoir.irisa.fr/shanoir-ng/import/swagger-ui.html)
* [MS Datasets](https://shanoir.irisa.fr/shanoir-ng/datasets/swagger-ui.html)
* [MS Preclinical](https://shanoir.irisa.fr/shanoir-ng/preclinical/swagger-ui.html)

### Architecture (Macro + Micro)
* [Integration of new MS Boutiques](https://github.com/fli-iam/shanoir-ng/wiki/Integration-Boutiques)

### Setup your development environment
* [Installations: Git Java Maven Eclipse](https://github.com/fli-iam/shanoir-ng/wiki/Installations:-GIT-Java-Maven-Eclipse)
* [Installation: Docker](https://github.com/fli-iam/shanoir-ng/wiki/Installation-Docker)
* [Installation of local dev environment](https://github.com/fli-iam/shanoir-ng/wiki/Installation-of-local-dev-environment) **where the link is gone?**

### Docker + Docker Compose
* [Remote debugging with docker-compose](https://github.com/fli-iam/shanoir-ng/wiki/Remote-debugging)
* [Docker compose with Shanoir front on host-machine](https://github.com/fli-iam/shanoir-ng/wiki/Docker-compose-with-Shanoir-front-on-host-machine)
* [Build and run Shanoir front with docker-compose via volume sharing](https://github.com/fli-iam/shanoir-ng/wiki/build-and-run-shanoir-front-with-docker-compose-via-volume-sharing)
* [Installation of Bruker2Dicom, Dicom2Nifti docker image](https://github.com/fli-iam/shanoir-ng/wiki/Installation-of-Bruker2Dicom-and-Dicom2Nifti)
* [How redeploy a single container using docker-compose](https://github.com/fli-iam/shanoir-ng/wiki/How-to-redeploy-a-single-micro-service-using-docker-compose)

### Git
* [Shanoir-NG Workflow based on forking workflow: The steps to follow is described by command lines and schemas in the google doc](https://docs.google.com/presentation/d/1cPvW424nUt49S55DP7bfF1PSSV7909A1nVNzG-Rh23A/edit)

### Imports and exports
* [Imports overview](https://github.com/fli-iam/shanoir-ng/wiki/Imports-overview-tables)
* [Import DICOM Process Steps](https://github.com/fli-iam/shanoir-ng/wiki/DICOM-Import-Process-Steps)
* [Import DICOM ShanoirUploader](https://github.com/fli-iam/shanoir-ng/wiki/Import-DICOM-ShanoirUploader)
* [Shanoir Exchange Format (SEF)](https://github.com/fli-iam/shanoir-ng/wiki/shanoir-exchange-format)

### Security/Keycloak
* [Securing Keycloak](https://github.com/fli-iam/shanoir-ng/wiki/Keycloak-Securing)

### Solr search
* [Specification](https://github.com/fli-iam/shanoir-ng/wiki/Solr)

### Roles and rights
* [Specification](https://github.com/fli-iam/shanoir-ng/wiki/Roles-and-rights-specification)

### DCM4CHEE
* [Connect to web interface of dcm4chee archive 5](https://github.com/fli-iam/shanoir-ng/wiki/Connect-to-web-interface-of-dcm4che-archive-5)

### Coding
* [Coding conventions](https://github.com/fli-iam/shanoir-ng/wiki/Code-convention-and-best-practices)
* [Use LocalDate of Java 8 for back developments](https://github.com/fli-iam/shanoir-ng/wiki/Use-java.time-package-of-Java8-instead-of-former-java.util.Date-solution)

### Angular frontend
* [Web components](https://github.com/fli-iam/shanoir-ng/wiki/Web-components)

### Microservices
* [Keycloak](https://github.com/fli-iam/shanoir-ng/wiki/Keycloak)
* [Challenge scores](https://github.com/fli-iam/shanoir-ng/wiki/Shanoir-Challenge-scores-microservice-design)
* [How to add a new micro-service](https://github.com/fli-iam/shanoir-ng/wiki/Add-a-new-microservice-to-shanoir-ng)

### ShanoirUploader (includes ShanoirToolKit/ShanoirTK since Shanoir-NG introduction)
* [ShanoirUploader Wiki](https://github.com/fli-iam/shanoir-ng/wiki/ShanoirUploader)

### ShanoirToolKit (ShanoirTK)
* not maintained anymore as separate tool, now part of ShanoirUploader to provide the same functionality

### Testing
* [[Automated testing: Selenium tests|Automated-tests:-Selenium]]
* [Manual testing - Users Management](https://github.com/fli-iam/shanoir-ng/wiki/manual-testing-users-management)
* [Tests configuration](https://github.com/fli-iam/shanoir-ng/wiki/Tests-configuration)
* [Security Integration Tests](https://github.com/fli-iam/shanoir-ng/wiki/Security-Integration-Tests-%5BDRAFT%5D)

### Qualif
We can redeploy on qualif:
- « build-shanoir-ng-new » pour reconstruire les images,
- et « reset-qualif-shanoir » pour relancer le déploiement (50 min)
- /var/log/dk/deploy-nightly-qualif.log
- /var/log/dk/qualif/dbdump-pre-migration.sql all databases before migration (as created by the ms)
- /var/log/dk/qualif/dbdump-post-migration.sql all databases after migration
- /var/log/dk/qualif/dbdump-prod-studies.sql production users db
- /var/log/dk/qualif/dbdump-prod-users.sql production studies db
- dk exec -t -i qualif-database mysql -uxxxx -pxxxx
- Logs: /var/log/dk/qualif/shanoir-ng
- https://shanoir-qualif.irisa.fr/auth/admin