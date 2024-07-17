The below test cases apply for each new release of ShanoirUploader.

We start with profile OFSEP as most distributed usage.

# Test cases (template)
| No. | Name | Steps              | Result    | Comment                       | 
|---- | ------ | ----------------- | ----------- | ------------------------------- | 
| 1.  | Profile OFSEP, Import from PACS - single-exam download and import | see below |  ? | ? |
| 2.  | Profile OFSEP, Import from PACS - multi-exam download and import | see below |  ? | ? |
| 3.  | Profile OFSEP, Import from PACS - mass import Excel | see below |  ? | ? |
| 4.  | Profile OFSEP, Import from disk - single-exam copy and import | see below |  ? | ? |
| 5.  | Profile OFSEP, Import from disk - multi-exam copy and import | see below |  ? | ? |
| 6.  | Profile OFSEP, Import from disk - mass import Folder | see below |  ? | ? |
| 7.  | Profile Neurinfo, Import from PACS - single-exam download and import | see below |  ? | ? |
| 8.  | Profile Neurinfo, Import from PACS - multi-exam download and import | see below |  ? | ? |
| 9.  | Profile Neurinfo, Import from PACS - mass import Excel | see below |  ? | ? |
| 10.  | Profile Neurinfo, Import from disk - single-exam copy and import | see below |  ? | ? |
| 11.  | Profile Neurinfo, Import from disk - multi-exam copy and import | see below |  ? | ? |
| 12.  | Profile Neurinfo, Import from disk - mass import Folder | see below |  ? | ? |

# Test steps, by test case
## 1. Profile OFSEP, Import from PACS - single-exam download and import
- Select profile OFSEP
- Login to server
- Query PACS with patient name + study date
- Select entire exam for download
- Verify in import tab if downloaded and READY state
- Import into server: create new subject + new exam
- Verify data on server: can download all series?

# Test session, 17.07.2024
| No. | Name | Steps              | Result    | Comment                       | 
|---- | ------ | ----------------- | ----------- | ------------------------------- | 
| 1.  | Profile OFSEP, Import from PACS - single-exam download | see below |  OK | ? |
| 2.  | Profile OFSEP, Import from PACS - multi-exam download | see below |  ? | ? |
| 3.  | Profile OFSEP, Import from PACS - mass import Excel | see below |  ? | ? |
| 4.  | Profile OFSEP, Import from disk - single-exam copy | see below |  ? | ? |
| 5.  | Profile OFSEP, Import from disk - multi-exam copy | see below |  ? | ? |
| 6.  | Profile OFSEP, Import from disk - mass import Folder | see below |  ? | ? |

1. Details on test case 1.: existing subject found with hash, 0010009, create new exam with new comment
KO: Error in createSubject: with subject null (status code: 500, message: unexpected error)

