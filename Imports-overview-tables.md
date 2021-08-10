# Import file formats:
### 1. DICOM (pseudonymised or not) + DICOM Enhanced (multi-frame): MR, CT, PT
Additionally to standard MR images, in DICOMs:
1. MR Spectroscopy (Example series: CSI, SPECTRO HISTO CNX, svs_st, 2D_SE_35 NEW)
- Detected by SOPClassUID equals 1.2.840.10008.5.1.4.1.1.4.2=MR Spectroscopy Storage OR
- Detected by SOPClassUID equals 1.3.12.2.1107.5.9.1=Private Siemens CSA Non Image Storage OR
- Detected by seriesDescription contains: seriesDescription==*CSI*;seriesDescription==*csi*;seriesDescription==*SPECTRO*;seriesDescription==*spectro*;
2. Physiological Data (_PhysioLog)
3. Tensor (Diffusion series)
4. _RGB Secondary Captures (without PHI)
### 2. Bruker (Micro MR), Preclinical Extension (to complete)
### 3. EEG: European Data Format (.edf) and BrainVision (.vhdr, .vmrk, .eeg)
### 4. Processed Datasets (upcoming soon):
1. NIfTI (1. + 2.)
2. Analyze
3. BIDS (NIfTI)
### 5. "Unprocessed" Files:
1. Extra Data Files (-> Exam): any
* Spectroscopy: rda for Siemens, spar+sdat for Philips
* Task Logs (for functional MR)
* Physiological Logging (not _PhysioLog, examples: .RESP, .ecg, .puls recorder via ideacmdtool menu for Siemens)
2. Study Protocol File: .pdf
3. Data User Agreement (DUA): .pdf

# Import types
## DICOM/Bruker
| No.| Tool              | Type         | Format  | Input                                   | Comment         |
|----| ----------------- | ------------ | ------- | --------------------------------------- | ----------------|
| 1. | Web GUI (Angular) | From file    |  DICOM  | ZIP with DICOMDIR                       ||
| 2. | Web GUI (Angular) | From file    |  DICOM  | ZIP with DICOM files, no DICOMDIR       ||
| 3. | Web GUI (Angular) | From PACS    |  DICOM  | DICOM Q/R to PACS                       | c-move activated|
| 4. | ShanoirUploader   | From file    |  DICOM  | Directory with DICOMDIR                 ||
| 5. | ShanoirUploader   | From file    |  DICOM  | Directory with DICOM files, no DICOMDIR | not existing yet|
| 6. | ShanoirUploader   | From PACS    |  DICOM  | DICOM Q/R to PACS                       | c-move activated|
| 7. | Web GUI (Angular) | From Bruker  |  Bruker | ZIP with Bruker structure               | small animal    |

The Bruker file import is a special case of the DICOM import, where a Bruker ZIP file is uploaded and converted
into DICOM format. After the conversion the import is a normal 1. import.