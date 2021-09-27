# Context

A dicentric study, funded by ARSEP, collects data about walking disorders from multisclerosis patients. The researchers plan to collect MRI files and hip/leg movement mesures.

Shanoir is perfectly suited for storing and organizing thoses files, but importing those walking measures could be fastidious as the Shanoir use might not be in possesion of the recording device at the moment he imports the data in Shanoir. Here we seek a way to automate the transfer of the walking data from the recording device to Shanoir.

## Constraints

* first measures : february 2022
* data format : csv with floats, timestamp, patient id (different from Shanoir's)
* date for the measure : date of the clinical examination
* 2 timepoints? (does that mean there are 2 csv files per patient?)
* 2 recording devices?
* study hosted the Neurinfo Shanoir instance

# Solution

The solution is to provide a buffer storage on the Shanoir server where the walk recording devices will upload csv files. After that, an authorized Shanoir user will be able to select file(s) among those when importing "extra data", directly from the Shanoir user interface.

## Buffer storage

Shanoir will provide a REST API to upload csv files



* The csv files name should be formatted so the Shanoir operator can identify them. The file names should contain :
    * date
    * patient id (different from Shanoir's)
* After being attached to an examination, a csv file is deleted from the buffer storage

* The REST API will require an authentication :

## Shanoir User Interface

### Examination create/edit page

Currently, it is possible to attach extra data when creating or editing an examination. Creating a new examination is already an option of the import process.
If necessary, we could provide an easy way to edit an examination during the import process.

* the authorized user is showed a list of the buffered csv files, ordered by name or by the date included in the file name.
* the user selects a file from the csv list and click "attach to examination"
* the file is removed from the csv list and added to the attached files list
* the user saves the examination
* if a mistake is made, one can still download the file from this examination, then delete it and reattach it "manually" to the right examination

### Shanoir tree

We could also add new features to the Shanoir tree that is displayed, for instance, on a study details page. From the tree, a user could :

* create a new subject bellow an existing study
* create a new examination bellow an existing subject
* add eextra data files bellow an existing examination