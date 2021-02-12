# [New Method]
With this method, we will launch a microservice in debug mode inside Eclipse with Spring boot plugin. A change in the code can be made and the microservice restarted in less then 20 seconds.
Example with shanoir-ng-import

**0) Install Spring Boot plugin for Eclipse**

**1) Create a new Spring Boot App Debug configuration**

Right-click on the shanoir-ng-import project, choose "Debug as > debug configurations..."

In the Debug Configurations window, double click the Spring Boot App in the left menu to create a new config. 

In the Spring Boot tab, choose:

    - Project: shanoir-ng-import

    - Main type: org.shanoir.ng.ShanoirDatasetApplication

    - Profile: dev

In the arguments tab you can add "-Djava.security.egd=file:/dev/./urandom" to the VM arguments.

In the JRE tab, choose the JRE you want to use ; it will be important to import the certificate in this specific JRE.

**2) Start shanoir-ng locally (in development mode)**

Deploy project with maven: 
 - in shanoir-ng-parent: `mvn install -DskipTests`.

Modify the `Dockerfile` of the service you want to debug: 
 - Set the Entrypoint of `docker-compose/import/Dockerfile` to `ENTRYPOINT ["/bin/entrypoint", "java", "-Xdebug", "-Xrunjdwp:transport=dt_socket,server=y,address=9913,suspend=y", "-Djava.security.egd=file:/dev/./urandom", "-Dspring.profiles.active=dev", "-jar", "/shanoir-ng-import.jar"]` by decommenting / commenting the last lines accordingly.

Now, the docker container will wait for a remote debugger to connect and launch the service.

Make sure your local project can write in `/var/log/shanoir-ng-logs/`.
If not, create the directory: `sudo mkdir /var/log/shanoir-ng-logs/`
and modify the permissions: `sudo chown -R user:group /var/log/shanoir-ng-logs/` (to see you username and group: `ls -alh ~`, it shows the current user and group owning the home directory).

Launch projet with docker-compose or bootstrap.sh: 
 - in the root folder: 
   - `docker-compose -f docker-compose.yml -f docker-compose-dev.yml build`,
   - `docker-compose -f docker-compose.yml -f docker-compose-dev.yml up`.

**Note:** you can create a nice alias in your `~/.bashrc` (or equivalent, `.zshrc` on mac): 
`alias dcd="docker-compose -f docker-compose.yml -f docker-compose-dev.yml"`
then you can use it in many ways: `dcd up`, `dcd build import` or `dcd up datasets`...

**3) Change config of Nginx to map shanoir-ng-import to local MS in shanoir-ng-nginx**

Enter the nginx container to modify the nginx configuration and reload nginx so that it redirects to the proper development ports:

`docker-compose exec nginx bash`

On Windows and Mac you can use `host.docker.internal` for the host IP:

`sed -i 's,import:9903,host.docker.internal:9923/,g' /etc/nginx/shanoir.conf && nginx -s reload`

This will replace `import:9903` by `host.docker.internal:9923` in `/etc/nginx/shanoir.conf`.
It will then reload the nginx configuration.

On Linux, `host.docker.internal` must be replaced with the host IP (see [this discussion](https://stackoverflow.com/questions/22944631/how-to-get-the-ip-address-of-the-docker-host-from-inside-a-docker-container)):

`sed -i 's,import:9903,172.17.0.1:9923,g' /etc/nginx/shanoir.conf && nginx -s reload`

Note: you could also print the file from the nginx container `cat /etc/nginx/shanoir.conf` or copy it on your host `docker cp shanoir-ng-nginx:/etc/nginx/shanoir.conf .`, then edit it in your favorite editor, and copy it back on the container: `docker cp shanoir.conf shanoir-ng-nginx:/etc/nginx/`. Then reload nginx in the container `nginx -s reload`.

**Possible errors:**
Clean up certificate (PKIX exception in outside docker-compose MS, to do only the first time)

Get certificate with browser from https://shanoir-ng-nginx
or copy it from the nginx container: `docker cp shanoir-ng-nginx:/etc/ssl/certs/java/shanoir-ng-nginx.crt .`.

On your own machine, make sure `$JAVA_HOME` points to the same JRE as you debug configuration in Eclipse (or modify the following paths accordingly):

`cd /path_of_the_certificate` (the `shanoir-ng-nginx.crt` you just copied in the host, or the one you downloaded from your browser)

`sudo keytool -delete -alias shanoir-ng-nginx -keystore $JAVA_HOME/jre/lib/security/cacerts`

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