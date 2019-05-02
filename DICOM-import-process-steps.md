# Overview
## A. Import preparation
1. Init import
2. Data transfer (downloadOrCopy: PACS or CD/DVD, upload: ZIP file)
3. Conversion Bruker to DICOM
4. Check studycard compatibility
* Get list of studies and studycards for user
* Read values from first DICOM file of each serie
* Compare values from studycard with DICOM file values
5. Calculate subjectIdentifier + hash values
6. Check subject existance
7. Create entities (subject, rel_subject_study, examination)
8. Anonymization
## B. Import
1. Calculate datasets from DICOM series
2. Conversion DICOM to NIfTI (datasets)
3. Create entities (acquisition, protocol, dataset, ...)
4. Apply studycard
5. Send DICOM files to backup PACS
6. Clean import

## Anonymization
DICOM files are anonymised in Shanoir. The anonymization module (shanoir-ng-anonymization)
anonymises DICOM tags according to the Excel file: **/shanoir-ng-anonymization/src/main/resources/anonymization.xlsx**.
We took the decision to use an Excel file, that it could be seen, extended and edited easily by everybody.

Two steps are done in shanoir-ng-anonymization:
1) Anonymise all tags according to Excel (input param: list of DICOM files + profile name)
2) Insert subjectIdentifier hash into Tag.PatientName and Tag.PatientID and set Tag.PatientBirthDate
to the first day of the year of birth

The anonymization in Shanoir is oriented on the **Supplement 142** of the DICOM standard: **Clinical Trials De-identification** (see the Excel file for details and comparison): see [DICOM standard, supplement 142](ftp://medical.nema.org/medical/dicom/final/sup142_ft.pdf)

Different profiles are available (Column 1.+2. List the tags):
* Basic Profile
* MR Profile
* Shanoir Profile (default)
* OFSEP Profile (check if similar to Shanoir)
