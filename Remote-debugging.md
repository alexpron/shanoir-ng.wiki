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
* 6.3 Add "Remote Java Application", see screenshot and start debugging
* 6.4. Add a break-point on the desired line of code
7. Connect with user interface, log-in and go where you want to debug
8. Use debugger in Eclipse

That's it, have fun.