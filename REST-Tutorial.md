Use the following HTTP-POST to authenticate against Keycloak and to obtain a JWT:
# URL:
https://{server-domain}/auth/realms/shanoir-ng/protocol/openid-connect/token

e.g. shanoir.irisa.fr as server-domain

# Content-type:
application/x-www-form-urlencoded

# Body:
client_id=shanoir-uploader&grant_type=password&username=**your_user_name**&password=**your_password**&scope=openid info offline_access

# Further requests to access to REST-API:
Once you have obtained the token, you can call the REST-API in the following way:
Add the http header for your HTTP-requests:

**Authorization: "Bearer " + JWT**

# Basic usage:
To connect to each microservice, depending on the REST resource required, you will have to use:

URL:

https://{server-domain}/shanoir-ng/{microservice}/{resource}/{id}

Examples:
* https://shanoir.irisa.fr/shanoir-ng/studies/studies/1
* https://shanoir.irisa.fr/shanoir-ng/studies/subjects/1
* https://shanoir.irisa.fr/shanoir-ng/studies/centers/1
* https://shanoir.irisa.fr/shanoir-ng/datasets/examinations/1
* https://shanoir.irisa.fr/shanoir-ng/datasets/datasets/1

