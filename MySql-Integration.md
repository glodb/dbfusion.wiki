### Establishing a Connection
To connect to a MySQL database, you need a valid URI and, if caching is required, a working cache connection. Here is how you can establish a connection:

```go
validDBName := "your_db"
validUri := "username:password@tcp(dbhost:port)/dbname"
cache := caches.RedisCache{}
err := cache.ConnectCache("host:port")
if err != nil {
  t.Errorf("Error in Redis connection: %v", err)
}
options :=
  dbfusion.Options{
    DbName: &validDBName,
    Uri:    &validUri,
    Cache:  &cache,
  }
con, err := dbfusion.GetInstance().GetMySqlConnection(options)
```

This code snippet will give you a valid connection to your MySQL database.

### Creating a Table

To create a table in MySQL with indexing, you can define the schema using struct tags. Here's an example schema definition:

```go

type UserCreateTable struct {
	Id        int    `dbfusion:"id,INT,AUTO_INCREMENT,PRIMARY KEY"`
	Email     string `dbfusion:"email,omitempty,VARCHAR(255),NOT NULL,UNIQUE"`
	Phone     string `dbfusion:"phone,VARCHAR(255),NOT NULL"`
	Password  string `dbfusion:"password,VARCHAR(50),NOT NULL"`
	FirstName string `dbfusion:"firstName,VARCHAR(50)"`
	LastName  string `dbfusion:"lastName,VARCHAR(50)"`
	CreatedAt int    `dbfusion:"createdAt,INT"`
	UpdatedAt int    `dbfusion:"updatedAt,INT"`
}
```
After defining the schema, you can create the table using the CreateTable function on the MySQL connection:

```go
CreateTable(dataStructure interface{}, bool IfExists)
```

Simply pass an object of UserCreateTable, and set ifExists to true if you want the query to run only if the table does not exist.

### Chaining Queries
DBFusion supports query chaining for constructing complex database queries. You can use the following functions in a chained manner:

#### Where

The Where function defines the conditions that must be met to retrieve data. It has the following signature:
```go
Where(interface{}) SQLConnection
```
#### Select
Select describes the variables to be selected by the query by default its *.
```go
Select(keys map[string]bool) SQLConnection
```
Select specifies the variables to be selected in the query (default is *). You can use it as follows:
```go
con.Select(map[string]bool{"firstname": true})
```
#### Table
Table sets the name of the table. If the passed variable is not a struct with a name, you can specify the table name using this function:

```go
Table(tableName string) SQLConnection
```
#### Group By
Use GroupBy to specify grouping by a field:

```go
GroupBy(fieldname string) SQLConnection
```
#### Having
Having works similarly to Where but is used for aggregation queries: 
```go
Having(conditions interface{}) SQLConnection
```
#### Sort
Sort is used to specify the sorting order:
```go
Sort(sortKey string, sortdesc ...bool) SQLConnection
```
Example
In order to sort descending on lastname we can use
```go
con.Sort("lastname", true)
```
#### Skip
Skip determines how many rows to skip:

```go
Skip(skip int64) SQLConnection
```
#### Limit 
Limit specifies how many rows to return:

```go
Limit(limit int64) SQLConnection
```
#### Join
Join is used for joining tables. It has the following structure:
```go
Join(join joins.Join) SQLConnection
type Join struct {
	Operator JoinType
	TableName string
	Condition string
}
```

JoinType includes
```go
const (
	INNER_JOIN = JoinType(1)
	LEFT_JOIN = JoinType(2)
	RIGHT_JOIN = JoinType(3)
	CROSS_JOIN = JoinType(4)
)
```
If we want to join user with address we need to use this
```go
con.Table("users").Join(Join{Operator:LEFT_JOIN, TableName:"address", Condition:"address.userId=user.id"})
```

### Inserting Data
To insert data into the database, use the InsertOne function:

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

#### Conditions
Conditions are supported by ftypes.DMap. You can use various conditions in your queries. Here are some examples:

```go
// Example 1: Select all records from the "users" table.
user := models.User{}
con.FindOne(&user)

// Example 2: Select records with a WHERE condition.
con.Where(ftypes.DMap{{Key: "firstname =", Value: "Aafaq"}}).FindOne(&user)

// Example 3: Select specific keys.
con.Where(ftypes.DMap{{Key: "firstname =", Value: "Aafaq"}}).Select(map[string]bool{"firstname": true}).FindOne(&user)

// Example 4: Select with DISTINCT.
con.Where(ftypes.DMap{{Key: "Distinct(firstname) =", Value: "Aafaq"}}).Select(map[string]bool{"firstname": true}).FindOne(&user)

// Example 5: Select with multiple conditions.
con.Where(ftypes.DMap{{"("}, {"firstname =", "Aafaq"}, {" AND lastname =", "Zahid"}, {")"}, {"OR email IN "}, []interface{}{"aafaqzahid9@gmail.com", "aafaq.zahid9@gmail.com"}}).
  Select(map[string]bool{"firstname": true}).
  Skip(20).
  Limit(10).
  Join(joins.Join{Operator: joins.INNER_JOIN, TableName: "users b", Condition: "users.firstname=b.firstname"}).
  FindOne(&user)

```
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