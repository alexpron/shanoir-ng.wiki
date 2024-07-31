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

| Label | Description | Database | Source | Format | :pencil: | Note |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| `patient_id` | Subject unique id | `datasets.subject.id`| generated (sequence) | number | :x: | |
| `shanoir_name` | Subject name | `datasets.subject.name`| TODO | string | :x: | |
| `double_hash` | TODO | `datasets.subject.name`| TODO | string | :x: | |
| `birthname1..3` | TODO | `datasets.subject.name`| TODO | string | :x: | |
| `lastname1..3` | TODO | `datasets.subject.name`| TODO | string | :x: | |
| `firstname1..3` | TODO | `datasets.subject.name`| TODO | string | :x: | |
| `birthdate1` | Subject date of birth | `datasets.subject.name`| TODO | `YYYY-MM-DD` | :x: | always at first day of the month (01) |
| `sex` | Subject sex | `datasets.subject.sex`| TODO | `M` or `F` | :x: |  |
| `birthyear` | Subject birth year | year(`datasets.subject.birthdate`)| Extracted from birth date | `YYYY` | :x: | |
| `study_id` | Study unique id | `datasets.study.id`| generated (sequence) | number | :x: | |
| `study_name` | Study name | `datasets.study.name`| TODO | string | :heavy_check_mark: | |
| `sequence_id` | Dataset unique id | `datasets.dataset.id`| generated (sequence) | number | :x: | |
| `norm_sequence_name` | Dataset name | `datasets.dataset_metadata.name`| TODO | string | :heavy_check_mark: | |
| `sequence_name` | Dataset comment | `datasets.dataset_metadata.comment`| TODO | string | :heavy_check_mark: | |
| `center_id` | Acquisition center unique id | `datasets.center.id`| generated (sequence) | number | :x: | |
| `center` | Acquisition center name | `datasets.center.name`| TODO | string | :heavy_check_mark: | |
| `center_postcode` | Acquisition center postcode | `datasets.center.postal_code`| TODO | string | :heavy_check_mark: | |
| `center_city` | Acquisition center city name | `datasets.center.city`| TODO | string | :heavy_check_mark: | |
| `device_manufacturer` | Acquisition equipment name | `datasets.manufacturer.name`| TODO | string | :heavy_check_mark: | |
| `device_model` | Acquisition equipment model name | `datasets.manufacturer_model.name`| TODO | string | :heavy_check_mark: | |
| `device_field_strength` | Acquisition equipment field strength | `datasets.manufacturer_model.magnetic_field` | TODO | number (float) | :heavy_check_mark: | In Tesla (T) |
| `device_serial_number` | Acquisition equipment serial number | `datasets.acquisition_equipment.serial_number`| TODO | string | :heavy_check_mark: | |
| `examination_id` | Examination unique id | `datasets.examination.id`| generated (sequence) | number | :x: | |
| `examination_date` | Examination date | `datasets.examination.examination_date`| TODO | `YYYY-MM-DD` | :heavy_check_mark: | |
| `import_date` | Acquisition import date | `datasets.dataset_acquisition.import_date`| TODO | `YYYY-MM-DD` | :x: | |
| `creation_date` | Dataset/sequence creation date | `datasets.dataset.creation_date`| TODO | `YYYY-MM-DD` | :heavy_check_mark: | |
| `series_number` | Acquisition series number | `datasets.dataset_acquisition.sorting_index`| DICOM : (0020,0011) Series number | number | :x: | |
| `protocol_type` | Acquisition protocol name | `datasets.mr_protocol_metadata.name`| DICOM : (0018,1030) Protocol name | string | :x: | |
| `dicom_size_mo` | Dataset DICOM files size on Shanoir PACS | sum(`datasets.dataset_expression.size`) | calculated | number | :x: | In megabyte (MB) |
| `execution` | VIP execution results | `datasets.dataset_property.*`| VIP | JSON | :x: | |