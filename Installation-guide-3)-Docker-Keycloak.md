Keycloak is an open source identity and access management solution.

# Configure the theme

First set the configuration of the shanoir theme for the keycloak common login page. Do it before build the image so this config will be applied directly.

In the project **shanoir-ng-keycloak** open **docker/shanoir-theme/login/theme.properties** and set :
* **assets** with the shanoir-ng assets directory
* **requestAccount** with the requestAccount page url

> If needed, you can modify the theme config (and other files) whil the container is running with the **docker cp** command. Example : 
> * (get the file from the container) **docker cp shanoir-ng-keycloak:/opt/jboss/keycloak/themes/shanoir-theme/login/theme.properties /users/me/**
> * (send back the file after edit) **docker cp /users/me/theme.properties shanoir-ng-keycloak:/opt/jboss/keycloak/themes/shanoir-theme/login/**

## Install docker
To install the docker, build the Dockerfile in the **shanoir-ng-keycloak** project. So in directory **docker**, use :

**docker build -t shanoir-ng/keycloak .**

Profiles can be used on image creation:
* dev (default)
* qualif
* prod

To use it, add **--build-arg profile=[profile]** to the command.

Ex: **docker build --build-arg profile=qualif -t shanoir-ng/keycloak .**

Then run the docker image with:

**docker run --network=shanoir_ng_network --name shanoir-ng-keycloak -d -p 8080:8080 -e KEYCLOAK_USER=admin -e KEYCLOAK_PASSWORD=admin shanoir-ng/keycloak**

## Configure Keycloak server
Keycloak administration console is used to configure server. Access to http://localhost:8080/auth/admin/master/console/ with login/password defined as container environment variable (admin/admin).

**Windows users: don't forget port redirection on virtualbox!**

### Create a new realm
On the left top of page, a menu appears when moving mouse on realm "Master". This menu allows to add a new realm.

Enter the name **shanoir-ng** and click on button **Create**.

### Create client shanoir-ng-front
Select created realm and click on menu **Clients**. Then create a new client by importing file **shanoir-ng-keycloak-init\scripts\shanoir-ng-front.json** on github.

### Create client shanoir-ng-users
Select created realm and click on menu **Clients**. Then create a new client by importing file **shanoir-ng-keycloak-init\scripts\shanoir-ng-users.json** on github.

### Create client shanoir-old
Select created realm and click on menu **Clients**. Then create a new client by importing file **shanoir-ng-keycloak-init\scripts\shanoir-old.json** on github.

### Set the shanoir-ng theme
You can apply a shanoir theme to the shanoir-ng login page by going into **Realm settings > Themes** then by setting **shanoir-theme** into "login page" and finally by clicking on **save**.

### Authentication script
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
    * Script Source: copy/paste content of file **shanoir-ng-keycloak-init\scripts\authentication_checkExpirationDate.js**
* Click on menu **Authentication > Bindings**
* Change **Browser flow** value with the new browser flow **Browser script** and save

## Import roles/users
Users should be imported into Keycloak database to allow authentication.
Steps to import data:
* Go to shanoir-ng-users project (found on github)
* Compile pom project with profile: **mvn install -Pinit-keycloak**
* if an error occurs, execute command **mvn install** on project **shanoir-ng-parent**
* Go to shanoir-ng-keycloak-init project (found on github)
* Configure application.yml to allow users microservice database access (profile _dev_)
* Compile pom project: **mvn package**
* Launch executable jar on target repository: **java -jar shanoir-ng-keycloak-init-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev** (if problems, logs are on _C:\\Temp\\shanoir-ng\\shanoir-ng-init-keycloak.log_)
