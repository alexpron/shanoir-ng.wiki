# Quality Cards Specification

## Functional

### Stating the Need

* Extension on study cards: to become study wide quality cards
* Study card conditions: based on dicom tags or database/entity fields + multi-values possible
* Two levels for quality control:
    1. Add limit rules and block/warn DURING IMPORT
    2. Post check the EXISTING DATA of a study to see if it respects the rules
* Frontend:
    * modification for multi-value condition (works as before with one value)
    * tag subject with VALID, WARNING or ERROR in case of quality control study card result

### Quality Tags

3 levels of quality are defined. Consequences of a determined quality level depend wether the quality card is applied pre or post import.

| Level            | Pre Import                      | Post Import                     |
| ---------------- | ------------------------------- | ------------------------------- |
| VALID            | -                               | green "valid" tag               |
| WARNING          | warning message to user         | orange "warning" tag            |
| ERROR            | import is blocked               | red "error" tag                 |

## Technical

### QualityCards vs StudyCards

|                  | Quality Card                    | Study Card                      |
| ---------------- | ------------------------------- | ------------------------------- |
| converter        | :heavy_multiplication_x:        | :heavy_check_mark:              |
| dataset acq      | :heavy_multiplication_x:        | :heavy_check_mark:              |
| equipment        | :heavy_multiplication_x:        | :heavy_check_mark:              |
| study            | :heavy_check_mark:              | :heavy_check_mark:              |
| conditions       | :heavy_check_mark:              | :heavy_check_mark:              |
| assignments      | :heavy_multiplication_x:        | :heavy_check_mark:              |
| quality tags     | :heavy_check_mark:              | :heavy_multiplication_x:        |

As we see Quality Cards and Study Cards have too much differences to share the same model. In the following topic we will define the new model. 

### Data Model

```
                                                   NiftiConverter      DatasetAcquisition
                                                               (1)      (*)
                                                                |        |
                                                                |        |
                                                               (*)      (1)
     QualityCard (*) ----------- (1) Study (1) ------------ (*) StudyCard (*) ------------ (1) AcquisitionEquipment
         (1)                                                       (1)  
          |                                                         |
          |                                                         |
         (*)                                                       (*) 
----------------------                                   -----------------------             -----------------------
|  QualityCardRule   |                                   |    StudyCardRule    | (1) --- (*) | StudyCardAssignment |
----------------------                                   -----------------------             -----------------------
|- id                |                                   |- id                 |             |- id                 |
|- tag               |                                   |- assignments        |             |- field:ShanoirField |
|- conditions        |                                   |- conditions         |             |- value              |   
----------------------                                   -----------------------             -----------------------
         (1)                                                       (1)       
          |                ----------------------                   | 
          |                | StudyCardCondition |                   |
          |                ----------------------                   |
          |                |- id                |                   |
          ------------ (*) |- type              | (*) ---------------
                           |- dicomTag          |
                           |- shanoirField:     |
                           |    ShanoirField    |
                           |- values            |
                           |- operation         |
                           ---------------------- 
```

* a StudyCard has several StudyCardRule and a QualityCard has several QualityCardRule
* a StudyCardRule has assignments whereas a QualityCardRule has a quality tag
* both rule types have the same kind of conditions : StudyCardCondition
* StudyCardCondition has new features
    * several values possible (at least one value has to match)
    * a condition can be either of 'dicom' of 'shanoir' type
        * 'dicom' is a condition on a dicom field
        * 'shanoir' is a condition on a metadata field from the Shanoir data model
* StudyCardCondition::shanoirField and StudyCardAssignment::field share the same type (a Java enum)