Welcome to the Advanced Topics! This category will show you some of the best features that this library offers.


## Mapping to objects
That's right! You can save and lolad objects from database using queries and map them automatically to Java objects. This section will show you how to do that.
```java
public class Database {

    class User {
        @PrimaryKey
        private String firstname;
        private String lastname;

        public User(String firstname, String lastname) {
            this.firstname = firstname;
            this.lastname = lastname;
        }
    }

    public void saveUser() {
        User user = new User("John", "Doe");
        QueryResult result = connection.save("users", user);
    }

    public void loadUser() {
        User user = connection.select()
                .from("users")
                .where().isEqual("firstname", "John")
                .obtainOne(User.class)
                .orElse(null);
    }
}
```

## Experimental: Queries gate
This is one of the latest and best things you can do with this library. You can create gate for queries so you will have prepared settings for queries on methods and then you can only run those methods to invoke queries.
```java
public class Database {

    @Table("users")
    interface UsersGate {

        @Save
        QueryResult saveUser(User user);

        @Select
        @Where(@Where.Condition(column = "firstname", value = "{First Name}"))
        Optional<User> getUser(@Placeholder("First Name") String firstName);

        @Select
        @Limit(10)
        List<User> selectFirstTen();

        @Delete
        void deleteAll();
    }

    public void gateExample() {
        UsersGate gate = connection.createGate(UsersGate.class);

        QueryResult result = gate.saveUser(new User("John", "Doe"));

        User user = gate.getUser("John").orElse(null);
    }
}
```


## Repository object