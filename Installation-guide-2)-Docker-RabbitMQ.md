RabbitMQ is open source message broker software that implements the Advanced Message Queuing Protocol (AMQP). It helps to send and receive messages between Shanoir and Shanoir-ng, and helps to keep the messages in a safe place to live until received.

To install the docker, please move to [the official rabbitMQ repository on Docker Hub](https://hub.docker.com/_/rabbitmq/) and get the image:

**_docker pull rabbitmq:3.6.9_**

Then run the docker image with:

**_docker run --network=shanoir_ng_network --name shanoir-ng-rabbitmq --restart=always -p 5672:5672 rabbitmq:3.6.9_**
