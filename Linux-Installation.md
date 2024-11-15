## Linux Installation Instructions

# Installation of Shanoir NG

The installation of Shanoir NG happens in three steps :
* BUILD
* CONFIGURE 
* DEPLOY

The TL;DR section gives the minimal for bootstrapping a development environment.
The following sections give detailed informations about each step.

### TL;DR

The default docker-compose configuration is well-suited for a development
environment. Each microservice is hosted in a separate container and the
application data are stored in named volumes.

Shanoir is now based on github packages for the microservices images.
If you want to build your own 'local' images, you have to run shanoir with docker-compose-dev.yml file.

Before deploying, some configuration is required:

* add the following line in your **/etc/hosts** (so that
  https://shanoir-ng-nginx/ is reachable from your web browser):
  ```
  127.0.0.1  shanoir-ng-nginx viewer
  ```
* if docker is not running natively and thus you are using docker-machine
  (windows/macos users), you will need to tune the virtualbox machine:
    * increase the amount of allocated RAM
    * set up tcp port redirections (at least for 8080 and 443)

The **bootstrap.sh** script automates the build and the deployment of shanoir.

**WARNING: this script is destructive** (as it will wipe out the external
volumes configured in the docker-compose.yml). It is not recommended to use on a
production host.

To deploy shanoir from scratch on a development machine you can just launch the
following command and have a coffee.
```
./bootstrap.sh --clean
```

Once the bootstrap is complete, go on to the [FIRST RUN](#first-run) section to
create the initial users.

## BUILD

The build consists of two stages: build the microservices and build the docker
images.

In the source tree, each microservice is located in a separate `shanoir-ng-*/`
directory containing a maven project. `shanoir-ng-parent` is a meta-project that
includes all the other projects. The contextes of the docker images are located
in the `docker-compose/*/` directories.

Procedure:

* Download or git clone the shanoir-ng code. The `master` branch should be the
  most stable while `develop` will contain the newests functionalities if you
  are interested in testing thoses.
* Execute the Maven build on the parent project with the following commands:
  ```
  cd shanoir-ng-parent/ && mvn install
  ```

  The build creates all .jar and .js executable files and stores a copy into the
  docker-compose/ folder to be used for building the docker images


* Build the docker images:
  ```
  docker-compose build
  ```
  
* In order to use these built images, when running "docker compose" command,
  you have to precise docker-compose-dev.yml file.
  Otherwise, github packages are used by default.

## CONFIGURE

Shanoir is configured with environment variables. It is mostly handled with a a
set of *facade* variables named `SHANOIR_*` (which cover the most typical
setups).

Name                  | Value             | Description                             |
--------------------- | ----------------- | --------------------------------------- | 
`SHANOIR_URL_HOST`    | *hostname*        | hostname where shanoir is reachable     |
`SHANOIR_URL_SCHEME`  | `http\|https`      | https (over TLS), http (plain text, NOT RECOMMENDED) |
`SHANOIR_SMTP_HOST`   | *hostname*        | SMTP relay for outgoing e-mails         |
`SHANOIR_ADMIN_EMAIL` | *e-mail address*  | contact address of the administrator (for outgoing e-mails) |
`SHANOIR_ADMIN_NAME`  | *name*            | name of the administrator (for outgoing e-mails) |
`SHANOIR_PREFIX`      | *slug* (optional) | prefix for container names (needed if you deploy multiple shanoir instances on the same host) |
`SHANOIR_X_FORWARDED` | `generate\|trust`  | configures whether the nginx container generates the `X-Forwarded-*` HTTP headers (if running stand-alone) or trusts the existing headers (if located behind another reverse-proxy) |
`SHANOIR_CERTIFICATE` | `auto\|manual`     | auto-generates a self-signed TLS certificate (NOT RECOMMENDED) or use a manually installed certificate |
`SHANOIR_MIGRATION`   | `auto\|init\|never\|manual\|export\|import` | Normal runs should use `auto` in development and `never` in production. Other values are for controlling deployment and migrations (see below). |
`SHANOIR_KEYCLOAK_USER`<br>`SHANOIR_KEYCLOAK_PASSWORD` | *username/password* | Keycloak admin account used by shanoir for managing user accounts |
`SHANOIR_VIEWER_OHIF_URL_SCHEME`  | `http\|https`      | https (over TLS), http (plain text, NOT RECOMMENDED) |
`SHANOIR_VIEWER_OHIF_URL_HOST`    | *hostname*         | hostname where the OHFI-Viewer is reachable     |

**Notes**
* You must ensure that the hostname `SHANOIR_URL_HOST` can be resolved from the
  clients using shanoir (the users) and from each microservice (running in the
  containers)
  * in development this is achieved by:
    * adding the following line to your **/etc/hosts**
      ```
      127.0.0.1  shanoir-ng-nginx viewer
      ```
    * ensuring that the nginx container name is equals to the value of
      `SHANOIR_URL_HOST` (in the default setup, they both use:
      `shanoir-ng-nginx`)
  * in production, you should have a the relevant A/AAAA configured in your DNS
    zone
* If docker is not running natively and thus you are using docker-machine
  (windows/macos users), you will need to tune the virtualbox machine:
    * increase the amount of allocated RAM
    * set up tcp port redirections (at least for 8080 and 443)
* The TLS configuration provided by the nginx container is permissive and not
  guaranteed to be up-to-date. You should not rely on it for facing the public
  internet. In production you should rather have a separate HTTP reverse-proxy,
  properly administrated according to your security policies.
* Upon config changes, for most cases you will just need to re-create the
  affected containers (run: `docker-compose up -d`). However if the changes also
  affect the *keycloak* container, then you will also need to re-deploy the
  shanoir-ng realm (see below).
  

## DEPLOY

For all the following commands, if you want to deploy locally built images,
you have to add "-f docker-compose-dev.yml" argument to the "docker compose up" command.

0. ensure all containers are stopped and all volumes are destroyed (**CAUTION:
   this destroys all external volumes defined in docker-compose.yml**) 
   ```
   fig down -v
   ```

1. deploy the database containers and wait until they are ready to accept
   incoming connections
   ```
   docker-compose up -d database keycloak-database
   ```

2. initialise the keycloak container, then start it
   ```
   docker-compose run --rm -e SHANOIR_MIGRATION=init keycloak
   docker-compose up -d keycloak
   ```

3. initialise each microservice
   ```
   for ms in users studies datasets import preclinical ; do
       docker-compose run --rm -e SHANOIR_MIGRATION=init "$ms"
   done
   ```

4. start the remaining containers
   ```
   docker-compose up -d
   ```

## FIRST RUN

New user accounts need to be validated by a shanoir admin. However, on the first
run, there is not admin account so you will need to create it on the keycloak
server directly:

1. go to Keycloak admin interface: http://localhost:8080/auth/admin/
2. sign in with the credentials configured in
   `SHANOIR_KEYCLOAK_USER`/`SHANOIR_KEYCLOAK_PASSWORD' (default is `admin`/`&a1A&a1A`)
3. go to the **shanoir-ng** realm
4. create/edit the new user and grant the relevant role (eg. `ROLE_ADMIN`). By
   default, new user accounts are created in Keycloak by the users microservice
   with temporary passwords, you may reset the password in keycloak's admin
   interface and receive the new password is by e-mail. In development, if you
   do hot have a configured SMTP relay, then you may choose to overide the
   password manually and set `Temporary password: No` to make it persistent.
   Go to the "Attributes" tab of your User page and create a new attribute "userId" and set the value with a random number not taken by another user.


### PACS dcm4chee

Access to the backup PACS dcm4chee 5 arc-light: http://localhost:8081/dcm4chee-arc/ui2/

### Local data

This installation uses Docker named volumes, find more here to handle your local data:
https://docs.docker.com/storage/volumes/



## Migrations

TODO