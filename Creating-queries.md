To create queries we will use the query builder. This is a simple form of executing simple queries.

# Why use the query builder?
Before I make a long talk about how much nicer the syntax and code is let me simple show you a comparison.

Without the query builder your code would ideally look like this:
```java
class MyQueries {
    
    DataSource dataSource;
    
    MyQueries(DataSource dataSource){
        this.dataSource = dataSource;
    }

    public CompletableFuture<Optional<Result>> getResultOld(int id) {
        return CompletableFuture.supplyAsync(() -> {
            try (Connection conn = source().getConnection(); PreparedStatement stmt = conn.prepareStatement("SELECT result FROM results WHERE id = ?")) {
                stmt.setInt(id);
                ResultSet rs = stmt.executeQuery();
                if (rs.next()) {
                    return Optional.of(new Result(rs.getString("result"));
                }
            } catch (SQLException e) {
                logger.error("Something went wrong", e);
            }
            return Optional.empty();
        });
    }
}
```

But using the query builder your code becomes this:
```java
class MyQueries extends QueryFactoryHolder {
    MyQueries(DataSource dataSource){
        this.dataSource = dataSource;
    }

    public CompletableFuture<Optional<Result>> getResultNew(int id) {
        return builder(Result.class)
                .query("SELECT result FROM results WHERE id = ?")
                .paramsBuilder(stmt -> stmt.setInt(id))
                .readRow(rs -> new Result(rs.getString("result")))
                .first();
    }
}
```

Beautiful isnt it?

# Configuration

We will set a default configuration for our query builder. That will make it much easier for us and will avoid of code
repetitions:

```java
import static org.slf4j.LoggerFactory.getLogger;

public class Main {
    private static final org.slf4j.Logger log = getLogger(Main.class);
    
    public static void main(String[] args) {
        QueryBuilderConfig.setDefault(QueryBuilderConfig.builder()
            .withExceptionHandler(err -> {
                logger.error("An error occured during a database request",err);
            })
                        
            .withExecutor(Executors.newCachedThreadPool())
            .build());
    }
}
```

## Executor
The excecutor for the completable futures can be set via `QueryBuilderConfig.Builder#withExecutor()`

## Exception handler
Make sure to add an exception handler. Otherwise error will be silent.

## Throwing

By default the query builder will catch all SQL Exceptions and log them properly.\
If you want to log them by yourself you should call `QueryBuilderConfig.Builder#throwing()` on the builder. As an
alterantive you can set a LoggingAdapter in the `QueryBuilderConfig`

## Atomic Transaction

By default the query builder will execute all queries in one atomic transaction. This has the effect, that the data will
only be changed if all queries were executed succesfully. This is especially usefull, when executing multiple queries.
If you dont want this call `QueryBuilderConfig.Builder#notAtomic()`. Tbh there is no real reason why you would want
this.

# Creating a query class

To create a query class we will extend the `QueryFactoryHolder`.

Now we can create functions which use the query builder.

```java
public class MyQueries extends QueryFactoryHolder {

    /**
     * Create a new queries object.
     * 
     * @param dataSource data source used to query data from a database
     */
    public MyQueries(DataSource dataSource) {
        super(dataSource);
    }

    /**
     * Retrieve a result by id.
     * 
     * @param id id to retrieve
     * @return An optional holding a result if found.
     */
    public CompletableFuture<Optional<Result>> getResult(int id) {
        // We want to have a class of type Result.
        return builder(Result.class)
                // We define our query
                .query("SELECT result FROM results WHERE id = ?")
                // The param builder will set the parameters in the order you define them
                .paramsBuilder(stmt -> stmt.setInt(id))
                // We map our current row to a result.
                .readRow(rs -> new Result(rs.getString("result")))
                // We retrieve only the first result we get.
                .first();
    }

    /**
     * Retrieve a list of all results in the result table.
     * 
     * @return list of results
     */
    public CompletableFuture<List<Result>> getResults() {
        // We want to have a class of type Result.
        return builder(Result.class)
                // We define our query
                .query("SELECT result FROM results")
                // We skip the parameter assignment
                .emptyParams()
                // We map our current row to a result.
                .readRow(rs -> new Result(rs.getString("result")))
                // We retrieve only the first result we get.
                .all();
    }
    
    /**
     * Delete a result.
     * 
     * @param id the id to delete
     * @return true if result was present and got deleted
     */
    public CompletableFuture<Boolean> deleteResult(int id) {
        // We want to delete. We leave the expected class empty.
        builder()
                // We define our query
                .query("DELETE FROM results WHERE id = ?")
                // We skip the parameter assignment
                // The param builder will set the parameters in the order you define them
                .paramsBuilder(stmt -> stmt.setInt(id))
                // We say that we want to execute a deletion
                .delete()
                // We execute the query asynchronously
                .execute()
                // We check if a row was changed
                .thenApply(changed -> changed > 0);
    }
    
    /**
     * Delete a result.
     * 
     * @param id the id to delete
     * @return true if result was present and got updated
     */
    public CompletableFuture<Boolean> updateResult(int id, String newValue) {
        // We want to update. We leave the expected class empty.
        builder()
                // We define our query
                .query("UPDATE results SET result = ? WHERE id = ?")
                // We skip the parameter assignment
                // The param builder will set the parameters in the order you define them
                .paramsBuilder(stmt -> stmt.setString(newValue).setInt(id))
                // We say that we want to execute a deletion
                .update()
                // We execute the query asynchronously
                .execute()
                // We check if a row was changed
                .thenApply(changed -> changed > 0);
    }
}
```

## Stages

The QueryBuilder uses a stage system to guilde you through the creation of your calls. If you didnt used
the `QueryBuilderFactor` to obtain your builder, you will start in the [ConfigurationStage](#ConfigurationStage) and
otherwise in the [QueryStage](#QueryStage)

### ConfigurationStage

The `ConfigurationStage` allows you to set your `QueryBuilderConfig`.

You can apply your configuration here or just use the default config.

This stage is only available when using the builder outside a `QueryFactoryHolder`.

### QueryStage

The `QueryStage` allows you to set your query with parameter for a `PreparedStatement`.

If you dont have parameter you can call `QueryStage#queryWithoutParams(String)` to skip
the [StagementStage](#StatementStage).

### StatementStage

The `StagementStage` allows you to invoke methods on the PreparedStatement.

### ResultStage

The `ResultStage` allows you to define what your query does.

#### Reading data

If you want to read data you have to call `ResultStage#readRow(ThrowingFunction<T, ResultSet, SQLException> mapper)`.

Now you have to map the current row to a object of your choice. This has to be the class you provided on creation of the
QueryBuilder.

**Note: Do only map the current row. Dont ever modify the ResultSet by calling `ResultSet#next()` or something else.**

Calling these functions will return a [RetrievalStage](#RetrievalStage).

#### Update, delete or insert

All these operations are just updates anyway in sql context. It doesn't matter what you call.

Calling these functions will return a [UpdateStage](#UpdateStage).

#### Append

You can also append another query by calling `StatementStage#append()`. This will return a `QueryStage` and allows you
to set another query.\
All queries will be executed in the order they were appended and with a single connection.

### RetrievalStage

The `RetrievalStage` allows you to actually call the queries you entered before.

If you want to retrieve the first or only one result call the `RetrievalStage#first` or `RetrievalStage#firstSync`
method. This will return the rows as a list mapped via the function provided in the [ResultStage](#ResultStage).

If you want to retrieve all entries in the `ResultSet` call `RetrievalStage#all` or `RetrievalStage#allSync`

#### Async retrieval

Methods not suffixed with `Sync` will return a CompleteableFuture

These methods will provide the list or single result to you.

#### Sync retrieval

Methods suffixed with `Sync` will block the thread until the result is retrieved from the database. Do not use blocking
methods unless you really know what you ar doing.

### UpdateStage

The update stage allows you to update entries in your table.

#### Async Update

Methods not suffixed with `Sync` will return a CompleteableFuture.

These methods will provide the amount of changed rows.

#### Sync Update

Methods suffixed with `Sync` will block the thread until the update is done.\
These methods will provide the amount of changed rows.\
Do not use blocking methods unless you really know what you ar doing.
