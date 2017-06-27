Main Server, Zuul API Gateway:

- Set access to Docker for Mac for Maven Plugin com.spotify (if not yet done)
    - vi .bash_profile and insert line:
export DOCKER_HOST=unix:///var/run/docker.sock
- If not exist, create template image with debian, java8, mariadb and python
    - go to directory "[SHANOIR-NG_PROJECT-HOME]\shanoir-ng-template\DockerWithJdk8AndMariaDbAndPython"
    - execute command **_docker build -t shanoir-ng/debianjava8mariadbpython:latest ._**
        - if not done, for Windows use **_docker-machine env_** in command prompt before previous command
- **_mvn clean package docker:build [-Pqualif/Prod]_**
    - do that in directory "[SHANOIR-NG_PROJECT-HOME]\shanoir-ng-users   
    - if not done, for Windows use **_docker-machine env_** in command prompt before previous command
    - if you want to skip tests launch: **mvn clean package -DskipTests docker:build**
- Check if image has been created: docker images
- Start container from image and initialize it (**TO DO ONLY ONCE**)
    - **_docker run --network=shanoir_ng_network --name shanoir-ng-users -p 9900:9900 -d -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=shanoir_ng_users -e MYSQL_USER=shanoir -e MYSQL_PASSWORD=shanoir -e KEYCLOAK_USER=admin -e KEYCLOAK_PASSWORD=admin -v [MACHINE_PATH]/shanoirng/users:/vol shanoir-ng/users /dk/container_init_**
    - MACHINE_PATH is the path on host machine where files are mount
    - Examples where $USER is connected user on host machine
        - linux: /home/$USER (but could be another directory)
        - windows: have to be /c/Users/$USER
- Wait 5 minutes (until roles and users are imported into Keycloak server) until container is stopped then remove container
    - **_docker rm -f shanoir-ng-users_**
- Start container from image
    - **_docker run --network=shanoir_ng_network --name shanoir-ng-users --restart=always -p 9900:9900 -d -v [MACHINE_PATH]/shanoirng/users:/vol shanoir-ng/users_**
    - MACHINE_PATH is the path on host machine where files are mount
    - Examples where $USER is connected user on host machine
        - linux: /home/$USER (but could be another directory)
        - windows: have to be /c/Users/$USER

### Development mode

For development, it's better not to use docker. Maven profile "dev" allows to launch project from eclipse on port 9901.

You should configure SQL configuration and other configurations in "application.yml" first.
**DO NOT COMMIT YOUR MODIFICATIONS**

Password for all users: &a1A&a1A