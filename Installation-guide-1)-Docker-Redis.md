# **Docker Redis**
  Install local docker with Redis server for shared sessions
    
  if you are using a Windows version below Windows 10, please read first Docker installation on Windows X < Windows 10

  See https://hub.docker.com/_/redis/

  _docker pull redis_ to download the image
    if there is a timeout or other problem:
    update your docker version on your machine
    use _docker images_, to see the new installed image

  _docker run --name shanoir-ng-redis --restart=always -p 6379:6379 -d redis_

      *returns ID of new created docker container
      *-d, means detached, means keeps running in background
      *-p, to do the port binding internally and externally
      *with restart policy even after computer restart
      *done, Redis docker is installed and running now

    that's it, now Redis is running inside your docker

  Some more other commands, useful/discovered in this context
    _docker ps -a_
      shows currently running redis container and his port 6379

    _docker port shanoir-ng-redis_
      displays the local internal and external ports that are used 6379/tcp -> 0.0.0.0:32769

    _docker restart shanoir-ng-redis_
      restart container when computer restarts (if no restart policy in command)

# **Docker installation on Windows X < Windows 10:**
  For Windows versions below Windows 10 you have to use the docker-toolbox
  (see installation instructions on docker website).
  docker-toolbox ships with a VirtualBox, where inside is the default docker vm.
  As a result of this your docker containers are somehow imprisoned inside the vm.
  Therefore to access the Redis container within the docker vm on port 6379, we have
  to configure a port forwarding within VirtualBox to connect the localhost port 6379,
  that is used by Spring Session to find Redis, with the port inside the default vm.
  Follow the instructions below:

  At this time Docker Machine is a virtual machine running under VirtualBox in your machine, so to expose your application
  port you need to map your virtual machine port to your host port.

  To achieve this there are two options, but before make sure your Docker Machine is stopped running:

  docker-machine stop default     # see PS below if docker machine isn't default

  **Option 1 - Use the VirtualBox interface**
  Open VirtualBox Manager
  Select your Docker Machine VirtualBox image (e.g.: default)
  Open Settings -> Network -> Advanced -> Port Forward
  Add your app name, the desired host port (e.g.: 80) and your Guest port (e.g.: 3000)
  
  **Option 2 - Use the VirtualBox command line**

  Just run the following command with your own parameters:
  VBoxManage modifyvm "dev" --natpf1 "myapp,tcp,,80,,3000"
  Final considerations
  
  Now you can start your Docker Machine running:

  docker-machine start default
  eval $(docker-machine env default)
  Then just start your application Docker container and test it running http://localhost/.

  P.S.: Your Docker Machine name may not be default, in this case change the name accordingly.

  (coming from: http://stackoverflow.com/questions/36286305/how-do-i-forward-a-docker-machine-port-to-my-host-port-on-osx)