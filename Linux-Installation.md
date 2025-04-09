## Linux Installation Instructions

### Install Linux Requirements

* Java 21 (since migration to Spring Boot 3.1.2)(https://www.oracle.com/fr/java/technologies/downloads/#java21)
* Docker (https://docs.docker.com/install/)
* Docker Compose 3 (https://docs.docker.com/compose/install/)
* Maven 3 (https://maven.apache.org/download.cgi)
* at least 10GB of available RAM


### Clone the Shanoir-NG repository

1. Create a fork of the [Shanoir-NG official repository](https://github.com/fli-iam/shanoir-ng)

2. Clone the fork locally following the [Cloning Instructions](https://github.com/fli-iam/shanoir-ng/wiki/Cloning) 

3. Create/Select the appropriate git branch according to the [Shanoir Git Flow](https://github.com/fli-iam/shanoir-ng/wiki/Contribution-Workflow#4---git-flow)

## 1.BUILD

The build consists of two stages: 
1. build the microservices 
2. build the docker images

>[!NOTE] 
> In the [Shanoir-NG source tree](https://github.com/fli-iam/shanoir-ng): 
> + each microservice is located in a separate `shanoir-ng-*/`directory containing a maven project. 
>
> + `shanoir-ng-parent` is a meta-project that includes all the other projects. 
>
> + Docker images contextes are located in the `docker-compose/*/` directories.

### 1.1 Build the microservices

In the `shanoir-ng/shanoir-ng-parent` folder execute the Maven build with the following command:
  ```
  mvn clean install -DskipTests
  ```

  The build creates all `.jar` and `.js` executable files and stores a copy into the
  docker-compose/ folder to be used for building the docker images

### 1.2 Build the docker images
In the shanoir-ng folder run: 
  ```
  docker compose -f docker-compose-dev.yml build
  ```
  


  


