## Requirements

Install Docker Desktop (https://docs.docker.com/desktop/setup/install/windows-install/)

Install WSL Linux 64bits
Run Docker in admin mode
Delete, if needed, %appData%/Docker/settings.json (Docker will create another one, see https://forums.docker.com/t/solved-docker-failed-to-start-docker-desktop-for-windows/106976/6)
Install Java 21

Download and install : https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html
Add enviromnent variable : On Windows (as environment variable): JAVA_HOME = C:\Program Files\Java\jdk-21.0.1 On Mac (in your .bashrc or .zshrc file): export JAVA_HOME=$(/usr/libexec/java_home)
Install Maven

Download : https://maven.apache.org/download.cgi
Install : https://maven.apache.org/install.html
Install NodeJS (+npm)

Download : https://nodejs.org/en/download/
Add a repository to maven (your_path_to_apache_folder\apache\conf\settings.xml or mvn help:effective-settings to check path) : shanoir shanoir-uploader shanoir-uploader-repo http://shanoir.gforge.inria.fr/doku.php?id=intern:shanoiruploader

Configure git to change end of line caracters to windows' instead of linux' : git config --global core.autocrlf input

Add this line to C:\Windows\System32\drivers\etc\hosts : 127.0.0.1 shanoir-ng-nginx viewer

Fork GitHub project

Clone

Edit .env file and set SHANOIR_MIGRATION=init

Using locally built docker images

Run "mvn clean install -DskipTests" in shanoir-ng/shanoir-ng-parent/ folder

Run docker-compose -f docker-compose-dev.yml up --build in shanoir-ng/

Using github packages images

Run docker-compose up --build in shanoir-ng/

Load data manually from Docker Desktop :

Open terminal in database microservice
Run command : mysql -uroot -ppassword
use users;
Copy/paste the content of the scripts (src/main/resources/scripts/import.sql from shanoir-ng/shanoir-ng-datasets/users/import/studies)
Shanoir : https://shanoir-ng-nginx/shanoir-ng/home

Keycloak : http://localhost:8080/auth/admin/master/console/#/realms/shanoir-ng/roles