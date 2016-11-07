Redis container has to be started first, see installation instruction for Redis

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