# OHIF-Viewer
Shanoir-NG proposes a direct integration of the DICOM viewer OHIF v2,
from the Open Health Imaging Foundation, see https://ohif.org.
As by version 3 of OHIF the Embedded Viewer is DEPRECATED, this
implementation already focuses on the stand-alone viewer installation,
even while using v2.

Within Shanoir-NG we can open an examination and visualise all DICOM files
of this examination (study in DICOM) using the viewer OHIF in another tab.
Therefore the button View DICOM has been introduced, that opens the tab.

As version 3 of the viewer OHIF is currently under development and does not yet seem
to support OpenID Connect (OIDC) with Keycloak (see user account control chapter empty),
we started with v2 of the viewer, the React version. As the OHIF viewer requires a
DICOMWeb interface (-> studies) this is now exposed by Shanoir-NG too in the microservice
MS Datasets (see the doc on DICOMWeb), see app-config.js.

Technically v2 is integrated into Shanoir-NG using the Docker image (FROM ohif/viewer:v4.12.9.17613)
of the OHIF-viewer, see the docker-compose.yml of Shanoir-NG. A separate domain has been configured
for the viewer in Nginx, that it can run on the root of the web path and no iframe had to be used.

The access to the viewer is protected by using OIDC, configured in the app-config.js and
a separate client has been introduced into Keycloak for that purpose. The viewer sends
the Keycloak token to the Shanoir-NG microservice, that answers him depending on the rights
of the user. Internally the microservice MS Datasets queries the internal backup PACS
dcm4chee arc light 5 and does a routing and transformation of his answers to provide a
DICOM json, without implementing it again.

In the docker image ohif-viewer, the source files are located under:
/usr/share/nginx/html