# JPA/Hibernate Demo Project

A simple standalone Java project demonstrating JPA (Jakarta Persistence API) and Hibernate ORM with MySQL database integration. This project uses pure Java with a `public static void main()` method to trigger database operations without Spring Boot.

## Overview

This project provides a basic setup for working with JPA and Hibernate in a standalone Java application. It includes:
- Entity mapping with JPA annotations
- CRUD (Create, Read, Update, Delete) operations
- MySQL database integration
- Transaction management
- JPQL query examples

## Prerequisites

Before running this project, ensure you have installed:

- **Java Development Kit (JDK)**: Version 11 or higher
- **Maven**: Version 3.6 or higher
- **MySQL Server**: Version 5.7 or higher
- **MySQL Client** (optional, for database administration)

### Verify Installations

```bash
java -version
mvn -version
mysql --version
```

## Project Structure

```
jpa-learning/
├── pom.xml                          # Maven configuration
├── README.md                        # This file
└── src/
    └── main/
        ├── java/
        │   └── org/quangphan/
        │       ├── Main.java        # Entry point with CRUD operations
        │       └── entity/
        │           └── User.java    # JPA entity class
        └── resources/
            └── META-INF/
                └── persistence.xml  # JPA configuration
```

## Setup Instructions

### 1. Create MySQL Database

First, create a MySQL database named `testdb`:

```sql
CREATE DATABASE testdb;
```

Or if you want to use a different database name, you'll need to update the connection URL in `persistence.xml`.

### 2. Configure Database Connection

Edit `src/main/resources/META-INF/persistence.xml` and update the database credentials if needed:

```xml
<property name="jakarta.persistence.jdbc.url" value="jdbc:mysql://localhost:3306/testdb"/>
<property name="jakarta.persistence.jdbc.user" value="root"/>
<property name="jakarta.persistence.jdbc.password" value="password"/>
```

Update the URL, username, and password to match your MySQL configuration.

### 3. Build the Project

Navigate to the project root directory and build with Maven:

```bash
mvn clean install
```

This will download all dependencies and compile the project. Maven will create a `target` folder with compiled classes.

## Running the Project

### Option 1: Using Maven (Recommended)

Run the application directly using Maven:

```bash
mvn exec:java -Dexec.mainClass="org.quangphan.Main"
```

### Option 2: Using Java Command

First, ensure the dependencies are in your classpath, then:

```bash
java -cp target/classes:target/dependency/* com.example.Main
```

### Expected Output

When you run the application successfully, you should see output similar to:

```
=== JPA/Hibernate Demo ===

1. Creating new users...
Hibernate: insert into users (email,name,phone) values (?,?,?)
Hibernate: insert into users (email,name,phone) values (?,?,?)
Users created successfully!

2. Retrieving all users...
Hibernate: select u1_0.id,u1_0.email,u1_0.name,u1_0.phone from users u1_0
User{id=1, name='John Doe', email='john@example.com', phone='123-456-7890'}
User{id=2, name='Jane Smith', email='jane@example.com', phone='098-765-4321'}

3. Finding user by ID...
Hibernate: select u1_0.id,u1_0.email,u1_0.name,u1_0.phone from users u1_0 where u1_0.id=?
Found: User{id=1, name='John Doe', email='john@example.com', phone='123-456-7890'}

4. Updating user...
Hibernate: update users set email=?,phone=? where id=?
Updated: User{id=1, name='John Doe', email='newemail@example.com', phone='555-1234'}

5. Deleting user...
Hibernate: delete from users where id=?
User deleted!

6. Final user list...
Hibernate: select u1_0.id,u1_0.email,u1_0.name,u1_0.phone from users u1_0
User{id=2, name='Jane Smith', email='jane@example.com', phone='098-765-4321'}
```

## What the Demo Does

The `Main.java` class demonstrates the following operations:

1. **Create**: Inserts two new users into the database
2. **Read**: Retrieves all users from the database using JPQL
3. **Find by ID**: Queries a specific user by ID
4. **Update**: Modifies a user's email and phone number
5. **Delete**: Removes a user from the database
6. **List**: Shows the final state of the database

## Key Technologies

- **Hibernate 6.2.0.Final**: ORM framework for Java
- **Jakarta JPA 3.1**: Standard persistence API
- **MySQL Connector 8.0.33**: JDBC driver for MySQL
- **SLF4J**: Simple logging facade

## Configuration Details

### Hibernate Properties (in persistence.xml)

- `hibernate.dialect`: Set to MySQL8Dialect for MySQL 8.x compatibility
- `hibernate.hbm2ddl.auto`: Set to "update" to automatically create/update tables
- `hibernate.show_sql`: Set to "true" to display generated SQL queries
- `hibernate.format_sql`: Set to "true" to format SQL for readability

### JPA Transaction Type

This project uses `RESOURCE_LOCAL` transaction type, which manages transactions manually using `EntityManager.getTransaction()`. This is suitable for standalone applications.

## Troubleshooting

### Issue: Connection Refused Error

**Problem**: `java.sql.SQLException: Communications link failure`

**Solution**: Ensure MySQL is running and accessible at the configured URL. Verify your database name, host, and port.

```bash
# Check if MySQL is running
mysql -u root -p -e "SELECT 1"
```

### Issue: User/Password Authentication Failed

**Problem**: `java.sql.SQLNonTransientConnectionException: Access denied`

**Solution**: Update the username and password in `persistence.xml` to match your MySQL credentials.

### Issue: Table Already Exists Error

**Problem**: `java.sql.SQLSyntaxErrorException: Table 'testdb.users' already exists`

**Solution**: This is expected if you've run the program before. The `hibernate.hbm2ddl.auto=update` setting will update existing tables, so subsequent runs will work fine. Or drop and recreate the database:

```sql
DROP DATABASE testdb;
CREATE DATABASE testdb;
```

### Issue: ClassNotFoundException or NoClassDefFoundError

**Problem**: Missing dependency error when running

**Solution**: Ensure all Maven dependencies were downloaded correctly:

```bash
mvn clean install -U
```

The `-U` flag forces Maven to update dependencies.

## Modifying the Project

### Add New Entity

1. Create a new entity class in `src/main/java/com/example/entity/`
2. Add JPA annotations (`@Entity`, `@Table`, `@Column`, etc.)
3. Register it in `persistence.xml` with a `<class>` tag
4. Use it in your code

### Change Database Name

Update in `persistence.xml`:

```xml
<property name="jakarta.persistence.jdbc.url" value="jdbc:mysql://localhost:3306/YOUR_DB_NAME"/>
```

### Enable SQL Debugging

Set `hibernate.show_sql` to "false" in `persistence.xml` to reduce console output:

```xml
<property name="hibernate.show_sql" value="false"/>
```

## License

This project is provided as-is for educational purposes.

## References

- [Hibernate Documentation](https://hibernate.org/orm/documentation/)
- [Jakarta JPA Specification](https://jakarta.ee/specifications/persistence/)
- [MySQL JDBC Driver](https://dev.mysql.com/doc/connector-j/)