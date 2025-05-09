1. Install Docker Desktop with WSL2 backend (https://docs.docker.com/desktop/setup/install/windows-install/)
2. Run Docker in admin mode
    >[!NOTE] 
    > Delete, if needed, `%appData%/Docker/settings.json` 
    > Docker will create another one, see https://forums.docker.com/t/solved-docker-failed-to-start-docker-desktop-for-windows/106976/6)
     
3. Install Java 21

   3.1 Download and install: https://www.oracle.
   com/java/technologies/javase/jdk21-archive-downloads.html

   3.2 Add `JAVA_HOME` environment variable :  `JAVA_HOME = 
   C:\Program Files\Java\jdk-21.0.1`

4. Install Maven 3

   4.1 Download : https://maven.apache.org/download.cgi

   4.2 Install : https://maven.apache.org/install.html

5. Install NodeJS (+npm)

   5.1 Download : https://nodejs.org/en/download/

   5.2 Add a repository to maven 
    `your_path_to_apache_folder\apache\conf\settings.xml` or ```mvn help:effective-settings``` to check path) : 
        shanoir shanoir-uploader shanoir-uploader-repo http://shanoir.gforge.inria.fr/doku.php?id=intern:shanoiruploader

6. Install Git 
   6.1 Download Git : https://gitforwindows.org/ 
   6.2 Configure git to change end of line caracters to `Windows` 
instead of `Linux` : `git config --global core.autocrlf input`