## Linux Installation Instructions

Requirements
Clone git

* Download or git clone the shanoir-ng code. 
 >[!NOTE]
 > Create and select the adapted branch according to the Shanoir [Git workflow](https://github.com/fli-iam/shanoir-ng/wiki/Contribution-Workflow#4---git-flow)

The installation of Shanoir NG happens in three steps :
1. BUILD
2. CONFIGURE 
3. DEPLOY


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
  


  

## 3. DEPLOY

0. ensure all containers are stopped and all volumes are destroyed 
 >[!WARNING]
 >this destroys all external volumes defined in the docker-compose .yml file used
   ```
   docker compose -f docker-compose-dev.yml down -v
   ```

1. deploy the database containers and wait until they are ready to accept
   incoming connections
   ```
   docker compose -f docker-compose-dev.yml up -d database keycloak-database 
   ```

2. initialise the keycloak container, then start it
   ```
   docker compose run --rm -e SHANOIR_MIGRATION=init keycloak 
   docker compose -f docker-compose-dev.yml up -d keycloak 
   ```

3. initialise each microservice
   ```
   for ms in users studies datasets import preclinical ; do
       docker compose run --rm -e SHANOIR_MIGRATION=init "$ms" 
   done
   ```

4. start the remaining containers
   ```
   docker compose -f docker-compose-dev.yml up -d 
   ```

