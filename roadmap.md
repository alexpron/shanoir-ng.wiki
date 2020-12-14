# Table of content

- [Suggestions by Camille](#suggestions-by-camille)
  * [Shanoir community building](#shanoir-community-building)
  * [Smooth dataset download](#smooth-dataset-download)
- [In Progress](#in-progress)
  * [Migration to Angular 10](#migration-to-angular-10)
  * [Migration to Keycloak 11](#migration-to-keycloak-11)
  * [Automatic export of BIDS (niftis+dicoms)](#automatic-export-of-bids--niftis-dicoms-)
  * [Administration - Studies (technical)](#administration---studies--technical-)
  * [Processed Datasets (Import + Export)](#processed-datasets--import---export-)
  * [Import PET/TEP/TP modality](#import-pet-tep-tp-modality)
- [Upcoming](#upcoming)
  * [Exposal of meta-data into FAIR repository/generate a DOI for a study in sh-ng](#exposal-of-meta-data-into-fair-repository-generate-a-doi-for-a-study-in-sh-ng)
  * [Pseudonymisation: cross-modality and optimisations](#pseudonymisation--cross-modality-and-optimisations)
  * [Optimisations on storage space](#optimisations-on-storage-space)
  * [ShanoirUploader: Mass imports: multi-exam + multi-patient (one modality, e.g. MR)](#shanoiruploader--mass-imports--multi-exam---multi-patient--one-modality--eg-mr-)
  * [ShanoirUploader: cross-modality imports](#shanoiruploader--cross-modality-imports)
  * [User agreement form](#user-agreement-form)
  * [Defacing of images during import (Dicom import)](#defacing-of-images-during-import--dicom-import-)
  * [GDPR compliance](#gdpr-compliance)
  * [Data Access Request](#data-access-request)
  * [Migration to Spring Boot 2](#migration-to-spring-boot-2)
  * [ShanoirUploader: Introduce secrets into clients](#shanoiruploader--introduce-secrets-into-clients)
  * [OFSEP: machine inconsistency dicoms <-> studycards error log writing/tracing](#ofsep--machine-inconsistency-dicoms-----studycards-error-log-writing-tracing)

# Suggestions by Camille

## Shanoir community building
* Categories: maintenance
* Proposed by: CM
* Lead developer: 
* Status: 
* Description: Structuring the Shanoir community and empowering members to provide feedback and contribute. This could first focus on providing documentation on how to report feedback. And Apply best practices in community building (see for instance [Turing Way: New community guide](https://the-turing-way.netlify.app/collaboration/new-community/new-community-guide.html)
* Related issues:

## Smooth dataset download
* Categories: maintenance/bug
* Proposed by: CM
* Lead developer: 
* Status: 
* Description: In collaboration with Shanoir users, update the download of Shanoir datasets to make the process as smooth as possible. This task will include effort on feedback collection (through different means: forms, meetings, etc.) and then implementation of the updates.
* Related issues:

# In Progress

## Migration to Angular 10
* Categories: maintenance
* Proposed by: AM
* Lead developer: AM
* Status: nearly finished
* Description: The entire web frontend is developed using Angular 6 at the moment. Migrate to Angular 10 to update the frontend library for faster frontend development using Angular CLI.
* Related issues:

## Migration to Keycloak 11
* Categories: maintenance, security
* Proposed by: MK
* Lead developer: MK
* Status: ongoing
* Description: Currently Keycloak v4.6.0Final is used. Migrate to the latest version of Keycloak, currently v11.0.3.
* Related issues:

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
* Lead developers: JCD+JL
* Status: spec to write
* Description: Finish the migration: import of processed datasets to source datasets, see sh-old.
* Related issues: [#194](https://github.com/fli-iam/shanoir-ng/issues/194)

## Import PET/TEP/TP modality
* Categories: import
* Proposed by: MK
* Lead developers: YC
* Status: spec to write, work to split
* Description: Finish the migration: import of PET/TEP/TP dicom files already implemented on challenges branch.
* Related issues: [#252](https://github.com/fli-iam/shanoir-ng/issues/252)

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

## User agreement form
* Categories: open data, data sharing, compliance
* Proposed by: EB, MK
* Lead developer: to be defined
* Status: specification started
* Description: The idea is to display to the user a configurable content, he has to accept befor accessing to the data itself.
* Related issues: [Wiki Entry](https://github.com/fli-iam/shanoir-ng/wiki/Consent-form-on-study)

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