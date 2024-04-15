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

![StudyCards at import](https://github.com/fli-iam/shanoir-ng/assets/117283961/43abfd34-ec6a-4ab2-97bc-84c84dc2d2d4)



Whenever a user wants to import data into this study, depending on this field, the import form will change a bit.

### If the study card is **mandatory**:

![image](https://github.com/fli-iam/shanoir-ng/assets/117283961/d1cce861-a0e7-4a14-86ff-2cf877a01776)

Just like before


### If the study card is **optional**:


![Study cards optional](https://github.com/fli-iam/shanoir-ng/assets/117283961/e84d832c-a42e-44a2-8dae-fd14438530b2)


### If the study card is **disabled**:

![Study cards disabled](https://github.com/fli-iam/shanoir-ng/assets/117283961/3c39447f-c391-4e4f-bbe3-268e315d9758)


### Pre-filling the fields

From the DICOM's serialNumber, we can find an already existing equipment which belongs to a center. This means that from a single value we can find both equipment and center.

If the serialNumber doesn't match any existing equipment (and center), we look for institution name and institution address to help create a new center. If those fields are empty, we pre-fill the form with 'Unknown center'. We also pre-fill the equipment with the serialNumber.


## ShanoirUploader

The GUI of ShanoirUploader also needs to be updated. From the study's detail we can get the study card nature (disabled, mandatory, optional) and adapt the GUI accordingly.

If the study card is set at **mandatory**:

![ShUp](https://github.com/fli-iam/shanoir-ng/assets/117283961/0fe446f8-f047-4d0d-8165-cdeb23225943)


If the study card is set at **optional**:

![ShUp1](https://github.com/fli-iam/shanoir-ng/assets/117283961/2306db8b-b49c-4708-8c3e-76c62ab876e9)


If the study card is set at **disabled**:

![ShUp2](https://github.com/fli-iam/shanoir-ng/assets/117283961/ad89d523-4b36-426e-a58b-583f3a33ecf1)

