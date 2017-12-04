Keycloak is an open source identity and access management solution.

# Configure the theme
Configuration of the shanoir theme for the keycloak common login page depends on profile:

  - qualif
  - prod

(do not use *dev* because this profile expects the microservices to be run natively (not inside docker containers))

> If needed, you can modify the theme config (and other files) whil the container is running with the **docker cp** command. Example : 
> * (get the file from the container) **docker cp shanoir-ng-keycloak:/opt/jboss/keycloak/themes/shanoir-theme/login/theme.properties /users/me/**
> * (send back the file after edit) **docker cp /users/me/theme.properties shanoir-ng-keycloak:/opt/jboss/keycloak/themes/shanoir-theme/login/**


## Install the keycloak container
Before installing the docker for keycloak, compile **shanoir-ng-keycloak-auth** project. So compile maven pom:

	(cd shanoir-ng-keycloak-auth && mvn package)

Then, build the docker image from **shanoir-ng-keycloak/docker**:

	docker build -t shanoir-ng/keycloak shanoir-ng-keycloak/docker


Then run the docker image to initialize keycloak configuration:

**docker run --network=shanoir_ng_network --name shanoir-ng-keycloak --rm -p 8080:8080 -e PROFILE=[profile] -v [MACHINE_PATH]/shanoirng/keycloak:/vol shanoir-ng/keycloak /dk/container_init**
* MACHINE_PATH is the path on host machine where files are mount
    - Examples where $USER is connected user on host machine
        - linux: /home/$USER (but could be another directory)
        - windows: have to be /c/Users/$USER
**Note:** during the process, the container creates a user named 'ng-users' with a random password. This is the account that will be used by the shanoir-ng-users container to query and update keycloak's user database, you will need it when initialising the shanoir-ng-users container.


And re run the container with command:

**docker run --network=shanoir_ng_network --name shanoir-ng-keycloak -d -p 8080:8080 -e PROFILE=[profile] -v [MACHINE_PATH]/shanoirng/keycloak:/vol shanoir-ng/keycloak**

### Dockers on localhost (dev)
To use keycloak with dockers on dev machine, **hosts** file should be modified. Add this line:

127.0.0.1       shanoir-ng-nginx

# Configure Keycloak server
-
-## Import roles/users
-Users should be imported into Keycloak database to allow authentication.
-Steps to import data:
-* Go to shanoir-ng-users project (found on github)
-* Compile pom project with profile: **mvn install -Pinit-keycloak**
-* if an error occurs, execute command **mvn install -Pinit-keycloak** on project **shanoir-ng-parent**
-* Go to shanoir-ng-keycloak project (found on github)
-* Compile pom project: **mvn package**