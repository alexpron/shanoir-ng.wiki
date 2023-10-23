The volumes (and their total) occupied by study files can be reviewed in the _General_ tab of the _Details on study_ view.

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/07a750ff-4b2c-4c51-8985-80275c8eb858)

The total volume is also displayed in the _Manage studies_ list view. The list can be ordered by this new column, and by hovering over it, the detailed volumes are displayed in a tip box.

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/ea0aaca3-aa3a-4e46-b813-39a10ce47943)

Theses volumes corresponds to the following elements size :
- DICOM files stored on PACS
- NIfTI files stored on disk
- Data user agreement stored on disk
- Additional study (protocol) files stored on disk
- BIDS files stored on disk

The size of the DICOM files is calculated on import and stored in the `datasets.dataset_expression` table.
The size of the others files, stored on disk, is calculated on the fly.

:warning: Note that this value corresponds to the size of **uncompressed** files. The size of the exported archives can therefore vary greatly.

