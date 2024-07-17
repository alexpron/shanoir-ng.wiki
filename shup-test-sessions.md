# Test session, 17.07.2024
| No. | Name | Steps              | Result    | Comment                       | 
|---- | ------ | ----------------- | ----------- | ------------------------------- | 
| 1.  | Profile OFSEP, Import from PACS - single-exam download | see below |  OK | ? |
| 2.  | Profile OFSEP, Import from PACS - multi-exam download | see below |  ? | ? |
| 3.  | Profile OFSEP, Import from PACS - mass import Excel | see below |  ? | ? |
| 4.  | Profile OFSEP, Import from disk - single-exam copy | see below |  ? | ? |
| 5.  | Profile OFSEP, Import from disk - multi-exam copy | see below |  ? | ? |
| 6.  | Profile OFSEP, Import from disk - mass import Folder | see below |  ? | ? |

1. Details on test case 1.: create new subject, create new exam with new comment

Download works from PACS for one exam

KO: Error in create new subject: with subject null (status code: 500, message: unexpected error)

OK: with existing subject found