This section gives the minimal instructions for bootstrapping a Shanoir development environment and perform an initial Shanoir local installation relying on the bootstrap.sh script. 

>[!Important] If the `bootstrap.sh` is not working for you please report to the Step-by-Step Installation Instructions.

1. Create a fork of the [Shanoir-NG official repository](https://github.com/fli-iam/shanoir-ng)

2. Clone the fork locally following the [Cloning Instructions](https://github.com/fli-iam/shanoir-ng/wiki/Cloning) 

3. Create/Select the appropriate git branch according to the [Shanoir Git Flow](https://github.com/fli-iam/shanoir-ng/wiki/Contribution-Workflow#4---git-flow)

4. Install [Shanoir Requirements](https://github.com/alexpron/shanoir-ng/wiki/Quick‐Install‐Requirements) 

5. Add the following line in your **/etc/hosts** :
  ```
  127.0.0.1  shanoir-ng-nginx viewer
  ```
  https://shanoir-ng-nginx/ will be reachable from your web browser

> [!IMPORTANT]
> Windows or Mac users need to tune the underlying Virtualbox machine used:
>   * increase the amount of allocated RAM (10GB minimun) 
>   * set up TCP port redirections (at least for ports 8080 and 443)

6. Build and deploy from scratch Shanoir on the development machine
```
./bootstrap.sh --clean
```

>[!WARNING] 
> ```bootstrap.sh``` is destructive: it will wipe out the external
volumes configured. Do not  use on it a production host !

Once the bootstrap is complete, go on to the [FIRST RUN](https://github.com/alexpron/shanoir-ng/wiki/First-Shanoir-Instance-Run) section to
create the initial users.