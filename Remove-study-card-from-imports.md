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
