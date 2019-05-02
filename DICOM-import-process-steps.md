# Process steps
### Anonymization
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
* OFSEP Profile (currently not included)
