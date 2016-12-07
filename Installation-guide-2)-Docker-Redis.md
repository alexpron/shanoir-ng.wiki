# **Docker Redis**
  Install local docker with Redis server for shared sessions
    
  See https://hub.docker.com/_/redis/

**_docker pull redis_**

to download the image
if there is a timeout or other problem:
update your docker version on your machine

**_docker images_**

to see the new installed image

**_docker run --network=shanoir_ng_network --name shanoir-ng-redis --restart=always -p 6379:6379 -d redis_**

* returns ID of new created docker container
* -d, means detached, means keeps running in background
* -p, to do the port binding internally and externally
* with restart policy even after computer restart

that's it, now Redis is running inside your docker


Some more other commands, useful/discovered in this context

  _docker ps -a_
      shows currently running redis container and his port 6379

  _docker port shanoir-ng-redis_
      displays the local internal and external ports that are used 6379/tcp -> 0.0.0.0:32769

  _docker restart shanoir-ng-redis_
      restart container when computer restarts (if no restart policy in command)
