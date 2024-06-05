Shanoir Uploader allows you to request a PACS and select examinations to import into the Shanoir database as new elements of a clinical study.

[The Shanoir web interface](https://shanoir.irisa.fr/shanoir-ng/welcome) then allows you to administer this study and explore its content.

## Installation

The last Shanoir Uploader release is available at [this link](https://mybox.inria.fr/f/402c5b9e98874830b3b7/?dl=1).

The installation process is detailed in [this wiki](https://github.com/fli-iam/shanoir-ng/wiki/ShanoirUploader-Installation).

## Use

### Proxy test

At startup, Shanoir Uploader attempts to call the Shanoir server.
If this test fails, a page allowing you to enter your network configuration parameters appears:

<img width="400" alt="proxy_error" src="https://github.com/fli-iam/shanoir-ng/assets/26709236/cce5bfcd-52ff-4846-a09e-9a8ecbe0e04b">

### Profile choice and authentication

If your network configuration allows access to the URL of the Shanoir web interface, then the application will ask you to choose a profile:

![login](https://github.com/fli-iam/shanoir-ng/assets/26709236/cfc556b1-84c1-41cd-9f52-4ad0f92d0a90)

The choice of profile depends on your study of interest and the Shanoir environment to which you wish to import your DICOM exams.

You are asked to save the profile chosen in the application configuration.

The profile is saved in the basic.properties file, you can reset this choice at any time or modify it with the 'profile' parameter in your basic.properties file.

If the Shanoir server is accessible and a profile is entered in the basic.properties file, Shanoir Uploader displays an authentication page.

Use your Shanoir username and password. If you do not have a Shanoir user account, you can request one on the [Shanoir web interface](https://shanoir.irisa.fr/shanoir-ng/account-request).

### Importing DICOM data

#### From a PACS

#### From a directory containing DICOM files

![importDcmFile](https://github.com/fli-iam/shanoir-ng/assets/26709236/c8b4618c-38c5-4a68-afec-4d85503e2d79)

- Only folders (and not .zip archives) can be selected from the "Open DICOM files..." menu.

- A “birth name” (in the absence of study-related directives, can be a copy of the name) as well as a date of birth must be provided in order to be able to import the DICOM.

- The import menu then allows you to select the study, the patient, the study card and the center already associated with the study in Shanoir.

#### From a .csv file (mass import)

You can import multiple datasets at once from a PACS using a configured CSV file.
In order to do this, got to import -> from a CSV File

![image](https://user-images.githubusercontent.com/7604176/224770666-fd54f55d-49cb-44b9-874c-1419353c36cd.png)

Then select a CSV file, respecting this format:
- IPP : The unique identifier of the patient we want to load data. If the IPP is set, NAME and SURNAME aren't necessary
- Patient name : Patient name as it appears in the pacs (can vary -> less reliable than IPP)
- Patient surname : Patient surname as it appears in the pacs (can vary -> less reliable than IPP)
- Study ID : Study ID in Shanoir
- Studycard Name : Shanoir study card name that will be used by default if another study card with adapted equipment is not found.
- Subject name : The name of the subject that will be created in Shanoir. it must be unique, and it is pertinent to add the study name.
- Study filter : Filter to apply at DICOM study level. The list can be separated by ";", and contain "*" (wildcard) and/or "!" (negation).
- Acquisition filter :  Filter to apply at DICOM acquisition level. The list can be separated by ";", and contain "*" (wildcard) and/or "!" (negation).
- Minimum date : Minimum date from which the data will be selected. Can be set to 0 in order to select all. Format : yyyy-MM-dd
- Exam comment : Shanoir examination comment, can be set to null.


## CSV example:
without IPP :

`,,NOM,PRENOM,202,SC_CT_OPTIMA_CT,Test04,!*inj*,Crane sans IV,2017-01-01,comment`


With IPP :


`123456789,,, ,202,SC_CT_OPTIMA_CT,Test04,!*inj*,Crane sans IV,2017-01-01,commentaire2IPP`

## Filter example
`!Crane			 `=> We exclude exactly "Crane"

`!*Crane*		 `=> We exclude all values containing "Crane"

`*Crane;!*Injection* 	 `=> We include all values finishing by "Crane" and not containing "Injection"

NB : It's not case sensitive

";" means AND

";;" means OR

## Configuration

### Configuration files

When the application is first launched, a .su_v8.0.0/ directory (example if you are using version 8) will be created in your personal directory (home directory).
There will therefore be as many Shanoir Uploader configuration files as there are user sessions on the same machine.
The configuration detailed below will therefore be carried over to each user session.

This directory contains the following configuration files:

#### basic.properties
This file contains the user profile configuration, mainly the Shanoir instance on which the user has an account and wishes to push their images.

#### dicom_server.properties
This file contains the configuration of the local PACS to which Shanoir Uploader will make its DICOM requests.

#### endpoint.properties
This file contains the list of APIs exposed by the Shanoir server. It does not have to be modified by the user.

#### language.properties
This file contains the language selected by the user for the display of Shanoir Uploader. This setting can be changed within the application via the Configuration menu --> Language configuration

#### profiles.properties
This file contains the list of Shanoir instances. It does not have to be modified by the user.

#### proxy.properties
This file contains the URL of the Shanoir instance called when launching the application in order to test your proxy. If it is not reachable, a screen will ask you to enter your proxy settings which will be saved in this proxy.properties file.

### PACS Configuration
So that Shanoir Uploader can communicate with your PACS you (or more precisely the PACS administrator) must perform the following operations:

#### Création of Shanoir Uploader Application Entity (AE) in your PACS
In the DICOM protocol, an Application Entity represents a server or a client during a transaction involving DICOM data.
Your PACS administrator must register a new AE in the PACS, for this you will need to provide: 

- a name which will be designed as the Application Entity Title (example: SHANOIR-UPLOADER)
- an IP address (the IP address of the workstation on which Shanoir Uploader was installed) 
- an access port (by default Shanoir Uploader uses port 44105. If this port is already used you will have to choose another one.)

#### Configuration of AEs in the dicom_server.properties file
You must obtain the AE parameters corresponding to your dicom server (name, address and access port) from your PACS administrator.
In the Shanoir Uploader interface, once authenticated, you can enter these parameters (in the remote PACS section) as well as those of the AE Shanoir Uploader (in the local PACS section) in the Configuration menu --> DICOM server configuration:

![pacsConf](https://github.com/fli-iam/shanoir-ng/assets/26709236/bf58fa17-1ee9-4497-a74b-767edc5671ef)

<div align="center"><em>example of local configuration in Configuration menu "DICOM server configuration"</em></div>

### Application logs

The logs are written to the su.log file present in the /.su_v8.0.0 directory of your personal directory.

