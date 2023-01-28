## Add the library to your project
For installation instructions, please follow <a href="https://github.com/ZorTik/AdvancedSQLClient/wiki/Installation">this</a> guide.

## Basic Usage
This part of the guide shows how to quicky start interacting with database using AdvancedSQLLib.<br>
For advanced usage, refer to [Advanced Topics](https://github.com/ZorTik/AdvancedSQLClient/wiki/Advanced-Topics)

### Create new connection
```java
String address = "localhost";
int port = 3306;
String database = "database";
String username = "username";
String password = "password";


SQLDatabaseConnection connection = new SQLConnectionBuilder(address, port, database, username, password).build();
```
