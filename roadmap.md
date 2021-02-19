# Table of content

- [In Progress](#in-progress)
  * [Challenges development](#challenges-development)
  * [Shanoir community building](#shanoir-community-building)
  * [Data User Agreement (DUA)](#data-user-agreement-dua)
  * [Automatic export of BIDS (niftis+dicoms)](#automatic-export-of-bids--niftis-dicoms-)
  * [Administration - Studies (technical)](#administration---studies--technical-)
  * [Processed Datasets (Import + Export)](#processed-datasets--import---export-)
- [Upcoming](#upcoming)
  * [Exposal of meta-data into FAIR repository/generate a DOI for a study in sh-ng](#exposal-of-meta-data-into-fair-repository-generate-a-doi-for-a-study-in-sh-ng)
  * [Pseudonymisation: cross-modality and optimisations](#pseudonymisation--cross-modality-and-optimisations)
  * [Optimisations on storage space](#optimisations-on-storage-space)
  * [Refactor file management](#refactor-file-management)
  * [ShanoirUploader: Mass imports: multi-exam + multi-patient (one modality, e.g. MR)](#shanoiruploader--mass-imports--multi-exam---multi-patient--one-modality--eg-mr-)
  * [ShanoirUploader: cross-modality imports](#shanoiruploader--cross-modality-imports)
  * [Defacing of images during import (Dicom import)](#defacing-of-images-during-import--dicom-import-)
  * [GDPR compliance](#gdpr-compliance)
  * [Data Access Request](#data-access-request)
  * [Migration to Spring Boot 2](#migration-to-spring-boot-2)
  * [ShanoirUploader: Introduce secrets into clients](#shanoiruploader--introduce-secrets-into-clients)
  * [OFSEP: machine inconsistency dicoms <-> studycards error log writing/tracing](#ofsep--machine-inconsistency-dicoms-----studycards-error-log-writing-tracing)
  * [PACS-Interface for Shanoir-NG](#pacs-interface-for-shanoir-ng)

# In Progress

## Challenges development 
* Categories: feature for Miccai 2021
* Proposed by: MK
* Lead developer: JCD+JL 
* Status: nearly finished
* Description: 1) Challenger subscription from the login page 2) Download of a big file containing all training/testing data
* Related issues:

## Shanoir community building
* Categories: maintenance
* Proposed by: CM
* Lead developer: 
* Status: 
* Description: Structuring the Shanoir community and empowering members to provide feedback and contribute. This could first focus on providing documentation on how to report feedback. And Apply best practices in community building (see for instance [Turing Way: New community guide](https://the-turing-way.netlify.app/collaboration/new-community/new-community-guide.html)
* Related issues:

## Data User Agreement (DUA)
* Categories: open data, data sharing, compliance
* Proposed by: EB, CM, MK
* Lead developers: MK+JL
* Status: dev finished, waiting for first testers response
* Description: A study administrator can upload a DUA file in form of a PDF. Each member of the study has to accept
the DUA before getting access to the data.
* Related issues: [Wiki Entry](https://github.com/fli-iam/shanoir-ng/wiki/Data-User-Agreement-(DUA)-form-on-study)

## Automatic export of BIDS (niftis+dicoms)
* Categories: exports
* Proposed by: MK
* Lead developer: JCD
* Status: ongoing
* Description: Automatic generation of a BIDS tree per study, using properly configured study cards in Shanoir-NG.
* Related issues: https://github.com/fli-iam/shanoir-ng/issues/469 https://github.com/fli-iam/shanoir-ng/issues/605 

## Administration - Studies (technical)
* Categories: prepare for future extensions, harmonise OFSEP+Neurinfo requirements
* Proposed by: MK
* Lead developer: JL
* Status: issue created
* Description: The idea is to have a menu, where technical configurations can be made, for each study.
* Related issues: [#703](https://github.com/fli-iam/shanoir-ng/issues/703)

## Processed Datasets (Import + Export)
* Categories: nifti import
* Proposed by: MK
* Lead developers: AM
* Status: dev is ongoing
* Description: Finish the migration: import of processed datasets to source datasets, see sh-old.
* Related issues: [#194](https://github.com/fli-iam/shanoir-ng/issues/194)

# Upcoming

## Exposal of meta-data into FAIR repository/generate a DOI for a study in sh-ng
* Categories: open data, data sharing
* Proposed by: MD, CM, AG
* Lead developer: to be defined
* Status: not started
* Description: please fill here, usage of schema.org?
* Related issues:

## Pseudonymisation: cross-modality and optimisations
* Categories: security, pseudonymisation
* Proposed by: MK
* Lead developer: to be defined
* Status: not started
* Description: Today the pseudonymisation module in sh-ng is developed for MR, and currently applied
on CT too, as the most essential informations are removed, but as we will support cross-modality imports:
MR, CT, PT, EEG, US we will have to extend it for all modalities, and maybe with different profiles for each.
* Related issues:

## Optimisations on storage space
* Categories: maintenance
* Proposed by: EB
* Lead developer: to be defined
* Status: not started
* Description: Today we store all nifti files in parallel to the dicom files, and their are not zipped
by default. It would be interesting to optimise the storage space usage in relation with the costs.
* Related issues:

## Refactor file management
* Categories: maintenance
* Proposed by: MK
* Lead developer: to be defined
* Status: issue written for discussion
* Description: Files are today stored with multiple implementations. The idea is to unify the code.
* Related issues: [#834](https://github.com/fli-iam/shanoir-ng/issues/834)

## ShanoirUploader: Mass imports: multi-exam + multi-patient (one modality, e.g. MR)
* Categories: import
* Proposed by: MK
* Lead developer: to be defined
* Status: not started
* Description: The idea is to use an Excel sheet with patient identifiers with ShUp
and do a mass import: multi-patient and multi-exam and multi-modality? at once.
Use BIDS format import for this and shanoir-exchange format, based on BIDS with some minor extensions.
* Related issues:

## ShanoirUploader: cross-modality imports
* Categories: import
* Proposed by: MK
* Lead developer: to be defined
* Status: not started
* Description: Today ShUp is only used for MR imports. The idea is to extend ShUp for all modalities:
MR, CT, EEG, PT, US etc. Use GUI modifiable references for new modalities in DICOM.
* Related issues:

## Defacing of images during import (Dicom import)
* Categories: open data, compliance
* Proposed by: MK
* Lead developer: to be defined
* Status: not started
* Description: The idea is to configure for each study a potential defacing of images during the import?
* Related issues:

## GDPR compliance
* Categories: compliance
* Proposed by: MK
* Lead developer: GME FLI
* Status: not started
* Description:
* Related issues: [#356](https://github.com/fli-iam/shanoir-ng/issues/356)

## Data Access Request
* Categories: open data, data sharing
* Proposed by: MD, CM
* Lead developer: to be defined
* Status: not started
* Description: please fill here
* Related issues:

## Migration to Spring Boot 2
* Categories: maintenance
* Proposed by:
* Lead developer: to be defined
* Status: not started
* Description: Currently Spring Boot v1.4.1 is used in all microservices. Migrate to the latest version of Spring Boot 2
to be ready for the upcoming evolutions with Java EE concerning GraalVM.
* Related issues:

## ShanoirUploader: Introduce secrets into clients
* Categories: security
* Proposed by: MK
* Lead developer: to be defined
* Status: not started
* Description: The idea is to use the secrets available on using OpenID Connect to identify clients into all installed ShanoirUploaders.
* Related issues:

## OFSEP: machine inconsistency dicoms <-> studycards error log writing/tracing
* Categories: maintenance
* Proposed by: OFSEP+MK
* Lead developer: to be defined
* Status: not started
* Description: The idea is to log in a dedicated log file on the server: read for each exam
the machine informations from a dicom file and compare them with the values of the acqu equipement
used related to the study card: in case of difference: log it and share with the OFSEP.
* Related issues:

## PACS-Interface for Shanoir-NG
* Categories: API development
* Proposed by: MK
* Lead developer: to be defined
* Status: not started
* Description: Today Shanoir-NG does not expose a DICOM interface to the outside world.
It does not process external C-STORE or REST STORE transactions, see
[DICOM standard](http://dicom.nema.org/medical/dicom/current/output/html/part18.html#sect_10.5).
We could expose this interface with a second PACS using docker-compose to provide it and
temporary store the images, that they could be imported using the Import from PACS feature.
This would allow centers to directly push into Shanoir from the IRM console.
* Related issues: