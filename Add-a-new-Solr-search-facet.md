> Faceting is the arrangement of search results into categories based on indexed terms.
>
> Searchers are presented with the indexed terms, along with numerical counts of how many matching documents were found for each term. Faceting makes it easy for users to explore search results, narrowing in on exactly the results they are looking for.

# Solr `schema.xml` configuration file

Add a new `<field>` element into `docker-compose/solr/core/schema.xml` (starting from line 441)
```xml
<field name="processed" type="boolean" indexed="true" stored="true" required="true" />
```
:book: Check [Solr documentation](https://solr.apache.org/guide/solr/latest/indexing-guide/fields.html) for properties description

# Datasets micro-service
## Models
### ShanoirMetadata.java
Add the new property into the `ShanoirMetadata` class
- new property
- accessors
- constructor parameter
- new `@ColumnResult` annotation

### ShanoirSolrDocument.java
Add the new property into the `ShanoirSolrDocument` class
- new `@Field` property
- accessors
- constructor parameter

## Repository
### ShanoirMetadataRepositoryImpl.java
Add the new property into the SQL `SELECT` clause of the String constants of the `ShanoirMetadataRepositoryImpl` class
- MR_QUERY
- PET_QUERY
- CT_QUERY
- GENERIC_QUERY
- EEG_QUERY
- BIDS_QUERY
- PROCESSED_QUERY
- MEASUREMENT_QUERY
- XA_QUERY

# Frontend

# Docker volumes

