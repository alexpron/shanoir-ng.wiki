The installation from source a Shanoir-NG application instance happens in three steps :
1. BUILD
   1.  Compilation of source files (e.g. `.java`) into binaries (e.g. `.jar`, `.js`)
   2. Build of the Docker containers for each of the microservices from the dependencies and binaries
2. CONFIGURE 
3. DEPLOY

>[!NOTE]
> The `bootstrap.sh` automates this 3 steps in the case of an initial installation. 
> In particular `bootstrap.sh` compiles sources inside a dedicated Docker container. 
> If `bootstrap.sh` (build step) can not be launched, compilation has to be performed
> on the developer's operating system. 

Hence hereunder are installation instructions per operating system: 

+ [:penguin: Linux Installation](https://github.com/alexpron/shanoir-ng/wiki/Shanoir-Installation-Linux)
+ [:apple: Mac Installation](https://github.com/alexpron/shanoir-ng/wiki/Mac-Installation)
+ [:window: Windows Installation](https://github.com/alexpron/shanoir-ng/wiki/Shanoir-Installation-Windows)

