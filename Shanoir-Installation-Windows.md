## [Requirements](Shanoir-Installation-Windows-Requirements.md)

8. Add the following line to `C:\Windows\System32\drivers\etc\hosts`: 
   `127.0.0.1 shanoir-ng-nginx viewer`

## BUILD 

Edit `.env` file and set `SHANOIR_MIGRATION=init`

### Using locally built docker images

1. Run `mvn clean install -DskipTests` in `shanoir-ng/shanoir-ng-parent/` folder

2. Run `docker-compose -f docker-compose-dev.yml up build` in shanoir-ng/

### Using github packages images

1. Run `docker-compose up build` in shanoir-ng/


### Load data manually from Docker Desktop :

1. Open terminal in database microservice
2. Run command: `mysql -u root -p password`use users;
3. Copy/paste the content of the scripts (`src/main/resources/scripts/import.sql` from `shanoir-ng/shanoir-ng-datasets/users/import/studies`)

### 
+ Shanoir : https://shanoir-ng-nginx/shanoir-ng/home

+ Keycloak : http://localhost:8080/auth/admin/master/console/#/realms/shanoir-ng/roles