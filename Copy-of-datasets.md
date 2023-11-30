# Description
The copy of datasets is a new feature that allow a user to duplicate dataset from a study to another. This can be used to share a subpart of a study to anyone instead of giving full access to all the data to someone.
Datasets are not duplicated in PACS.

In order to keep the study's tree similar, the copy of datasets will also keep the examination, dataset acquisitions, centers and subjects linked to the selected datasets.

# Prerequisites
In order to copy datasets from a study to another, there are a few rules: 

* You must be part of both studies (source and target) to copy datasets
* You must have admin rights on both studies
* You can't copy datasets that are copied from another study
* You can't copy a dataset to the study the dataset comes from
* You can't copy a dataset to a study that already contains the dataset
* You can't copy a processed dataset

The copy is creating new examinations, dataset acquisitions and datasets. If you want to delete a dataset, you must make sure no copy exist or a warning will be displayed. The same goes for examinations and dataset acquisitions.

If you select a processed dataset, it won't be copied but it won't throw an error either.

# Usage
Create a new study, let's call it 'DestinationStudy'.
Go to solr, filter and select the datasets that you want to copy, then click on the "copy to study" button

![image](https://github.com/fli-iam/shanoir-ng/assets/117283961/04a66283-847a-4567-9992-c82605816af9)


A dialog opens and asks you to select the study you want to copy those datasets in. Let's select 'DestinationStudy'.

![image](https://github.com/fli-iam/shanoir-ng/assets/117283961/94730f68-5f56-4a68-b8bd-4e266ee75f5b)

Click "Copy" to start the copy. A new task will appear in the "Job" page, and once the progress hits 100%, the copy is done.
You can compare both studies and see how similare they are

![image](https://github.com/fli-iam/shanoir-ng/assets/117283961/5c3a277e-2ede-4aed-a703-aa2a8a4d2ade)

