A French version is available [here](https://github.com/fli-iam/shanoir-ng/wiki/Guide-d'utilisation).

Shanoir Uploader allows you to query a PACS (or a local file system folder) and select examinations to import into the Shanoir database as new elements of a clinical study.

[The Shanoir web interface](https://shanoir.irisa.fr/shanoir-ng/welcome) then allows you to administer this study and explore its content.

## Installation

The installation process is detailed in [this wiki](https://github.com/fli-iam/shanoir-ng/wiki/ShanoirUploader-Installation).

## Use

### Profile choice and authentication

If your network configuration allows access to the URL of the Shanoir web interface, then the application will ask you to choose a profile:

![login](https://github.com/fli-iam/shanoir-ng/assets/26709236/cfc556b1-84c1-41cd-9f52-4ad0f92d0a90)

The choice of profile depends on your study of interest and the Shanoir environment to which you wish to import your DICOM exams.

You are asked to save the profile chosen in the application configuration.

The profile is saved in the basic.properties file (created in a ~/.su_v8.0.0/ directory for the version 8.0), you can reset this choice at any time or modify it with the 'profile' parameter in your basic.properties file.

If the Shanoir server is accessible and a profile is entered, Shanoir Uploader displays an authentication page.

Use your Shanoir username and password. If you do not have a Shanoir user account, you can request one via the Shanoir web interface [for Neurinfo](https://shanoir.irisa.fr/shanoir-ng/account-request) or [for OFSEP](https://shanoir-ofsep.irisa.fr/shanoir-ng/account-request).
Depending on your profile "Neurinfo" (shanoir.irisa.fr) or "OFSEP" (shanoir-ofsep.irisa.fr) orient yourself to the matching server URL.

### Importing DICOM data

#### From a PACS

Querying a PACS for DICOM data and importing it into Shanoir server is the main feature of Shanoir Uploader and is done using the two main tabs of the app.

##### 1st step - Locally prepare data

The first tab allows you to query a PACS using the following fields : 

- Name of the patient
- ID of the patient (equals IPP)
- Birth Date
- Description of the study
- Date of the study
- Modality of the DICOM data

![queryPACS](https://github.com/fli-iam/shanoir-ng/assets/26709236/6d175acd-09cb-43f1-95bc-9b58281f4efc)

The field "Patient Name" can be filled using the "*" wildcard character (click on the "Help" button for detailed informations).

**On some PACS (e.g Telemis), querying using the date of the study or its description works when the patient's name does not return any results.**

Once you selected your data of interest you'll have to verify patient's informations before clicking on the "Download (PACS) or copy (CD/DVD)" button

![verifyData](https://github.com/fli-iam/shanoir-ng/assets/26709236/0af698d4-0a45-4c98-bd06-94e2eafa022c)

You can modify any of the fields, the Birth Name and Birth Date fields are mandatory to import data.

Once you click on "Download (PACS) or copy (CD/DVD)" a pop-up window will tell you that you can import your data in the server with the 2nd tab.

**You can select and verify as many DICOM data as desired before going on with the 2nd tab.**

##### 2nd step - Import data into Shanoir server

The 2nd tab allows you to select multiple informations in order to import the DICOM data in the right Shanoir study, applying the right study card, selecting the center and setting a specific Shanoir patient's name if desired.

![importData](https://github.com/fli-iam/shanoir-ng/assets/26709236/5b01ba91-10e6-46a3-a08a-48400fadcb78)

#### From a directory containing DICOM files

![importDcmFile](https://github.com/fli-iam/shanoir-ng/assets/26709236/c8b4618c-38c5-4a68-afec-4d85503e2d79)

- Only folders (and not .zip archives) can be selected from the "Open DICOM files..." menu.

- A “birth name” (in the absence of study-related directives, can be a copy of the name) as well as a date of birth must be provided in order to be able to import the DICOM.

- The import menu then allows you to select the study, the patient, the study card and the center already associated with the study in Shanoir.

#### From a .csv file (mass import)

You can import multiple datasets at once from a PACS using a configured CSV file.
This feature is detailed on [this page](https://github.com/fli-iam/shanoir-ng/wiki/%5BShanoir-uploader%5D-Massive-import-from-PACS-using-a-CSV).

#### Import a whole study from a directory

Shanoir Uploader allows you to import a whole study into Shanoir or a part of this study.
Your folder containing the study must be unzipped and following the Brain Imaging Data Structure standards.
