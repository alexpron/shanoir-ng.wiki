# Scheduled tasks

## MS Users
* everyday: deletes events older than 1 year from the database (USERS.EVENTS)
* @Scheduled(fixedDelay = 30000) private void keepConnectionAlive() with
AsyncTaskApiController

## MS Studies
* nothing scheduled

## MS Import
* nothing scheduled

## MS Datasets
* at "0 0 6 * * *" (every day at 6:00) the search indexation runs (Solr: feed all datasets into Lucene search index)
* at "0 0 6 * * *" (every day at 6:00) the DICOMWeb examinationIdToStudyInstanceUID cache is cleared

## MS Preclinical
* nothing scheduled