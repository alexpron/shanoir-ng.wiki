Do steps for next microservices (see [part 4](https://github.com/fli-iam/shanoir-ng/wiki/Installation-guide-4\)-Docker-shanoir-ng-users) for more details):
* studies (port: 9901)
* studycards (port: 9902)
* datasets (port: 9903)

## Image creation
On microservice project directory, execute command:
- **`mvn clean package docker:build [-Pqualif/Prod]`**
    - if you want to skip tests launch: **`mvn clean package -DskipTests docker:build`**

## Database initialization
**TO DO ONCE**

- **_docker run --network=shanoir_ng_network --name shanoir-ng-[MICROSERVICE_NAME] -p [MICROSERVICE_PORT]:9900 --rm -v [MACHINE_PATH]/shanoirng/[MICROSERVICE_NAME]:/vol shanoir-ng/[MICROSERVICE_NAME] /dk/container_init**
    - **Note:** the container will import the user database from the old shanoir mysql db. This database is expected to be served by the host named *mysql*. If this mysql server is running natively on your machine, then add **`--add-host mysql:172.17.0.1`** in the command line.

## Run container
- **`docker run --network=shanoir_ng_network --name shanoir-ng-[MICROSERVICE_NAME] --restart=always -p [MICROSERVICE_PORT]:9900 -d -v [MACHINE_PATH]/shanoirng/[MICROSERVICE_NAME]:/vol shanoir-ng/[MICROSERVICE_NAME]`**
