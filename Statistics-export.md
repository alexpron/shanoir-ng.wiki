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

| Label | Description | Database field | Source | Format | Updatable | Note |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| `patient_id` | Unique identifier of the subject in Shanoir | `subjects.subject.id`| generated (sequence) | number | :x: | |
| `shanoir_name` | Name of the subject in Shanoir | `subjects.subject.name`| TODO | string | :x: | |
| `double_hash` | Name of the subject in Shanoir | `subjects.subject.name`| TODO | string | :x: | |
| `birthname1..3` | Name of the subject in Shanoir | `subjects.subject.name`| TODO | string | :x: | |
| `lastname1..3` | Name of the subject in Shanoir | `subjects.subject.name`| TODO | string | :x: | |
| `firstname1..3` | Name of the subject in Shanoir | `subjects.subject.name`| TODO | string | :x: | |
| `birthdate1` | Date of birth of the subject in Shanoir | `subjects.subject.name`| TODO | `YYYY-MM-DD` | :x: | always at first day of the month (01) |
| `sex` | Sex of the subject in Shanoir | `subjects.subject.name`| TODO | `M` or `F` | :x: |  |
| `birthyear` | Birth year of the subject in Shanoir | `subjects.subject.name`| Extracted from `birthdate1` | `YYYY` | :x: | |
| `study_id` | Unique identifier of the study in Shanoir | `studies.study.id`| generated (sequence) | number | :x: | |
| `study_name` | Name of the study in Shanoir | `studies.study.name`| generated | string | :heavy_check_mark: | |
| `sequence_id` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated (sequence) | number | :x: | |
| `norm_sequence_name` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated | string | :heavy_check_mark: | |
| `sequence_name` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated | string | :heavy_check_mark: | |
| `center_id` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated (sequence) | number | :x: | |
| `center` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated | string | :heavy_check_mark: | |
| `center_postcode` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated | number sequence | |
| `center_city` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated | number sequence | |
| `device_manufacturer` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated | number sequence | |
| `device_model` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated | number sequence | |
| `device_field_strength` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated | number sequence | |
| `device_serial_number` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated | number sequence | |
| `examination_id` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated (sequence) | number | :x: | |
| `examination_date` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated | number sequence | |
| `import_date` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated (sequence) | number  | |
| `creation_date` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated (sequence) | number sequence | |
| `series_number` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated (sequence) | number | |
| `protocol_type` | Unique identifier of the dataset in Shanoir | `datasets.dataset.id`| generated | number sequence | |
| `dicom_size_mo` | Size of DICOM files on Shanoir PACS | `datasets.dataset.id`| calculated | number | :x: | In megabyte (MB) |
| `execution` | VIP execution results | `datasets.dataset.id`| VIP | JSON | |

## `examination_date`
`YYYY-MM-DD`

## `import_date`
`YYYY-MM-DD`

## `creation_date`
`YYYY-MM-DD`

## `series_number`

## `protocol_type`
Corresponding Dicom information : (0018,1030) Protocol name

## `dicom_size_mo`
In Megabyte (MB)

## `execution`
JSON