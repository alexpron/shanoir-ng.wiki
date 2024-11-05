### Qualif
We can redeploy on qualif:
- « build-shanoir-ng-new » pour reconstruire les images,
- et « reset-qualif-shanoir » pour relancer le déploiement (50 min)
- /var/log/dk/deploy-nightly-qualif.log
- /var/log/dk/qualif/dbdump-pre-migration.sql all databases before migration (as created by the ms)
- /var/log/dk/qualif/dbdump-post-migration.sql all databases after migration
- /var/log/dk/qualif/dbdump-prod-studies.sql production users db
- /var/log/dk/qualif/dbdump-prod-users.sql production studies db
- dk exec -t -i qualif-database mysql -uxxxx -pxxxx
- Logs: /var/log/dk/qualif/shanoir-ng
- https://shanoir-qualif.irisa.fr/auth/admin
