# Description

Lots of studies in Shanoir are not using study cards but in the import form, the user is asked to have one. This adds unecessary tasks and it happens a lot. In order to make it easier and after talking about it with the consortium, we agreed to remove study cards from imports.

# Usage
For all kinds of (MR) imports the behavior should be harmonized (Web + ShUp):
- display the information from the DICOMs: InstitutionName, InstitutionAddress, Manufacturer, ManufacturerModelName, StationName, DeviceSerialNumber, MagneticFieldStrength
- use the above information to pre-select, center + equipment
- auto-create (propose) new center + new equipment
- add a filter text field for the acquisition equipment, that users can filter on using device serial numbers

## New field
We will add a field in study's detail:


![StudyCards at import](https://github.com/fli-iam/shanoir-ng/assets/117283961/c243f71e-28e4-486d-b2fc-ec45042452f1)


Whenever a user wants to import data into this study, depending on this field, the import form will change a bit.

If the study card is **mandatory**:

![image](https://github.com/fli-iam/shanoir-ng/assets/117283961/d1cce861-a0e7-4a14-86ff-2cf877a01776)

Just like before


If the study card is **optional** (no -> yes):


![Study cards optional](https://github.com/fli-iam/shanoir-ng/assets/117283961/cf25ad3b-a58a-4a74-96a1-73555dcd8bb6)


If the study card is **disabled**:

![Study cards disabled](https://github.com/fli-iam/shanoir-ng/assets/117283961/3c39447f-c391-4e4f-bbe3-268e315d9758)


### Pre-filling the fields

From the DICOM's serialNumber, we can find an already existing equipment which belongs to a center. This means that from a single value we can find both equipment and center.

If the serialNumber doesn't match any existing equipment (and center), we look for institution name and institution address to help create a new center. If those fields are empty, we pre-fill the form with 'Unknown center'. We also pre-fill the equipment with the serialNumber.


## ShanoirUploader

The GUI of ShanoirUploader also needs to be updated. From the study's detail we can get the study card nature (disabled, mandatory, optional) and adapt the GUI accordingly.

If the study card is set at **mandatory**:

![ShUp](https://github.com/fli-iam/shanoir-ng/assets/117283961/0fe446f8-f047-4d0d-8165-cdeb23225943)


If the study card is set at **optional**:

We'll add the possibility to create centers and equipment, just like in shanoir web

![ShUp optional](https://github.com/fli-iam/shanoir-ng/assets/117283961/b1b58e08-2662-440c-98c4-878a16a9d211)


If the study card is set at **disabled**:

![Study cards disabled](https://github.com/fli-iam/shanoir-ng/assets/117283961/a68d60e7-cbc4-4c46-9c0d-6c0a6a9a72ae)


