## Linux Installation Instructions

### [Install Requirements](https://github.com/fli-iam/shanoir-ng/wiki/Requirements) 


### [Clone the Shanoir-NG repository](https://github.com/alexpron/shanoir-ng/)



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
  `docker-compose/` folder to be used for building the docker images

### 1.2 Build the docker images
In the shanoir-ng folder run: 
  ```
  docker compose -f docker-compose-dev.yml build
  ```
  


  


