DBFusion provides seamless cache support for all database operations. One of the primary motivations behind building this package was to enable efficient caching over any database. In this library, we have achieved just that by implementing cache hooks.

### Cache Integration

To enable caching for a Go structure, you need to implement the `GetCacheIndexes()` function. Consider the following example using a `User` structure:

```go
type User struct {
	FirstName string `dbfusion:"firstname"`
	Email     string `dbfusion:"email"`
	Username  string `dbfusion:"username"`
	Password  string `dbfusion:"password"`
	CreatedAt int64  `dbfusion:"createdAt"`
	UpdatedAt int64  `dbfusion:"updatedAt"`
}

func (ne User) GetCacheIndexes() []string {
	return []string{"email", "email,password", "email,username"}
}
```

The GetCacheIndexes() function returns an array of cache indexes. You can specify multiple indexes separated by commas. The library will create cache indexes based on the provided index combinations. It's important to note that the library separates indexes for databases and tables, but it doesn't handle uniqueness in the indexes; this responsibility falls on the implementation.

These cache indexes are created during the insertion of data and updated when data is modified. They are also deleted when you provide a query in the structure object for deletion.

### Cache Usage in Find Operations
Another valuable use of cache is in the Find operation. If you have a query that needs to be executed frequently, you can instruct the library to store the results of the query. Subsequent executions of the same query will then retrieve the data from the cache, improving performance.

Cache support in DBFusion ensures that your database operations are not only efficient but also optimized for speed and responsiveness.