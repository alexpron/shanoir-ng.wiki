As a tool for clinical and preclinical research Shanoir-NG de-identifies DICOM files during the
import or, to say it differently, removes protected health information (PHI) from the DICOM
files.

The current implementation does not provide defacing of MRI images, but as [Freesurfer tools](https://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferWiki) are available on [VIP platform](https://www.creatis.insa-lyon.fr/vip/) the freesurfer de-facing tool could be theorically applied on Shanoir dataset via a VIP process.
However, this solution still needs to be tested.

The de-identification in Shanoir-NG is based on multiple information sources/papers and
analyses:

* (1) DICOM standard, Supplement 142: Clinical Trials De-identification (see
ftp://medical.nema.org/medical/dicom/final/sup142_ft.pdf)

* (2) The paper „Free DICOM de-identification tools in clinical research: functioning and
safety of patient privacy“ (see https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4636522/pdf/330_2015_Article_3794.pdf)

* (3) The paper „De-identification of Medical Images with Retention of Scientific Research
Value“ (see https://pubs.rsna.org/doi/pdf/10.1148/rg.2015140244)

# Technical details on pseudonymization

## Public tags

According to (1, Table E.1-1) the Basic Profile (page 9) has been used as reference for the
implementation of the Shanoir-NG de-identification.

Table E.1-1 has been copied and used as reference for the Excel file „anonymization.xlsx“. The
pseudonymization module (shanoir-ng-anonymization) de-identifies DICOM tags according to
the Excel file: [/shanoir-ng-anonymization/src/main/resources/anonymization.xlsx](https://github.com/fli-iam/shanoir-ng/tree/develop/shanoir-ng-anonymization/src/main/resources).

We took the decision to use an Excel file, that it could be seen, extended and edited easily by
everybody. In yellow all differences from (1).

According to the paper (2, Table 1, page 3687) 50 public DICOM tags are considered as
containing data, that could be used to reconstruct a patient’s real identity individually (direct) or in combination with others (indirect - different levels). 

According to (2) the below text analyses
these 50 public tags and their processing in Shanoir-NG:

### Summary: 
The pseudonymization of Shanoir-NG at first deletes all direct identifying tags of
the patient, according to (1) and (2).
Furthermore all tags, that allow a link with the hospital or the MD are removed from the
DICOM files. The only exception in a general way are the dates and descriptions (study, series,
acquisition), that are kept for long-time studies to track time and important for Shanoir to
order the data (DeviceSerialNumber) (AND within one clinical study these values are very
similar, what will not allow to identify one specific patient). Everything else is in line with (1)
and (2) and the CNIL, e.g. for OFSEP.

### Details:

1. De-identification of tags - direct identification:

The DICOM Group Number 0010 groups all tags with direct patient information and is
therefore the most sensible in the first place.
* 0010,0010 - PatientsName: removed and contains after the common name (e.g. 0010012)
of the Shanoir database (today the case in Neurinfo and for OFSEP)
* 0010,0020 - PatientID: removed and contains after the common name (e.g. 0010012) of
Shanoir database (Neurinfo) or the subjectIdentifier hash (OFSEP, pseudonymus mode)
* 0010,0030 - PatientsBirthDate: set to the 01.01. of the birth year (Neurinfo and OFSEP
(validated by CNIL))
* 0040,A123 - PersonName: replaced with a random non-zero length value (according to (1))
All others are removed: e.g. IssuerOfPatientID, PatientsBirthTime, OtherPatientIDs,
OtherPatientNames, PatientsBirthName,
PatientsAddress, PatientsMothersBirthName, CountryOfResidence, RegionOfResidence,
PatientsTelephoneNumbers,
CurrentPatientLocation, PatientsInstitutionResidence and more according to (1)

2. De-identification of tags - indirect identification:

Other tags do not allow direct identification, but are carefully handled according to the
following:
* 0010,0040 - PatientsSex: keep (Neurinfo and OFSEP(validated by CNIL))
* 0010,1010 - PatientsAge: keep for Neurinfo and removed for OFSEP
(comment: CNIL allows for OFSEP to keep the 01.01. of the year, which allows to calculate the
approximative age)
* 0010,1030 - PatientsWeight: keep (Neurinfo and OFSEP(validated by CNIL))
* 0010,1020 - PatientsSize: keep for Neurinfo and removed for OFSEP
* 0008,0020 - StudyDate: keep (Neurinfo and OFSEP(validated by CNIL))
* 0008,0021 - SeriesDate: keep (Neurinfo and OFSEP(validated by CNIL))
(in 99% same as StudyDate)
* 0008,0022 - AcquisitionDate: keep (Neurinfo and OFSEP(validated by CNIL))
(in 99% same as StudyDate)
* 0008,0022 - AcquisitionTime: keep (Neurinfo and OFSEP(validated by CNIL))

All others are removed: 
ContentDate, OverlayDate, CurveDate, AcquisitionDateTime,
StudyTime, SeriesTime, ContentTime, OverlayTime, CurveTime, AccessionNumber,
InstitutionName, InstitutionAddress, ReferringPhysiciansName, ReferringPhysiciansAddress,
ReferringPhysiciansTelephoneNumber, ReferringPhysicianIDSequence,
InstitutionalDepartmentName, PhysicianOfRecord, PhysicianOfRecordIDSequence,
PerformingPhysiciansName, PerformingPhysiciansIDSequence,
NameOfPhysicianReadingStudy, NameOfPhysicianReadingStudyIDSequence,
OperatorsName

Three major steps are done in shanoir-ng-pseudonymization:

1. Anonymise all tags according to Excel (input param: list of DICOM files + profile name)
2. Insert subjectIdentifier hash into Tag.PatientName and Tag.PatientID and set
Tag.PatientBirthDate to the first day of the year of birth (see the Excel file for details and
comparison): see DICOM standard, supplement 142
3. Remove black listed private tags and detect PHI in private tags (see below chapter private
tags)
Different profiles are available (Column 1.+2. List the tags):
* Profile Basic (Supplement 142)
* Profile MR
* Profile Neurinfo
* Profile OFSEP

## Private tags

According to (1) all private tags should be removed from the DICOM files to avoid the risk,
that they may contain identifying information.
The problem with this approach is, that some private tags contain information important for
later research. One example is described in
the below section.

One problem example: missing bvec/bval:
dcm2niix can be used to convert DICOM images to NIfTI format. Additional infos why private
tags are needed therefore can be found on
the following websites:
• https://github.com/rordenlab/dcm2niix/issues/293#
• https://github.com/rordenlab/dcm2niix/tree/master/Siemens
E.g. the private tags (0029,1010) and (0029,1020) of the Siemens CSA header are necessary
for dcm2niix to work properly to convert the DICOM files to NIfTI files (diffusion imaging, as
the private tags contain bvec/bval values necessary for conversion).

### General problems and context

The problem with the private tags is, that they are not at all standardised. Each manufacturer
can handle them as he likes. What means in the consequence, that the same private tag, can
have different meanings between different manufacturer DICOM images. They are not tested
from outside, so if tags listed in the conformance statement exist or not is not guaranteed.
First we could have tags which exist and are never mentioned in the conformance statement
and second from a conformance statement we are not able to get a full list.

We investigated some examples, e.g. the one below of "Siemens - Verio - MR - syngo MR
B17“ and what is described in the conformance
statement. Some example lines below:
(0029,xx08) SIEMENS CSA NON-IMAGE CSA Data Type CS 1
(0029,xx09) SIEMENS CSA NON-IMAGE CSA Data Version LO 1
(0029,xx10) SIEMENS CSA NON-IMAGE CSA Data Info OB 1
(0029,xx08) SIEMENS CSA HEADER CSA Image Header Type CS 1
(0029,xx09) SIEMENS CSA HEADER CSA Image Header Version LO 1
(0029,xx10) SIEMENS CSA HEADER CSA Image Header Info OB 1
(0029,xx18) SIEMENS CSA HEADER CSA Series Header Type CS 1
(0029,xx19) SIEMENS CSA HEADER CSA Series Header Version LO 1
… and more …
The "xx" means Siemens does not specify what tags will really exist, they reserve the range of
tags 0029,1000-0029,10FF for all tags containing the CSA Header Info, e.g. see above the both
tags necessary for dcm2niix. E.g. General Electric in Discovery MR450 mentions a list of
concrete tags, but sometimes it can already be difficult to know which conformance
statement corresponds to which images. A real world problem found by us, occurs when the
tag "Software Version(s) (0018,1020)“ (optional) is missing in the DICOM images, so we do
not even know to analyse which conformance statement. And the tag software versions is not
standardised for its content, it can be a list of anything or just a version like „1.5". Furthermore
by the standard „MR Image“ (IOD) the DICOM tags: Manufacturer's Model Name (0008,1090)
and Device Serial Number (0018,1000) are optional too.

### Specific problem analysis

According to the data we have, we undertook a deeper analysis of the problem. We analysed
the six most common MR acquisition equipments
in our database and their private tags on using 5 randomly chosen examples (next too
SIEMENS - Verio, already analysed as the most common):
1) Philips Medical Systems - Achieva
2) SIEMENS - Skyra
3) GE MEDICAL SYSTEMS - Signa
4) GE MEDICAL SYSTEMS - Discovery MR450
5) SIEMENS - Aera
Result: We searched in 5 different samples, all from different sites, on using the most
common machines and could not detect any direct PHI in all existing private tags.

### Possible solutions

A) Paper (3) proposes a new approach concerning the private tags: a knowledge base, that
contains rules for managing the private tags. The approach in (3) creates a four parameter
signature (manufacturer, manufacturerModelName, modality, software version) and a
human data curator creates rules for each private tag mentioned in the DICOM conformance
statement. All unspecified private tags are removed. A data curator evaluates each incoming
DICOM import (no rules and creates them) and a tag sniffer helps with reports to manage the
problem. This is called the Retain Safe Option within the confidentiality profiles.
Weakness: This solution approach has weaknesses: The biggest weakness is the 2 optional
tags: manufacturerModelName and software version.

When the tags are missing, you will not find the rules, you want to apply. The second
weakness is to find the really corresponding DICOM conformance
statement, what is a task far from trivial. The third weakness are the ranges, that are
described in the DICOM conformance statement, so we will never know the exact tags. The
fourth weakness is, that it seems to be a very time consuming approach, especially for the
data curators to maintain the knowledge base.

**Our solution chosen: Black list approach with patient information deletion**

B) Because of the weaknesses of solution A), we decided to implement our own approach,
corresponding to our methods and specific problem analyses. We use a black list approach
and retain private tags in general (Retain Safe Option). For each manufacturer (the only
mandatory field) a list of private tags to delete can be defined in our anonymization.xlsx file,
work sheet two: TagsToDeleteForManufacturer, if we will in the future detect sensible tags
(our black list). Our process foresees with the addition of each new machine, to make a
training import, where we analyse the private tags and add - if found - the bad tags to our
black list. This minimises work time to one training import per machine. Furthermore our de-
identification module checks in every existing private tag, if the patient last name, first name,
birth name, patient ID and birth date can be detected. If this is the case the pseudonymization
module deletes the data from from the DICOM files. A simple text contains is used here.