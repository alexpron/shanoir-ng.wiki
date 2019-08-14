# Template:
| No.| Mode Pseudonymus | Common Name | NG    | ZIP | File/Patient | Series? | New Patient | New Exam | RESULT     |
|----|------------------|-------------|-------|-----|--------------|---------|-------------|----------|------------|
| 1. | false            | manual      | false | Y   | sample1.zip  |         | Y           | Y        |            |


# Tests, 2019-08-14
| No.| Mode Pseudonymus | Common Name | NG    | ZIP | File/Patient | Series? | New Patient | New Exam | RESULT     |
|----|------------------|-------------|-------|-----|--------------|---------|-------------|----------|------------|
| 1. | false            | manual      | false | Y   | sample1.zip  | 1,mprage| Y, T01      | Y        | Success    |

## Notes to test No.1:
1. Error: config error, prearchive folder not correctly configured on server, restart and retest: now upload finished
2. Error: existing exams are not found and displayed: refactor error, examinationList not returned, corrected

