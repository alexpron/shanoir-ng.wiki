Shanoir-ng docker images are built on the top of two base images **shanoir-ng/base** and **shanoir-ng/base-ms** (which is itself based on shanoir-ng/base).


**Build shanoir-ng/base**

This is the base image used by all other images. It is based on debian and provides a set of common packages and utilties. It also provides a script to run automatic security upgrades (on the debian packages).

	docker build -t shanoir-ng/base     shanoir-ng-template/shanoir-ng-base


**Build shanoir-ng/base-ms**

This images provides the common setup for all the microservices and the keycloak server. It includes a mysql server and a supervisord daemon. The main app (microservice or keycloak) is referred as *msapp* inside the image.

	docker build -t shanoir-ng/base-ms  shanoir-ng-template/shanoir-ng-base-ms

