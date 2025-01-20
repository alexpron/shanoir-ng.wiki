The installation of a Shanoir-NG application instance from source is based on a 4-stage process:
1. Compilation of source files (e.g. `.java`) into binaries (e.g. `.jar`, `.js`)
2. Build of the Docker containers for each of the microservices from the dependencies and binaries 
3. Configuration of the microservices Docker containers
4. Deployment of the Docker containers and associated Docker volumes. 

>[!NOTE]
> The `bootstrap.sh` automates this 4 steps in the case of the build and an initial deployment. 
> In particular `bootstrap.sh` compiles sources inside a dedicated Docker container. 
> If `bootstrap.sh` (build step) can not be launched, compilation requirements need to be installed 
> on the developer operating system. 

Hence hereunder are installation instructions per operating system: 

+ [:penguin: Linux Installation](https://github.com/alexpron/shanoir-ng/wiki/Linux-Installation)
+ [:apple: Mac Installation](https://github.com/alexpron/shanoir-ng/wiki/Mac-Installation)
+ [:window: Windows Installation](https://github.com/alexpron/shanoir-ng/wiki/Windows-Installation)

