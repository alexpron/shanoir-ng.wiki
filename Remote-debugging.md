# [New Method]
With this method, we will launch a microservice in debug mode inside Eclipse with Spring boot plugin. A change in the code can be made and the microservice restarted in less then 20 seconds.
Example with shanoir-ng-import

**0) Install Spring Boot plugin for Eclipse**

**1) Create a new Spring Boot App Debug configuration**

Project: shanoir-ng-import

Profile: dev

**2) Start shanoir-ng dev locally**

Deploy project with maven

Launch projet with docker-compose or bootstrap.sh

**3) Change config of Nginx to map shanoir-ng-import to local MS in shanoir-ng-nginx**

`docker-compose exec nginx sh`

WINDOWS

`sed -i 's,import:9903,host.docker.internal:9923/,g' /etc/nginx/shanoir.conf && nginx -s reload`

LINUX

`sed -i 's,import:9903,172.17.0.1:9923,g' /etc/nginx/shanoir.conf && nginx -s reload`

**Possible errors:**
Clean up certificate (PKIX exception in outside docker-compose MS, to do only the first time)

Get certificate with browser from https://shanoir-ng-nginx

On your own machine:

`cd /path_of_the_certificate`

`sudo keytool -delete -alias shanoir-ng-nginx`

`sudo keytool -import -alias shanoir-ng-nginx -file shanoir-ng-nginx.crt -keystore $JAVA_HOME/jre/lib/security/cacerts`

The password of the certificat could be asked here. Use the default one ('changeit')

**Share a common folder (example /tmp folder for import purpose)**

Debugged microservice will automatically use "local" (host) folders. If some folders has to be shared with other microservice, you can configure docker volumes to use local (host) folders too.

In docker-compose.yml, for every service where it's necessary change

`  datasets:`

`[...]`

    `volumes:`

      `- tmp:/tmp`

instead of 

     `- "tmp:/tmp"`

# [Archive]

Based on docker-compose deployment

This page describes how to enable remote debugging between Eclipse
and a microservice running in a docker container.

1. Decide which microservice you want to debug, we take the example of "studies" here
2. Open the Dockerfile of studies ms in /docker-compose/studies/Dockerfile
3. Switch on using comment symbol "#" between the last lines of entrypoint to enable remote
debugging on the port e.g. 9912 (Tomcat will open this port then for remote debugging)
4. Assure, that in the docker-compose file the port 9912 is exposed and open for outside
connection (already pre-configured for studies)
5. Start on using docker-compose up (no Maven build required here as all in docker)
(the studies microservice is now waiting for your remote debugging connection and until that in sleep mode)
6. Open Eclipse and configure remote debugging:
* 6.1 Open the project of your interest, e.g. studies
* 6.2 Open "Debug configurations..."
* 6.3 Add "Remote Java Application" and start debugging
* 6.4. Add a break-point on the desired line of code
7. Connect with user interface, log-in and go where you want to debug
8. Use debugger in Eclipse

That's it, have fun.