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

**docker run --network=shanoir_ng_network --name shanoir-ng-keycloak-mysql -e MYSQL_DATABASE=keycloak -e MYSQL_USER=keycloak -e MYSQL_PASSWORD=password -e MYSQL_ROOT_PASSWORD=root_password -d -v [MACHINE_PATH]/shanoirng/keycloak:/vol shanoir-ng/keycloak-mysql**

* MACHINE_PATH is the path on host machine where files are mount
* Examples where $USER is connected user on host machine
    * linux: /home/$USER (but could be another directory)
    * windows: have to be /c/Users/$USER

## Install Keycloak docker
To install the docker, build the Dockerfile in the **shanoir-ng-keycloak** project. So in directory **dockers > keyclaok**, use :

**docker build -t shanoir-ng/keycloak .**

Profiles should be used on image creation:
* dev (default)
* qualif
* prod

To use it, add **--build-arg profile=[profile]** to the command.

Ex: **docker build --build-arg profile=qualif -t shanoir-ng/keycloak .**

Then run the docker image with:

**docker run --network=shanoir_ng_network --name shanoir-ng-keycloak -d -p 8080:8080 -e MYSQL_PORT_3306_TCP_ADDR=shanoir-ng-keycloak-mysql -e MYSQL_PORT_3306_TCP_PORT=3306 -e KEYCLOAK_USER=admin -e KEYCLOAK_PASSWORD=admin shanoir-ng/keycloak**

# Configure Keycloak server
Keycloak administration console is used to configure server. Access to http://localhost:8080/auth/admin/master/console/ with login/password defined as container environment variable (admin/admin).

**Windows users: don't forget port redirection on virtualbox!**

## Create a new realm
On the left top of page, a menu appears when moving mouse on realm "Master". This menu allows to add a new realm.

Enter the name **shanoir-ng** and click on button **Create**.

## Create client shanoir-ng-front
Select created realm and click on menu **Clients**. Then create a new client by importing file **shanoir-ng-keycloak\scripts\shanoir-ng-front.json** on github.

## Create clients for backend microservices
Create a client for these microservices:
* shanoir-ng-users
* shanoir-ng-centers

Steps: Select created realm and click on menu **Clients**. Then create a new client by importing file **shanoir-ng-keycloak\scripts\[MICROSERVICE_NAME].json** on github.

## Create client shanoir-old
Select created realm and click on menu **Clients**. Then create a new client by importing file **shanoir-ng-keycloak\scripts\shanoir-old.json** on github.

## Set the shanoir-ng theme
You can apply a shanoir theme to the shanoir-ng login page by going into **Realm settings > Themes** then by setting **shanoir-theme** into "login page" and finally by clicking on **save**.

## Configure the login page
In menu **Realm settings > Login**, enable **Forgot password** and click on **save**.

## Authentication scripts
Expiration date is managed with a script on authentication.

To enable this script, follow next steps on admin console:
* On realm **shanoir-ng** go to menu **Authentication**
* Copy flow **Browser** and name it **Browser script**
* On flow **Browser script** add an execution of type **Script**
* Set it as **required**
* Configure this execution (button **Actions** on grid) with these values:
    * Alias: CheckExpirationDateConfig
    * Script Name: CheckExpirationDate
    * Script Description: Check expiration date on login
    * Script Source: copy/paste content of file **shanoir-ng-keycloak\scripts\authentication_checkExpirationDate.js**
* Click on menu **Authentication > Bindings**
* Change **Browser flow** value with the new browser flow **Browser script** and save

Login date update is managed with an action.
* On realm **shanoir-ng** go to menu **Registration**
* Click on **Record Login Date Action**
* Select **Default Action"

# Import roles/users
Users should be imported into Keycloak database to allow authentication.
Steps to import data:
* Go to shanoir-ng-users project (found on github)
* Compile pom project with profile: **mvn install -Pinit-keycloak**
* if an error occurs, execute command **mvn install -Pinit-keycloak** on project **shanoir-ng-parent**
* Go to shanoir-ng-keycloak project (found on github)
* Compile pom project: **mvn package**
