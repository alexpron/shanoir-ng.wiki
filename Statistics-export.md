# Download statistics export

The "Download statistics" feature allow you to download a TSV (Tab Separated Value) statistics file.

Excluding the first header row, **each row corresponds to one Shanoir dataset / sequence**.

You need to be an **administrator** to access this feature.

> ![image](https://github.com/user-attachments/assets/54153c50-66af-49cf-85a8-e05a2621cdab)

Before launching download, regular expressions can be defined to **filter results**
- study name(s) to includes
- study name(s) to excludes
- subject name(s) to include
- subject name(s) to exclude


> ![image](https://github.com/user-attachments/assets/03986f52-f165-47cd-b08c-a6308ef09150)

# Fields description

## `patient_id`
Unique identifier of the subject in Shanoir

`subjects.subject.id` in Shanoir database

## `shanoir_name`
Name of the subject in Shanoir
`subjects.subject.name`


## `double_hash`

## `birthname1..3`
## `lastname1..3`
## `firstname1..3`
## `birthdate1`
## `sex`
## `birthyear`
## `study_id`
Unique identifier of the study in Shanoir

`studies.study.id` in database
## `study_name`
Name of the study in Shanoir

`studies.study.name` in database

## `sequence_id`
Unique identifier of the dataset in Shanoir

`datasets.dataset.id` in Shanoir database

## `norm_sequence_name`