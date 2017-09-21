A docker nginx is required for shanoir-ng.

The required code can be found in this repository in the folder shanoir-ng-nginx.

It should contain shanoir-ng statics. Statics (Angular 2 files) are in the project shanoir-ng-front.

To compile Angular 2 files, npm should be installed: http://blog.npmjs.org/post/85484771375/how-to-install-npm.

Note: For linux (ubuntu), read this guide: https://doc.ubuntu-fr.org/nodejs and install npm & node.js using:

> sudo apt-get update

> sudo apt-get install nodejs npm

> sudo apt install nodejs-legacy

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

**`(cd shanoir-ng-front && mvn clean package [-Pqualif/prod])`**

To install the docker, with the required shanoir-ng config, please use the Dockerfile. Move to shanoir-ng-nginx directory and execute this command:

**`docker build -t shanoir-ng/nginx:latest  shanoir-ng-nginx`**

Then run the docker image with:

**`docker run --network=shanoir_ng_network --name shanoir-ng-nginx --restart=always --add-host shanoir-server:10.0.2.2 -p 80:80 -d shanoir-ng/nginx`**

Configure a port forwarding within VirtualBox to connect the localhost port 80 to docker vm port 80

Access to application: [http://localhost/shanoir-ng/](http://localhost/shanoir-ng/)

## Usefull commands

### Set the keyboard to azerty mode

    su docker
    tce-load -wi kmaps
    sudo loadkmap < /usr/share/kmap/azerty/fr-latin9.kmap
