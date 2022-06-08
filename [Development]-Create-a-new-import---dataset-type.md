## Use case

The principal steps of an import:
1) The connected user goes on a specific import page and upload its data file
2) The file is uploaded on import micro-service
2.1) Check the file consistency / validity
2.2) Extract some metadata (if necessary) and information about the imported data
3) The user can display the main content of its data (what kind of data ? main information) and eventually select the data to import or not
4) The user choose the clinical context (study, subject, examination..) in Shanoir
5) The import starts in Datasets micro-service
5.1) An adapted Dataset is created
5.2) Dataset file is linked to this dataset

## Technically

**[FRONT]** Create an adapted angular page for file upload

**[BACK/IMPORT]**
In ImporterApiController, implement a new API method to receive the file (usually as zip)
In this method:
- Unzip the file
- Check data type consistency (first only by the extension)
- "Read" the data and extract some metadata if possible.

The idea here is that we don't really want just to "store" any file a user wants to upload but actually gather some metadata.
This allows to
- Get some information to display on shanoir (not just a file name)
- Check data consistency (the user can check if he uploaded the good file)
- Check if the data is really an ECAT dataset

For this step, could be really interesting to have a tool (developed in java preferentially) to read ECAT files.
I found LONI https://www.loni.usc.edu/research/software?name=IO%20Plugins that seems to be able to read ECAT files.
You may have to integrate this to be able to get some metadata on the data.

At the end of this method, we create a EcatImportJob.java (extends ImportJob object with specfic elements) object that will hold all the information about the import.

**[FRONT]** Create an adapted "data selector" angular page
-> This one isn't necessarily mandatory. We are using this for dicom because there may be lots of different exams/series in a single dicom that we don't want to see in shanoir.

**[FRONT]** Add an option/new page for "Clinical context import" angular existing page too add your data type.
This page goal is to create/select the context of the import (Study, center, subject, examination..)

**[BACK/DATASETS]**
Classes to extend
- Dataset
- DatasetAcquisition
Implement a new method in DatasetAcquisitionApiController
Implement a new method in ImporterService
This method will have the responsibility to create a dataset acquisition and a dataset and to link them with the examination
It will also have the responsibility to create a "DatasetFile" and store it intelligently on the file system.