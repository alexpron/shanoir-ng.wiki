# Description
The idea of this feature is to be able to quickly create and add dataset to a new study. This allow to share a smaller part of a study to anyone, instead of giving access to all the data to someone.
The datasets are not duplicated.

# Usage
I have a study (origin study) with 10 datasets, 5 of those are meant to be shared with another co-worker.
I create a new study with a name, pseudonymisation profile and center (mandatory fields). In solr page, I search for the datasets I want to share, select them and click "link datasets to study" and select the newly created study (called "derived study").
This new study now references those datasets without duplicating them.

I can now invite my co-worker in the study.


At any time, I can go back to solr, filter by studies and select the datasets from the derived study. Clicking the button "Unlink from study" removes the datasets from the study, which is now empty and can be deleted.
Linking dataset to another study requires to have the "can admin" rights on both studies.
Removing dataset from a derived study only requires to have the "can admin" right on the derived study (same rights to delete datasets).

# Functional specifications
In solr we add two buttons to link and unlink datasets to another study.

In this new study, datasets originating from another study are displayed in another color ("Tree" tab). Those datasets can't be remove from the origin study if they are still link to a derived study.


# Technical specifications
A derived study is just the same as a normal study.

By linking datasets from another study, we also have to link subject, examination and dataset-acquisition. A table in database already exist for subject-study relation (== related-subjects) but we have to create the new tables 'related-examination', 'related-dataset-acquisition' and 'related-datasets'. Those table contains a (derived) study id and item (dataset, examination, dataset-acquisition) id.

With those tables, we have all the data needed to reconstruct the tree

Members of the derived study need to see the datasets in solr page. We have to adapt the solr request to also display datasets from derived studies.
