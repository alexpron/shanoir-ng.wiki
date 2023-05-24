# Guide (ENGLISH, FRENCH below)
You can use the **System Center Configuration Manager (SCCM)** tool to automatically deploy applications to your machines.
You can create a SCCM package which launches a **powershell script** copying the files of ShanoirUploader (.bat and .jar) in a specific directory of the work station. One issue was the request for proxy settings when starting the application.

You can see that when you launch your .bat, a **".su_v7.0.1"** or **".su_v8.0.0"** directory with the configuration files
of the tool is created on the open profile. You can modify the _proxy.properties_ and _dicom_server.properties_ and
add it into the package installation script.

# Guide (FRENCH)
Vous pouvez utiliser l’outil **System Center Configuration Manager (SCCM)** pour déployer automatiquement des applications sur vos machines.
Vous pouvez créer un package SCCM qui lance un **script powershell** copiant les fichiers de ShanoirUploader (.bat et .jar) dans un répertoire spécifique du poste de travail. Une problématique pourait etre la demande des paramètres proxy au démarrage de l’application.

Vous pouvez constater qu’au lancement de votre .bat, un répertoire **«.su_v7.0.1»** ou **«.su_v8.0.0»** avec les fichiers de configuration
de l’outil se créé sur le profil ouvert. Vous pouvez modifier le _proxy.properties_ et _dicom_server.properties_ et l’
ajouter dans le script d’installation du package.