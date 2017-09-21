Main Server, Zuul API Gateway:

- Set access to Docker for Mac for Maven Plugin com.spotify (if not yet done)
    - vi .bash_profile and insert line:
export DOCKER_HOST=unix:///var/run/docker.sock

- Build the docker image shanoir-ng/users

    - **`(cd shanoir-ng-users && mvn clean package docker:build -Pqualif)`**
    - if not done, for Windows use **`docker-machine env`** in command prompt before previous command
    - if you want to skip tests launch: **`mvn clean package -DskipTests docker:build`**

- Check if image has been created: **`docker images shanoir-ng/users`**

- Start container from image and initialize it (**TO DO ONLY ONCE**)
    - **`docker run --network=shanoir_ng_network --name shanoir-ng-users -p 9900:9900 --rm -v [MACHINE_PATH]/shanoirng/users:/vol shanoir-ng/users /dk/container_init [NG_USERS_PASSWORD]`**
    - **Note:** the container will import the user database from the old shanoir mysql db. This database is expected to be served by the host named *mysql*. If this mysql server is running natively on your machine, then add **`--add-host mysql:172.17.0.1`** in the command line.
    - MACHINE_PATH is the path on host machine where files are mount
    - Examples where $USER is connected user on host machine
        - linux: /home/$USER (but could be another directory)
        - windows: have to be /c/Users/$USER
- Start container from image
    - **`docker run --network=shanoir_ng_network --name shanoir-ng-users --restart=always -p 9900:9900 -d -v [MACHINE_PATH]/shanoirng/users:/vol shanoir-ng/users`**
    - MACHINE_PATH is the path on host machine where files are mount
    - Examples where $USER is connected user on host machine
        - linux: /home/$USER (but could be another directory)
        - windows: have to be /c/Users/$USER

### Development mode

For development, it's better not to use docker. Maven profile "dev" allows to launch project from eclipse on port 9901.

You should configure SQL configuration and other configurations in "application.yml" first.
**DO NOT COMMIT YOUR MODIFICATIONS**

Password for all users: &a1A&a1A
