# **Java + MySQL: Junior → Senior → Expert → Production-Level Learning**

We will approach this as a real backend engineering course, not just a collection of Java database tutorials.

The goal is to understand how Java applications communicate with MySQL, how databases work internally, how to build reliable backend systems, and how experienced engineers make database-related decisions in production.

Since you're learning Java backend development with Spring Boot, we'll connect the concepts to actual backend applications.

# **1. Complete learning roadmap**

**Java + MySQL Engineering Roadmap**

10 stages

1. **Stage 1 — Database Fundamentals**
   - What is a database?
   - What is MySQL?
   - SQL vs MySQL
   - Relational databases
   - Tables, rows, columns
   - Primary keys and foreign keys
   - How Java communicates with MySQL
2. **Stage 2 — SQL From Beginner to Advanced**
   - SELECT, INSERT, UPDATE, DELETE
   - WHERE, ORDER BY, GROUP BY
   - JOINs and subqueries
   - Aggregate functions
   - Constraints
   - Views and stored procedures
   - Advanced SQL queries
3. **Stage 3 — Java JDBC Internals**
   - What is JDBC?
   - JDBC architecture
   - JDBC Driver
   - Connection, Statement, PreparedStatement
   - ResultSet
   - Connection lifecycle
   - SQL injection prevention
   - Batch processing
4. **Stage 4 — Java + MySQL Integration**
   - Connecting Java to MySQL
   - CRUD application
   - DAO and Repository patterns
   - Database configuration
   - Connection management
   - Exception handling
   - Transaction management
5. **Stage 5 — Spring Boot + MySQL**
   - Spring Data JPA
   - Hibernate internals
   - Entity mapping
   - One-to-One, One-to-Many, Many-to-Many
   - JpaRepository
   - JPQL vs native SQL
   - Lazy vs eager loading
   - N+1 query problem
6. **Stage 6 — MySQL Internal Architecture**
   - MySQL server architecture
   - Storage engines
   - InnoDB internals
   - Buffer Pool
   - Redo logs and Undo logs
   - Binary logs
   - B-Tree indexes
   - Query execution lifecycle
7. **Stage 7 — Performance Engineering**
   - Index optimization
   - EXPLAIN and EXPLAIN ANALYZE
   - Slow query analysis
   - Query optimization
   - Connection pooling
   - HikariCP
   - Pagination
   - Database bottlenecks
8. **Stage 8 — Transactions, Concurrency & Security**
   - ACID properties
   - Isolation levels
   - Dirty reads and phantom reads
   - Deadlocks
   - Optimistic vs pessimistic locking
   - SQL injection
   - Database permissions
   - Secure credential management
9. **Stage 9 — Production & Scalability**
   - Database migrations
   - Flyway and Liquibase
   - Database backups
   - Replication
   - Read/write splitting
   - Connection exhaustion
   - High traffic handling
   - Monitoring and troubleshooting
10. **Stage 10 — Senior Engineer & Interview Preparation**
    - Database architecture
    - Real production incidents
    - System design
    - Code reviews
    - Performance investigations
    - Complex debugging
    - Senior-level interview simulations

# **Lesson 1 — Understanding MySQL and How Java Communicates With a Database**



Junior foundation

Backend engineering



## **1. What is a database?**

Imagine you're developing an employee attendance application.

You have thousands of employees.

Each employee has information:

- Employee ID
- Name
- Email
- Phone number
- Department
- Salary

Where should you store this information?

You could store it in Java variables:

```
String name = "John";
String email = "john@gmail.com";
```

But there is a problem.

**What happens when your Java application stops?**

Those ordinary variables disappear when the application terminates.

You need permanent storage.

That's where a database comes in.

A database is an organized system for storing, managing, retrieving, and modifying data.

[List of MicroSims for Organizational Analytics - Organizational Analytics](https://images.openai.com/static-rsc-4/YS8eE1lkzNdOHqs4s7MKu7YGFrAAVXmEvdS1eC9xFzOPD-hdALiP4xQemFbYJn3j3BTdU5CBI1MxFz4Lb7ndxfHP2JVt_9vhTFw_fGW4naV28e482eKwUseSHhVNGPQBq3X5-d8cr5Qb5_Cc1ysh0FDd2wb848MeVsfuDdaO6RI?purpose=inline)

[dmccreary.github.io](https://dmccreary.github.io/organizational-analytics/sims/?utm_source=chatgpt.com)

For example:

**employees table**

| id | name  | email            |
| -- | ----- | ---------------- |
| 1  | John  | john\@gmail.com  |
| 2  | David | david\@gmail.com |
| 3  | Sarah | sarah\@gmail.com |

Unlike ordinary application variables, database records persist after your application shuts down.

### **Why do backend applications need databases?**

1. Permanent data storage.
2. Searching and retrieving information.
3. Managing relationships between records.
4. Supporting multiple users simultaneously.
5. Maintaining data consistency.
6. Handling large amounts of information.

**Expert insight:** A database isn't simply a place where data lives. It's responsible for maintaining correctness when multiple users and application instances access and modify the same information.

## **2. What exactly is MySQL?**

[Kanbel Technologies](https://images.openai.com/static-rsc-4/lIUH81tejlkswCXyNrWuAAxHsjybAQlaIuDKv-Z_XUmCzHcKcT0u90kraHfiEhBc5_c_lgT8bKGRksbnHzwIig_sBovMW8wilv9VZzv32K_9sTK0jrXJGhpYyCvO-HD-GtYa78cFp6aregV3pNY-Eylq1Zne85ayQKZjtQ3hhl4?purpose=inline)

**MySQL**

A relational database management system (RDBMS).

Stores and manages structured relational data using SQL.

[Official MySQL documentation](https://dev.mysql.com/doc/?utm_source=chatgpt.com)

Let's understand three terms.

| Term     | Meaning                         |
| -------- | ------------------------------- |
| Database | Organized collection of data    |
| DBMS     | Software that manages databases |
| MySQL    | A specific relational DBMS      |

Other examples of database systems:

- PostgreSQL
- Oracle Database
- Microsoft SQL Server
- SQLite

### **SQL vs MySQL**

This is a very common interview question.

**SQL (Structured Query Language)** is a language used to communicate with relational databases.

**MySQL** is software that understands and executes SQL statements.

For example:

```
SELECT * FROM employees;
```

This is SQL.

MySQL executes this query and returns matching records.

Think about it this way:

- Java is a programming language.
- SQL is a database query language.
- MySQL is a database management system.

## **3. How does MySQL organize data?**

MySQL uses relational tables.

Consider an attendance application.

You might have three tables:

**employees**

| id | name  | department_id |
| -- | ----- | ------------- |
| 1  | John  | 10            |
| 2  | David | 20            |

**departments**

| id | department_name |
| -- | --------------- |
| 10 | Engineering     |
| 20 | HR              |

**attendance**

| id  | employee_id | status  |
| --- | ----------- | ------- |
| 101 | 1           | PRESENT |
| 102 | 2           | ABSENT  |

Notice something important.

The attendance table doesn't store the employee's entire information again.

It stores `employee_id`.

This allows tables to be related.

### **Primary Key**

A primary key uniquely identifies each record.

```
CREATE TABLE employees (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150)
);
```

Here, `id` is the primary key.

You cannot have two employee records with the same primary key.

### **Foreign Key**

A foreign key connects one table to another.

```
CREATE TABLE attendance (
    id BIGINT PRIMARY KEY,
    employee_id BIGINT,

    FOREIGN KEY (employee_id)
        REFERENCES employees(id)
);
```

Here:

`attendance.employee_id` references `employees.id`.

This creates a relationship between employees and attendance records.

**Expert insight:** Foreign keys help enforce referential integrity at the database level. Application-level validation alone cannot guarantee that every database write respects these relationships.

## **4. How does Java communicate with MySQL?**

This is one of the most important concepts in Java backend development.

Java and MySQL don't automatically understand each other.

They need a communication mechanism.

That mechanism is called **JDBC (Java Database Connectivity)**.

[JBK Tutorials | JDBC Interview Questions](https://images.openai.com/static-rsc-4/UtQRI3D5S8VCVRAAuiw1VUIhPrROik3-R7HQJu0-XHzvvJqcXSj5CwtZV74pUeSbNa4_gbLi7AmrfWBnt-noiutxvAbfqG8p-D3zjdAdEuCx7OUNkLPqZBl7XiQ5yiUxweOAJae8893A8U7nxc4Udtp-AnO2p5NPbpg6IsphVS8?purpose=inline)

[thekiranacademy.com](https://thekiranacademy.com/tutorials/core-java-interview-questions/jdbc-interview-questions.php?utm_source=chatgpt.com)

The communication flow:

```
       Java Application
              |
              v
          JDBC API
              |
              v
         JDBC Driver
              |
              v
         MySQL Server
              |
              v
          Database
```

Let's understand each component.

| Component        | Responsibility                    |
| ---------------- | --------------------------------- |
| Java Application | Contains your backend logic       |
| JDBC API         | Provides Java database interfaces |
| JDBC Driver      | Implements database communication |
| MySQL Server     | Processes database requests       |
| Database         | Stores your actual data           |

### **What is a JDBC Driver?**

A JDBC driver is a software component that allows Java applications to communicate with a particular database.

For MySQL, we commonly use:

`com.mysql:mysql-connector-j`

Maven dependency:

```
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>9.5.0</version>
</dependency>
```

Use a version compatible with your Java version and MySQL server.

Official reference: [MySQL Connector/J documentation](https://dev.mysql.com/doc/connector-j/en/?utm_source=chatgpt.com).

## **5. Your first Java + MySQL connection**

Let's build a real connection.

First, create a database in MySQL.

```
CREATE DATABASE company_db;
```

Now create a table:

```
USE company_db;

CREATE TABLE employees (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150)
);
```

Now Java.

```
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DatabaseConnection {

    public static void main(String[] args) {

        String url =
            "jdbc:mysql://localhost:3306/company_db";

        String username = "root";
        String password = "your_password";

        try (Connection connection =
                 DriverManager.getConnection(
                     url, username, password)) {

            System.out.println(
                "Database connected successfully!"
            );

        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

### **Understand this line carefully**

```
DriverManager.getConnection(url, username, password);
```

What happens here?

1. Java receives the database URL.
2. JDBC identifies an appropriate registered driver.
3. The MySQL driver establishes communication with the MySQL server.
4. MySQL authenticates the credentials.
5. Java receives a `Connection` object.

You now have a connection to MySQL.

### **Understanding the database URL**

```
jdbc:mysql://localhost:3306/company_db
```

| Part       | Meaning                    |
| ---------- | -------------------------- |
| jdbc       | Java Database Connectivity |
| mysql      | Database type              |
| localhost  | Database server address    |
| 3306       | Default MySQL port         |
| company_db | Database name              |

**Important:** `localhost` means the MySQL server is running on the same machine from the application's perspective. In Docker or cloud deployments, this may be a different hostname.

## **6. How does a real Spring Boot application communicate with MySQL?**

In production, you generally don't manually create a JDBC connection every time you execute a query.

Spring Boot simplifies database integration.

Example configuration:

```
spring.datasource.url=jdbc:mysql://localhost:3306/company_db
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

Add the required dependencies:

- Spring Data JPA
- MySQL Connector/J

Then create an entity:

```
@Entity
@Table(name = "employees")
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String email;
}
```

Create a repository:

```
@Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

}
```

Now you can retrieve employees:

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    public List<Employee> getAllEmployees() {
        return repository.findAll();
    }
}
```

Notice something interesting.

You didn't write a SQL query.

You didn't manually open a JDBC connection.

You didn't manually create a ResultSet.

Spring Data JPA and Hibernate handle much of that work.

But underneath, JDBC is still involved in communicating with MySQL.

**Senior-level understanding:**

[Spring Data JPA Vs Hibernate Vs JDBC | by Vishnu Vandana Pyatla | Dec, 2025 | Medium](https://images.openai.com/static-rsc-4/Hj1zyN4Gu0DKtYU_RE3Nv8zGgP4uoZXP6CSIgmCYedjxKLbxtzKIgLnJz8mDvDOz8CHzQteot3gIyHAdvE3nedjeR8J0_yrPvUTBOPAxDwp53fttZy4hCiQ-nbUGH4APY2jcZZ_66Ynb-CNVfsQC7ap0E8g9t1BHiEV_lpxxiOw?purpose=inline)

[medium.com](https://medium.com/%40vvandanapdev/spring-data-jpa-vs-hibernate-vs-jdbc-dc51829309e8?utm_source=chatgpt.com)

```
Controller
    |
    v
Service
    |
    v
Repository
    |
    v
Spring Data JPA
    |
    v
Hibernate ORM
    |
    v
JDBC
    |
    v
MySQL Driver
    |
    v
MySQL Server
```

This is why understanding JDBC is important even when you're using Spring Boot.

# **7. What can go wrong in production?**

Let's think like a senior backend engineer.

**Scenario 1: Your application cannot connect to MySQL.**

Possible causes:

- MySQL server is stopped.
- Incorrect database hostname.
- Incorrect port.
- Invalid username or password.
- Firewall blocks the connection.
- Database connection limit reached.

What would you investigate?

```
Application logs
      |
      v
Database hostname and port
      |
      v
MySQL server availability
      |
      v
Credentials and permissions
      |
      v
Connection limits
```

**Scenario 2: Your API works locally but fails in production.**

For example:

```
Local:
localhost:3306/company_db

Production:
mysql-production:3306/company_db
```

The production hostname, credentials, network access, or database configuration may be different.

Never assume that local and production environments have identical infrastructure.

**Scenario 3: 10,000 requests hit your API.**

Imagine every request opens a new database connection.

Potential problems:

- Database connection exhaustion.
- Increased connection overhead.
- MySQL server overload.
- Slow response times.
- Request timeouts.

This is why production Java applications commonly use connection pooling, such as HikariCP.

We'll study this in depth in the performance and production stages.

# **8. Lesson 1 — Final revision**

## **Key takeaways**

1. A database provides persistent data storage.
2. MySQL is a relational database management system.
3. SQL is the language used to communicate with relational databases.
4. Tables organize data into rows and columns.
5. Primary keys uniquely identify records.
6. Foreign keys establish relationships between tables.
7. JDBC allows Java applications to communicate with databases.
8. Spring Data JPA uses JDBC underneath.

## **Expert insights**

- A database connection is a resource, not an ordinary Java object that should be created without considering its lifecycle.
- A JDBC driver is database-specific.
- ORM frameworks don't eliminate SQL; they generate and execute SQL for you.
- Database constraints protect data integrity even when multiple application instances are running.
- Connection pooling is essential for efficient production database access.

## **Common mistakes**

| Mistake                              | Better approach                             |
| ------------------------------------ | ------------------------------------------- |
| Hardcoding passwords                 | Environment variables or secrets management |
| Opening connections without closing  | Use try-with-resources or managed pooling   |
| Ignoring foreign keys                | Enforce database relationships              |
| Assuming JPA replaces JDBC           | Understand both layers                      |
| Using root credentials in production | Apply least-privilege database permissions  |

## **Practical exercise**

Try completing these tasks yourself:

**Lesson 1 progress**

**0/7**

Install MySQL Server and MySQL Workbench.

Create a database named company_db.

Create an employees table with id, name, email and salary.

Insert three employees.

Retrieve all employees using SELECT.

Connect your Java application to MySQL using JDBC.

Print a successful database connection message.

# **9. Interview preparation**

Try answering these questions without looking at the lesson.

**Conceptual interview questions**

5 questions

**1. What is the difference between SQL and MySQL?**

Reveal answer

**2. Why do Java applications need JDBC?**

Reveal answer

**3. What is the difference between a primary key and a foreign key?**

Reveal answer

**4. Does Spring Data JPA communicate directly with MySQL?**

Reveal answer

**5. What happens if 10,000 requests open database connections simultaneously?**

Reveal answer

## **Senior engineer interview challenge**

Imagine you're building an employee attendance system using Java Spring Boot and MySQL.

One employee checks in.

Your API needs to:

1. Identify the employee.
2. Validate their attendance request.
3. Save their check-in time.
4. Return a successful response.

**Question:** What happens internally from the moment the API receives the request until the attendance record is permanently saved in MySQL?

Don't just say Controller → Service → Repository.

I want you to explain the complete database communication flow.

## **Next lesson**

Lesson 2

**SQL Fundamentals — How to Actually Work With MySQL**

We'll cover:

- CREATE, INSERT, SELECT, UPDATE, DELETE.
- WHERE, ORDER BY, LIMIT.
- Constraints and data types.
- AUTO_INCREMENT.
- NULL vs empty values.
- How MySQL executes a basic SELECT query.
- Real employee and attendance database examples.
- SQL coding and interview challenges.

**My recommendation:** Don't rush through the JDBC and SQL foundations. A strong senior Java backend developer should understand what happens underneath Hibernate, not just know how to call `repository.save()`.

# **Complete Java + MySQL Course — Junior to Senior, Expert & Production Level**

Let's cover the entire learning path together rather than stopping after each lesson.

This will be a comprehensive backend engineering guide, using Java, JDBC, MySQL, Spring Boot, Hibernate, and real production scenarios.

We'll use an employee attendance management system as our running project. This will help connect database theory with practical backend engineering.

**One important distinction:** Learning all the topics in one guide is possible, but becoming proficient requires implementing, testing, debugging, and revisiting them. The goal here is to give you the complete technical foundation and a practical path to mastery.

# **Part 1 — Database fundamentals**

## **Lesson 1. Understanding databases and MySQL**

A database is an organized system for storing and retrieving information.

Imagine an attendance application with 10,000 employees.

You need to store:

- Employee details
- Attendance records
- Payroll information
- Departments
- Login credentials
- Leave applications

A relational database stores this information in related tables.

[Free Payroll System ERD Template to Edit Online](https://images.openai.com/static-rsc-4/aZSFpVZIf6DUEtR1_scnowKd1sSedSnOsmvvQMt0NEWdDxPfwR7_f3Qh2zgflwuz9QG8PlED3ASyob-KHTsU4LDrTbjyiLP7QAQtGHJznL8mnptffSkhwcp2ENxr7n6oLgwxw1vFsj7LUQEOh48KN70J8r6TMwCGc07edhIxZG8?purpose=inline)

[template.net](https://www.template.net/edit-online/498799/payroll-system-erd?utm_source=chatgpt.com)

**What is MySQL?**

MySQL is a relational database management system (RDBMS).

It manages data using tables and supports SQL.

Understand the distinction:

| Concept   | Meaning                                     |
| --------- | ------------------------------------------- |
| Database  | Organized data                              |
| DBMS      | Software managing databases                 |
| RDBMS     | Database system using relational structures |
| MySQL     | An RDBMS                                    |
| SQL       | Language used to query relational databases |
| JDBC      | Java API for database connectivity          |
| Hibernate | Java ORM framework                          |

Other relational database systems include PostgreSQL, Oracle Database and SQL Server.

## **Lesson 2. Database, tables, rows and columns**

Let's create an employee table.

```
CREATE DATABASE attendance_db;

USE attendance_db;

CREATE TABLE employees (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    salary DECIMAL(12, 2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Understand the structure:

- Database: `attendance_db`
- Table: `employees`
- Columns: `id`, `name`, `email`, `salary`
- Rows: Individual employee records.

### **Important MySQL data types**

| Type      | Purpose                                      | Example             |
| --------- | -------------------------------------------- | ------------------- |
| INT       | Integer                                      | 100                 |
| BIGINT    | Large integer                                | 100000              |
| VARCHAR   | Variable-length text                         | John                |
| CHAR      | Fixed-length text                            | BD                  |
| TEXT      | Longer text                                  | Description         |
| DECIMAL   | Exact decimal values                         | 25000.50            |
| FLOAT     | Approximate decimal                          | 12.5                |
| DATE      | Date                                         | 2026-12-01          |
| TIME      | Time                                         | 09:30:00            |
| DATETIME  | Date and time                                | 2026-12-01 09:30:00 |
| TIMESTAMP | Timestamp with time-zone conversion behavior | Created timestamp   |
| BOOLEAN   | Boolean-like value                           | TRUE                |

**Expert insight:** For financial values such as salary and payments, prefer `DECIMAL` rather than `FLOAT` or `DOUBLE`, because floating-point arithmetic can introduce precision errors.

## **Lesson 3. Primary keys, foreign keys and constraints**

### **Primary key**

Uniquely identifies a row.

```
CREATE TABLE departments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL
);
```

### **Foreign key**

Connects related tables.

```
CREATE TABLE employees (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT,

    CONSTRAINT fk_employee_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
);
```

### **Other constraints**

```
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,

    email VARCHAR(150) NOT NULL UNIQUE,

    age INT CHECK (age >= 18),

    status VARCHAR(20) DEFAULT 'ACTIVE'
);
```

| Constraint  | Responsibility           |
| ----------- | ------------------------ |
| PRIMARY KEY | Unique record identity   |
| FOREIGN KEY | Referential integrity    |
| UNIQUE      | Prevent duplicate values |
| NOT NULL    | Reject missing values    |
| CHECK       | Enforce a condition      |
| DEFAULT     | Provide a default value  |

**Senior insight:** Application validation and database constraints serve different purposes. Validate in Java for useful error messages, but enforce critical integrity rules in the database too.

## **Lesson 4. Database relationships**

Three major relationships are used in relational database design.

**One-to-One**

[Tables Relations: One-to-One, One-to-Many, Many-to-Many](https://images.openai.com/static-rsc-4/_l9w74e3cin7fXCSlrk11m63cJVV23FpIWWkyx2I3j3c9gbGkqBGasNwNPSdt7cy8_3aAM9DxGWKur6FQQ3A1W5XgIofT7GqT9CujWg3TXwBwsudDS865lghrQ17RKok6k0KSEeUxfhRGTKg6fRiBRBkvbn6-TAyegDokYyEvy4?purpose=inline)

[tutorialsteacher.com](https://www.tutorialsteacher.com/sqlserver/tables-relations?utm_source=chatgpt.com)

One employee has one profile.

**One-to-Many**

[The Entity-Relationship Model(ER Diagram).pptx](https://images.openai.com/static-rsc-4/VcptHcxg2Kwxm7cDyyhTNw3Yq27QyQFFPG_fU5q1Y-oEimtiIio7bW-MoZiciCQ2ZEb2OKMlJieKADh-Jdo8GHJkWC5dILPDFck-NaP4mkQkTCI0U56_3ugLaXt8fF27N3PEHb5HC8AO900QEW_8qERUq3O1ZUhS4WcGR_0xWFM?purpose=inline)

[slideshare.net](https://www.slideshare.net/slideshow/the-entity-relationship-model-er-diagram-pptx/268449784?utm_source=chatgpt.com)

One department has many employees.

**Many-to-Many**

[Relational and non relational databases](https://images.openai.com/static-rsc-4/ocx36F89upXSy6aYzVvzLypR2Nni6bdhJxc80cbuB0xr9aJVanIgbv2-Q8LCimdHzzGgJDnGWRjTuLKK02zVbOFwaKGodYPgnPzrl802e5esOtV6fuqCbNWP4aoZSNF6wXMp-w_ajw91SZSf3zm9eG9Y5r9qGKw5JZ-3iJ46mnE?purpose=inline)

[pragimtech.com](https://www.pragimtech.com/blog/mongodb-tutorial/relational-and-non-relational-databases/?utm_source=chatgpt.com)

Employees can have multiple skills, and each skill can belong to multiple employees.

For a many-to-many relationship, use a junction table.

```
CREATE TABLE employee_skills (
    employee_id BIGINT NOT NULL,
    skill_id BIGINT NOT NULL,

    PRIMARY KEY (employee_id, skill_id),

    FOREIGN KEY (employee_id)
        REFERENCES employees(id),

    FOREIGN KEY (skill_id)
        REFERENCES skills(id)
);
```

# **Part 2 — SQL from beginner to advanced**

## **Lesson 5. CRUD operations**

CRUD means Create, Read, Update and Delete.

### **INSERT**

```
INSERT INTO employees (name, email, salary)
VALUES ('John', 'john@gmail.com', 45000);
```

Insert multiple records:

```
INSERT INTO employees (name, email, salary)
VALUES
('David', 'david@gmail.com', 50000),
('Sarah', 'sarah@gmail.com', 55000),
('Michael', 'michael@gmail.com', 60000);
```

### **SELECT**

```
SELECT * FROM employees;
```

Select specific columns:

```
SELECT name, salary
FROM employees;
```

### **UPDATE**

```
UPDATE employees
SET salary = 60000
WHERE id = 1;
```

### **DELETE**

```
DELETE FROM employees
WHERE id = 1;
```

Production warning

Never casually execute:

```
DELETE FROM employees;
```

Without a `WHERE` clause, this deletes all rows in the table.

## **Lesson 6. WHERE, ORDER BY, LIMIT and DISTINCT**

```
-- Employees earning more than 40,000
SELECT *
FROM employees
WHERE salary > 40000;

-- Highest salary first
SELECT *
FROM employees
ORDER BY salary DESC;

-- First five employees
SELECT *
FROM employees
LIMIT 5;

-- Unique salaries
SELECT DISTINCT salary
FROM employees;
```

Other useful operators:

```
WHERE salary BETWEEN 30000 AND 60000;

WHERE name LIKE 'J%';

WHERE department_id IN (1, 2, 3);

WHERE email IS NULL;

WHERE salary > 30000 AND status = 'ACTIVE';
```

**Expert insight:** `LIMIT 10` without a deterministic `ORDER BY` does not guarantee which ten records you'll get. For predictable pagination, order by a stable unique combination.

## **Lesson 7. Aggregate functions and GROUP BY**

Aggregate functions calculate values across multiple records.

```
SELECT COUNT(*) FROM employees;

SELECT AVG(salary) FROM employees;

SELECT MAX(salary) FROM employees;

SELECT MIN(salary) FROM employees;

SELECT SUM(salary) FROM employees;
```

Group employees by department:

```
SELECT
    department_id,
    COUNT(*) AS total_employees,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id;
```

### **HAVING vs WHERE**

`WHERE` filters rows before grouping.

`HAVING` filters groups after aggregation.

```
SELECT department_id, AVG(salary)
FROM employees
WHERE salary > 20000
GROUP BY department_id
HAVING AVG(salary) > 40000;
```

This distinction is a frequent interview topic.

## **Lesson 8. SQL JOINs**

JOINs combine data from multiple tables.

Assume:

`employees`

| id | name  | department_id |
| -- | ----- | ------------- |
| 1  | John  | 10            |
| 2  | David | 20            |
| 3  | Sarah | 10            |

`departments`

| id | name        |
| -- | ----------- |
| 10 | Engineering |
| 20 | HR          |
| 30 | Finance     |

### **INNER JOIN**

Only matching records.

```
SELECT e.name, d.name AS department
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.id;
```

### **LEFT JOIN**

All employees, including those without a matching department.

```
SELECT e.name, d.name AS department
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.id;
```

### **RIGHT JOIN**

All departments, including those without employees.

```
SELECT e.name, d.name AS department
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id;
```

[mysql - Diferencia práctica entre INNER JOIN y LEFT JOIN - Stack Overflow en español](https://images.openai.com/static-rsc-4/fNExUzEhbu9QPru9eMDXP5cp1rf8FZ-H5CGcqx4UgKg2Pzre9IYrhTmbSdv-7B5iQu1e_wv-1m5ynCMOYXT1ryNJ6ycAiBSJ-_yMOOqoMPGdggdxjkkFnprZDFdJpjvh0vu4w-c4pUw65VykR4mvIABXn8toJpM0oIcLBpTP0R0?purpose=inline)

[es.stackoverflow.com](https://es.stackoverflow.com/questions/634194/diferencia-pr%C3%A1ctica-entre-inner-join-y-left-join?utm_source=chatgpt.com)

MySQL does not directly support the standard `FULL OUTER JOIN` syntax. You can combine left and right joins using `UNION` when that result is required.

**Senior insight:** JOINs are not inherently slow. Poor join conditions, missing indexes, excessive row counts, and bad query plans are common causes of slow joins.

## **Lesson 9. Subqueries and CTEs**

A subquery is a query inside another query.

Example: Find employees earning more than the average salary.

```
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

### **Common Table Expressions (CTEs)**

CTEs improve the readability of complex queries.

```
WITH department_salary AS (
    SELECT
        department_id,
        AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
)
SELECT *
FROM department_salary
WHERE avg_salary > 40000;
```

MySQL 8.0 supports CTEs and window functions.

## **Lesson 10. Window functions**

Window functions perform calculations across related rows without collapsing the result into one row per group.

Find each employee's salary rank:

```
SELECT
    name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Compare salaries within each department:

```
SELECT
    name,
    department_id,
    salary,
    DENSE_RANK() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC
    ) AS department_rank
FROM employees;
```

Know these functions:

- `ROW_NUMBER()`
- `RANK()`
- `DENSE_RANK()`
- `LAG()`
- `LEAD()`
- `SUM() OVER()`
- `AVG() OVER()`

These are especially useful in analytics, reporting, and interview SQL challenges.

## **Lesson 11. Views, stored procedures and triggers**

**View:**

A saved query exposed as a virtual table.

```
CREATE VIEW active_employees AS
SELECT id, name, email
FROM employees
WHERE status = 'ACTIVE';
```

**Stored procedure:**

A database-side routine.

```
DELIMITER //

CREATE PROCEDURE GetEmployees()
BEGIN
    SELECT * FROM employees;
END //

DELIMITER ;
```

Execute it:

```
CALL GetEmployees();
```

**Trigger:**

Automatically executes in response to specified table events.

```
CREATE TRIGGER before_employee_insert
BEFORE INSERT ON employees
FOR EACH ROW
SET NEW.name = TRIM(NEW.name);
```

**Senior insight:** Triggers can enforce certain database-side rules, but excessive hidden logic makes systems harder to debug. Keep business workflows understandable and explicitly owned.

# **Part 3 — Java and MySQL integration**

## **Lesson 12. What is JDBC?**

JDBC stands for Java Database Connectivity.

It is a Java API that allows Java applications to communicate with relational databases.

Without JDBC or a framework built on it, Java wouldn't have a standard database communication interface.

### **JDBC architecture**

[Unlocking the Power of JDBC: A Comprehensive Guide to Java Database Connectivity | by CodeWithNanda | Medium](https://images.openai.com/static-rsc-4/2WGtrhdaSRTn8kqc3_z1tHvjBq9qYN0gjXVh1o84LoFQNlpKVnbWk85VdpjUJr2zjrCuKHVgf075mbzwENxw8L1uwn8owwx12QUBrq5Hg3-7VcG7IoBFuAmZ52jn6Qbi6b3keu-xM8ZnDuOjp_2UrMyWFDy2jlIUZy25x-56o1A?purpose=inline)

[medium.com](https://medium.com/%40codewithnanda/unlocking-the-power-of-jdbc-a-comprehensive-guide-to-java-database-connectivity-c1991178a2da?utm_source=chatgpt.com)

The flow:

```
Java Application
       |
       v
     JDBC API
       |
       v
  JDBC Driver
       |
       v
  MySQL Server
       |
       v
    Database
```

Important JDBC classes and interfaces:

| Component         | Purpose                           |
| ----------------- | --------------------------------- |
| DriverManager     | Obtains database connections      |
| Connection        | Represents a database connection  |
| Statement         | Executes SQL                      |
| PreparedStatement | Executes parameterized SQL        |
| CallableStatement | Calls stored procedures           |
| ResultSet         | Holds query results               |
| SQLException      | Represents database access errors |

## **Lesson 13. Connecting Java to MySQL**

Maven dependency:

```
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>9.5.0</version>
</dependency>
```

Create a connection:

```
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DatabaseUtil {

    private static final String URL =
        "jdbc:mysql://localhost:3306/attendance_db";

    private static final String USER = "root";

    private static final String PASSWORD =
        System.getenv("DB_PASSWORD");

    public static Connection getConnection()
            throws SQLException {

        return DriverManager.getConnection(
            URL,
            USER,
            PASSWORD
        );
    }
}
```

In a small demonstration, this is fine.

In a real application, use a managed connection pool rather than opening a fresh physical connection for every request.

## **Lesson 14. Statement vs PreparedStatement**

This is one of the most important JDBC interview topics.

### **Statement**

```
String sql =
    "SELECT * FROM employees WHERE id = " + id;

Statement statement =
    connection.createStatement();

ResultSet result =
    statement.executeQuery(sql);
```

Problem: SQL injection.

Imagine someone supplies this input:

```
1 OR 1=1
```

If directly concatenated into a query, it can change the query's meaning.

### **PreparedStatement**

```
String sql =
    "SELECT * FROM employees WHERE id = ?";

PreparedStatement statement =
    connection.prepareStatement(sql);

statement.setLong(1, id);

ResultSet result =
    statement.executeQuery();
```

The parameter is bound separately from the SQL structure.

Unsafe

```
String sql = "SELECT * FROM users WHERE email = '"
             + email + "'";
```

Recommended

```
String sql =
    "SELECT * FROM users WHERE email = ?";

PreparedStatement ps =
    connection.prepareStatement(sql);

ps.setString(1, email);
```

### **Why is PreparedStatement better?**

1. Separates SQL structure from parameter values.
2. Protects against SQL injection through bound parameters.
3. Can support statement reuse.
4. Makes parameter handling cleaner.

Important: It does not automatically make arbitrary dynamic SQL safe. Table names and column names cannot be bound as ordinary parameters; use strict allowlists for dynamic identifiers.

## **Lesson 15. ResultSet**

A ResultSet contains the records returned by a SELECT query.

```
String sql = "SELECT id, name, email FROM employees";

try (
    Connection connection = DatabaseUtil.getConnection();

    PreparedStatement ps =
        connection.prepareStatement(sql);

    ResultSet rs = ps.executeQuery()
) {
    while (rs.next()) {

        long id = rs.getLong("id");

        String name = rs.getString("name");

        String email = rs.getString("email");

        System.out.println(
            id + " " + name + " " + email
        );
    }
}
```

Understand this:

```
rs.next()
```

It moves the cursor to the next row.

Initially, the cursor is before the first record.

Each successful call moves it forward.

## **Lesson 16. Execute methods in JDBC**

| Method            | Use                                             |
| ----------------- | ----------------------------------------------- |
| `executeQuery()`  | SELECT queries                                  |
| `executeUpdate()` | INSERT, UPDATE, DELETE                          |
| `execute()`       | General SQL execution with varying result types |

Example:

```
String sql =
    "UPDATE employees SET salary = ? WHERE id = ?";

try (
    Connection con = DatabaseUtil.getConnection();
    PreparedStatement ps = con.prepareStatement(sql)
) {
    ps.setBigDecimal(1, new java.math.BigDecimal("60000"));
    ps.setLong(2, 1);

    int affectedRows = ps.executeUpdate();

    System.out.println("Updated: " + affectedRows);
}
```

## **Lesson 17. DAO pattern**

DAO stands for Data Access Object.

It separates database operations from business logic.

Without DAO:

```
Controller
   |
   v
SQL queries mixed with business logic
```

With DAO:

```
Controller
    |
    v
Service
    |
    v
DAO
    |
    v
MySQL
```

Example:

```
public interface EmployeeDao {

    Employee findById(Long id);

    void save(Employee employee);

    void update(Employee employee);

    void delete(Long id);
}
```

The implementation contains JDBC operations.

**Expert insight:** DAO is a design pattern, not a replacement for JDBC. Spring Data repositories provide a higher-level abstraction for many of the same responsibilities.

## **Lesson 18. JDBC transactions**

Suppose you're transferring money between two accounts.

Account A has 10,000.

Account B has 5,000.

You transfer 2,000.

Two operations must happen:

1. Deduct 2,000 from A.
2. Add 2,000 to B.

What happens if the first operation succeeds but the second fails?

The database becomes inconsistent.

A transaction ensures that both operations succeed together or fail together.

```
try (Connection con = DatabaseUtil.getConnection()) {

    con.setAutoCommit(false);

    try {
        String debit =
            "UPDATE accounts SET balance = balance - ? WHERE id = ?";

        String credit =
            "UPDATE accounts SET balance = balance + ? WHERE id = ?";

        try (PreparedStatement ps = con.prepareStatement(debit)) {
            ps.setBigDecimal(1, new BigDecimal("2000"));
            ps.setLong(2, 1);
            ps.executeUpdate();
        }

        try (PreparedStatement ps = con.prepareStatement(credit)) {
            ps.setBigDecimal(1, new BigDecimal("2000"));
            ps.setLong(2, 2);
            ps.executeUpdate();
        }

        con.commit();

    } catch (Exception e) {

        con.rollback();

        throw e;
    }
}
```

Production code must also verify that the expected rows were updated and that the source account had sufficient funds. Concurrent transfers require additional protection, such as conditional updates or row locking.

# **Part 4 — Spring Boot, Hibernate and MySQL**

## **Lesson 19. What is ORM?**

ORM means Object Relational Mapping.

It connects Java objects with relational database tables.

Consider a Java object:

```
Employee employee = new Employee();

employee.setName("John");
employee.setEmail("john@gmail.com");
```

You want to store this object in MySQL.

Without ORM, you manually write SQL and map the returned rows to Java objects.

With ORM, a framework such as Hibernate handles much of this mapping.

[🔍 JPA, Hibernate, JDBC… I Was Confused Until This Finally Clicked | by Shashwath S H | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/pHPK6y6fHn7G0a-qdhIGpBRtH8tLk5SCUWWtOqwBmrBgBw7JeSWINVXwPy2tThab4Dh_wv41lRB17OCTUFKOOLFugO0lj8YUBSVHvTMQidA8vGCozPLDxQ4WO0uz2VDXm7QqUIMjTLnfKkKuGGWKFmRhYKanM5iCrl1U3CL-pO0?purpose=inline)

[medium.com](https://medium.com/%40shashwathshashu15/jpa-hibernate-jdbc-i-was-confused-until-this-finally-clicked-76301ff05ada?utm_source=chatgpt.com)

Understand the terminology:

- ORM: Mapping concept and technique.
- JPA: Java persistence specification (Jakarta Persistence in current versions).
- Hibernate: ORM implementation.
- Spring Data JPA: Spring abstraction for repository-based persistence.

## **Lesson 20. Entity mapping**

```
@Entity
@Table(name = "employees")
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(precision = 12, scale = 2)
    private BigDecimal salary;

    // Constructors, getters and setters
}
```

Important annotations:

| Annotation        | Purpose                           |
| ----------------- | --------------------------------- |
| `@Entity`         | Marks a persistent entity         |
| `@Table`          | Specifies table mapping           |
| `@Id`             | Primary key                       |
| `@GeneratedValue` | ID generation strategy            |
| `@Column`         | Column configuration              |
| `@Transient`      | Excludes a field from persistence |
| `@Enumerated`     | Maps enum values                  |
| `@Version`        | Supports optimistic locking       |

For money, use `BigDecimal` in Java and `DECIMAL` in MySQL.

## **Lesson 21. Spring Data JPA repository**

```
@Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    Optional<Employee> findByEmail(String email);

    List<Employee> findByNameContainingIgnoreCase(
        String name
    );

    List<Employee> findBySalaryGreaterThan(
        BigDecimal salary
    );
}
```

Spring Data JPA can derive queries from method names.

You can also write JPQL:

```
@Query("""
    SELECT e
    FROM Employee e
    WHERE e.salary > :salary
""")
List<Employee> findEmployeesAboveSalary(
    @Param("salary") BigDecimal salary
);
```

Or native SQL:

```
@Query(
    value = "SELECT * FROM employees WHERE salary > :salary",
    nativeQuery = true
)
List<Employee> findNativeEmployeesAboveSalary(
    @Param("salary") BigDecimal salary
);
```

### **JPQL vs SQL**

| SQL                                | JPQL                      |
| ---------------------------------- | ------------------------- |
| Works with tables                  | Works with entities       |
| Uses column names                  | Uses entity properties    |
| Database-oriented                  | Object-oriented           |
| Database-specific syntax may apply | More database abstraction |

## **Lesson 22. Spring Boot configuration**

Maven dependencies:

```
<dependencies>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <version>9.5.0</version>
    </dependency>

</dependencies>
```

Example `application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/attendance_db
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=validate

spring.jpa.show-sql=false
spring.jpa.properties.hibernate.format_sql=true
```

Why `validate`?

Hibernate checks whether the database schema matches the entity mappings.

For production, prefer controlled schema migrations rather than allowing Hibernate to automatically modify your production schema.

## **Lesson 23. Entity relationships in Hibernate**

### **One-to-One**

```
@Entity
public class EmployeeProfile {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @OneToOne
    @JoinColumn(name = "employee_id", unique = true)
    private Employee employee;
}
```

### **One-to-Many**

```
@Entity
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @OneToMany(mappedBy = "employee")
    private List<Attendance> attendances;
}
```

### **Many-to-One**

```
@Entity
public class Attendance {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "employee_id")
    private Employee employee;
}
```

### **Many-to-Many**

```
@ManyToMany
@JoinTable(
    name = "employee_skills",
    joinColumns = @JoinColumn(name = "employee_id"),
    inverseJoinColumns = @JoinColumn(name = "skill_id")
)
private Set<Skill> skills;
```

**Senior insight:** Many-to-many relationships often deserve an explicit entity when the relationship itself contains data, such as assigned date, proficiency, status, or audit fields.

## **Lesson 24. Lazy loading vs eager loading**

This is extremely important in Hibernate.

### **Lazy loading**

Related data is loaded when accessed.

```
@ManyToOne(fetch = FetchType.LAZY)
private Employee employee;
```

### **Eager loading**

Related data is fetched as part of the initial loading strategy.

```
@ManyToOne(fetch = FetchType.EAGER)
private Employee employee;
```

Comparison:

| Lazy                                      | Eager                         |
| ----------------------------------------- | ----------------------------- |
| Deferred loading                          | Early loading                 |
| Can reduce unnecessary data retrieval     | May retrieve unnecessary data |
| Can cause N+1 queries                     | Can create large result sets  |
| Requires awareness of persistence context | Can make queries expensive    |

Avoid blindly changing everything to eager loading.

## **Lesson 25. N+1 query problem**

Imagine retrieving 100 employees.

Then your code accesses the department of every employee.

Hibernate might execute:

```
SELECT * FROM employees;

SELECT * FROM departments WHERE id = 10;
SELECT * FROM departments WHERE id = 20;
SELECT * FROM departments WHERE id = 10;
-- More queries...
```

You expected one query but got many.

This is the N+1 problem.

Possible solutions:

**1. JOIN FETCH**

```
@Query("""
    SELECT e
    FROM Employee e
    JOIN FETCH e.department
""")
List<Employee> findAllWithDepartment();
```

**2. Entity graphs**

```
@EntityGraph(attributePaths = {"department"})
List<Employee> findAll();
```

**3. DTO projections**

Fetch only the fields your API needs.

**Expert insight:** JOIN FETCH is not universally appropriate. Fetching multiple collections in one query can create duplicate rows or Hibernate limitations. Optimize the actual SQL and result shape.

## **Lesson 26. DTO vs Entity**

An entity represents persistent database state.

A DTO (Data Transfer Object) represents data exchanged between application layers or API clients.

Don't expose your JPA entities directly in every API response.

Example:

```
public record EmployeeResponse(
    Long id,
    String name,
    String email,
    BigDecimal salary
) {}
```

Service:

```
public EmployeeResponse getEmployee(Long id) {

    Employee employee = repository.findById(id)
        .orElseThrow(() ->
            new RuntimeException("Employee not found")
        );

    return new EmployeeResponse(
        employee.getId(),
        employee.getName(),
        employee.getEmail(),
        employee.getSalary()
    );
}
```

Benefits:

- Avoid exposing internal database structure.
- Control sensitive information.
- Prevent accidental recursive relationship serialization.
- Keep API contracts independent from persistence models.

# **Part 5 — MySQL internal architecture**

This is where you move beyond writing SQL and start understanding what the database does internally.

## **Lesson 27. MySQL architecture**

[MySQL/Oracle/PostgreSQL DBA database management|| Performance Optimization | Upwork](https://images.openai.com/static-rsc-4/pQ64ryQOq2DSVl4dYDDmEoYArDEMfhr2NQ_zee7q-CQsivfBoOecomVtu6BJnGqFGYDZ-tXW2_hKUx35tJo6vV6loH6kTF5-qlQ89Bi4tuaJpFHTh8tBgQV07q_GJXBGQnoHtWmf-Sm8u_mcSG7FtvlixWSvUuYWyjIfi7Q4Qvg?purpose=inline)

[upwork.com](https://www.upwork.com/services/product/development-it-an-expert-in-mysql-database-to-solve-your-problems-quickly-1543758072497901568?utm_source=chatgpt.com)

A simplified query execution flow:

```
Java Application
       |
       v
MySQL Connection
       |
       v
SQL Parser
       |
       v
Query Validation
       |
       v
Query Optimizer
       |
       v
Execution Engine
       |
       v
Storage Engine
       |
       v
Data / Indexes
```

What happens when Java executes:

```
SELECT * FROM employees WHERE id = 10;
```

1. MySQL receives the request.
2. It parses the SQL.
3. It checks syntax and permissions.
4. It optimizes the query.
5. It selects an execution plan.
6. The storage engine retrieves the required records.
7. MySQL returns the results.

This is a simplified model; actual MySQL execution includes additional components and engine-specific behavior.

## **Lesson 28. Storage engines**

A storage engine controls how table data is stored and accessed.

MySQL supports multiple storage engines.

| Engine | Characteristics                               |
| ------ | --------------------------------------------- |
| InnoDB | Transactions, row-level locking, foreign keys |
| MyISAM | Legacy engine, no transactional support       |
| MEMORY | Stores table data in memory                   |

In modern transactional applications, InnoDB is the usual choice.

```
CREATE TABLE employees (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100)
) ENGINE = InnoDB;
```

### **Why InnoDB?**

- ACID transactions.
- Foreign key support.
- Row-level locking for ordinary record operations.
- Crash recovery.
- MVCC.

## **Lesson 29. InnoDB Buffer Pool**

This is an important production concept.

The Buffer Pool is an in-memory cache used by InnoDB to cache frequently accessed data and index pages.

[【数据库】MySQL InnoDB存储引擎详解 - 读书笔记-CSDN博客](https://images.openai.com/static-rsc-4/Op5XQ5S8_QDC9Tvqq4FW7zL1obMV9I6_Xkl-72l14FOam9RRgOU1mqUOpHt6U9lJV9FlVmCfHx0C_0FxO1msx9AIYGBdASOYz46Qh88VbCA3Y4pW51i3Bo7ljCgPjBQbAbuX6YDA6_quFnZsycCuE2DwLHTMV8zioH3dlp0wA5A?purpose=inline)

[blog.csdn.net](https://blog.csdn.net/qq_45277554/article/details/136675845?utm_source=chatgpt.com)

Without a useful cache:

```
Application
    |
    v
MySQL
    |
    v
Disk access
```

With a warm Buffer Pool:

```
Application
    |
    v
MySQL
    |
    v
Buffer Pool
    |
    +---- Cache hit: Read memory
    |
    +---- Cache miss: Load page from storage
```

Why does it matter?

Memory access is generally much faster than physical storage access.

Inspect the configuration:

```
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
```

**Expert insight:** A large Buffer Pool is not automatically the answer to every slow query. A query doing a full table scan, returning huge amounts of data, or waiting on locks may remain slow.

## **Lesson 30. Redo log and Undo log**

These are two very important InnoDB concepts.

### **Redo log**

Helps recover committed changes after a crash.

Think:

"What changes must be replayed to restore the database?"

### **Undo log**

Stores information needed to roll back changes and support consistent reads.

Think:

"What was the previous version of this data?"

[\[MySQL\] InnoDB - Redo Log](https://images.openai.com/static-rsc-4/6yWvAr7O1NeTZuUHuhUGQTxBtkw2SYi3WTwofRdwYaBsydRu_SHRHzyLTetv6zQi0KtdSWyBna02gMD1MzC7ha6gZv4cYFiUaEZIUpckiIn519tPp0vGGie_x_RSA7sNsYs4vtldZP47xRyBgOkR3sfOJfaNxOqsCd5sm7Tm908?purpose=inline)

[myinfrabox.tistory.com](https://myinfrabox.tistory.com/259?utm_source=chatgpt.com)

Comparison:

| Redo log                     | Undo log                        |
| ---------------------------- | ------------------------------- |
| Supports crash recovery      | Supports rollback               |
| Records changes for recovery | Preserves previous row versions |
| Used in recovery processing  | Supports MVCC and rollback      |

## **Lesson 31. Binary log**

The MySQL binary log records database changes in a format that can be used for replication and point-in-time recovery.

Common uses:

- Replication.
- Recovery to a particular point in time.
- Change data capture integrations.

Check:

```
SHOW VARIABLES LIKE 'log_bin';
```

Important distinction:

- Redo log: InnoDB crash recovery.
- Binary log: Server-level change logging, commonly used for replication and recovery.

They solve different problems.

## **Lesson 32. How MySQL indexes work**

Suppose you have 10 million employee records.

You execute:

```
SELECT *
FROM employees
WHERE email = 'john@gmail.com';
```

Without a suitable index, MySQL may scan a large number of rows.

A full table scan is potentially expensive.

Create an index:

```
CREATE INDEX idx_employee_email
ON employees(email);
```

[COMP 163 - Database Management Systems](https://images.openai.com/static-rsc-4/EWh8Z3uSHgbaTcVFsk9AdOro0zWxtBHvDwy-t7rViNilvrTfH9lbUqTlawYTacxWMw0lg7Scr3RB14wSDYor7QfDKMC2OaAiT_jaLq_O9fGsvuek0u4bdl3QWnCc9LTCX_brpRg81acj857undUwE1x-HupPIHU0ifiTTBz7XYM?purpose=inline)

[se4cps.github.io](https://se4cps.github.io/lab/comp-163/?utm_source=chatgpt.com)

InnoDB commonly uses B+ tree indexes.

An index helps locate matching records without examining every row in many common query patterns.

### **Primary index**

In InnoDB, the primary key is the clustered index.

The table's rows are organized around the primary key's index structure.

### **Secondary index**

```
CREATE INDEX idx_employee_name
ON employees(name);
```

A secondary index in InnoDB contains the indexed columns and the primary key needed to locate the corresponding clustered record.

### **Composite index**

```
CREATE INDEX idx_department_salary
ON employees(department_id, salary);
```

The order matters.

This index is useful for queries such as:

```
WHERE department_id = 10;
```

and:

```
WHERE department_id = 10
AND salary > 40000;
```

But it is generally not equally useful for a query filtering only on `salary`.

This is known as the leftmost-prefix principle.

### **Covering index**

An index is covering when it contains all the columns needed for a query.

```
CREATE INDEX idx_employee_email_name
ON employees(email, name);
```

```
SELECT email, name
FROM employees
WHERE email = 'john@gmail.com';
```

This may be satisfied entirely from the index, avoiding a separate clustered record lookup.

### **Index disadvantages**

Indexes are not free.

- Consume disk space.
- Consume memory.
- Increase INSERT overhead.
- Increase UPDATE overhead when indexed columns change.
- Increase DELETE overhead.

**Senior rule:** Don't create indexes simply because a column exists. Create them based on query patterns, selectivity, and execution plans.

# **Part 6 — Database performance engineering**

## **Lesson 33. Query optimization**

A slow query can make an otherwise well-designed API slow.

Consider:

```
SELECT *
FROM employees
WHERE email = 'john@gmail.com';
```

Start by examining the execution plan.

```
EXPLAIN
SELECT *
FROM employees
WHERE email = 'john@gmail.com';
```

For supported query forms in MySQL 8.0.18 and later:

```
EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE email = 'john@gmail.com';
```

Understand these important fields:

| Field         | Meaning                                    |
| ------------- | ------------------------------------------ |
| type          | Access method                              |
| possible_keys | Potential indexes                          |
| key           | Selected index                             |
| rows          | Estimated rows examined                    |
| filtered      | Estimated percentage passing the condition |
| Extra         | Additional execution information           |

Common access types include:

- `system`
- `const`
- `eq_ref`
- `ref`
- `range`
- `index`
- `ALL`

`ALL` generally indicates a full table scan.

It is not automatically bad: scanning a small table or returning most of a table can make a scan the best plan.

### **Example optimization**

Poor query:

```
SELECT *
FROM employees
WHERE YEAR(created_at) = 2026;
```

A function applied to the indexed column can prevent a normal index range lookup.

Better:

```
SELECT *
FROM employees
WHERE created_at >= '2026-01-01'
AND created_at < '2027-01-01';
```

This form can use an index on `created_at`.

## **Lesson 34. Connection pooling**

Imagine 1,000 API requests arrive.

Opening 1,000 physical database connections can be expensive.

Connection pooling solves this by maintaining reusable connections.

[Effective API Optimization Techniques for Modern Applications | by Code Wiz | Javarevisited | Medium](https://images.openai.com/static-rsc-4/n3jTiQaGNibMgekod9CIqoHdZbpzAmB4CzPosjz5NZIZtcWTEO9WcClaGyEAVIRdh1FI_NJHqHCmMdY-eAOodDDY84ED-ODY2GPSeyQ3gHfGLTPglPOGKYv9J_N37dbX4w6og-xEDl0gTbgDiSs7ojL8ntKmqVxR5r8PqBJ-jvY?purpose=inline)

[medium.com](https://medium.com/javarevisited/effective-api-optimization-techniques-for-modern-applications-5363bd8149ff?utm_source=chatgpt.com)

Without pooling:

```
Request 1 → New DB connection
Request 2 → New DB connection
Request 3 → New DB connection
```

With pooling:

```
Request 1 ─┐
Request 2 ─┼── Connection Pool ── MySQL
Request 3 ─┘
```

Spring Boot commonly uses HikariCP by default when JDBC pooling is needed.

Example:

```
spring.datasource.hikari.maximum-pool-size=10

spring.datasource.hikari.minimum-idle=2

spring.datasource.hikari.connection-timeout=30000

spring.datasource.hikari.idle-timeout=600000

spring.datasource.hikari.max-lifetime=1800000
```

These are illustrative starting values, not universal production settings.

### **How do you choose pool size?**

Consider:

- MySQL maximum connection capacity.
- Number of application instances.
- Number of concurrent database operations.
- Average query execution time.
- CPU and I/O capacity.
- Other applications sharing the database.

For example:

```
Application instances: 4
Pool size per instance: 10

Total potential connections: 40
```

Remember to account for administrative connections, background workers, and other applications.

**Expert insight:** Increasing the pool size can make a database slower. More concurrent queries can increase CPU contention, disk contention, and lock waits.

## **Lesson 35. Pagination**

Imagine your employees table contains one million records.

This is dangerous:

```
SELECT * FROM employees;
```

You don't need one million records for a normal API page.

Use pagination.

### **Offset pagination**

```
SELECT *
FROM employees
ORDER BY id
LIMIT 20 OFFSET 0;
```

Second page:

```
SELECT *
FROM employees
ORDER BY id
LIMIT 20 OFFSET 20;
```

Spring Data:

```
Page<Employee> employees =
    repository.findAll(
        PageRequest.of(
            0,
            20,
            Sort.by("id").ascending()
        )
    );
```

### **Problem with large OFFSET**

```
SELECT *
FROM employees
ORDER BY id
LIMIT 20 OFFSET 500000;
```

MySQL may need to scan or walk past many rows before returning the requested page.

### **Keyset pagination**

For deep pagination, consider:

```
SELECT *
FROM employees
WHERE id > 500000
ORDER BY id
LIMIT 20;
```

This works well when the pagination key is indexed and the ordering is suitable.

For more complex sorting, use a stable composite cursor, such as `(created_at, id)`.

## **Lesson 36. Batch processing**

Suppose you need to insert 100,000 attendance records.

Executing one INSERT for every record creates a lot of overhead.

Use batch processing.

JDBC:

```
String sql = """
    INSERT INTO attendance
    (employee_id, attendance_date, status)
    VALUES (?, ?, ?)
""";

try (
    Connection con = DatabaseUtil.getConnection();
    PreparedStatement ps = con.prepareStatement(sql)
) {
    con.setAutoCommit(false);

    for (Attendance attendance : attendances) {

        ps.setLong(1, attendance.getEmployeeId());

        ps.setDate(
            2,
            Date.valueOf(attendance.getDate())
        );

        ps.setString(3, attendance.getStatus());

        ps.addBatch();
    }

    ps.executeBatch();

    con.commit();
}
```

For large datasets, process manageable batches rather than building an unlimited batch in memory.

## **Lesson 37. Database caching**

Caching reduces repeated database reads.

Imagine an API repeatedly retrieves department information.

Instead of querying MySQL every time, you can cache frequently used information.

Common caching technologies:

- Redis
- Caffeine
- Application-level in-memory caches

Example Spring Cache:

```
@Cacheable(
    value = "departments",
    key = "#id"
)
public Department getDepartment(Long id) {
    return departmentRepository.findById(id)
        .orElseThrow();
}
```

When appropriate, invalidate or update the cache when department data changes.

### **Cache problems**

- Stale data.
- Cache invalidation.
- Cache stampede.
- Memory pressure.
- Inconsistent cache and database updates.

**Senior insight:** Caching is a consistency decision, not just a performance optimization.

## **Lesson 38. Slow query investigation**

MySQL provides a slow query log.

Example:

```
SHOW VARIABLES LIKE 'slow_query_log';

SHOW VARIABLES LIKE 'long_query_time';
```

Enable it through a controlled configuration change:

```
SET GLOBAL slow_query_log = 'ON';

SET GLOBAL long_query_time = 2;
```

A threshold of two seconds is just an example.

In production, also investigate:

- Query execution plans.
- Lock waits.
- Connection pool metrics.
- Database CPU.
- Disk I/O.
- Rows examined versus rows returned.
- Network latency.

A query taking two seconds might be caused by a lock wait rather than an inefficient query plan.

# **Part 7 — Transactions and concurrency**

## **Lesson 39. ACID properties**

ACID describes four important transaction properties.

# **A — Atomicity**

All operations in a transaction succeed or the transaction is rolled back.

# **C — Consistency**

Transactions preserve database constraints and defined invariants.

# **I — Isolation**

Concurrent transactions are controlled to avoid invalid interference.

# **D — Durability**

Committed changes survive failures within the database's configured durability guarantees.

A classic example is bank transfers.

You must not deduct money from one account without properly crediting the other.

## **Lesson 40. Transaction isolation levels**

When multiple transactions execute simultaneously, they can interfere with each other.

Four standard isolation levels:

| Isolation        | General behavior             |
| ---------------- | ---------------------------- |
| READ UNCOMMITTED | Allows dirty reads           |
| READ COMMITTED   | Prevents dirty reads         |
| REPEATABLE READ  | Provides repeatable reads    |
| SERIALIZABLE     | Strongest standard isolation |

### **Dirty read**

Transaction A changes a record but hasn't committed.

Transaction B reads that uncommitted change.

If A rolls back, B has read data that never became committed.

### **Non-repeatable read**

Transaction A reads a row.

Transaction B modifies and commits it.

Transaction A reads it again and sees a different value.

### **Phantom read**

Transaction A runs a range query.

Transaction B inserts a new matching row and commits.

Transaction A runs the range query again and may see an additional row.

MySQL InnoDB defaults to REPEATABLE READ.

InnoDB uses MVCC and locking mechanisms to implement its isolation behavior. Its handling of phantom reads and locking reads has important nuances.

## **Lesson 41. MVCC**

MVCC stands for Multi-Version Concurrency Control.

It allows transactions to work with consistent versions of records.

[Complete Database Mastery Part 5: Transactions, Concurrency & ACID | Wasil Zafar](https://images.openai.com/static-rsc-4/8eZcRsqjueG8Qt2SPJkttSVLZtBYrYLZ2cM1wDi_8IGHImgBA0TJQJyGmm1rpJTUAgj7QAxjqAEYSpTC9J1e_z4WJsRu8prCxR3C3MLt6LyWiZrPu1cFpISsOL1tqYfmk-AViDCfWGXanT9-Y_MgjirfgWHPykVnqGv5_1-9bIU?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/database-mastery/database-mastery-transactions-concurrency.html?utm_source=chatgpt.com)

Imagine:

```
Transaction A reads employee salary = 40000

Transaction B updates salary = 50000

Transaction A continues using its consistent snapshot
```

Depending on the transaction isolation and read type, transaction A can continue seeing its earlier version.

This reduces the need for readers and writers to block each other.

**Expert insight:** MVCC doesn't eliminate all locks. UPDATE, DELETE, locking reads, and foreign key checks can still involve locks.

## **Lesson 42. Database locking**

Two major locking approaches:

### **Pessimistic locking**

Assume conflicts may happen and lock the data before modifying it.

Spring Data example:

```
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("""
    SELECT a
    FROM Account a
    WHERE a.id = :id
""")
Optional<Account> findForUpdate(
    @Param("id") Long id
);
```

### **Optimistic locking**

Assume conflicts are relatively uncommon.

Use a version column.

```
@Entity
public class Account {

    @Id
    private Long id;

    private BigDecimal balance;

    @Version
    private Long version;
}
```

Hibernate checks the version when updating.

If another transaction has changed the record, the update can fail with an optimistic locking exception.

| Pessimistic                            | Optimistic                          |
| -------------------------------------- | ----------------------------------- |
| Locks records                          | Checks versions                     |
| Useful for highly contended operations | Useful for lower-conflict workloads |
| Can increase waiting                   | Can cause retries                   |
| Requires careful lock management       | Requires conflict handling          |

## **Lesson 43. Deadlocks**

A deadlock occurs when transactions wait on each other's locks in a cycle.

Example:

```
Transaction A:
Locks Employee 1
Waits for Employee 2

Transaction B:
Locks Employee 2
Waits for Employee 1
```

Neither can proceed.

MySQL detects many InnoDB deadlocks and rolls back one transaction.

### **How to investigate**

```
SHOW ENGINE INNODB STATUS;
```

Look for the latest detected deadlock.

### **How to prevent them**

- Access records in a consistent order.
- Keep transactions short.
- Add suitable indexes.
- Avoid unnecessary locking.
- Implement retries for transient deadlock failures.

**Senior insight:** Deadlocks are not always proof of bad database design. Even well-designed concurrent systems can experience them. The important thing is handling them correctly.

## **Lesson 44. Spring transaction management**

Spring provides declarative transactions.

```
@Service
public class TransferService {

    private final AccountRepository repository;

    public TransferService(AccountRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void transfer(
            Long fromId,
            Long toId,
            BigDecimal amount) {

        Account from = repository.findById(fromId)
            .orElseThrow();

        Account to = repository.findById(toId)
            .orElseThrow();

        if (from.getBalance().compareTo(amount) < 0) {
            throw new IllegalArgumentException(
                "Insufficient balance"
            );
        }

        from.setBalance(from.getBalance().subtract(amount));

        to.setBalance(to.getBalance().add(amount));
    }
}
```

Hibernate can flush these changes within the transaction, and Spring manages commit or rollback.

Important transaction behavior:

- Spring transactions typically use proxies.
- By default, unchecked exceptions trigger rollback.
- Checked exceptions don't trigger rollback by default.
- Calling a transactional method from another method in the same object can bypass proxy-based transaction interception.

A configurable rollback rule:

```
@Transactional(rollbackFor = Exception.class)
```

**Interview question:** Why might `@Transactional` not work?

Common causes:

1. Method called through self-invocation.
2. Object created manually instead of managed by Spring.
3. Incorrect transaction manager.
4. Transaction propagation misunderstood.
5. Method or class proxy limitations.
6. Exception handling prevents expected rollback.

# **Part 8 — Security and database integrity**

## **Lesson 45. SQL injection**

Consider:

```
String sql =
    "SELECT * FROM users WHERE email = '"
    + email + "'";
```

An attacker can supply specially crafted input to alter the query.

Use parameterized queries.

```
String sql =
    "SELECT * FROM users WHERE email = ?";

PreparedStatement ps =
    connection.prepareStatement(sql);

ps.setString(1, email);
```

Also:

- Validate input.
- Use least-privilege database accounts.
- Avoid exposing database errors to clients.
- Store secrets securely.
- Keep database drivers updated.

## **Lesson 46. Database user permissions**

Don't use the MySQL root account for your production Spring Boot application.

Create a restricted account.

```
CREATE USER 'attendance_app'@'%'
IDENTIFIED BY 'use-a-secure-secret';

GRANT SELECT, INSERT, UPDATE, DELETE
ON attendance_db.*
TO 'attendance_app'@'%';
```

In real deployments, restrict the host appropriately rather than allowing every host.

Use separate accounts for migrations and runtime application access where appropriate.

## **Lesson 47. Encryption and sensitive information**

A backend application may store:

- Password hashes.
- Personal information.
- Financial information.
- Geolocation data.
- Authentication tokens.

Different information requires different protection.

| Data                    | Protection                                       |
| ----------------------- | ------------------------------------------------ |
| Password                | Strong password hashing, e.g. Argon2id or bcrypt |
| Database connection     | TLS where appropriate                            |
| Sensitive personal data | Encryption at rest and access controls           |
| Secrets                 | Secret manager                                   |
| Database backups        | Encryption and restricted access                 |

Never store plain-text passwords.

Also remember that encrypted fields cannot always be searched or indexed like ordinary text. Design the data model according to the security and search requirements.

## **Lesson 48. Multi-tenant database design**

Suppose your attendance application serves 100 companies.

Each company must only access its own employees and payroll.

A common shared-database approach uses `tenant_id`.

```
CREATE TABLE employees (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    tenant_id BIGINT NOT NULL,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL,

    UNIQUE KEY uk_tenant_email (tenant_id, email)
);
```

Queries should include tenant scope:

```
SELECT *
FROM employees
WHERE tenant_id = ?
AND id = ?;
```

Important protections:

- Resolve tenant identity from authenticated context.
- Never trust an arbitrary tenant ID from a client.
- Enforce tenant filters consistently.
- Include tenant IDs in relevant unique constraints.
- Test for cross-tenant access.
- Consider database-level isolation where appropriate.

**Expert insight:** Multi-tenancy is not simply adding a `tenant_id` column. It's a security boundary that must be maintained across queries, caching, background jobs, and authorization.

# **Part 9 — Production database engineering**

## **Lesson 49. Database normalization**

Normalization organizes relational data to reduce duplication and update anomalies.

Imagine storing:

| employee_name | department_name | manager_name |
| ------------- | --------------- | ------------ |
| John          | Engineering     | David        |
| Sarah         | Engineering     | David        |
| Michael       | HR              | Robert       |

The department name and manager information are repeated.

This can cause update inconsistencies.

A normalized design separates the data.

```
employees
---------
id
name
department_id

departments
-----------
id
name
manager_id

managers
--------
id
name
```

### **Important normal forms**

| Normal form | Main principle                                            |
| ----------- | --------------------------------------------------------- |
| 1NF         | Atomic column values; no repeating groups                 |
| 2NF         | No partial dependency on part of a candidate key          |
| 3NF         | No inappropriate transitive dependency on a candidate key |

**Senior insight:** Normalization improves integrity, but denormalization can be useful for reporting and read-heavy workloads. Make that decision based on measured requirements.

## **Lesson 50. Database schema design**

Let's design an attendance database.

[Payroll System Entity Relationship Diagram](https://images.openai.com/static-rsc-4/I9KqVwBhvZlzubinFDLYZpPoXXdaDuxzbFFDlCvrMl6JIAHgZA7ksiA9206UOLjDct9KCSikdlfK9A48syPjm5j9r6cY0sxUR3VRVC0NOT2L9UJ6hWjLg_Kxu3peULA01hWPp5giTfiDTWc8PtH7A0qLtBn9z1YwiImFe4XsiFQ?purpose=inline)

[inettutor.com](https://www.inettutor.com/diagrams/payroll-system-entity-relationship-diagram/?utm_source=chatgpt.com)

A simplified schema:

```
CREATE TABLE tenants (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE departments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    tenant_id BIGINT NOT NULL,
    name VARCHAR(100) NOT NULL,

    FOREIGN KEY (tenant_id)
        REFERENCES tenants(id)
);

CREATE TABLE employees (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    tenant_id BIGINT NOT NULL,
    department_id BIGINT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',

    UNIQUE KEY uk_tenant_email (tenant_id, email),

    FOREIGN KEY (tenant_id)
        REFERENCES tenants(id),

    FOREIGN KEY (department_id)
        REFERENCES departments(id)
);

CREATE TABLE attendance (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    tenant_id BIGINT NOT NULL,
    employee_id BIGINT NOT NULL,
    check_in DATETIME,
    check_out DATETIME,
    attendance_date DATE NOT NULL,
    status VARCHAR(20) NOT NULL,

    UNIQUE KEY uk_employee_attendance (
        tenant_id,
        employee_id,
        attendance_date
    ),

    FOREIGN KEY (employee_id)
        REFERENCES employees(id)
);
```

This is a starting point, not a complete production schema. In a real multi-tenant design, composite foreign keys can also enforce that an employee and their attendance belong to the same tenant.

### **Why is schema design important?**

Bad schema design can cause:

- Duplicate records.
- Data inconsistency.
- Slow queries.
- Difficult reporting.
- Difficult database migrations.
- Security vulnerabilities.

## **Lesson 51. Database migrations**

Imagine you have deployed an application with this table:

```
CREATE TABLE employees (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100)
);
```

Now the business asks you to add an email column.

You shouldn't manually change production and hope all environments match.

Use database migration tools.

Popular tools:

- Flyway
- Liquibase

Example Flyway migration:

Filename:

`V2__add_employee_email.sql`

```
ALTER TABLE employees
ADD COLUMN email VARCHAR(150);
```

Flyway tracks which migrations have been executed.

### **Production migration best practices**

1. Version every schema change.
2. Test migrations before deployment.
3. Back up important data.
4. Avoid destructive changes without a migration plan.
5. Consider large-table locking and migration duration.
6. Maintain application compatibility during rolling deployments.

**Expert insight:** For a zero-downtime column rename, consider expand-and-contract:

1. Add the new column.
2. Deploy code that supports both columns.
3. Backfill existing data.
4. Switch reads and writes.
5. Remove the old column in a later deployment.

## **Lesson 52. Backup and recovery**

A database backup is a copy of database information that can be used to recover from failures.

Common approaches:

- Logical backups using `mysqldump`.
- Physical backups.
- Managed database snapshots.
- Binary log-based point-in-time recovery.

Example:

```
mysqldump \
  -u root \
  -p \
  attendance_db \
  > attendance_backup.sql
```

Restore:

```
mysql -u root -p attendance_db \
  < attendance_backup.sql
```

A backup is not enough.

You must test restoration.

### **RPO and RTO**

| Term | Meaning                                       |
| ---- | --------------------------------------------- |
| RPO  | Maximum acceptable data loss measured in time |
| RTO  | Maximum acceptable recovery time              |

Example:

- RPO: 15 minutes.
- RTO: 1 hour.

Your backup and recovery strategy must be designed to meet those objectives.

## **Lesson 53. Replication**

Replication copies data from one MySQL server to another.

[MySQL HeatWave: Read Replicas for Scaling Read-Heavy Workloads | by Derrick Ryan Giggs | Medium](https://images.openai.com/static-rsc-4/KaO9rqcL7UJuTzW8IRv_ffNkFl16-0uWEjKHMkEeQhCPEqnvXlgbYzjpenJJQfYYw2i11airfssFq5fl2H-oa6VlINSeTiNXvQSsvKBVnYH1muqaE-2qsp2dsEoJ21hoChOid-TNfeHHYBZlGugoIOaJRqi7EJQ5iPb8lUgAuyg?purpose=inline)

[medium.com](https://medium.com/%40derrickryangiggs/mysql-heatwave-read-replicas-for-scaling-read-heavy-workloads-7ac0ab8f6992?utm_source=chatgpt.com)

Example:

```
        Application
             |
             v
       Primary MySQL
          /     \
         v       v
    Replica 1  Replica 2
```

Primary server:

- Receives writes.
- Records changes.

Replica servers:

- Receive replicated changes.
- Can serve appropriate read workloads.

### **Why use replication?**

- Read scaling.
- High availability architecture.
- Disaster recovery support.
- Separation of some analytical workloads.

### **Replication challenges**

- Replication lag.
- Failover complexity.
- Read-after-write consistency.
- Duplicate writes during retry scenarios.
- Operational monitoring.

**Senior insight:** A write followed immediately by a read from a lagging replica may return stale data. Critical read-after-write flows should use the primary or another consistency-aware strategy.

## **Lesson 54. Sharding**

What if your database grows beyond what one database server can comfortably handle?

One option is sharding.

Sharding divides data across multiple database instances.

Example:

```
Tenant 1–1000   → Database A

Tenant 1001–2000 → Database B

Tenant 2001–3000 → Database C
```

Benefits:

- Distributes storage.
- Distributes workload.
- Can support larger datasets.

Challenges:

- Cross-shard queries.
- Distributed transactions.
- Rebalancing.
- Routing.
- Operational complexity.

Don't introduce sharding too early. Optimize schema, indexes, queries, caching, and infrastructure first.

## **Lesson 55. Database monitoring**

Production systems must be observable.

Important metrics include:

| Metric                   | Why it matters                 |
| ------------------------ | ------------------------------ |
| Active connections       | Detect connection pressure     |
| Connection utilization   | Detect pool exhaustion         |
| Query latency            | Detect slow database access    |
| CPU utilization          | Detect compute bottlenecks     |
| Disk I/O                 | Detect storage pressure        |
| Buffer Pool hit behavior | Understand cache effectiveness |
| Lock waits               | Detect contention              |
| Deadlocks                | Detect transaction conflicts   |
| Replication lag          | Detect replica staleness       |

Useful MySQL commands:

```
SHOW PROCESSLIST;

SHOW ENGINE INNODB STATUS;

SHOW GLOBAL STATUS;

SHOW VARIABLES;
```

For application monitoring, also examine:

- HikariCP active connections.
- HikariCP pending threads.
- HikariCP connection acquisition time.
- API response time.
- JDBC query duration.
- Transaction duration.

## **Lesson 56. Database failure handling**

Never assume a database will always be available.

Consider:

```
Spring Boot
    |
    v
MySQL connection lost
    |
    v
API request fails
```

A robust application should:

- Set connection and query timeouts appropriately.
- Handle database exceptions.
- Avoid unlimited retries.
- Use bounded retries with backoff for transient failures.
- Avoid retrying non-idempotent operations blindly.
- Monitor database health.
- Return appropriate API errors.

Example:

```
try {
    return repository.findById(id)
        .orElseThrow();
} catch (DataAccessException ex) {

    log.error("Database operation failed", ex);

    throw new ServiceUnavailableException(
        "Database temporarily unavailable"
    );
}
```

Don't catch every exception and pretend the operation succeeded.

# **Part 10 — Real-world production scenarios**

These are the kinds of situations that separate someone who knows SQL from someone who can operate a backend system.

## **Lesson 57. Your API became slow in production**

Imagine:

```
Before:
API response = 100 ms

After:
API response = 5 seconds
```

What should you investigate?

**Senior engineer investigation flow**

1. **Check application metrics**

   CPU, memory, thread pools, request latency.
2. **Check connection pool**

   Are connections exhausted? Are requests waiting for connections?
3. **Check slow queries**

   Identify expensive SQL statements.
4. **Inspect execution plans**

   Look for full scans, poor indexes, unexpected joins.
5. **Check lock waits**

   Are transactions blocking each other?
6. **Check infrastructure**

   CPU, storage, network latency, database availability.

Don't immediately create an index.

First establish where the time is being spent.

## **Lesson 58. Application works locally but fails in production**

Possible differences:

| Local                 | Production                     |
| --------------------- | ------------------------------ |
| localhost database    | Remote database hostname       |
| Developer credentials | Restricted service account     |
| Small dataset         | Millions of records            |
| Low concurrency       | High concurrency               |
| Local timezone        | Configured production timezone |
| Development schema    | Migrated production schema     |

A systematic investigation:

1. Compare environment variables.
2. Compare database versions.
3. Check migrations.
4. Check permissions.
5. Check network connectivity.
6. Check timezone and character set.
7. Check connection limits.
8. Inspect logs and stack traces.

## **Lesson 59. 10,000 requests hitting an API**

Imagine:

```
10,000 requests
       |
       v
Spring Boot
       |
       v
HikariCP
       |
       v
MySQL
```

Potential failures:

- Connection pool exhaustion.
- Database CPU saturation.
- Slow queries.
- Lock contention.
- Memory pressure.
- Thread starvation.
- Timeouts.
- Duplicate operations.

Solutions:

- Optimize queries.
- Use appropriate connection pooling.
- Add suitable indexes.
- Cache suitable read-heavy data.
- Introduce rate limiting.
- Control concurrency.
- Use asynchronous processing where appropriate.
- Scale the database when justified.
- Use read replicas for suitable workloads.

**Important:** 10,000 incoming requests do not mean you need 10,000 database connections.

## **Lesson 60. Duplicate attendance records**

Problem:

An employee clicks the check-in button twice.

Two requests arrive almost simultaneously.

Both check whether attendance exists.

Both find nothing.

Both attempt to insert.

This is a race condition.

[The Perils of Uniqueness Validations](https://images.openai.com/static-rsc-4/b9Usrm-WVKeR-Van4sgD2R9uOr-_2ecHR8RgioNSo8re6WhbKQs1kKovEQZiWGGnNFK5qo_ca4t9qTbUIiwaxu-aqhFD3nMo8_FqJ8F9Aovbbd39YPVRAwLRdoKNR2DwJQ0YKJioHP0FF4haFv8qMw5NqYUIsvaBnLDp-29Xb-I?purpose=inline)

[thoughtbot.com](https://thoughtbot.com/blog/the-perils-of-uniqueness-validations?utm_source=chatgpt.com)

A weak solution is:

```
if (!repository.existsByEmployeeIdAndDate(
        employeeId, date)) {

    repository.save(attendance);
}
```

This check-then-insert approach is not safe against concurrent requests by itself.

A stronger solution:

```
ALTER TABLE attendance
ADD CONSTRAINT uk_employee_date
UNIQUE (employee_id, attendance_date);
```

Then handle duplicate-key violations properly.

Also consider an idempotency key if clients may retry requests.

**Senior insight:** Correctness must be enforced at the database boundary, not just through a Java `if` condition.

## **Lesson 61. Deadlock in production**

Suppose two payroll jobs update multiple employee records in different orders.

Transaction A:

```
Employee 1 → Employee 2
```

Transaction B:

```
Employee 2 → Employee 1
```

They may deadlock.

Investigate:

```
SHOW ENGINE INNODB STATUS;
```

Then:

1. Identify the conflicting statements.
2. Identify locked indexes and records.
3. Check transaction ordering.
4. Reduce transaction duration.
5. Apply consistent lock ordering.
6. Implement safe retry behavior.

## **Lesson 62. Database connection pool exhausted**

Example application logs:

```
Connection is not available,
request timed out after 30000ms.
```

Possible reasons:

- Long-running queries.
- Connections not released.
- Too many concurrent requests.
- Long transactions.
- Database overload.
- Pool configured too small.

Investigate HikariCP metrics.

Don't automatically increase the maximum pool size. Find out why connections aren't returning quickly enough.

## **Lesson 63. Memory issues in Hibernate**

Example:

```
List<Employee> employees = repository.findAll();
```

Suppose there are millions of records.

Hibernate may load a huge number of entities into memory.

Consequences:

- Heap pressure.
- Garbage collection overhead.
- OutOfMemoryError.
- Slow application startup or requests.

Better approaches:

- Pagination.
- DTO projections.
- Streaming or controlled batch reads.
- JDBC for suitable bulk-processing tasks.
- Periodic flush and clear in batch writes.

# **Part 11 — Advanced Java + MySQL interview preparation**

Here are the questions you should be comfortable answering at different engineering levels.

## **Lesson 64. Basic and conceptual questions**

| Question                    | What you should understand            |
| --------------------------- | ------------------------------------- |
| What is MySQL?              | RDBMS                                 |
| SQL vs MySQL?               | Language vs software                  |
| What is JDBC?               | Java database API                     |
| What is a JDBC driver?      | Database communication implementation |
| What is a primary key?      | Unique record identity                |
| What is a foreign key?      | Referential integrity                 |
| What is normalization?      | Data organization                     |
| What is an index?           | Faster data access                    |
| What is a transaction?      | Atomic unit of work                   |
| What is connection pooling? | Reusable database connections         |
| What is ORM?                | Object-relational mapping             |
| What is Hibernate?          | ORM implementation                    |

## **Lesson 65. Tricky interview questions**

**Q1. Is a primary key always an index?**

Yes. In MySQL, a primary key is implemented as a unique index. In InnoDB, it is the clustered index.

**Q2. Can a table have multiple primary keys?**

A table has one primary key constraint, which can consist of multiple columns.

**Q3. Can a foreign key contain NULL?**

Yes, unless the column is also declared NOT NULL.

**Q4. Is NULL equal to NULL?**

No. SQL uses three-valued logic. Use:

```
WHERE email IS NULL;
```

**Q5. Does an index always improve performance?**

No. It increases storage and write overhead and may not be selected by the optimizer.

**Q6. Does Hibernate eliminate SQL?**

No. Hibernate generates SQL and communicates through JDBC.

**Q7. Can two transactions update the same record?**

Yes, but locking and isolation mechanisms determine how they interact.

**Q8. Is REPEATABLE READ always safer than READ COMMITTED?**

It offers stronger repeatable-read guarantees, but the best isolation level depends on business requirements, concurrency behavior, and performance.

**Q9. Does&#x20;**`@Transactional`**&#x20;mean every database operation is automatically rolled back after any exception?**

No. Default rollback behavior generally applies to unchecked exceptions and errors, not all checked exceptions.

**Q10. Can increasing connection pool size improve performance?**

Sometimes, but excessive concurrency can overload MySQL and worsen latency.

## **Lesson 66. SQL coding interview challenges**

Try solving these using the attendance database.

**SQL challenge set**

8 problems

**1. Find the second-highest salary.**\


Show hint

**2. Find employees who earn more than the average salary.**\


Show hint

**3. Find employees who have no attendance records.**\


Show hint

**4. Find the department with the highest number of employees.**\


Show hint

**5. Find duplicate employee email addresses.**\


Show hint

**6. Find the highest-paid employee in every department.**\


Show hint

**7. Find employees who checked in more than 20 days in a month.**\


Show hint

**8. Find attendance records where check-out is earlier than check-in.**\


Show hint

## **Lesson 67. Java coding interview challenges**

1. Write a JDBC method to find an employee by ID.
2. Implement employee CRUD using DAO.
3. Implement batch insertion of attendance records.
4. Implement a transaction for transferring money.
5. Build a Spring Boot employee repository.
6. Implement pagination and sorting.
7. Prevent duplicate attendance check-ins.
8. Implement optimistic locking.
9. Handle database exceptions properly.
10. Build a service with transaction rollback behavior.

## **Lesson 68. Code review interview**

Consider this code:

```
public Employee getEmployee(Long id) {

    Employee employee =
        repository.findById(id).get();

    return employee;
}
```

What would you improve?

Potential issues:

- `.get()` can throw `NoSuchElementException`.
- No meaningful error handling.
- Entity may expose internal database fields.
- No consideration of authorization.
- No API-specific response model.

Improved version:

```
public EmployeeResponse getEmployee(Long id) {

    Employee employee = repository.findById(id)
        .orElseThrow(() ->
            new EmployeeNotFoundException(
                "Employee not found: " + id
            )
        );

    return new EmployeeResponse(
        employee.getId(),
        employee.getName(),
        employee.getEmail(),
        employee.getSalary()
    );
}
```

The controller should also apply the necessary authorization checks.

## **Lesson 69. System design interview**

Question:

**Design an employee attendance management system supporting 100,000 employees and multiple organizations.**

Think about these components:

[LLM-based Automated Architecture View Generation: Where Are We Now?](https://images.openai.com/static-rsc-4/zbx8k2UwQVKoZ0gSNuabpP33UjrQTbLOiXlDp18Vl0r-Pm08dVqbOtZ-lBjGi3_Xi79JHh3MicxHWo3_gxRnwLis6h2XsNsmEAP4GAfORi93E1Hd7pUdMZmGn5DTTKci_gPM0EEoaVFXrPAjSe6LnFQmfH6_3J9c_YXxh3Wu5EU?purpose=inline)

[sa4s-serc.github.io](https://sa4s-serc.github.io/ViewGeneration/?utm_source=chatgpt.com)

```
              Web / Mobile
                   |
                   v
              API Gateway
                   |
                   v
             Spring Boot
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Auth     Employee  Attendance
          |        |        |
          +--------+--------+
                   |
                   v
             Service Layer
                   |
          +--------+--------+
          |                 |
          v                 v
        Redis             MySQL
        Cache          Primary DB
                           |
                      Read Replicas
```

Things you must consider:

**Database design**

- Tenant isolation.
- Employee relationships.
- Attendance uniqueness.
- Payroll data integrity.

**Performance**

- Composite indexes.
- Pagination.
- Connection pooling.
- Caching.
- Batch processing.

**Reliability**

- Transactions.
- Idempotency.
- Deadlock handling.
- Database backups.
- Recovery.

**Security**

- Authentication.
- Role-based authorization.
- Tenant isolation.
- Sensitive data encryption.
- Audit logging.

**Scalability**

- Horizontal application scaling.
- Read replicas.
- Asynchronous processing.
- Database partitioning when justified.

# **Part 12 — Complete practical project**

## **Lesson 70. Build a production-oriented attendance management database**

Now connect everything you learned.

Your project should include the following entities:

**Database project structure**

1. **Tenant**

   Organization information and tenant configuration.
2. **Department**

   Organization departments.
3. **Employee**

   Employee details and department relationships.
4. **User**

   Login identity and authentication information.
5. **Role**

   Permissions and authorization.
6. **Attendance**

   Check-in and check-out records.
7. **Leave**

   Employee leave applications.
8. **Payroll**

   Salary and payroll calculations.
9. **Audit Log**

   Important changes and security events.

### **Recommended backend structure**

```
src/main/java/com/example/attendance/
│
├── config/
│   ├── DatabaseConfig.java
│   └── SecurityConfig.java
│
├── controller/
│   ├── EmployeeController.java
│   ├── AttendanceController.java
│   └── PayrollController.java
│
├── service/
│   ├── EmployeeService.java
│   ├── AttendanceService.java
│   └── PayrollService.java
│
├── repository/
│   ├── EmployeeRepository.java
│   ├── AttendanceRepository.java
│   └── PayrollRepository.java
│
├── entity/
│   ├── Employee.java
│   ├── Attendance.java
│   └── Payroll.java
│
├── dto/
│
├── exception/
│
└── AttendanceApplication.java
```

### **Project implementation requirements**

| Feature              | Engineering concepts          |
| -------------------- | ----------------------------- |
| Employee CRUD        | JDBC, JPA, SQL                |
| Employee search      | Indexes, pagination           |
| Attendance check-in  | Transactions, uniqueness      |
| Attendance check-out | Concurrency control           |
| Payroll processing   | ACID, decimal precision       |
| Multi-tenant support | Data isolation                |
| Reporting            | JOINs, aggregation            |
| Audit logging        | Persistence and security      |
| High traffic         | Pooling, caching              |
| Database deployment  | Migration, backup, monitoring |

### **Production-quality check-in example**

```
@Service
public class AttendanceService {

    private final AttendanceRepository repository;

    public AttendanceService(
            AttendanceRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public Attendance checkIn(
            Long employeeId,
            LocalDate attendanceDate,
            LocalDateTime checkInTime) {

        if (repository.existsByEmployeeIdAndAttendanceDate(
                employeeId, attendanceDate)) {

            throw new IllegalStateException(
                "Attendance already exists"
            );
        }

        Attendance attendance = new Attendance();

        attendance.setEmployeeId(employeeId);
        attendance.setAttendanceDate(attendanceDate);
        attendance.setCheckIn(checkInTime);
        attendance.setStatus("PRESENT");

        return repository.save(attendance);
    }
}
```

This is a starting implementation, not a concurrency-safe complete production solution by itself.

For production, add:

- A unique database constraint on the employee/date combination.
- Correct tenant scoping.
- Authentication and authorization.
- Duplicate-key exception handling.
- An idempotency strategy where appropriate.
- A trusted server-side time source.
- Audit logging.

That distinction between code that works in a simple demonstration and code that survives concurrent production traffic is exactly what senior engineers need to understand.

# **Part 13 — Your senior engineer mastery checklist**

## **Key concepts you must eventually master**

**Mastery tracker**

# **0/27**

**1. Database fundamentals**

SQL vs MySQL vs DBMS

Primary and foreign keys

Relationships and normalization

Constraints and data types

**2. SQL engineering**

CRUD and advanced queries

JOINs and subqueries

CTEs and window functions

Query execution plans

**3. Java integration**

JDBC architecture

PreparedStatement and ResultSet

DAO and Repository patterns

Transactions and exception handling

**4. Spring Boot**

JPA and Hibernate internals

Entity relationships

Lazy loading and N+1

DTOs and transaction management

**5. Database internals**

InnoDB architecture

Buffer Pool

Redo and Undo logs

Indexes and B+ trees

MVCC and locking

**6. Production engineering**

Connection pooling

Query optimization

Deadlocks and concurrency

Replication and backups

Migrations and monitoring

Security and multi-tenancy

## **Recommended learning sequence**

Don't measure your progress by how many lessons you read. Measure it by what you can implement and explain independently.

| Level      | What you should be able to do                              |
| ---------- | ---------------------------------------------------------- |
| Junior     | Write SQL and connect Java to MySQL                        |
| Mid-level  | Build CRUD applications with Spring Data JPA               |
| Senior     | Optimize queries, transactions and concurrency             |
| Expert     | Understand database internals and architectural trade-offs |
| Production | Diagnose incidents, scale systems and protect data         |

## **Essential official documentation**

Use these resources alongside practical coding:

1. [MySQL 8.4 Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/?utm_source=chatgpt.com)
2. [MySQL Connector/J](https://dev.mysql.com/doc/connector-j/en/?utm_source=chatgpt.com)
3. [Java JDBC API](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/module-summary.html?utm_source=chatgpt.com)
4. [Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/?utm_source=chatgpt.com)
5. [Hibernate User Guide](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html?utm_source=chatgpt.com)
6. [Spring Boot SQL and database documentation](https://docs.spring.io/spring-boot/reference/data/sql.html?utm_source=chatgpt.com)

# **Final senior engineer challenge**

Before considering yourself comfortable with Java + MySQL, you should be able to answer these five questions without memorized answers:

1. What exactly happens internally when `repository.save(employee)` executes?
2. Why can an API become slow even when every SQL query looks simple?
3. How would you prevent two simultaneous requests from creating duplicate attendance records?
4. How does InnoDB maintain consistency when multiple transactions update the same record?
5. How would you investigate a production database that suddenly starts rejecting connections?

These questions test your understanding of the entire course.

**My recommendation:** Start implementing the attendance project while studying. Don't wait until you've memorized all 70 lessons.

The real transition from a junior to a senior engineer happens when you can explain not only *how to make something work*, but also *why it works, what can fail, and how to fix it when it fails in production*.
