Add self-signed certificate to the Java keystore : 

In the shanoir ng directory : 
```
sudo $JAVA_HOME/keytool -import -v -trustcacerts -alias shanoir-ng-nginx -file ./shanoir-ng-template/shanoir-ng-base/files/usr/local/share/ca-certificates/shanoir-aba.irisa.fr.crt -keystore /etc/ssl/certs/java/cacerts -keypass changeit -storepass changeit
```