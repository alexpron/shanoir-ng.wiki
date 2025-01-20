### Development
* [Contributing to Shanoir](https://github.com/fli-iam/shanoir-ng/wiki/Contribution-Workflow)

### Shanoir-NG Developer Installation

The installation of a Shanoir NG application instance from source is based on a 4-stage process:
1. Compilation of source files (e.g. `.java`) into binaries (e.g. `.jar`)
2. Build of the Docker containers for each of the microservices from the dependencies and binaries 
3. Configuration of the microservices Docker containers
4. Deployment of the Docker containers and associated Docker volumes. 

#### [Quick First Install](https://github.com/alexpron/shanoir-ng/wiki/Quick-Installation)
The `Quick First Install` section explains how to install the Shanoir NG application from source for the first time relying on the [`bootstrap.sh`](https://github.com/fli-iam/shanoir-ng/blob/develop/bootstrap.sh) shell script.

#### [Quick Re Install](https://github.com/alexpron/shanoir-ng/wiki/Quick‐Reinstall)
The  `Quick Re Install` section describes how to update the Shanoir-NG application from source following modifications to the source code relying on the [`bootstrap.sh`](https://github.com/fli-iam/shanoir-ng/blob/develop/bootstrap.sh) shell script. 

#### [Step by Step Installation](https://github.com/alexpron/shanoir-ng/wiki/Developper-Installation-Step-by-Step)
The `Step-by-Step Installation` section essentially details the step of compiling source into binaries for each native operating system (Linux, MacOS, Windows). It also covers the configuration and deployment instructions, with variants for specific development cases.

>[!NOTE]
>To be used when the `bootstrap.sh` script does not work or for specific needs (e.g. redeployment of shanoir after modification of a single container).

### Testing
* [[Automated testing: Selenium tests|Automated-tests:-Selenium]]
* [Tests configuration](https://github.com/fli-iam/shanoir-ng/wiki/Tests-configuration)
* [Security Integration Tests](https://github.com/fli-iam/shanoir-ng/wiki/Security-Integration-Tests-%5BDRAFT%5D)
* [Qualification instances](https://github.com/alexpron/shanoir-ng/wiki/Testing-on-Qualification-Instances)

### Docker + Docker Compose
* [Remote debugging with docker-compose](https://github.com/fli-iam/shanoir-ng/wiki/Remote-debugging)
* [Docker compose with Shanoir front on host-machine](https://github.com/fli-iam/shanoir-ng/wiki/Docker-compose-with-Shanoir-front-on-host-machine)
* [Build and run Shanoir front with docker-compose via volume sharing](https://github.com/fli-iam/shanoir-ng/wiki/build-and-run-shanoir-front-with-docker-compose-via-volume-sharing)
* [Installation of Bruker2Dicom, Dicom2Nifti docker image](https://github.com/fli-iam/shanoir-ng/wiki/Installation-of-Bruker2Dicom-and-Dicom2Nifti)
* [How redeploy a single container using docker-compose](https://github.com/fli-iam/shanoir-ng/wiki/How-to-redeploy-a-single-micro-service-using-docker-compose)

### [REST- APIs](https://github.com/alexpron/shanoir-ng/wiki/shanoir-REST-apis-doc)