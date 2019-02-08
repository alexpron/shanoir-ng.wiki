Add self-signed certificate to the Java keystore : 

`keytool -import -v -trustcacerts -alias shanoir-ng-nginx -file ???/shanoir-ng/shanoir-ng-template/shanoir-ng-base/files/usr/local/share/ca-certificates/shanoir-aba.irisa.fr.crt -keystore /etc/ssl/certs/java/cacerts -keypass changeit -storepass changeit`