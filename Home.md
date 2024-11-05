# Welcome to the Wiki of Shanoir‐NG !

- The Shanoir-NG Wiki is the first source of information.
- From this Wiki all additional information will be linked.

Find general information and news on the Shanoir website:
* [Project Shanoir](https://project.inria.fr/shanoir/)
* [News](https://project.inria.fr/shanoir/news/)

## Users
### Main tutorials
| Tutorial                                                                                                    | Topic                                                                              | Useful For | Comment |
|-------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|---|---------|
| [Shanoir User Guide](https://docs.google.com/document/d/1kfsYJXxm3Ts0_qxCxDIPeSdwZnvjh2qhzb9jQbpobt4/edit#) | Step by Step Guide on main manipulations on a Shanoir Instance Graphical Interface | Shanoir User | available on home page of Shanoir-NG Web-GUI instance |
| [ShanoirUploader User Guide](https://github.com/fli-iam/shanoir-ng/wiki/User-Guide)                         | User uploading data with ShanoirUploader to a Shanoir instance                     |   |

### Features Tutorial
| Tutorial                                                                                                    | Topic                                                   | Useful For                                              | Comment |
|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|---------------------------------------------------------|---------|
| [Subject Tags Tutorial](https://github.com/fli-iam/shanoir-ng/wiki/Shanoir-TAGS-tutoriel)                   |   Shanoir Subject Level Tags                            |                                                         |         |
| [Copy of datasets](https://github.com/fli-iam/shanoir-ng/wiki/Copy-of-datasets)                             |   Shanoir Processed Dataset                             |                                                         |         |
| [Statistics export](https://github.com/fli-iam/shanoir-ng/wiki/Statistics-export)                           |   Shanoir Statistics Export                             |                                                         |         |
| [VIP processing through Shanoir](https://github.com/fli-iam/shanoir-ng/wiki/VIP-processing-through-Shanoir) |   Processing Shanoir Datasets through VIP               |                                                         |         |


## Developers (DEV)

### Development
* [Contributing to Shanoir](https://github.com/fli-iam/shanoir-ng/wiki/Contribution-Workflow)
* [Shanoir-NG Workflow based on forking workflow: The steps to 
  follow is described by command lines and schemas in the google doc](https://docs.google.com/presentation/d/1cPvW424nUt49S55DP7bfF1PSSV7909A1nVNzG-Rh23A/edit)

### Shanoir-NG Developper Installation
####  Setup your development environment
* [Installations: Git Java Maven Eclipse](https://github.com/fli-iam/shanoir-ng/wiki/Installations:-GIT-Java-Maven-Eclipse)
* [Installation: Docker](https://github.com/fli-iam/shanoir-ng/wiki/Installation-Docker)


### Testing
* [[Automated testing: Selenium tests|Automated-tests:-Selenium]]
* [Tests configuration](https://github.com/fli-iam/shanoir-ng/wiki/Tests-configuration)
* [Security Integration Tests](https://github.com/fli-iam/shanoir-ng/wiki/Security-Integration-Tests-%5BDRAFT%5D)

### Deploy Qualif
[Deploy-Qualif](deploy-qualif.md)

### Docker + Docker Compose
* [Remote debugging with docker-compose](https://github.com/fli-iam/shanoir-ng/wiki/Remote-debugging)
* [Docker compose with Shanoir front on host-machine](https://github.com/fli-iam/shanoir-ng/wiki/Docker-compose-with-Shanoir-front-on-host-machine)
* [Build and run Shanoir front with docker-compose via volume sharing](https://github.com/fli-iam/shanoir-ng/wiki/build-and-run-shanoir-front-with-docker-compose-via-volume-sharing)
* [Installation of Bruker2Dicom, Dicom2Nifti docker image](https://github.com/fli-iam/shanoir-ng/wiki/Installation-of-Bruker2Dicom-and-Dicom2Nifti)
* [How redeploy a single container using docker-compose](https://github.com/fli-iam/shanoir-ng/wiki/How-to-redeploy-a-single-micro-service-using-docker-compose)


### REST-APIs
* [REST-Tutorial](https://github.com/fli-iam/shanoir-ng/wiki/REST-Tutorial)
#### Shanoir-NG-REST-API
* [MS Studies Swagger doc](https://shanoir.irisa.fr/shanoir-ng/studies/swagger-ui/index.html)
* [MS Import Swagger doc](https://shanoir.irisa.fr/shanoir-ng/import/swagger-ui/index.html)
* [MS Datasets Swagger doc](https://shanoir.irisa.fr/shanoir-ng/datasets/swagger-ui/index.html)
* [MS Datasets Details](https://github.com/fli-iam/shanoir-ng/wiki/Dataset-Rest-API)
* [MS Preclinical Swagger doc](https://shanoir.irisa.fr/shanoir-ng/preclinical/swagger-ui/index.html)

##### DICOMWeb-REST-API
* [DICOMWeb](https://github.com/fli-iam/shanoir-ng/wiki/DICOMWeb)



### Shanoir Architecture (Macro + Micro)


#### Microservices
* [How to add a new micro-service](https://github.com/fli-iam/shanoir-ng/wiki/Add-a-new-microservice-to-shanoir-ng)

#### Imports and exports
* [Imports overview](https://github.com/fli-iam/shanoir-ng/wiki/Imports-overview-tables)
* [Imports architecture](https://github.com/fli-iam/shanoir-ng/wiki/Imports-architecture)
* [Import DICOM Process Steps](https://github.com/fli-iam/shanoir-ng/wiki/DICOM-Import-Process-Steps)
* [Import DICOM ShanoirUploader](https://github.com/fli-iam/shanoir-ng/wiki/Import-DICOM-ShanoirUploader)
* [Mass Import ShanoirUploader](https://github.com/fli-iam/shanoir-ng/wiki/%5BSpecification---Shanoir-Uploader%5D-Mass-import-from-a-folder)
* [BIDS Specification](https://github.com/fli-iam/shanoir-ng/wiki/BIDS-Specification)
* [MR Spectroscopy](https://github.com/fli-iam/shanoir-ng/wiki/MR-Spectroscopy)
* [PT Specification](https://github.com/fli-iam/shanoir-ng/wiki/PET)
* [Shanoir Exchange Format (SEF)](https://github.com/fli-iam/shanoir-ng/wiki/shanoir-exchange-format)
* [Study Cards Specification](https://github.com/fli-iam/shanoir-ng/wiki/Study-Cards-specification)
* [Re-apply Study Cards Specification](https://github.com/fli-iam/shanoir-ng/wiki/Studycard-reaplication-%5BDRAFT%5D)
* [Develop a new import type](https://github.com/fli-iam/shanoir-ng/wiki/%5BDevelopment%5D-Create-a-new-import---dataset-type)
* [Remove study cards from import](https://github.com/fli-iam/shanoir-ng/wiki/Remove-study-card-from-imports)

#### Security/Keycloak
* [Keycloak](https://github.com/fli-iam/shanoir-ng/wiki/Keycloak)
* [Securing Keycloak](https://github.com/fli-iam/shanoir-ng/wiki/Keycloak-Securing)

#### DCM4CHEE (internal PACS of Shanoir-NG)
* [DCM4CHEE GitHub page](https://github.com/dcm4che/dcm4chee-arc-light)
* [DICOM files storage](https://github.com/fli-iam/shanoir-ng/wiki/DICOM-files-storage)
* [Connect to web interface of dcm4chee archive 5](https://github.com/fli-iam/shanoir-ng/wiki/Connect-to-web-interface-of-dcm4che-archive-5)

#### Angular frontend
* [Web components](https://github.com/fli-iam/shanoir-ng/wiki/Web-components)

#### Solr
* [Add a Solr facet](https://github.com/fli-iam/shanoir-ng/wiki/Add-a-new-Solr-search-facet)

#### Viewers
* [OHIF-Viewer](https://github.com/fli-iam/shanoir-ng/wiki/ohif-viewer)

#### Miscelleaneous 
* [Integration of new MS Boutiques](https://github.com/fli-iam/shanoir-ng/wiki/Integration-Boutiques)
* [Challenge scores](https://github.com/fli-iam/shanoir-ng/wiki/Shanoir-Challenge-scores-microservice-design)


## Operations (OPS): Shanoir Instance Administration

### Installation

What do I have to do to install a Shanoir-NG instance on a new server?

* [Deployment, see readme.md](https://github.com/fli-iam/shanoir-ng/)
* [Deployment of shanoir-ng-dev, see installation notes](https://github.com/fli-iam/shanoir-ng/wiki/Installation-notes)

### Maintenance
* [Scheduled tasks](https://github.com/fli-iam/shanoir-ng/wiki/Scheduled-tasks)
* [Storage](https://github.com/fli-iam/shanoir-ng/wiki/storage)


### Configuration
* [Configuring Import from PACS](https://github.com/fli-iam/shanoir-ng/wiki/import-from-pacs-configuration)
* [Configuring Connection with a VIP instance](Configuring-connection-with-a-VIP-instance)


## Shanoir Project Management

* [Project Shanoir](https://project.inria.fr/shanoir/)

### Roadmap
* [Roadmap process](https://github.com/fli-iam/shanoir-ng/wiki/roadmap-process)
* [Roadmap](https://github.com/fli-iam/shanoir-ng/issues?q=is%3Aopen+is%3Aissue+label%3AROADMAP)
* [Release notes](https://github.com/fli-iam/shanoir-ng/wiki/release-notes)

### Functional specifications
#### Roles and rights
* [Specification on roles and rights](https://github.com/fli-iam/shanoir-ng/wiki/Roles-and-rights-specification)
* [Specification on data user agreement (DUA)](https://github.com/fli-iam/shanoir-ng/wiki/data-user-agreement)
* [Specification on access by center limitation](https://github.com/fli-iam/shanoir-ng/wiki/Dataset-visualization-limit-by-center)
#### Solr search/downloads
* [Search specification](https://github.com/fli-iam/shanoir-ng/wiki/Solr)
* [Download options](https://github.com/fli-iam/shanoir-ng/wiki/download-options)
#### Study storage volume
* [Specifications](https://github.com/fli-iam/shanoir-ng/wiki/Study-storage-volume)
### Subject tags
* [Specification](https://github.com/fli-iam/shanoir-ng/wiki/Shanoir-TAGS)

## Deprecated documentation

>[!NOTE]
> Some additional documentation (mostly deprecated) can be found 
> in the [/shanoir-ng/docs](https://github.com/fli-iam/shanoir-ng/tree/develop/docs) 
> folder.
