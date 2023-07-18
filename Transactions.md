We allow you to easily enable and manage connection transaction. You can read more about SQL connection transactions [in this article](https://www.tutorialspoint.com/sql/sql-transactions.htm).<br>
To activate transaction mode, run:
```java
SQLDatabaseConnection connection = ...;
Transaction transaction = connection.beginTransaction();
```

You can perform variety of actions with the connection, including:
```java
transaction.commit(); // Commit the transaction
transaction.rollback(); // Rollback changes
transaction.close(); // Close transaction

boolean notCommited = transaction.isActive(); // Transaction commit state
```