In DBFusion, we introduce two convenient shorthand types to simplify working with maps and BSON primitive.D objects: `QMap` and `DMap`.

### QMap: String Keys and Interface{} Values

`QMap` is a shorthand for a map with string keys and interface{} (empty interface) values. It provides a flexible way to work with key-value pairs where the key is always a string, and the value can be of any type. For example:

```go
type QMap map[string]interface{}
```
With QMap, you can easily create and manipulate maps with heterogeneous values, which is particularly useful for dynamic data structures.

### DMap: Ordered Map for Queries
DMap is a shorthand for a BSON primitive.D object, primarily used for ordered maps across all queries in DBFusion. 

DMap ensures that the order of fields in your document is preserved, which can be important when constructing complex queries.

These types help streamline your database-related code by providing clear and concise ways to work with maps and objects, simplifying the process of constructing and managing data for your queries.