Télécharger le certificat depuis un navigateur sur `https://shanoir.irisa.fr`

Par exemple sur Firefox (à vérifier, le fichier est peut-être différent) :
 - le fichier `shanoir-test-irisa-fr.pem` en cliquant sur icône à gauche de l'URL : `Connection Secure > More information > Security > View certificate > Download PEM (cert)`

Puis l'ajouter en faisant :

`sudo keytool -import -alias shanoir-irisa-fr -file shanoir-test-irisa-fr.pem -keystore $JAVA_HOME/jre/lib/security/cacerts`

(il est possible de donner le chemin complet vers le fichier `shanoir-test-irisa-fr.pem`).

