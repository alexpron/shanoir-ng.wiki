## Requirements

1. Install Docker Desktop (https://docs.docker.com/desktop/setup/install/windows-install/)
2. Install WSL Linux 64bits
3. Run Docker in admin mode
>[!NOTE] 
> Delete, if needed, `%appData%/Docker/settings.json` 
> Docker will create another one, see https://forums.docker.com/t/solved-docker-failed-to-start-docker-desktop-for-windows/106976/6)

4. Install Java 21

   4.1 Download and install : https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html

   4.2 Add enviromnent variable :  `JAVA_HOME = C:\Program Files\Java\jdk-21.0.1`

5. Install Maven 3

   5.1 Download : https://maven.apache.org/download.cgi

   5.2 Install : https://maven.apache.org/install.html

6. Install NodeJS (+npm)

   6.1 Download : https://nodejs.org/en/download/

   6.2 Add a repository to maven (your_path_to_apache_folder\apache\conf\settings.xml or mvn help:effective-settings to check path) : shanoir shanoir-uploader shanoir-uploader-repo http://shanoir.gforge.inria.fr/doku.php?id=intern:shanoiruploader

7. Configure git to change end of line caracters to `Windows` instead of `Linux` : `git config --global core.autocrlf input`

8. Add the following line to `C:\Windows\System32\drivers\etc\hosts`: 
   `127.0.0.1 shanoir-ng-nginx viewer`

## Cloning Shanoir-NG Repository
Fork GitHub project

Clone

## BUILD 

Edit `.env` file and set `SHANOIR_MIGRATION=init`

### Using locally built docker images

1. Run `mvn clean install -DskipTests` in `shanoir-ng/shanoir-ng-parent/` folder

2. Run docker-compose -f docker-compose-dev.yml up --build in shanoir-ng/

### Using github packages images

1. Run `docker-compose up --build in shanoir-ng/`


### Load data manually from Docker Desktop :

1. Open terminal in database microservice
2. Run command: `mysql -u root -p password`use users;
3. Copy/paste the content of the scripts (`src/main/resources/scripts/import.sql` from `shanoir-ng/shanoir-ng-datasets/users/import/studies`)

### 
+ Shanoir : https://shanoir-ng-nginx/shanoir-ng/home

+ Keycloak : http://localhost:8080/auth/admin/master/console/#/realms/shanoir-ng/roles