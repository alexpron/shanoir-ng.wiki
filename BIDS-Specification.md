# BIDS integration into Shanoir

BIDS official spec: https://bids-specification.readthedocs.io/en/latest/02-common-principles.html

## Import

Shanoir exposes an API to allow import of a BIDS dataset, which can be used from the interface or directly. Different types of import will be proposed:
[NI] = Not Implement (yet)
[DICOM/NIFTI]
1) [NI] Direct import from NIFTI files in /rawData && NO sourceData (DICOM)
2) [NI] Direct import from NIFTI files in /rawData && Keep rawData (DICOM) (Not very likely to happen)
3) Direct import from DICOM files in /sourceData => Ignore rawData (NIFTI)
4) [NI] Direct import from DICOM files in /sourceData => Keep rawData (NIFTI) (Shanoir does not convert)

[EEG / SCAN / Other]
[NI] Other data types can be imported too.

[NI] Other files (not data) from the BIDS specification has to be copied to the destination BIDS folder to keep the logic/information.

#### Using interface

Order

1) Upload the archive
2) Check archive validity (voir https://github.com/bids-standard/bids-validator)
3) Check subject, create missing one from particpants.tsv
4) Read the data and prepare import
5) Display the BIDS hierarchy and let the user choose Study, StudyCard, Examination, [...]
 -> Either using the interface [NI]
 -> Using a specific import.json file
6) Import data subject by subject

**shanoir-import.json **
{
studyId: XX,
examinationId: XX,
studyCardId: XX
}
examinationId can be set to 0 to be created dynamically

**participants.tsv** file allows to list subjects and to create one if not existing in the DB.
- participant_id (name - mandatory)
- subject_identifier
- sex (M/F)
- birthdate (yyyy/mm/dd)
- manual_hemispheric_dominance (LEFT/RIGHT/null)
- language_hemispheric_dominance (LEFT/RIGHT/null)
- imaged_object_category (PHANTOM/LIVING_HUMAN_BEING/HUMAN_CADAVER/ANATOMICAL_PIECE/LIVING_ANIMAL/ANIMAL_CADAVER - mandatory)

#### Using the API directly

When loading directly data from the API, a user has to set participants.tsv an shanoir-import.json files.

### Import from RawData

Create a BIDSDataset, with little information:

 -> Nifti files reference

 -> Potentially informations coming from json

Keep data structure with Examination / DatasetAcquisition

 -> Create a specific type of examination that'll not have any pertinent information (and may not be displayed directly in Examinations menu)

Concerning subjects for BIDS import in general:

- For BIDS import, subject are in general already anomyzed.
- Subjects must be specific to a given study, based on name.
- Based on participants.tsv => name

 -> if the subject already exists in the study, we use it

 -> Otherwise, we create dynamically a new subject

## Storage

A BIDS structure is stored on the disk: datasets-data/bids-data.
No DICOM in this structure.

**BidsService** (datasets)
This class allows to create, destroy, update a BIDS folder, managing studies, subjects, exams.

For MR dataset, there is a challenge to know what "kind" of data it is to know in which folder it has to go: 
- Functionnal
- Anatomical
- Diffusion
- Fmap

In BIDS, data is distributed between those 3 folders types (func/anat/dwi/fmap).
This informations has to be stored during the import, because there is no strict rules allowing us to know which type of data we are using (this is usually specific to constructor and data).
We can link this to study card rules allowing to set informations fields on the dataset according to the DICOM.

According to bidsCoin & Elise Bannier

ANAT
SeriesDescription contains:
- T1w
- T2w
- T1rho
- T1map
- T2map
- T2star
- FLAIR
- FLASH
- PD
- PDmap
- PDT2
- inplaneT1
- inplaneT2
- angio
- defacemask
- MPRAGE
- ASL
- T2 ISO CORO

FUNC
SeriesDescription contains:
- bold
- cbv
- phase
- events
- physio
- stim
- sbref

DWI
SeriesDescription contains:
- DIFF

FMAP
SeriesDescription contains:
- magnitude1
- magnitude2
- phasediff
- phase1
- phase2
- fieldmap
- epi

## Vizualisation

1) Use of CompositObject pattern.

**BidsElement** => **BidsFile**

2) Use of BidsDeserializer, creating a BidsElement tree from a BIDS folder.

3) Display on the front this tree view alowing to download at every level.

## Export

The export can be done from the detail of a study. It is possible to dowload an element at every branch of the tree (file or element).
