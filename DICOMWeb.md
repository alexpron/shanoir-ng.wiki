# DICOMWeb + OpenID Connect (OIDC)
# Introduction
Shanoir-NG **supports** [DICOMWeb](https://www.dicomstandard.org/using/dicomweb), please see
the conformance statement below for more details.
Shanoir-NG integrates by default the DICOM viewer [OHIF](https://ohif.org/), that is based
on DICOMWeb and therefore the first ongoing "user" of the DICOMWeb-REST-API implementation.
This has been implemented as a proof of concept and ongoing test for the DICOMWeb support.

Any viewer supporting DICOMWeb can in the future be connected to Shanoir-NG. To access to
the DICOMWeb-REST-API of Shanoir the authentication will have to be implemented by the viewer
with **OpenID Connect (OIDC)** and the internal [Keycloak](https://keycloak.org) of Shanoir-NG,
that offers full support for that question.

Internally Shanoir-NG exposes its DICOMWeb-REST-API inside the microservice **MS Datasets**
under the URL **/dicomweb**: [MS Datasets](https://shanoir.irisa.fr/shanoir-ng/datasets/swagger-ui.html).
Shanoir-NG bases its DICOMWeb implementation on dcm4chee arc light 5, the Java PACS reference implementation.


# Conformance statement

## QIDO-RS
| Method | Resource | Implemented |
|------- | -------- | ----------- |
| GET | SearchForPatients | Y |
| GET | SearchForStudies | Y |
| GET | SearchForSeries  | Y |
| GET | SearchForInstances  | Y |

## WADO-RS
| Method | Resource | Implemented |
|------- | -------- | ----------- |
| GET | RetrieveStudy | Y |
| GET | RetrieveSeries | Y |
| GET | RetrieveInstance | Y |
| GET | RetrieveMetadata | Y |
| GET | RetrieveBulkdata | Y |
| GET | RetrieveFrames | Y |
| GET | RetrieveRenderedTransaction | N |

Metadata resource representations are requested in JSON format according to the
DICOM JSON model using **application/dicom+json** media type. Retrieval of metadata
in XML form using application/dicom+xml is not supported.

## STOW-RS
| Method | Resource | Implemented |
|------- | -------- | ----------- |
| POST | StoreInstances | Y |

# Implementation
* The viewer OHIF is integrated via Docker compose and loaded as a separate Docker
image, using a separate URL to access and connected on using OpenID Connect (OIDC)
with Shanoir-NG.