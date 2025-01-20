# Testing on Qualification Instances
## Qualification Instances
The Shanoir neurinfo (https://shanoir.irisa.fr/) and shanoir-ofsep (https://shanoir-ofsep.irisa.fr/) instances,
have so-called _qualification versions for testing purposes_.
 
These qualification instances, particularly their deployment, is detailed in the documentation of the private [shanoir-deploy repository](https://github.com/fli-iam/shanoir-deploy). 
 
## How to test 

A [test table template](https://github.com/orgs/fli-iam/projects/1) to be followed during test sessions or pull request tests is currently being developed.

## Miscelleaneous

Below you'll find information that is probably out of date (to be checked):
```sh
/var/log/dk/deploy-nightly-qualif.log
/var/log/dk/qualif/dbdump-pre-migration.sql       # all databases before migration (as created by the microservice)
/var/log/dk/qualif/dbdump-post-migration.sql      # all databases after migration
/var/log/dk/qualif/dbdump-prod-studies.sql        # production users database
/var/log/dk/qualif/dbdump-prod-users.sql          # production studies database
dk exec -t -i qualif-database mysql -uxxxx -pxxxx # ?
/var/log/dk/qualif/shanoir-ng                     # logs
```