## Database

### SQL Queries
SQL queries are managed by the class `database.sql.SQL`. SQL objects can be created either without arguments or using a separately created DB Connection. When no connection is provided the SQL object will automatically create a connection when the `execute` method is called the first time. The `close` method of the SQL object will close an automatically created connection. 

A connection provided with the creation of the SQL object will be used for any `execute` calls and will not be closed by the SQL object. This allows the usage of TEMPORARY TABLEs and transactions. However the `database.db_base.DB` class supports automatic closing of connection after execution. If this feature is used the connection implicitly closing transactions and TEMP objects. Therefor care must be taken to not have such connections be closed prematurely.

The SQL class provides methods to create `database.sql_statement.SQLStatement` objects that can be used to build SQL statements. Calling the `execute` method runs the current statement in the DB and returns a `Cursor` object that can be used to retrieve responses from the DB. Multiple executions can be done with the same SQL object in sequence. Generally the methods return the objects itself allowing to chain the calls.

This:
```
userids = await (await SQL().select('id').from_('users').execute()).fetchall()
```
is equivalent to:
```
sql = SQL()
sql.select('id')
sql.from_('users')
cursor = await sql.execute()
userids = await cursor.fetchall()
```

Multiple executions can be done with the same SQL object in sequence. However if a connection is automatically closed the following statements will be run in a new connection.

An SQL object can be used us an asynchronous context manager. When no connection was provided, a connection will be automatically created and closed when the context is exited:
```
async with SQL() as sql:
  sql.select('id').from_('users')
  userids = await (await sql.execute()).fetchall()
```
When a connection is provided the context manager will do nothing when entering and exiting the context.