>[!NOTE]
> This page assumes that you have already performed an initial installation of shanoir using `bootstrap.sh` and that, in particular, the docker volumes corresponding to the user database already exist. 

>[!IMPORTANT]
If this is not the case, please refer to the [Shanoir Quick Install](https://github.com/alexpron/shanoir-ng/wiki/Shanoir-Installation-QuickInstall) instructions.


In this scenario, some modifications have been made to the code and containers need to be rebuilt and deployed

1. Rebuild binaries and microservices containers after source code modification

```sh bootstraph.sh --no-deploy```

2. Deploy containers 

```docker compose -f docker-compose-dev up -d```