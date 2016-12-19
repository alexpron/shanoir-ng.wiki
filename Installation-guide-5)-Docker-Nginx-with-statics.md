A docker nginx is required for shanoir-ng.

The required code can be found in this repository in the folder shanoir-ng-nginx.

It should contain shanoir-ng statics. Statics (Angular 2 files) are in the project shanoir-ng-front.

To compile Angular 2 files, npm should be installed: http://blog.npmjs.org/post/85484771375/how-to-install-npm
* In case of problems on **mac** with node/npm package, clean modules
    - rm -rf src/main/webapp/node_modules/
* In case of problems on **mac** with node/npm package, launch the commands:
    - sudo brew uninstall node
    - brew update
    - brew upgrade
    - brew cleanup
    - brew install node
    - sudo chown -R $(whoami) /usr/local
    - brew link --overwrite node
    - brew postinstall node

Then to copy these statics from shanoir-ng-front to shanoir-ng-nginx, please execute this maven command in shanoir-ng-front folder:

**_mvn clean package_**

To install the docker, with the required shanoir-ng config, please use the Dockerfile. Move to shanoir-ng-nginx directory and execute this command:

**_docker build -t shanoir-ng-nginx:latest ._**

Then run the docker image with:

**_docker run --network=shanoir_ng_network --name shanoir-ng-users --restart=always -p 9900:9900 -d -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=shanoir_ng_users -e MYSQL_USER=shanoir -e MYSQL_PASSWORD=shanoir -v /c/Users/msimon/shanoirng/users:/vol shanoir-ng-users_**

Configure a port forwarding within VirtualBox to connect the localhost port 80 to docker vm port 80

Access to application: [http://localhost](http://localhost)

## Usefull commands

### Set the keyboard to azerty mode

    su docker
    tce-load -wi kmaps
    sudo loadkmap < /usr/share/kmap/azerty/fr-latin9.kmap
