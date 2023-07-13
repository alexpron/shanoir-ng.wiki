The total volume occupied by study files can be reviewed in the _General_ tab of the _Details on study_ view.

> ![image](https://github.com/fli-iam/shanoir-ng/assets/59697998/490a8a80-ed06-44f2-9a62-b59a2042d19a)

This total corresponds to the sum of the following elements size :
- DICOM files stored on PACS
- NIfTI files stored on disk
- Data user agreement stored on disk
- Additional study (protocol) files stored on disk
- BIDS files stored on disk

The size of the DICOM files is calculated on import and stored in the `datasets.dataset_expression` table.
The size of the others files, stored on disk, is calculated on the fly.

:warning: Note that this value corresponds to the size of **uncompressed** files. The size of the exported archives can therefore vary greatly.

