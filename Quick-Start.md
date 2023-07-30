## Add the library to your project
For installation instructions, please follow <a href="https://github.com/ZorTik/AdvancedSQLClient/wiki/Installation">this</a> guide.

## Basic Usage
This part of the guide shows how to quicky start interacting with database using AdvancedSQLLib.<br>
For advanced usage, refer to [Mapping to Objects](https://github.com/ZorTik/AdvancedSQLClient/wiki/Mapping-to-Objects)

### Prepare connection
```java
String address = "localhost";
int port = 3306;
String database = "database";
String username = "username";
String password = "password";


SQLDatabaseConnection connection = new SQLConnectionBuilder(address, port, database, username, password).build();
```

### Connect to the database
```java
if (!connection.connect()) {
    System.out.println("Failed to connect to the database!");
    System.exit(1);
}
```

### Create table
For guide how to generate schema automatically, refer to [Mapping to Objects](https://github.com/ZorTik/AdvancedSQLClient/wiki/Mapping-to-Objects#create-table)
```java
connection.exec(() ->
        "CREATE TABLE IF NOT EXISTS users(" +
        "firstname VARCHAR(32) PRIMARY KEY NOT NULL," +
        "lastname VARCHAR(32) NOT NULL);");

if (!result.isSuccessful()) {
    System.out.println("Failed to create the table!");
    System.out.println(result.getRejectMessage());
    System.exit(1);
}
```

### Make first query
```java
QueryResult result2 = connection.insert()
        .into("users", "firstname", "lastname")
        .values("John", "Doe")
        .execute()
```

### Select the data
```java
Optional<Row> result3 = connection.select()
        .from("users")
        .where().isEqual("firstname", "John")
        .obtainOne();

if (!result3.isPresent()) {
    System.out.println("Where did John go?");
    System.exit(1);
}
```

Library supports variety of other queries, invokable in the SQLDatabaseConnection object.<br>
Don't forget to close the connection on **program exit**. Otherwise, the library manages it's connection automatically.

`connection.disconnect();`

## Get maximum from the library
Now, if you are familiar with the basics, head up to the [Mapping to Objects](https://github.com/ZorTik/AdvancedSQLClient/wiki/Mapping-to-Objects) section to learn more things this library can do! [🚀](https://emojipedia.org/rocket/)