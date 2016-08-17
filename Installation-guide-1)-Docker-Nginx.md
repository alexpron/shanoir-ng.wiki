A docker nginx is required for shanoir-ng.

The required code can be found in this repository in the folder shanoir-ng-nginx.

To install the docker, with the required shanoir-ng config, please use the Dockerfile:

**_docker build -t nginx-shanoir-ng:latest ._**

Then run the docker image with:

**_docker run --name shanoir-ng-nginx --restart=always -p 80:80 -p 9000:9000 -p 9001:9001 -p 8080:8080 -d nginx-shanoir-ng_**