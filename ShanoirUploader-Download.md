# Datasets Download
ShanoirUploader proposes a download of datasets tab with the GUI.

ShanoirUploader contains a command line script to download a dataset, depending on the OS: **downloadDataset.sh** or **downloadDataset.sh**

“./downloadDataset.sh -host shanoir.irisa.fr -port 443 -user user -password “password” -datasetId 1” (NIfTI download example)

“./downloadDataset.sh -host shanoir.irisa.fr -port 443 -user user -password “password” -datasetId 1 -formatId 6” (DICOM download example)