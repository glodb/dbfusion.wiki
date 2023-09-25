To establish a connection with MongoDB using DBFusion, you can use the following code snippet as a reference:

```go
validDBName := "testDBFusion"
validUri := "mongodb://localhost:27017"
cache := caches.RedisCache{}
err := cache.ConnectCache("localhost:6379")
if err != nil {
  t.Errorf("Error in redis connection, occurred %v", err)
}
options := dbfusion.Options{
  DbName: &validDBName,
  Uri:    &validUri,
  Cache:  &cache,
}
con, err := dbfusion.GetInstance().GetMongoConnection(options)
```
This code establishes a connection to MongoDB with the specified database name and connection URI. It also demonstrates the integration of a Redis cache for improved performance.

These functions allow you to construct complex queries and aggregations in a flexible and expressive manner, making MongoDB integration seamless and powerful within your Go applications.

### MongoDB Conditions in DBFusion

```go
user := models.User{}

// Example 1: Select all records from the "users" collection.
con.FindOne(&user)

// Example 2: Select records with a WHERE condition.
con.Where(ftypes.DMap{{Key: "firstname", Value: "Aafaq"}}).FindOne(&user)

// Example 3: Select specific keys.
con.Where(ftypes.DMap{{Key: "firstname", Value: ftypes.QMap{"$ne":"Aafaq"}}}).
  Select(map[string]bool{"firstname": true}).
  FindOne(&user)

// Example 4: Select with multiple conditions. in this case show firstname but not lastname
con.Where(ftypes.DMap{{"("}, {"firstname =", "Aafaq"}, {" AND lastname =", "Zahid"}, {")"}, {"OR email IN "}, []interface{}{"aafaqzahid9@gmail.com", "aafaq.zahid9@gmail.com"}}).
  Select(map[string]bool{"firstname": true, "lastname":false}).
  Skip(20).
  Limit(10).
  FindOne(&user)
```
These MongoDB conditions provide fine-grained control over your queries, making it easy to retrieve the specific data you need from your MongoDB collections.

### Inserting Data

To insert data into the database, use the `InsertOne` function:

```go
InsertOne(interface{}) error
```
The object you pass should have DBFusion struct tags. InsertOne supports all the data types defined and supported by the library. It also creates cache keys defined by cache hooks.

### Retrieving Data with Find
The Find function is essential for retrieving data. It supports caching and options to force fetching data from the database or cache. Here's how it works:
```go
FindOne(interface{}, ...queryoptions.FindOptions) error
ForceDB bool
CacheResult bool
```
You can specify options in FindOptions to skip checking the cache, force results from the database, or cache the results for future queries.

### Update
To update data and find one record, use the UpdateAndFindOne function:

```go
UpdateAndFindOne(interface{}, interface{}, bool) error
```
This function synchronizes the cache after the update.
### Delete
To delete one record from the database, use the DeleteOne function. If you provide a parameter, it checks if caching is implemented and deletes
```go
DeleteOne(...interface{}) error
```
### Pagination

DBFusion supports pagination for retrieving large datasets. By default, the page size is set to 10, but you can customize it using the `SetPageSize` function. Pagination works similarly to the `Find` function but returns results as an array of objects. Here's how you can use it:

```go
users := make([]models.User{}, 0)
pageNumber := 2
con.Table("users").Where(ftypes.DMap{{Key: "firstname =", Value: "Aafaq"}}).SetPageSize(15).Paginate(&users, 2)
```

In this example, we retrieve a page of records with a page size of 15 and page number 2. The results are stored in the users array.

The SetPageSize function allows you to control the number of records per page, making it easy to manage and display large datasets.

This pagination feature is useful when dealing with extensive data and ensures efficient retrieval and display of records.

Limitation for this pagination is that it always need to provide Table function.

Pagination Returns

```go
type PaginationResults struct {
	TotalDocuments int64 // Total number of documents in the query result.
	TotalPages     int64 // Total number of pages based on the pagination criteria.
	CurrentPage    int64 // The current page number being viewed.
	Limit          int64 // The limit of documents displayed per page.
}
```
While other data is in the provided address of the object.
### MongoDB Aggregation in DBFusion

One of the primary functionalities of MongoDB is data retrieval through aggregation pipelines. DBFusion offers extensive support for MongoDB functionality, allowing you to build powerful and flexible queries using an aggregation pipeline. Below are some of the supported MongoDB aggregation functions and their explanations:

- **Match**: Specifies a `$match` stage in the aggregation pipeline for filtering documents based on criteria.
- **Bucket**: Specifies a `$bucket` stage to categorize documents into buckets based on criteria.
- **BucketsAuto**: Specifies a `$bucketAuto` stage to automatically create buckets for documents based on criteria.
- **AddFields**: Specifies a `$addFields` stage to add new fields to documents in the pipeline.
- **GeoNear**: Specifies a `$geoNear` stage for geospatial queries, finding documents near a specified point.
- **Group**: Specifies a `$group` stage to group documents by specified criteria.
- **LimitAggregate**: Specifies a `$limit` stage in the aggregation pipeline to limit the number of documents returned.
- **SkipAggregate**: Specifies a `$skip` stage to skip a specified number of documents in the result set.
- **SortAggregate**: Specifies a `$sort` stage to sort documents in the aggregation pipeline.
- **SortByCount**: Specifies a `$sortByCount` stage in the aggregation pipeline.
- **Project**: Specifies a `$project` stage to specify the projected fields.
- **Unset**: Specifies a `$unset` stage to remove fields from documents.
- **ReplaceWith**: Specifies a `$replaceWith` stage to replace documents with a new one.
- **Merge**: Specifies a `$merge` stage to merge documents.
- **Out**: Specifies a `$out` stage to specify the output location.
- **Facet**: Specifies a `$facet` stage to use aggregation pipelines for multiple categories.
- **CollStats**: Specifies a `$collStats` stage to collect statistics about a collection.
- **IndexStats**: Specifies a `$indexStats` stage to collect statistics about indexes.
- **PlanCacheStats**: Specifies a `$planCacheStats` stage to collect statistics about the query plan cache.
- **Redact**: Specifies a `$redact` stage to control access to data.
- **ReplaceRoot**: Specifies a `$replaceRoot` stage to replace the root document.
- **ReplaceCount**: Specifies a `$replaceCount` stage to replace the count of matching documents.
- **Sample**: Specifies a `$sample` stage to return a random sample of documents.
- **Set**: Specifies a `$set` stage to set values in documents.
- **Unwind**: Specifies a `$unwind` stage to unwind arrays.
- **Lookup**: Specifies a `$lookup` stage to perform a left outer join on documents.
- **GraphLookup**: Specifies a `$graphLookup` stage to perform recursive graph lookup.


### Chaining Aggregation Functions

You can chain these aggregation functions in any order to create powerful aggregation pipelines. Here's an example of how to use these functions in combination:

```go
user := models.User{}
con.Match(ftypes.DMap{{"firstname": "Aafaq"}}).Limit(2).Aggregate(&user)
```
In this example, we use the Match function to filter documents where the "firstname" field is "Aafaq," then we limit the result to 2 documents. Finally, we perform the aggregation and populate the user object with the results.

These aggregation functions provide the flexibility and expressiveness needed to construct complex queries and aggregations in MongoDB, seamlessly integrated with DBFusion.

### Mongodb Aggregate Pagination
Aggregate Pagination works similarly to the Aggregate function, with the added capability of returning paginated results. This feature is particularly useful when dealing with large datasets and allows you to efficiently retrieve and display data.

#### Using Aggregate Pagination

You can use Aggregate Pagination by chaining the aggregation functions as needed and specifying the page number to retrieve the records for that page. Here's an example:

```go
user := models.User{}
con.Match(ftypes.DMap{{"firstname": "Aafaq"}}).Limit(2).Aggregate(&user)
```
In this example, we use the Match function to filter documents where the "firstname" field is "Aafaq" and limit the result to 2 documents.

Aggregate Pagination Results
When using Aggregate Pagination, you can expect to receive the following information:

```go
type PaginationResults struct {
	TotalDocuments int64 // Total number of documents in the query result.
	TotalPages     int64 // Total number of pages based on the pagination criteria.
	CurrentPage    int64 // The current page number being viewed.
	Limit          int64 // The limit of documents displayed per page.
}
```
The other data, such as the query results, will be populated in the provided address of the object.

Aggregate Pagination is a powerful feature that helps you manage and display large datasets effectively, providing control over the number of records per page and improving the user experience.

### Mongodb create indexes

DBFusion for MongoDB supports various types of indexes that can be defined and managed using hooks and the CreateIndexes function. These indexes help optimize query performance and enforce constraints on your data. This documentation provides an overview of supported index interfaces and how to use them.

Supported Index Interfaces
DBFusion supports the following index interfaces that you can implement in your user-defined models to specify which indexes to create:

#### NormalIndexes
Implement the NormalIndexes interface to specify normal indexes that optimize queries on specified fields.

Example Usage:

```go

func (model *MyModel) GetNormalIndexes() []string {
    return []string{"fieldName1:1", "fieldName2:-1"}
}
```
#### UniqueIndexes
Implement the UniqueIndexes interface to specify unique indexes that enforce uniqueness constraints on specified fields.

Example Usage:

```go

func (model *MyModel) GetUniqueIndexes() []string {
    return []string{"uniqueField1:1", "uniqueField2:-1"}
}
```
#### TextIndexes
Implement the TextIndexes interface to specify a text index for full-text search on the specified field.

Example Usage:

```go

func (model *MyModel) GetTextIndex() string {
    return "textField"
}
```
#### TwoDimensionalIndexes
Implement the TwoDimensionalIndexes interface to specify two-dimensional indexes for geospatial data.

Example Usage:

```go

func (model *MyModel) Get2DIndexes() []string {
    return []string{"location"}
}
```
#### TwoDimensionalSpatialIndexes
Implement the TwoDimensionalSpatialIndexes interface to specify two-dimensional spatial indexes for geospatial data with spatial coordinates.

Example Usage:

```go

func (model *MyModel) Get2DSpatialIndexes() []string {
    return []string{"location"}
}
```
#### HashedIndexes
Implement the HashedIndexes interface to specify hashed indexes for efficiently querying hashed values.

Example Usage:

```go

func (model *MyModel) GetHashedIndexes() []string {
    return []string{"hashedField1:1", "hashedField2:-1"}
}
```
#### SparseIndexes
Implement the SparseIndexes interface to specify sparse indexes that only index documents containing the indexed field.

Example Usage:

```go

func (model *MyModel) GetSparseIndexes() []string {
    return []string{"sparseField1:1", "sparseField2:-1"}
}
```
#### Creating Indexes
After implementing the necessary index interfaces in your models, you can call the CreateIndexes function on your DBFusion connection (con). This function is intelligent enough to create indexes only if they haven't been created before.

Example Usage:

```go

err := con.CreateIndexes()
if err != nil {
    // Handle the error
}
```