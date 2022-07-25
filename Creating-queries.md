To create queries we will use the query builder. This is a simple form of executing simple queries.

# Configuration

We will set a default configuration for our query builder. That will make it much easier for us and will avoid of code repetitions:
```java
QueryBuilderConfig.setDefault(QueryBuilderConfig.builder()
        // Make sure to add an exception handler. Otherwise error will be silent.
        .withExceptionHandler(err -> {
            logger.error("An error occured during a database request", err);
        })
        .withExecutor(Executors.newCachedThreadPool())
        .build());
```

# Creating a query class

To create a query class we will extend the `QueryFactoryHolder`.

Now we can create functions which use the query builder.

```java
public class MyQueries extends QueryFactoryHolder {

    public MyQueries(DataSource dataSource {
        super(dataSource);
    }

    public CompletableFuture<Result> getSomething(int id) {
        builder(Result.class)
            .query("SELECT result FROM results WHERE id = ?")
            .paramsBuilder(stmt -> stmt.setInt(id))
            .readRows(rs -> new Result(rs.getString("result")))
            .first()
```
