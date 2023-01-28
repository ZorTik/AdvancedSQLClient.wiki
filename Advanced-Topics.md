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

    public void saveObject() {
        User user = new User("John", "Doe");
        QueryResult result = connection.save("users", user);
    }

    public void loadObject() {
        User user = connection.select()
                .from("users")
                .where().isEqual("firstname", "John")
                .obtainOne(User.class)
                .orElse(null);
    }
}
```

## Experimental: Queries gate

## Repository object