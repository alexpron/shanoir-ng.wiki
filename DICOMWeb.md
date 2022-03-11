# DICOMWeb + OpenID Connect (OIDC)
# Introduction
Shanoir-NG supports DICOMWeb, please see the conformance statement below for more details.
Shanoir-NG integrates by default the DICOM viewer [OHIF](https://ohif.org/), that is based
on DICOMWeb and therefore the first ongoing "user" of the DICOMWeb-REST-API implementation.
This has been implemented as a proof of concept and ongoing test for the DICOMWeb support.

Internally Shanoir-NG exposes its DICOMWeb-REST-API inside the microservice **MS Datasets**
under the URL **/dicomweb**:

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
