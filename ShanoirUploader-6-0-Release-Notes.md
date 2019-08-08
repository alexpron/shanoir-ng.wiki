**Release notes ShanoirUploader, version 6.0 (2019-08-08)**

- Big feature: auto-import added (no need for browser anymore to finish import)
- Big feature: refactoring into two steps: download or copy and import (auto) added
- Big feature: the code of the ShanoirUploader v6.0 has been moved to GitHub:
https://github.com/fli-iam/shanoir-ng/ into the repository of Shanoir-NG
From now on GitHub issues will be used to track bugs and their solutions.
The same applies for feature requests. They will have to be entered as GitHub
issue.
- Big feature: as the code on GitHub is open-source, the executables of pseudonymus
have been removed, the same applies for the pseudonymus key. For the OFSEP project
from now on (see migration notes) the folder /.su/pseudonymus (containing the execs
of pseudonymus for Shanoir) and the corresponding key in properties file format:
key=key_value will have to be copied manually during the first installation after
the first run of ShUp v6.0.
- Big feature: new anonymization module integrated, already from Shanoir-NG
- Feature: mriInformations are now always read from the DICOM files (as some of them are missing
in the infos from the PACS or DICOMDIR)
- Fix, important: if error occurs during hash creation, error displayed to the user
- Fix: see mriInformations: now in the Imports tab MRI is always correct, if present in DICOM
- Feature: StudyCard compatibility check is now case-insensitive (asked by Gabriel)
- Feature: Download from PACS or copy from CD/DVD/folder into background thread to avoid wait time
--- E.g. one hour in Lyon in the afternoon
- Feature/fix: if birthDate is missing in DICOMDIR, continue with infos from files (asked by Gabriel)
- Feature: StartupDialog completely refactored and startup time from 5 secs to 1 sec down
- Run up scripts simplified and entire ShUp is now with all dependencies in only one .jar file
--- Maven build adapted therefore
- Fixed: removed from log: java.lang.IllegalStateException: No active conversation context
- Fixed: ERROR [org.shanoir.uploader.action.SelectionActionListener] [146] 
	java.lang.NullPointerException
	at org.shanoir.uploader.action.DicomDataTransferObject.<init>(DicomDataTransferObject.java:96)
	Attention: clearSelection() on the tree triggers valueChanged on the listener, fixed in listener
- Fixed: 2019-05-23 10:31:27 ERROR [org.shanoir.anonymization.anonymization.AnonymizationServiceImpl] [174] performAnonymization : error while anonimizing file /Users/mkain/.su/workFolder/5ad6e34bbbe2e49_2019_05_23_10_27_47_642/upload-job.xml : 
org.dcm4che3.io.DicomStreamException: Not a DICOM Stream
	at org.dcm4che3.io.DicomInputStream.guessTransferSyntax(DicomInputStream.java:807)
	Problem uploadJob.xml and nominativeData
- Clean up: webstart completely removed as technology is deprecated now