#### 1. What is a database and a DBMS? Why do we use a database instead of plain files?

A database is an organized collection of data that allows us to store, retrieve, and manage information.
<br>
A DBMS stands for Database Management System. It is software used to create, manage, and access databases. Examples of DBMS are MySQL, PostgreSQL, Oracle, and SQL Server.
<br>
We use databases instead of plain files because databases provide several advantages such as security, better data management, efficient searching and backup & recovery.

---

#### 2. RDBMS vs NoSQL: what is the difference, and when do you choose which?

RDBMS and NoSQL both are dbms but they store and manage data in different way.
<br>
RDBMS stands for Relational Database Management System. It stores data in tables with rows and columns and uses relationships like primary keys and foreign keys. Examples are MySQL, PostgreSQL, and Oracle.

<br>

NoSQL databases are non-relational databases. They store data in different formats, such as documents, key-value pairs, and wide-column structures. Examples are MongoDB, Redis, and Cassandra.

<br>

The main differences are:

1. RDBMS generally uses a predefined schema, whereas NoSQL often provides a flexible schema.
2. RDBMS supports relationships using foreign keys and joins, whereas NoSQL commonly uses embedded documents or references.
3. RDBMS is a good choice when complex transactions are important.
4. NoSQL is useful when we need flexible data.

<br>

I choose RDBMS when relationships and transactions are important. I choose NoSQL for flexible data.

---

#### 3. Explain the differences between SQL and MySQL?

SQL stands for Structured Query Language. It is a language used to communicate with relational databases. We use SQL commands like SELECT, INSERT, UPDATE, and DELETE to manage data.
<br>
MySQL is a Relational Database Management System. It is software used to store, manage, and retrieve data in tables. We use SQL to interact with MySQL.

---

#### 4. What are a table, a row and a column?

A table is a structure in a relational database that stores data in rows and columns.
<br>
A row represents a single record in a table. For example, one user's complete information is stored in one row.
<br>
A column represents a particular field or attribute of the data. For example, id, name, and email are columns in a users table.

---

#### 5. What is storage engine? What are the different storage engines available in MySQL?

A storage engine is a component of MySQL that determines how data is stored, retrieved, and managed in database tables. MySQL provides different storage engines, such as: InnoDB, MyISAM, MEMORY, CSV and ARCHIVE.

---

#### 6. What is a schema?

A schema is the logical structure or blueprint of a database. It defines how data is organized, including tables, columns, data types, primary keys, foreign keys, and relationships between tables.

---

#### 7. What are the SQL categories?

SQL commands are divided into five main categories:

1. DDL (Data Definition Language): Used to define or modify database structures.
2. DML (Data Manipulation Language): Used to insert, update, and delete data.
3. DQL (Data Query Language): Used to retrieve data from the database.
4. DCL (Data Control Language): Used to manage database permissions.
5. TCL (Transaction Control Language): Used to manage transactions.

---

#### 8. DELETE vs TRUNCATE vs DROP: what is the difference?

1. DELETE: Removes specific rows or all rows from a table. We can use the WHERE clause to delete specific records. It is a DML command.
2. TRUNCATE: Removes all rows from a table but keeps the table structure. We cannot use the WHERE clause with it. It is a DDL command.
3. DROP: Removes the complete table, including its data and structure. It is also a DDL command.

---

#### 9. What are the different data types available in MySQL?

MySQL provides different data types to define what kind of data a column can store.
<br>
The main categories are:

1. **Numeric Types:** Used to store numbers. Examples: INT, BIGINT, FLOAT, DOUBLE, and DECIMAL.
2. **String Types:** Used to store text and characters. Examples: CHAR, VARCHAR, and TEXT.
3. **Date and Time Types:** Used to store date and time values. Examples: DATE, TIME, DATETIME, TIMESTAMP, and YEAR.
4. **Boolean Type:** Used to represent true or false values. In MySQL, BOOLEAN is an alias for TINYINT(1).
5. **Other Types:** MySQL also provides JSON, BLOB, ENUM, and SET.

---

#### 10. CHAR vs VARCHAR: what is the difference?

CHAR is a fixed-length data type. It reserves a fixed amount of space for the defined length and uses padding spaces for shorter values.
<br>
VARCHAR is a variable-length data type. It stores values according to their actual length.

---

#### 11. DATETIME vs TIMESTAMP: what is the difference?

Both DATETIME and TIMESTAMP are used to store date and time in MySQL.
<br>
The main difference is that DATETIME stores the date and time as it is, while TIMESTAMP converts the value according to the timezone.

---

#### 12. What is NULL? How is it different from 0 and an empty string, and how do you check for it?

NULL represents a missing or unknown value in a database.
<br>
It is different from zero and an empty string. Zero is an actual numeric value, an empty string means blank text, and NULL means the value is missing or unknown.
<br>
In SQL, we use IS NULL to check for NULL values and IS NOT NULL to check for non-NULL values.

---

#### 13. How do aggregate functions behave with NULL?

In MySQL, most aggregate functions ignore NULL values and perform calculations only on non-NULL values.
<br>
For example, SUM, AVG, MIN, and MAX ignore NULL values.

---

#### 14. Explain the main difference between FLOAT and DOUBLE?

FLOAT and DOUBLE are both used to store decimal numbers in MySQL. The main difference is precision and storage size.
<br>
FLOAT uses 4 bytes and provides around 7 digits of precision. DOUBLE uses 8 bytes and provides around 15 to 16 digits of precision.

---

#### 15. What is a primary key?

A primary key is a column or combination of columns that uniquely identifies each record in a table. It has two main properties: it cannot contain duplicate values and it cannot contain NULL values.

---

#### 16. What is a composite key?

A composite key is a key that consists of two or more columns used together to uniquely identify a record in a table.
<br>
We use it when a single column cannot uniquely identify a record.
<br>
For example, in a student_courses table, student_id and course_id together can uniquely identify each enrollment.

---

#### 17. What is a foreign key?

A foreign key is a column that creates a relationship between two tables. It usually references the primary key of another table.

---

#### 18. What is unique key?

A unique key is a constraint that prevents duplicate values in a column.

---

#### 19. What are candidate, alternate and surrogate keys?

Candidate Key: A candidate key is a column or combination of columns that can uniquely identify each record in a table.
<br>
Alternate Key: When we select one candidate key as the primary key, the remaining candidate keys are called alternate keys.
<br>
Surrogate Key: A surrogate key is an artificially generated key used to uniquely identify records, such as an auto-increment ID.

---

#### 20. Surrogate key vs natural key: What is difference?

A natural key is a key that comes from real-world data and naturally identifies a record, such as an email address or passport number.
<br>
A surrogate key is an artificially generated ID used to identify a record, such as an auto-increment ID.

---

#### 21. What constraints are available in MySQL?

Constraints are rules applied to table columns to maintain data accuracy and integrity. The commonly used constraints in MySQL are:

1. NOT NULL: Prevents NULL values.
2. UNIQUE: Prevents duplicate values.
3. PRIMARY KEY: Uniquely identifies each record.
4. FOREIGN KEY: Creates relationships between tables.
5. CHECK: Ensures that values satisfy a specific condition.
6. DEFAULT: Assigns a default value when no value is provided.

---

#### 22. What are the cascading rules? and when do you use each.

Cascading rules define what happens to child records when a parent record is updated or deleted.

1. CASCADE: Automatically deletes or updates related child records.
2. SET NULL: Sets the foreign key in child records to NULL.
3. RESTRICT: Prevents deleting or updating a parent record if related child records exist.
4. NO ACTION: In MySQL InnoDB, it works like RESTRICT.

For example, I use CASCADE when child records depend completely on the parent, SET NULL when I want to keep child records, and RESTRICT when I want to protect important related data.

---

#### 23. What is relationship in SQL? Where does the foreign key go in each case?

A relationship in SQL defines how two tables are connected using keys. There are four main types of relationships:

1. One-to-One: One record in a table is related to one record in another table. The foreign key is usually placed in the dependent table, with a UNIQUE constraint.
2. One-to-Many: One record in a table can be related to multiple records in another table. The foreign key is placed on the many side, also called the child table.
3. Many-to-One: Many records in a table can be related to only one record in another table. The foreign key is placed on the many side, also called the child table.
4. Many-to-Many: Multiple records in one table can be related to multiple records in another table. We create a separate junction table containing foreign keys from both tables.

---

#### 24. What is CRUD, and what is the difference between INSERT, UPDATE and DELETE?

CRUD stands for Create, Read, Update, and Delete. These are the four basic operations used to manage data in a database.

1. INSERT is used to add new records.
2. SELECT is used to retrieve existing records.
3. UPDATE is used to modify existing records.
4. DELETE is used to remove records.

---

#### 25. How does NOW() differ from CURRENT_DATE()?

The NOW() function returns the current date and time, including hours, minutes and seconds, whereas CURRENT_DATE() returns only the current date.

---

#### 26. What is ORDER BY, LIMIT and OFFSET?

ORDER BY is used to sort records in ascending or descending order. LIMIT specifies the maximum number of records to return. OFFSET specifies how many records to skip before returning the result.

---

#### 27. What does DISTINCT do? What is the difference between COUNT(\*), COUNT(column) and COUNT(DISTINCT column)?

DISTINCT is used to remove duplicate values from the query result. It returns only unique values.

There are three common ways to use COUNT:

1. COUNT(\*) counts all rows, including rows containing NULL values.
2. COUNT(column) counts only non-NULL values in that column.
3. COUNT(DISTINCT column) counts only unique, non-NULL values in that column.

---

#### 28. What does GROUP BY do?

GROUP BY is used to group rows that have the same values in one or more columns. It is commonly used with aggregate functions like COUNT, SUM, AVG, MIN, and MAX

---

#### 29. WHERE vs HAVING: what is the difference? Can you use an aggregate function in WHERE?

WHERE and HAVING are both used to filter data, but they work at different stages.

- WHERE filters individual rows before grouping.
- HAVING filters groups after GROUP BY.

We cannot directly use aggregate functions like COUNT(), SUM(), or AVG() in the WHERE clause because aggregation happens after row filtering.

---

#### 30. What is the logical order of SQL execution?

The logical execution order of SQL is different from the order in which we write a query.

The general logical execution order is:

1. FROM – Selects the source table.
2. JOIN / ON – Joins tables using the join condition.
3. WHERE – Filters individual rows.
4. GROUP BY – Groups rows.
5. HAVING – Filters groups.
6. SELECT – Selects the required columns and expressions.
7. DISTINCT – Removes duplicate rows.
8. ORDER BY – Sorts the result.
9. LIMIT / OFFSET – Limits the result and skips rows.

---

#### 31. Why can't you use a column alias in WHERE, but can in ORDER BY?

We cannot generally use a column alias in WHERE because WHERE is logically executed before SELECT. so it is not available when WHERE is executed. ORDER BY is executed after SELECT, so the alias is available there.

---

#### 32. How does CASE work?

CASE is used to apply conditional logic in SQL. It works like if-else statements in Java.

---

#### 33. What is the difference between IFNULL, COALESCE and NULLIF?

IFNULL, COALESCE, and NULLIF are SQL functions used to handle NULL values, but they work differently.

1. IFNULL(): It takes two arguments. If the first value is NULL, it returns the second value. Otherwise, it returns the first value.
2. COALESCE(): It takes multiple arguments and returns the first non-NULL value.
3. NULLIF(): It compares two values. If both values are equal, it returns NULL. Otherwise, it returns the first value.

---

#### 34. What is a JOIN, and why do we need it?

A JOIN is used to combine data from two or more tables based on a related column. We need JOIN because data is usually stored in multiple related tables in a database. and we need to combine them into a single result table.

---

#### 35. What is the difference between INNER JOIN, LEFT JOIN and RIGHT JOIN?

The main difference between INNER JOIN, LEFT JOIN, and RIGHT JOIN is how they handle unmatched rows.

1. INNER JOIN returns only matching rows from both tables.
2. LEFT JOIN returns all rows from the left table and matching rows from the right table. If there is no match, it returns NULL for right table columns.
3. RIGHT JOIN returns all rows from the right table and matching rows from the left table. If there is no match, it returns NULL for left table columns.

We use INNER JOIN when we need only matching records, and LEFT or RIGHT JOIN when we also need unmatched records from one table.

---

#### 36. Does MySQL support FULL OUTER JOIN?

No, MySQL does not directly support FULL OUTER JOIN. However, we can achieve the same result using LEFT JOIN and RIGHT JOIN with UNION.
<br>
LEFT JOIN returns all rows from the left table, and RIGHT JOIN returns all rows from the right table. UNION combines both results and removes duplicate rows.
<br>
This gives us the result of a FULL OUTER JOIN.

---

#### 37. What is a CROSS JOIN? and when do you use it?

A CROSS JOIN combines every row of the first table with every row of the second table. We use CROSS JOIN when we need all possible combinations, such as generating different product color and size combinations. Unlike other joins, CROSS JOIN does not require a matching condition.

---

#### 38. What is a SELF JOIN?

A SELF JOIN is a join in which a table is joined with itself. We use it when we need to find relationships between rows of the same table.

---

#### 39. How do you join more than two tables?

We can join more than two tables by using multiple JOIN statements in a single SQL query.

---

#### 40. What is the difference between UNION and UNION ALL?

UNION and UNION ALL are used to combine the results of multiple SELECT queries. The main difference is that UNION removes duplicate rows, while UNION ALL keeps duplicate rows. UNION ALL is generally faster because it does not need to remove duplicates.

---

#### 41. What are INTERSECT and EXCEPT?

INTERSECT and EXCEPT are SQL set operators. INTERSECT returns only the rows that are common in both both. EXCEPT returns rows from the first table that are not present in the second table.

---

#### 42. What is Join Fetch?

JOIN FETCH is a JPQL feature used to fetch an entity along with its associated entities in a single query.
