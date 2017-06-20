Keycloak is an open source identity and access management solution.

# Configure the theme
Configuration of the shanoir theme for the keycloak common login page depends on profile:
* dev (default)
* qualif
* prod

> If needed, you can modify the theme config (and other files) whil the container is running with the **docker cp** command. Example : 
> * (get the file from the container) **docker cp shanoir-ng-keycloak:/opt/jboss/keycloak/themes/shanoir-theme/login/theme.properties /users/me/**
> * (send back the file after edit) **docker cp /users/me/theme.properties shanoir-ng-keycloak:/opt/jboss/keycloak/themes/shanoir-theme/login/**

# Install dockers
To mount Keycloak data on host machine, we have to create a MySQL container and link Keycloak container to it.

## Install MySQL docker
To install the MySQL docker for keycloak, build the Dockerfile in the **shanoir-ng-keycloak** project. So in directory **dockers > mysql**, use :

**docker build -t shanoir-ng/keycloak-mysql .**

Then run the docker image with:

**docker run --network=shanoir_ng_network --name shanoir-ng-keycloak-mysql -e MYSQL_DATABASE=keycloak -e MYSQL_USER=keycloak -e MYSQL_PASSWORD=keycloak -e MYSQL_ROOT_PASSWORD=root -d -v [MACHINE_PATH]/shanoirng/keycloak:/vol shanoir-ng/keycloak-mysql**

* MACHINE_PATH is the path on host machine where files are mount
* Examples where $USER is connected user on host machine
    * linux: /home/$USER (but could be another directory)
    * windows: have to be /c/Users/$USER

Wait 1 minute until database is populated and continue installation:

## Install Keycloak docker
Before installing the docker for keycloak, compile **shanoir-ng-keycloak-init** project. So in this directory, compile maven pom:

**mvn package**

To install the docker, build the Dockerfile in the **shanoir-ng-keycloak** project. So in directory **dockers > keyclaok**, use :

**docker build -t shanoir-ng/keycloak .**

Then run the docker image to initialize keycloak configuration:

**docker run --network=shanoir_ng_network --name shanoir-ng-keycloak -d -p 8080:8080 -e MYSQL_PORT_3306_TCP_ADDR=shanoir-ng-keycloak-mysql -e MYSQL_PORT_3306_TCP_PORT=3306 -e MYSQL_DATABASE=keycloak -e MYSQL_USER=keycloak -e MYSQL_PASSWORD=keycloak -e KEYCLOAK_USER=admin -e KEYCLOAK_PASSWORD=admin -e DOCKER_PROFILE=[profile] -e SHANOIR_SERVER_URL=[url] -e SMTP_HOST=[host]-e SMTP_PORT=[port] --entrypoint /dk/container_init shanoir-ng/keycloak**

Profiles should be used on container creation (environment variable):
* dev
* qualif
* prod

Shanoir server url could be "http://localhost", "https://shanoir-qualif.irisa.fr" or another URL

Wait 3 minutes until database is populated and container is stopped then remove container:

**docker rm -f shanoir-ng-keycloak**

And re run the container with command:

**docker run --network=shanoir_ng_network --name shanoir-ng-keycloak -d -p 8080:8080 -e MYSQL_PORT_3306_TCP_ADDR=shanoir-ng-keycloak-mysql -e MYSQL_PORT_3306_TCP_PORT=3306 -e MYSQL_DATABASE=keycloak -e MYSQL_USER=keycloak -e MYSQL_PASSWORD=keycloak -e DOCKER_PROFILE=[profile] shanoir-ng/keycloak**

### Dockers on localhost (dev)
To use keycloak with dockers on dev machine, **hosts** file should be modified. Add this line:

127.0.0.1       shanoir-ng-nginx

# Configure Keycloak server

## Import roles/users
Users should be imported into Keycloak database to allow authentication.
Steps to import data:
* Go to shanoir-ng-users project (found on github)
* Compile pom project with profile: **mvn install -Pinit-keycloak**
* if an error occurs, execute command **mvn install -Pinit-keycloak** on project **shanoir-ng-parent**
* Go to shanoir-ng-keycloak project (found on github)
* Compile pom project: **mvn package**
