Mass import from a PACS is now available from Shanoir-Uploader using a CSV.

We want to be able to do the same from a folder with multiple datasets and subjects.

The idea is to have a program that scrolls through files and folders to prepare a list of available subjects/datasets.

Either:
- The main folder has to be organized with configuration files for every subject to configure them.
- The user configures for every group of dataset the subject / examination / etc.. as a normal import
- The user associates with such folder a similar CSV file as configured in PACS mass import that contains the configuration

We can imagine integrating a BIDS import that takes into account a full BIDS folder, iterates over it and upload it, as is, in Shanoir. This implies to be able to import nifti directly. Every files considered in the BIDs folder should be kept too.
How to adapt such structure to the Shanoir structure ?