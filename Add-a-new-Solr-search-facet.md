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



# Frontend

# Docker volumes

