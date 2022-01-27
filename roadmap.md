# Overview

- [In Progress](#in-progress)
  * [NG-2021-22 StudyCard Reapplication](#NG-2021-22-studycard-reapplication)
  * [NG-2021-24 Support DICOMWeb](#NG-2021-24-support-DICOMWeb)
  * [NG-2021-9 OHIF DICOM Viewer](#NG-2021-9-new-dicom-viewer)
  * [NG-2021-1 Shanoir Community Building](#NG-2021-1-Shanoir-Community-Building)
  * [NG-2021-3 Study Administration Extension](#NG-2021-3-Study-Administration-Extension)
  * [NG-2021-5 Study Data Transfer](#NG-2021-5-study-data-transfer)
  * [NG-2021-7 Homologation GDPR](#NG-2021-7-homologation-gdpr)
  * [NG-2021-10 Challenges Extensions and VIP Integration](#NG-2021-10-challenges-extensions-and-vip-integration)
  * [NG-2022-1 BIDS-Import](#NG-2022-1-bids-import)
  * [NG-2022-2 Subject Attach Files](#NG-2022-2-subject-attach-files)
  * [NG-2022-3 Auto Detection MR Sequences](#NG-2022-3-auto-detection-mr-sequences)
  * [NG-2022-4 Continuous Integration](#NG-2022-4-continuous-integration)

- [Upcoming](#upcoming)
  * [NG-2021-8 Images Defacing](#NG-2021-8-images-defacing)
  * [NG-2021-11 DATS Repository](#NG-2021-11-dats-repository)
  * [NG-2021-12 Pseudonymisation Optimisations](#NG-2021-12-pseudonymisation-optimisations)
  * [NG-2021-13 Optimisations On Storage Space](#NG-2021-13-optimisations-on-storage-space)
  * [NG-2021-14 Refactor File Management](#NG-2021-14-refactor-file-management)
  * [NG-2021-15 ShanoirUploader Cross-Modality Imports](#NG-2021-15-shanoiruploader-cross-modality-imports)
  * [NG-2021-16 Data Access Request](#NG-2021-16-data-access-request)
  * [NG-2021-17 ShanoirUploader Keycloak Secrets](#NG-2021-17-shanoiruploader-keycloak-secrets)
  * [NG-2021-18 DICOM Import Optimisations](#NG-2021-18-dicom-import-optimisations)
  * [NG-2021-19 PACS-Interface](#NG-2021-19-pacs-interface)
  * [NG-2021-20 GDPR Compliance](#NG-2021-20-gdpr-compliance)
  * [NG-2021-21 Browser Pseudonymisation](#NG-2021-21-browser-pseudonymisation)
  * [NG-2021-22 PACS Import Scheduling](#NG-2021-22-pacs-import-scheduling)
  * [NG-2021-23 Interoperability CRF Tool](#NG-2021-23-interoperability-crf-tool)
  * [NG-2021-25 Rights More Fine Grained](#NG-2021-25-rights-more-fine-grained)
  * [NG-2021-26 User Account Self Deletion](#NG-2021-26-User-Account-Self-Deletion)
  * [NG-2021-27 LesionViewer Integration](#NG-2021-27-LesionViewer-Integration)

# In Progress

## NG-2021-1 Shanoir Community Building
* Description: Structuring the Shanoir community and empowering members to provide feedback and contribute. This could first focus on providing documentation on how to report feedback. And apply best practices in community building (see for instance [Turing Way: New community guide](https://the-turing-way.netlify.app/collaboration/new-community/new-community-guide.html)).
* Proposed by: CM
* Lead developer: MK
* Status: ongoing
* Categories: maintenance
* Related issues: none
* Results: currently multiple user forums have been organised to better integrate the end user feedback.

## NG-2021-3 Study Administration Extension
* Description: The idea is to have a menu, where technical configurations can be made, for each study.
E.g. the pseudonymisation profile can be configured for each study.
* Proposed by: MK
* Lead developer: JL
* Status: issue created
* Categories: prepare for future extensions, harmonise OFSEP+Neurinfo requirements
* Related issues: [#703](https://github.com/fli-iam/shanoir-ng/issues/703)

## NG-2021-5 Study Data Transfer
* Description: Migrate all data of an entire Shanoir study from one server instance to another.
* Proposed by: MK
* Lead developer: JCD
* Status: nearly finished
* Categories: maintenance
* Related issues: none

## NG-2021-7 Homologation GDPR
* Description: Inria has started an internal GDPR homologation process for Shanoir Neurinfo+OFSEP servers.
* Proposed by: CSI
* Lead developer: MK
* Status: started
* Categories: GDPR
* Related issues: none

## NG-2021-22 StudyCard Reapplication
* Description: StudyCards are rules, that allow for multi-center and therefore multi-machine studies the
harmonization of the meta-data stored in the dedicated database of Shanoir-NG. StudyCards do NOT manipulate
the DICOMs stored, but the meta-data of Shanoir, that can e.g. be searched with Solr. Today StudyCards are
applied during the import of MR DICOMs, but can not be reapplied once the import is done. The idea of this
extension is to reapply StudyCards on already imported data (retrospectively) to restructure the meta-data.
As condition for this implementation, the production PACS will have to be migrated to dcm4chee 5 or later,
to have a support for WADO-RS -> /meta-data requests.
* Proposed by: EB
* Lead developer: JL
* Status: started to work on specification
* Categories: BIDS, data harmonization
* Related issues: none

## NG-2021-24 Support DICOMWeb
* Description: DICOMWeb: WADO-RS, STOW-RS and QIDO-RS are REST-interfaces to interact with a DICOM server.
Shanoir-NG uses internally a backup-PACS to store its DICOM files, but strictly protects the access to this
files via the Shanoir REST-interface. Each user has only access to its Shanoir studies (projects, this term
has nothing in common with the "DICOM study"!) depening on its role and access rights. The idea is now, if
we could depending on the user account in Keycloak, its roles and access rights, expose a DICOMweb interface
only with the data accessible already inside Shanoir to the user. This interface could be used by any outside
DICOM viewer and other tool.
* Proposed by: MK
* Lead developer: MK
* Status: started to work on specification
* Categories: interoperability
* Related issues: none

## NG-2021-9 New DICOM Viewer
* Description: Integration of OHIF-Viewer into sh-ng.
* Proposed by: MK
* Lead developer: MK
* Status: started
* Categories: viewer
* Related issues: none

## NG-2021-10 Challenges Extensions and VIP Integration
* Description: Manage the study members of a study, type challenge, and group the members into teams,
that share the same data access. Finish the integration of VIP (Virtual Imaging Platform), that we can
host an ongoing challenge, with new pipelines arriving in VIP, new results uploaded and scores in
Shanoir.
* Proposed by: MK
* Lead developer: tbd
* Status: not started
* Categories: challenges
* Related issues: none

## NG-2022-1 BIDS-Import
* Description: The idea is to import an existing BIDS structure with multiple subjects in
a file system and integrate the converted nifti+json files into Shanoir-NG.
ShanoirUploader is used for that purpose, to select a local disk folder and a list of
BIDS subjects to import.
* Proposed by: JCD+MK
* Lead developer: JCD
* Status: specification started
* Categories: import + data management
* Related issues: none

## NG-2022-2 Subject Attach Files
### Promised for May-2022, BEGINNING
* Description: Feature required by AS to attach movement capture files recorded
by a smartphone to Shanoir server directly via smartphone.
* Proposed by: AS
* Lead developer: tbd
* Status: specification written
* Categories: import of extra data - movement
* Related issues: none

## NG-2022-3 Auto Detection MR Sequences
* Description: RC has developed a tool, that can detect MS related organs
and sequences automatically. The idea is to integrate this tool into Shanoir.
* Proposed by: RC
* Lead developer: MK?
* Status: discussions started
* Categories: import of MR sequences
* Related issues: none

## NG-2022-4 Continuous Integration
* Description: Set up a Jenkins or similar CI instance to auto-test qualif
and different aspects, after modifications, e.g. run the SoapUI tests automatically.
* Proposed by: MK
* Lead developer: tbd
* Status: to discuss
* Categories: testing
* Related issues: none


# Upcoming

## NG-2021-8 Images Defacing
* Description: Currently algorithms exist to do de-facing of DICOM brain images.
The idea is to configure for each study a potential defacing of images during the import,
that can be dis-/enabled by the study responsible.
* Categories: open data, compliance
* Proposed by: MK
* Lead developer: to be defined
* Status: not started, spec to write
* Related issues: none yet

## NG-2021-11 DATS Repository
* Description: The Canadian Open Neuroscience Platform ([CONP](https://conp.ca/)) publishes datasets.
The idea is to use the DATS format to publish some meta data from within Shanoir into COPN to promote
our datasets. See DATS editor: [https://portal.conp.ca/dats-editor](https://portal.conp.ca/dats-editor)
* Proposed by: CM
* Lead developer: to be defined
* Status: not started
* Categories: open data, data sharing, interoperability
* Related issues: none yet

## NG-2021-12 Pseudonymisation Optimisations
* Description: Today the pseudonymisation module in sh-ng is developed for MR, and currently applied
on CT too, as the most essential informations are removed, but as we will support cross-modality imports:
MR, CT, PT, EEG, US we will have to extend it for all modalities, and maybe with different profiles for each.
* Proposed by: MK
* Lead developer: to be defined
* Status: not started
* Categories: security, pseudonymisation
* Related issues:

## NG-2021-13 Optimisations On Storage Space
* Description: Today we store all nifti files in parallel to the dicom files, and their are not zipped
by default. It would be interesting to optimise the storage space usage in relation with the costs.
* Proposed by: EB
* Lead developer: to be defined
* Status: not started
* Categories: maintenance
* Related issues:

## NG-2021-14 Refactor File Management
* Description: Files are today stored with multiple implementations. The idea is to unify the code.
* Proposed by: MK
* Lead developer: to be defined
* Status: issue written for discussion
* Categories: maintenance
* Related issues: [#834](https://github.com/fli-iam/shanoir-ng/issues/834)

## NG-2021-15 ShanoirUploader Cross-Modality Imports
* Description: Today ShUp is only used for MR imports. The idea is to extend ShUp for all modalities:
MR, CT, EEG, PT, US etc. Use GUI modifiable references for new modalities in DICOM.
* Proposed by: MK
* Lead developer: to be defined
* Status: not started
* Categories: import
* Related issues:

## NG-2021-16 Data Access Request
* Description: An anonymous user can ask access from outside to some datasets.
* Proposed by: MD, CM
* Lead developer: to be defined
* Status: not started
* Categories: open data, data sharing
* Related issues:

## NG-2021-17 ShanoirUploader Keycloak Secrets
* Description: The idea is to use the secrets available on using OpenID Connect to identify clients into all installed ShanoirUploaders.
* Proposed by: MK
* Lead developer: to be defined
* Status: not started
* Categories: security
* Related issues:

## NG-2021-18 DICOM Import Optimisations
* Description: The idea is to log in a dedicated log file on the server: read for each exam
the machine informations from a dicom file and compare them with the values of the acqu equipement
used related to the study card: in case of difference: log it and share with the OFSEP.
* Proposed by: OFSEP+MK
* Lead developer: to be defined
* Status: not started
* Categories: maintenance
* Related issues:

## NG-2021-19 PACS-Interface
* Description: Today Shanoir-NG does not expose a DICOM interface to the outside world.
It does not process external C-STORE or REST STORE transactions, see
[DICOM standard](http://dicom.nema.org/medical/dicom/current/output/html/part18.html#sect_10.5).
We could expose this interface with a second PACS using docker-compose to provide it and
temporary store the images, that they could be imported using the Import from PACS feature.
This would allow centers to directly push into Shanoir from the IRM console.
* Proposed by: MK
* Lead developer: to be defined
* Status: not started
* Categories: API development
* Related issues:

## NG-2021-20 GDPR compliance
* Description: Shanoir-NG shall by fully compliant to GDPR.
* Proposed by: MK
* Lead developer: GME FLI
* Status: not started
* Categories: compliance
* Related issues: [#356](https://github.com/fli-iam/shanoir-ng/issues/356)

## NG-2021-21 Browser Pseudonymisation
* Description: Today using the DICOM zip file upload/import the DICOM files are pseudonymised on the server
and then directly deleted afterwards with their nominative data. The idea is to use JavaScript to pseudonymise
already in the browser before the data leave the desktop machine, that has the access to the original data.
In some way, this could finally replace ShanoirUploader.
* Proposed by: MK
* Lead developer: tbd
* Status: not started
* Categories: pseudonymisation
* Related issues: none yet

## NG-2021-22 PACS Import Scheduling
* Description: Today Shanoir-NG already supports direct DICOM query/retrieve (C-FIND + C-MOVE) from a PACS.
The idea is for one study to schedule an automatic import, e.g. during the night, of specific exams
using some rules to identify the studies and series, to import automatically all series.
* Proposed by: MK
* Lead developer: tbd
* Status: not started
* Categories: import
* Related issues: none yet

## NG-2021-23 Interoperability CRF Tool
* Description: A case report form (or CRF) is a paper or electronic questionnaire specifically used in clinical trial research. The case report form is the tool used by the sponsor of the clinical trial to collect data from each participating patient. All data on each patient participating in a clinical trial are held and/or documented in the CRF, including adverse events. The idea is to identify a CRF tool of interest and make Shanoir interoperable with it to provide the images.
* Proposed by: MS
* Lead developer: tbd
* Status: not started
* Categories: interoperability
* Related issues: none yet

## NG-2021-25 Rights More Fine Grained
* Description: The idea of this proposal is to limit some access rights for one specific center
within a multi-centric study in Shanoir:
1. E.g. send import report mail depending on center, that made the import, to the "center responsible"
2. E.g. do not show any content from other centers to an user, that imports for one specific center to simplify his import
* Proposed by: EB
* Lead developer: tbd
* Status: not started
* Categories: rights and data access management
* Related issues: none yet

## NG-2021-26 User Account Self Deletion
* Description: An user should be able to delete its account himself, if desired.
* Proposed by: MK
* Lead developer: tbd
* Status: not started
* Categories: account management
* Related issues: none yet

## NG-2021-27 LesionViewer Integration
* Description: Arthur has developed a viewer for MS lesions, based on Papaya.
It would be intesting to integrate this viewer directly into Shanoir.
* Proposed by: MK
* Lead developer: tbd
* Status: not started
* Categories: nifti viewer
* Related issues: none yet