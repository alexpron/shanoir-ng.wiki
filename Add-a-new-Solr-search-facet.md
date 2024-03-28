> Faceting is the arrangement of search results into categories based on indexed terms.
>
> Searchers are presented with the indexed terms, along with numerical counts of how many matching documents were found for each term. Faceting makes it easy for users to explore search results, narrowing in on exactly the results they are looking for.

In this example, we add a new boolean `processed` field, that will allow users to filter processed / non-processed dataset (see PR [#2146](https://github.com/fli-iam/shanoir-ng/pull/2146))

# Solr configuration file

Add a new `<field>` element into `docker-compose/solr/core/schema.xml` (starting from line 441)
```xml
...
<field name="processed" type="boolean" indexed="true" stored="true" required="true" />
...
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

```java
@Entity
@SqlResultSetMapping(name = "SolrResult", classes = {@ConstructorResult(targetClass = ShanoirMetadata.class,
		columns = {...,
			@ColumnResult(name="processed", type = Boolean.class)
		})
})

...

	private boolean processed;

	...

	public ShanoirMetadata (..., boolean processed) {
		...
		this.processed = processed;
	}

	...

	public boolean isProcessed() {
		return processed;
	}

	public void setProcessed(boolean processed) {
		this.processed = processed;
	}
...
}
```

### ShanoirSolrDocument.java
Add the new property into the `ShanoirSolrDocument` class
- new `@Field` property
- accessors
- constructor parameter
```java
...
@Field
private boolean processed;

...

public ShanoirSolrDocument (..., boolean processed) {
	...
	this.processed = processed;
}

...

public boolean isProcessed() {
	return processed;
}

public void setProcessed(boolean processed) {
	this.processed = processed;
}
...
```

### ShanoirSolrQuery.java

Add the new `Collection` property into the ShanoirSolrQuery class

 * new property
 * accessors

``` java
...
private Collection<Boolean> processed;
...
public Collection<Boolean> getProcessed() {
	return processed;
}

public void setProcessed(Collection<Boolean> processed) {
	this.processed = processed;
}
```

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

``` java
...
public static final String MR_QUERY = "SELECT d.id as datasetId, " +
	...
	"0 as processed"
	+ " FROM dataset d"
	+ " LEFT JOIN dataset_acquisition da on da.id = d.dataset_acquisition_id"
	...
	+ " WHERE d.updated_metadata_id = dm.id AND md.id = d.id";
...
```

## Service
### SolrServiceImpl.java
Add the new property as parameter of the `ShanoirSolrDocument` class constructor in the `getShanoirSolrDocument()` method of the `SolrServiceImpl` class
``` java
...
private ShanoirSolrDocument getShanoirSolrDocument(ShanoirMetadata shanoirMetadata) {
		return new ShanoirSolrDocument(..., shanoirMetadata.isProcessed());
	}
...
```
:construction: TODO add fields to `prepareTextFields()`

### SolrJWrapperImpl.java

:construction: TODO

# Frontend

:construction: TODO

# Docker volumes

:warning: **This operation will most certainly reset your Shanoir local environment**

For the change to be taken into account on your local environment, Solr docker volume need to be recreated.

Either by executing
``` shell
./bootstrap.sh --clean
```

Or 
``` shell
docker-compose down --volumes
docker volume rm shanoir-ng_solr-data
```