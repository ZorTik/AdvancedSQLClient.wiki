Our client also supports performing queries using connection pool objects.
To create new connection pool, you need to have [SQLConnectionBuilder](https://github.com/ZorTik/AdvancedSQLClient/wiki/Quick-Start) first.
```java
SQLConnectionBuilder template = ...;
```
Then, you are able to create a brand new connection pool.
> Note: You should create only one pool.
```java
SQLConnectionBuilder template = ...;

SQLConnectionPool.Options options = new SQLConnectionPool.Options();
options.setMaxConnections(10); // Connections limit in the pool.
options.setBorrowObjectTimeout(5000L); // Timeout for borrowing objects from the pool.
options.setBlockWhenExhausted(true); // Block or throw exception if the pool is exhausted.

SQLConnectionPool pool = new SQLConnectionPool(template, options);
```
So, when we have our connection pool, we can get first connection from the pool and execute first query.
```java
SQLConnectionBuilder template = ...;

SQLConnectionPool.Options options = new SQLConnectionPool.Options();
options.setMaxConnections(10); // Connections limit in the pool.
options.setBorrowObjectTimeout(5000L); // Timeout for borrowing objects from the pool.
options.setBlockWhenExhausted(true); // Block or throw exception if the pool is exhausted.

SQLConnectionPool pool = new SQLConnectionPool(template, options);

try (SQLDatabaseConnection resource = pool.getResource()) {
    QueryRowsResult<Row> all = resource.select().from(table).obtainAll();
    // TODO: Do something with the data
} catch(SQLException e) {
    throw new RuntimeException(e);
}
```
> Don't forget to put the resource in try-with-resources statement or execute close(), to return the resource to the connection pool.