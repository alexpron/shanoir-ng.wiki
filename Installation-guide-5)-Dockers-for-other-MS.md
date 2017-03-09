Do steps for next microservices (see [part 4](https://github.com/fli-iam/shanoir-ng/wiki/Installation-guide-4\)-Docker-shanoir-ng-users) for more details):
* centers (port: 9901)
* studies (port: 9902)

## Image creation
On microservice project directory, execute command:
- **_mvn clean package docker:build_**
    - if you want to skip tests launch: **mvn clean package -DskipTests docker:build**

## Database initialization
**TO DO ONCE**

- **_docker run --network=shanoir_ng_network --name shanoir-ng-[MICROSERVICE_NAME] --restart=always -p [MICROSERVICE_PORT]:9900 -d -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=shanoir_ng_[MICROSERVICE_NAME] -e MYSQL_USER=shanoir -e MYSQL_PASSWORD=shanoir -v [MACHINE_PATH]/shanoirng/[MICROSERVICE_NAME]:/vol shanoir-ng/[MICROSERVICE_NAME] /dk/container_init_**
- Wait 2 minutes until database is populated and remove container
    - **_docker rm -f shanoir-ng-[MICROSERVICE_NAME]_**

## Run container
- **_docker run --network=shanoir_ng_network --name shanoir-ng-[MICROSERVICE_NAME] --restart=always -p [MICROSERVICE_PORT]:9900 -d -v [MACHINE_PATH]/shanoirng/[MICROSERVICE_NAME]:/vol shanoir-ng/[MICROSERVICE_NAME]_**
