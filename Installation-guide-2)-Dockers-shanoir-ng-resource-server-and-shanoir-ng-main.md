Redis container has to be started first, see installation instruction for Redis

Resource Server:

- Set access to Docker for Mac for Maven Plugin com.spotify
    - vi .bash_profile and insert line:
export DOCKER_HOST=unix:///var/run/docker.sock
- mvn clean package docker:build
    - for Windows use mvn clean package and launch application from eclipse (Run as Spring Boot App)
    - windows docker configuration will be set later
- Check if image has been created: docker images
- Start container from image
    - docker run --name shanoir-ng-resource-server --restart=always -p 9901:9901 -d --link shanoir-ng-redis:redis resource-server-shanoir-ng
    - explanation: links redis container into resource server
- Check if container has started: docker ps -a

Main Server, Zuul API Gateway:

- Set access to Docker for Mac for Maven Plugin com.spotify (if not yet done)
    - vi .bash_profile and insert line:
export DOCKER_HOST=unix:///var/run/docker.sock
- mvn clean package docker:build
    - for Windows use mvn clean package and launch application from eclipse (Run as Spring Boot App)
    - windows docker configuration will be set later
- Check if image has been created: docker images
- Start container from image
    - docker run --name shanoir-ng-main --restart=always -p 9900:9900 -d --link shanoir-ng-redis:redis --link shanoir-ng-resource-server:resource main-shanoir-ng