# Description

Lots of studies in Shanoir are not using study cards but in the import form, the user is asked to have one. This adds unecessary tasks and it happens a lot. In order to make it easier and after talking about it with the consortium, we agreed to remove study cards from imports.

# Usage
For all kinds of (MR) imports the behavior should be harmonized (Web + ShUp):
- display the information from the DICOMs: InstitutionName, InstitutionAddress, Manufacturer, ManufacturerModelName, StationName, DeviceSerialNumber, MagneticFieldStrength
- use the above information to pre-select, center + equipment
- auto-create (propose) new center + new equipment
- add a filter text field for the acquisition equipment, that users can filter on using device serial numbers

## In Shanoir web
When importing a MR dataset, three data are extracted from the study card : the center, the acquisition equipment and the nifti converter.

This is what an MR import form looks like:

![MR](https://github.com/fli-iam/shanoir-ng/assets/117283961/77f7ff10-0306-4049-aa3f-ac4abda1529a)

The aim is to remove the auto-read of study card to fill these fields and to make it a manual input, like in a CT import:

![CT](https://github.com/fli-iam/shanoir-ng/assets/117283961/f6fde194-3969-47e5-89a4-ae6c23303054)

In order to make it quicker to fill the import form, we will re-use all the data that we can to pre-fill the form.
Moreover, while creating a study, the user is prompted to create a study card. This pop-up will be removed.

## In ShanoirUploader

In the ImportDialog of ShanoirUploader, the selection of the StudyCard will have to be removed as well.



## After the meeting
We will add a field in study's detail:

![StudyCards at import](https://github.com/fli-iam/shanoir-ng/assets/117283961/9654adbf-f23b-4a46-80f3-646586245f9b)

Whenever a user wants to import data into this study, depending on this field, the import form will change a bit.

### If the study card is **mandatory**:

![image](https://github.com/fli-iam/shanoir-ng/assets/117283961/d1cce861-a0e7-4a14-86ff-2cf877a01776)

Just like before


### If the study card is **optional**:

![Study cards optional](https://github.com/fli-iam/shanoir-ng/assets/117283961/ff833c87-de37-4d22-a4bd-a8a6997db423)


### If the study card is **disabled**:

![CT](https://github.com/fli-iam/shanoir-ng/assets/117283961/2e92a072-8c55-4cf6-88de-55cf935e89e9)



Then, if the DICOM contains a serialNumber, we will search for it in our database. If we find it, it means the equipment is already known and part of a center, we can find the center and auto-fill center and equipment.
If we can't find an equipment with the same serialNumber, we ask the user to fill both center and acquisition equipment field but we pre-fill the form either with institution name/institution address (if present in dicom) and with the serialNumber (if present in dicom)

If institution name/address are unknown (as well as the serialNumber), we pre-fill the form with "Unknown Center" instead. This center will be added in the study.
