# Import file formats
1. DICOM (raw or anonymised) + DICOM Enhanced: MR, CT, PET
2. NIfTI (1. + 2.)
3. Analyze
4. Spectrography
5. Extra data (simple files): like .pdf, .doc, .txt, etc.
6. EEG specific formats: European data format (.edf) and BrainVision (.vhdr, .vmrk, .eeg)
7. BIDS
8. Bruker

# Import types
## DICOM/Bruker
| No.| Tool              | Type         | Format  | Input                                   | Comment         |
|----| ----------------- | ------------ | ------- | --------------------------------------- | ----------------|
| 1. | Web GUI (Angular) | From file    |  DICOM  | ZIP with DICOMDIR                       ||
| 2. | Web GUI (Angular) | From file    |  DICOM  | ZIP with DICOM files, no DICOMDIR       | not existing yet|
| 3. | Web GUI (Angular) | From PACS    |  DICOM  | DICOM Q/R to PACS                       | c-move activated|
| 4. | ShanoirUploader   | From file    |  DICOM  | Directory with DICOMDIR                 ||
| 5. | ShanoirUploader   | From file    |  DICOM  | Directory with DICOM files, no DICOMDIR | not existing yet|
| 6. | ShanoirUploader   | From PACS    |  DICOM  | DICOM Q/R to PACS                       | c-move activated|
| 7. | Web GUI (Angular) | From Bruker  |  Bruker | ZIP with Bruker structure               | small animal    |

Today in ShanoirUploader the imports 4. + 6. exist in two different implementations:

**4.1 Manual import**: user copies DICOM files from the directory and uploads the DICOM files to Shanoir server;
the import itself is done using the Web GUI of Shanoir-old.

**4.2 Auto-import**: user copies DICOM files from the directory and uploads the DICOM files to Shanoir server;
the import itself is done in ShUp as well, no connection to the Web GUI anymore.

**6.1 Manual import**: user downloads DICOM files from the PACS and uploads the DICOM files to Shanoir server;
the import itself is done using the Web GUI of Shanoir-old.

**6.2 Auto-import**: user downloads DICOM files from the PACS and uploads the DICOM files to Shanoir server;
the import itself is done in ShUp as well, no connection to the Web GUI anymore.

The manual imports 4.1 and 6.1 will soon be deprecated and not supported anymore.

The Bruker file import is a special case of the DICOM import, where a Bruker ZIP file is uploaded and converted
into DICOM format. After the conversion the import is a normal 1. import.