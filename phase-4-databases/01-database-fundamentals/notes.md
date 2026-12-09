# Database Fundamentals: Notes

**Topics covered:**

1. What is a Database and DBMS
2. RDBMS vs NoSQL (overview)
3. Tables, Rows, Columns
4. MySQL Installation and Workbench
5. SQL Categories (DDL, DML, DQL, DCL, TCL)
6. Creating Database and Tables
7. SQL Data Types
8. NULL and Its Behavior

---

## 1. What is a Database and DBMS

### Data vs Database

| Term         | Matlab                                                                                         | Example                  |
| ------------ | ---------------------------------------------------------------------------------------------- | ------------------------ |
| **Data**     | Kachhi jaankari (raw facts)                                                                    | "Aditya", 21, "Jaipur"   |
| **Database** | Organized tareeke se store kiya hua data, jisse aasani se search, update aur manage kar sakein | Students ka poora record |

### Hum database kyu use karte hain, file kyu nahi?

Agar hum data ko normal files (Excel, text file) me rakhein, toh problems aati hain:

| Problem               | Explanation                                                |
| --------------------- | ---------------------------------------------------------- |
| **Data redundancy**   | Same data kai jagah repeat hota hai                        |
| **Inconsistency**     | Ek jagah update kiya, doosri jagah purana reh gaya         |
| **Search slow**       | Lakhon records me kuch dhundhna mushkil                    |
| **Concurrency**       | Kai log ek saath file edit karein toh data bigad sakta hai |
| **Security**          | Kisko kya dekhna hai ye control karna mushkil              |
| **Integrity**         | Galat data (jaise age = -5) rokne ka tareeka nahi          |
| **Backup / recovery** | Crash hone par data wapas laana mushkil                    |

Database in sab problems ko solve karta hai.

### DBMS kya hai?

**DBMS** (Database Management System) ek **software** hai jo database ko **banata, store karta, manage karta aur access karne deta hai.**

```
User / Application  ──►  DBMS (MySQL)  ──►  Database (data files)
```

Hum database se seedha baat nahi karte. **DBMS ke through** karte hain.

### DBMS ke kaam

| Kaam                     | Matlab                                      |
| ------------------------ | ------------------------------------------- |
| Data store karna         | Data ko organized tarike se rakhna          |
| Data retrieve karna      | Query se data nikalna                       |
| Data update / delete     | Data me badlav                              |
| Security                 | Kaun kya kar sakta hai (users, permissions) |
| Concurrency control      | Kai users ek saath kaam karein              |
| Backup aur recovery      | Data safe rakhna                            |
| Integrity maintain karna | Rules lagana (constraints)                  |

### Popular DBMS

| Type       | Examples                              |
| ---------- | ------------------------------------- |
| Relational | MySQL, PostgreSQL, Oracle, SQL Server |
| NoSQL      | MongoDB, Redis, Cassandra             |

---

## 2. RDBMS vs NoSQL (overview)

### RDBMS (Relational DBMS)

Data **tables** (rows aur columns) me store hota hai, aur tables ke beech **relationships** hoti hain. Query ke liye **SQL** use hota hai.

```
students table              courses table
┌────┬────────┐             ┌────┬──────────┐
│ id │ name   │             │ id │ title    │
├────┼────────┤             ├────┼──────────┤
│ 1  │ Aditya │ ◄──related──│ 1  │ Java     │
└────┴────────┘             └────┴──────────┘
```

Examples: MySQL, PostgreSQL, Oracle.

### NoSQL

Data **tables me nahi**, kisi aur format me store hota hai. Schema flexible hota hai. "NoSQL" ka matlab aksar "Not Only SQL".

| NoSQL type        | Kaise store karta hai | Example   |
| ----------------- | --------------------- | --------- |
| **Document**      | JSON jaise documents  | MongoDB   |
| **Key-Value**     | Key aur uski value    | Redis     |
| **Column-family** | Columns ke groups     | Cassandra |
| **Graph**         | Nodes aur edges       | Neo4j     |

### Comparison

| Point               | RDBMS (SQL)                                             | NoSQL                                             |
| ------------------- | ------------------------------------------------------- | ------------------------------------------------- |
| Data ka format      | Tables (rows, columns)                                  | Documents, key-value, graph, etc.                 |
| Schema              | **Fixed** (pehle se decide)                             | **Flexible**                                      |
| Relationships       | Strong (foreign keys, joins)                            | Kam ya alag tareeke se                            |
| Query language      | SQL                                                     | Alag-alag (MongoDB ka apna)                       |
| Transactions (ACID) | Strong support                                          | Alag-alag (kuch me limited)                       |
| Scaling             | Mostly vertical (bada server)                           | Mostly horizontal (kai servers)                   |
| Kab use karein      | Structured data, relations zaruri (banking, e-commerce) | Flexible ya bahut bada data (logs, chat, caching) |

**Simple rule:** Zyada tar business applications ke liye **RDBMS (MySQL)** sahi hai. NoSQL tab jab data ka structure badalta rehta ho ya bahut bade scale ki zarurat ho. Real projects me aksar **dono saath** use hote hain.

---

## 3. Tables, Rows, Columns

### Table

**Table** me data **rows aur columns** ke form me store hota hai. Ek table ek **entity** ko represent karta hai (jaise students, orders).

### Example: `students` table

```
                    Columns (attributes)
              ┌────────┬──────────┬─────┬──────────┐
              │ id     │ name     │ age │ city     │   ← header (column names)
              ├────────┼──────────┼─────┼──────────┤
   Row 1 ──►  │ 1      │ Aditya   │ 21  │ Jaipur   │
   Row 2 ──►  │ 2      │ Rahul    │ 22  │ Delhi    │
   Row 3 ──►  │ 3      │ Priya    │ 20  │ Mumbai   │
              └────────┴──────────┴─────┴──────────┘
```

### Terms

| Term       | Matlab                               | Doosra naam      |
| ---------- | ------------------------------------ | ---------------- |
| **Table**  | Data ka collection                   | Relation         |
| **Row**    | Ek poora record (ek student)         | Record, Tuple    |
| **Column** | Ek property (name, age)              | Field, Attribute |
| **Cell**   | Ek row aur column ka milan, ek value | Value            |

### Important baatein

| Baat                                        | Explanation                           |
| ------------------------------------------- | ------------------------------------- |
| Har **row** ek alag cheez ka data hai       | Ek row = ek student                   |
| Har **column** ka ek **data type** hota hai | `age` me sirf numbers                 |
| Column ke naam **unique** hote hain         | Ek table me do `name` columns nahi    |
| Rows ka **order fixed nahi** maana jaata    | Order chahiye toh `ORDER BY` use karo |

### Database, table, row ka hierarchy

```
MySQL Server
   └── Database (jaise college_db)
          └── Table (students, courses)
                 └── Row (ek record)
                        └── Column values
```

---

## 4. MySQL Installation and Workbench

### MySQL aur Workbench kya hain

| Cheez                         | Kya hai                                                                               |
| ----------------------------- | ------------------------------------------------------------------------------------- |
| **MySQL Server**              | Asli database software jo data store karta hai aur background me chalta hai           |
| **MySQL Workbench**           | Ek **GUI tool**, jisse hum MySQL se connect karke queries likhte aur data dekhte hain |
| **MySQL command line client** | Terminal se MySQL use karne ka tareeka                                                |

```
Workbench (tool)  ──connect──►  MySQL Server (port 3306)  ──►  Databases
```

### Installation ke steps (Windows)

1. **MySQL Community Edition** (free) ka **MySQL Installer** official MySQL website se download karo.
2. Installer chalao aur setup type chuno: **Developer Default** (isme Server aur Workbench dono aa jaate hain).
3. Installation complete karo.
4. **Root password** set karo. **Ye password yaad rakho**, ye bahut zaruri hai.
5. Port wahi rehne do: **3306** (MySQL ka default).
6. MySQL ko **Windows Service** ki tarah chalne do, taaki system start hote hi chal jaaye.

### Important details

| Cheez      | Default                      |
| ---------- | ---------------------------- |
| Port       | **3306**                     |
| Admin user | **root**                     |
| Host       | **localhost** (apni machine) |

### Workbench se connect karna

1. Workbench kholo. Home screen pe **"MySQL Connections"** me ek connection dikhega (`Local instance MySQL`).
2. Us par double click karo.
3. **Root password** daalo.
4. Connect ho jaane par **SQL Editor** khulega.

### Workbench ke main hisse

| Hissa                    | Kaam                                                  |
| ------------------------ | ----------------------------------------------------- |
| **Schemas panel** (left) | Saare databases (schemas) aur unke tables dikhata hai |
| **SQL Editor** (beech)   | Yahan queries likhte hain                             |
| **Run button (⚡)**      | Query chalane ke liye (ya `Ctrl + Enter`)             |
| **Result grid** (neeche) | Query ka output dikhata hai                           |
| **Output panel**         | Query chali ya error aaya, wo dikhata hai             |

_(MySQL me **schema** aur **database** ka matlab ek hi hota hai.)_

### Pehli query chalake dekho

```sql
SELECT VERSION();
```

Agar MySQL ka version dikh gaya, toh installation sahi hai.

### Command line se connect karna (optional)

```
mysql -u root -p
```

Phir password daalo. Prompt `mysql>` aa jaayega. Band karne ke liye `exit`.

### Common problems

| Problem                         | Wajah / Fix                                                        |
| ------------------------------- | ------------------------------------------------------------------ |
| Workbench connect nahi ho raha  | MySQL service chal nahi rahi. Services me jaake `MySQL` start karo |
| `Access denied for user 'root'` | Galat password                                                     |
| Port 3306 already in use        | Koi aur MySQL ya app us port pe hai                                |
| Password bhool gaye             | Reset karna padta hai. Isliye install ke waqt hi note kar lo       |

**Tip:** Practice ke liye `root` theek hai, par real project me alag user banate hain (jo baad me Users aur Privileges me aayega).

---

## 5. SQL Categories (DDL, DML, DQL, DCL, TCL)

**SQL** (Structured Query Language) database se baat karne ki language hai. SQL ke commands **5 categories** me baante jaate hain.

```
SQL Commands
   ├── DDL  (structure banana)
   ├── DML  (data badalna)
   ├── DQL  (data padhna)
   ├── DCL  (permissions)
   └── TCL  (transactions)
```

### DDL: Data Definition Language

Database aur table ka **structure** banata ya badalta hai.

| Command    | Kaam                                                    |
| ---------- | ------------------------------------------------------- |
| `CREATE`   | Naya database ya table banana                           |
| `ALTER`    | Table ka structure badalna (column add, change)         |
| `DROP`     | Table ya database **poora hata dena**                   |
| `TRUNCATE` | Table ka **saara data** hata dena (structure rehta hai) |
| `RENAME`   | Naam badalna                                            |

```sql
CREATE TABLE students (id INT, name VARCHAR(50));
ALTER TABLE students ADD age INT;
DROP TABLE students;
```

### DML: Data Manipulation Language

Table ke andar ke **data** ko badalta hai.

| Command  | Kaam                |
| -------- | ------------------- |
| `INSERT` | Naya data daalna    |
| `UPDATE` | Purana data badalna |
| `DELETE` | Data hataana        |

```sql
INSERT INTO students VALUES (1, 'Aditya', 21);
UPDATE students SET age = 22 WHERE id = 1;
DELETE FROM students WHERE id = 1;
```

### DQL: Data Query Language

Data ko **padhne** (retrieve) ke liye.

| Command  | Kaam         |
| -------- | ------------ |
| `SELECT` | Data nikalna |

```sql
SELECT * FROM students;
```

_(Kuch log `SELECT` ko DML me hi ginte hain. Dono tareeke chalte hain.)_

### DCL: Data Control Language

**Permissions** (access control).

| Command  | Kaam                    |
| -------- | ----------------------- |
| `GRANT`  | User ko permission dena |
| `REVOKE` | Permission wapas lena   |

```sql
GRANT SELECT ON college_db.* TO 'user1'@'localhost';
REVOKE SELECT ON college_db.* FROM 'user1'@'localhost';
```

### TCL: Transaction Control Language

**Transactions** ko control karta hai (DML ke changes ko save ya wapas lena).

| Command     | Kaam                               |
| ----------- | ---------------------------------- |
| `COMMIT`    | Changes permanently save           |
| `ROLLBACK`  | Changes wapas (undo)               |
| `SAVEPOINT` | Transaction ke beech ek checkpoint |

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;
COMMIT;
```

_(Transactions ki detail aage ke section me aayegi.)_

### Ek table me sab

| Category | Poora naam          | Kaam         | Commands                              |
| -------- | ------------------- | ------------ | ------------------------------------- |
| **DDL**  | Data Definition     | Structure    | CREATE, ALTER, DROP, TRUNCATE, RENAME |
| **DML**  | Data Manipulation   | Data badalna | INSERT, UPDATE, DELETE                |
| **DQL**  | Data Query          | Data padhna  | SELECT                                |
| **DCL**  | Data Control        | Permissions  | GRANT, REVOKE                         |
| **TCL**  | Transaction Control | Transactions | COMMIT, ROLLBACK, SAVEPOINT           |

### Ek important baat

MySQL me **DDL commands (CREATE, ALTER, DROP, TRUNCATE) apne aap commit ho jaate hain**, matlab unhe `ROLLBACK` se wapas nahi kar sakte. Isliye `DROP` aur `TRUNCATE` bahut dhyan se chalao.

### DELETE vs TRUNCATE vs DROP (aksar confusion hota hai)

|                       | DELETE                               | TRUNCATE        | DROP                            |
| --------------------- | ------------------------------------ | --------------- | ------------------------------- |
| Category              | DML                                  | DDL             | DDL                             |
| Kya hatata hai        | Chuni hui rows (`WHERE` se) ya saari | **Saari rows**  | **Poora table** (structure bhi) |
| `WHERE` lag sakta hai | Haan                                 | Nahi            | Nahi                            |
| Rollback              | Ho sakta hai (transaction me)        | Nahi            | Nahi                            |
| Structure             | Bacha rehta hai                      | Bacha rehta hai | Chala jaata hai                 |
| Speed                 | Slow                                 | Fast            | Fast                            |

---

## 6. Creating Database and Tables

### Database banana

```sql
CREATE DATABASE college_db;
```

`IF NOT EXISTS` lagane se error nahi aata agar database pehle se hai:

```sql
CREATE DATABASE IF NOT EXISTS college_db;
```

### Database se jude commands

| Command                     | Kaam                                               |
| --------------------------- | -------------------------------------------------- |
| `SHOW DATABASES;`           | Saare databases ki list                            |
| `USE college_db;`           | Is database ko use karo (ab saari queries isi par) |
| `SELECT DATABASE();`        | Abhi kaunsa database chuna hai                     |
| `DROP DATABASE college_db;` | Database **poora hata do** (saare tables ke saath) |

**Dhyan:** Table banane se pehle `USE database_name;` zaruri hai, warna error aayega (_No database selected_).

### Table banana

```sql
CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    age INT,
    city VARCHAR(50) DEFAULT 'Jaipur',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Syntax samjho

```
CREATE TABLE table_name (
    column_name  data_type  constraints,
    column_name  data_type  constraints,
    ...
);
```

| Part               | Matlab                                    |
| ------------------ | ----------------------------------------- |
| `id INT`           | Column ka naam aur uska data type         |
| `PRIMARY KEY`      | Ye column har row ko unique pehchanta hai |
| `AUTO_INCREMENT`   | Number apne aap 1, 2, 3... badhta hai     |
| `NOT NULL`         | Is column me khaali (NULL) nahi chalega   |
| `UNIQUE`           | Is column me value repeat nahi ho sakti   |
| `DEFAULT 'Jaipur'` | Value na do toh ye default value lagegi   |

_(Constraints ki poori detail agle section "Keys, Constraints" me aayegi.)_

### Table se jude commands

| Command                                    | Kaam                                      |
| ------------------------------------------ | ----------------------------------------- |
| `SHOW TABLES;`                             | Database ke saare tables                  |
| `DESCRIBE students;` (ya `DESC students;`) | Table ka structure (columns, types, keys) |
| `SHOW CREATE TABLE students;`              | Table banane ki poori query               |
| `DROP TABLE students;`                     | Table hata do                             |
| `DROP TABLE IF EXISTS students;`           | Agar hai toh hata do, error nahi          |

### Table me data daalna aur dekhna

```sql
INSERT INTO students (name, email, age)
VALUES ('Aditya', 'aditya@example.com', 21);

SELECT * FROM students;
```

Output:

```
┌────┬────────┬────────────────────┬─────┬────────┬─────────────────────┐
│ id │ name   │ email              │ age │ city   │ created_at          │
├────┼────────┼────────────────────┼─────┼────────┼─────────────────────┤
│ 1  │ Aditya │ aditya@example.com │ 21  │ Jaipur │ 2026-12-09 10:30:00 │
└────┴────────┴────────────────────┴─────┴────────┴─────────────────────┘
```

`id`, `city` aur `created_at` humne nahi diye, par `AUTO_INCREMENT` aur `DEFAULT` ne apne aap bhar diye.

### Naming ki achhi aadatein

| Rule                                    | Example                               |
| --------------------------------------- | ------------------------------------- |
| Lowercase aur underscore                | `student_courses`, `created_at`       |
| Table naam me plural ya meaningful naam | `students`, `orders`                  |
| Space ya special character mat do       | `first name` galat, `first_name` sahi |
| SQL keyword ko naam mat banao           | `order`, `group` jaise naam se bacho  |

### Dhyan rakhne wali baatein

| Baat                                                                 | Explanation                                                    |
| -------------------------------------------------------------------- | -------------------------------------------------------------- |
| SQL keywords **case-insensitive** hain                               | `select` aur `SELECT` same. Par convention: keywords UPPERCASE |
| Har statement ke end me **`;`**                                      | Warna kai statements ek saath chalane me dikkat                |
| Table aur database ke naam Linux pe **case-sensitive** ho sakte hain | Windows pe nahi. Isliye hamesha lowercase rakho                |
| MySQL ka default engine **InnoDB** hai                               | Ye transactions aur foreign keys support karta hai             |

---

## 7. SQL Data Types

Har column ka ek **data type** hota hai, jo batata hai ki us column me **kis tarah ka data** jaa sakta hai. Sahi type chunne se **storage kam lagta hai, query tez hoti hai aur galat data rukta hai.**

### 1. Numeric types

**Integer (poore numbers):**

| Type       | Size    | Range (signed)                | Kab use karein                       |
| ---------- | ------- | ----------------------------- | ------------------------------------ |
| `TINYINT`  | 1 byte  | -128 se 127                   | Chhote numbers (age ya flag)         |
| `SMALLINT` | 2 bytes | -32,768 se 32,767             | Chhote counts                        |
| `INT`      | 4 bytes | ~ -2.1 billion se 2.1 billion | **Sabse common** (id, age, quantity) |
| `BIGINT`   | 8 bytes | Bahut bada                    | Bahut bade ids, counters             |

`UNSIGNED` lagane se sirf positive numbers chalte hain, range doguni ho jaati hai:

```sql
age TINYINT UNSIGNED   -- 0 se 255
```

**Decimal (point wale numbers):**

| Type            | Matlab                                                        | Kab use karein                                 |
| --------------- | ------------------------------------------------------------- | ---------------------------------------------- |
| `DECIMAL(p, s)` | **Exact** value. `p` = kul digits, `s` = point ke baad digits | **Paisa / price** (`DECIMAL(10,2)`)            |
| `FLOAT`         | Approximate, 4 bytes                                          | Scientific values jahan thodi galti chalti hai |
| `DOUBLE`        | Approximate, 8 bytes                                          | Zyada precision wala approximate               |

```sql
price DECIMAL(10, 2)   -- jaise 99999999.99 tak
```

**Paisa ke liye hamesha `DECIMAL`.** `FLOAT` aur `DOUBLE` me thodi rounding ki galti aati hai (jaise 0.1 + 0.2 exactly 0.3 nahi aata).

### 2. String types

| Type            | Matlab                                                  | Kab use karein                                      |
| --------------- | ------------------------------------------------------- | --------------------------------------------------- |
| `CHAR(n)`       | **Fixed length** (hamesha `n` characters ki jagah)      | Fixed length data (country code `IN`, gender `M/F`) |
| `VARCHAR(n)`    | **Variable length** (max `n`, utna hi space jitna data) | **Sabse common** (name, email, city)                |
| `TEXT`          | Bahut lamba text                                        | Description, comments, blog                         |
| `ENUM('a','b')` | Pehle se tay values me se ek                            | Status (`'PENDING','PAID'`)                         |

**CHAR vs VARCHAR:**

|                      | CHAR(10)                       | VARCHAR(10)                              |
| -------------------- | ------------------------------ | ---------------------------------------- |
| "Hi" store karne par | 10 bytes jagah (baaki padding) | Sirf utna jitna zaruri (2 + length byte) |
| Length               | Fixed                          | Variable                                 |
| Best for             | Hamesha same length ka data    | Alag-alag length ka data                 |

### 3. Date and Time types

| Type        | Format                | Kya store karta hai                                   |
| ----------- | --------------------- | ----------------------------------------------------- |
| `DATE`      | `YYYY-MM-DD`          | Sirf date (birth date)                                |
| `TIME`      | `HH:MM:SS`            | Sirf time                                             |
| `DATETIME`  | `YYYY-MM-DD HH:MM:SS` | Date aur time dono                                    |
| `TIMESTAMP` | `YYYY-MM-DD HH:MM:SS` | Date aur time, **timezone ke saath convert hota hai** |
| `YEAR`      | `YYYY`                | Sirf saal                                             |

**DATETIME vs TIMESTAMP:**

|          | DATETIME                   | TIMESTAMP                                              |
| -------- | -------------------------- | ------------------------------------------------------ |
| Range    | 1000 se 9999 saal          | 1970 se 2038 tak                                       |
| Timezone | Jaisa daala waisa store    | UTC me store, session timezone ke hisaab se dikhta hai |
| Use      | Bhavishya ya door ki dates | `created_at`, `updated_at` jaise tracking              |

```sql
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
```

### 4. Boolean

MySQL me alag `BOOLEAN` type nahi hota. `BOOLEAN` likhne par wo asal me **`TINYINT(1)`** ban jaata hai.

```sql
is_active BOOLEAN DEFAULT TRUE
```

| Value            | Matlab |
| ---------------- | ------ |
| `0` (ya `FALSE`) | False  |
| `1` (ya `TRUE`)  | True   |

### Ek poora example

```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    stock INT DEFAULT 0,
    country_code CHAR(2),
    status ENUM('ACTIVE', 'INACTIVE') DEFAULT 'ACTIVE',
    is_featured BOOLEAN DEFAULT FALSE,
    manufactured_on DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Data type chunne ke rules

| Rule                                   | Explanation                                                                 |
| -------------------------------------- | --------------------------------------------------------------------------- |
| **Sabse chhota sahi type** chuno       | Age ke liye `BIGINT` nahi, `TINYINT UNSIGNED`                               |
| **Paisa = DECIMAL**                    | `FLOAT` nahi                                                                |
| **Name, email = VARCHAR**              | Sahi length do (jaise 50, 100)                                              |
| **Date = DATE / DATETIME / TIMESTAMP** | String me date mat rakho, warna sort aur filter galat                       |
| **Phone number = VARCHAR**             | Number nahi, kyunki leading zero ya `+91` aata hai aur uspe math nahi karte |
| **Boolean = BOOLEAN (TINYINT(1))**     | 0 ya 1                                                                      |

### Java ke saath mapping (Spring Boot / JPA ke liye)

| SQL type                 | Java type             |
| ------------------------ | --------------------- |
| `INT`                    | `int` / `Integer`     |
| `BIGINT`                 | `long` / `Long`       |
| `VARCHAR`, `TEXT`        | `String`              |
| `DECIMAL`                | `BigDecimal`          |
| `BOOLEAN`                | `boolean` / `Boolean` |
| `DATE`                   | `LocalDate`           |
| `DATETIME` / `TIMESTAMP` | `LocalDateTime`       |

---

## 8. NULL and Its Behavior

### NULL kya hai?

**NULL** ka matlab hai: **value maujood nahi hai ya pata nahi hai** (missing / unknown).

| NULL ye **nahi** hai | Matlab                                    |
| -------------------- | ----------------------------------------- |
| `0`                  | Zero ek actual number hai                 |
| `''` (empty string)  | Empty string ek actual (khaali) value hai |
| `'NULL'` (text)      | Ye bas ek string hai                      |

**Example:** Ek student ka `phone` NULL hai, matlab uska phone number **pata nahi / diya nahi gaya**. Ye "phone number hai hi nahi" ya "0" se alag baat hai.

### NULL ke saath comparison (sabse badi galti yahan hoti hai)

NULL kisi bhi value ke barabar **nahi hota, apne aap ke barabar bhi nahi.** `=` ya `!=` se NULL ko check nahi kar sakte.

```sql
SELECT * FROM students WHERE phone = NULL;     -- GALAT (kuch nahi milega)
SELECT * FROM students WHERE phone IS NULL;    -- SAHI
SELECT * FROM students WHERE phone IS NOT NULL;  -- SAHI
```

Kyunki `NULL = NULL` ka result **TRUE nahi, UNKNOWN** hota hai.

### Three-valued logic

SQL me condition ke teen result ho sakte hain: **TRUE, FALSE, UNKNOWN.** `WHERE` sirf **TRUE** wali rows deta hai.

| Expression     | Result  |
| -------------- | ------- |
| `NULL = NULL`  | UNKNOWN |
| `NULL = 5`     | UNKNOWN |
| `NULL != 5`    | UNKNOWN |
| `NULL > 5`     | UNKNOWN |
| `NULL IS NULL` | TRUE    |
| `5 IS NULL`    | FALSE   |

### NULL ke saath calculation

NULL ke saath koi bhi arithmetic ya string operation karo, result **NULL** aata hai.

```sql
SELECT 10 + NULL;                    -- NULL
SELECT CONCAT('Hello ', NULL);       -- NULL
```

### Aggregate functions me NULL

Aggregate functions (`SUM`, `AVG`, `MIN`, `MAX`, `COUNT(column)`) **NULL values ko ignore** karte hain.

Table:

```
┌────┬────────┐
│ id │ salary │
├────┼────────┤
│ 1  │ 1000   │
│ 2  │ 2000   │
│ 3  │ NULL   │
└────┴────────┘
```

| Query           | Result | Kyu                              |
| --------------- | ------ | -------------------------------- |
| `COUNT(*)`      | 3      | Saari rows ginta hai             |
| `COUNT(salary)` | 2      | NULL wali row nahi ginta         |
| `SUM(salary)`   | 3000   | NULL ignore                      |
| `AVG(salary)`   | 1500   | (1000 + 2000) / **2**, 3 se nahi |

### NULL ko handle karne ke functions

| Function               | Kaam                           | Example                                         |
| ---------------------- | ------------------------------ | ----------------------------------------------- |
| `IFNULL(x, y)`         | `x` NULL ho toh `y` do         | `IFNULL(phone, 'N/A')`                          |
| `COALESCE(a, b, c...)` | Pehli **non-NULL** value do    | `COALESCE(mobile, phone, 'N/A')`                |
| `NULLIF(a, b)`         | `a = b` ho toh NULL, warna `a` | `NULLIF(x, 0)` (zero se divide bachane ke liye) |

```sql
SELECT name, IFNULL(phone, 'Not provided') AS phone FROM students;
```

### NOT IN aur NULL ka jaal

Agar `NOT IN` ki list me **ek bhi NULL** hai, toh result me **kuch bhi nahi** aata.

```sql
SELECT * FROM students WHERE id NOT IN (1, 2, NULL);   -- khaali result!
```

Isliye subquery me NULL ho sakta ho toh `NOT EXISTS` ya `IS NOT NULL` ka filter lagao.

### NULL aur sorting, grouping

| Cheez               | Behavior                                             |
| ------------------- | ---------------------------------------------------- |
| `ORDER BY col ASC`  | MySQL me NULL **sabse pehle** aate hain              |
| `ORDER BY col DESC` | NULL **sabse last** me                               |
| `GROUP BY`          | Saare NULL values **ek hi group** me gine jaate hain |
| `DISTINCT`          | NULL values ko **ek hi value** maana jaata hai       |

### NULL aur constraints

| Constraint    | NULL ke saath                                              |
| ------------- | ---------------------------------------------------------- |
| `NOT NULL`    | NULL **allow nahi**                                        |
| `PRIMARY KEY` | NULL **allow nahi**                                        |
| `UNIQUE`      | **Kai NULL allow** hain (har NULL ko alag maana jaata hai) |
| `DEFAULT`     | Value na dene par default lagti hai (NULL nahi)            |

### NULL kab use karein, kab nahi

| Use karo                               | Mat karo                                         |
| -------------------------------------- | ------------------------------------------------ |
| Value optional ho (middle name, phone) | Aisi cheez jo hamesha honi chahiye (name, email) |
| Value baad me aayegi (`delivered_at`)  | Jahan `0` ya `''` ka alag matlab ho              |

Jo column **hamesha** bharna zaruri hai, usse `NOT NULL` banao, taaki galat ya adhura data na jaaye.

### Java ke saath

JPA me NULL ho sakne wale column ke liye **wrapper types** (`Integer`, `Long`) use karo, `int` / `long` nahi, kyunki primitive type me `null` nahi ho sakta.

---

## Quick Revision (ek line me)

| Topic                      | Ek line me                                                                               |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| Database                   | Organized data, jise aasani se search aur manage kar sakein                              |
| DBMS                       | Software jo database banata aur manage karta hai (MySQL)                                 |
| File se behtar kyu         | Redundancy, security, concurrency, integrity, search                                     |
| RDBMS                      | Data tables me, fixed schema, SQL, relationships (MySQL, PostgreSQL)                     |
| NoSQL                      | Flexible schema, alag formats (document, key-value), bade scale ke liye (MongoDB, Redis) |
| Table / Row / Column       | Table = entity, Row = ek record, Column = ek property                                    |
| MySQL Server               | Asli database software, port **3306**, user **root**                                     |
| Workbench                  | MySQL ka GUI tool, queries likhne aur data dekhne ke liye                                |
| DDL                        | Structure: CREATE, ALTER, DROP, TRUNCATE                                                 |
| DML                        | Data: INSERT, UPDATE, DELETE                                                             |
| DQL                        | SELECT                                                                                   |
| DCL                        | Permissions: GRANT, REVOKE                                                               |
| TCL                        | Transactions: COMMIT, ROLLBACK, SAVEPOINT                                                |
| DELETE vs TRUNCATE vs DROP | Rows (WHERE ke saath) / saari rows / poora table                                         |
| Database banana            | `CREATE DATABASE`, phir `USE`                                                            |
| Table banana               | `CREATE TABLE name (column type constraints, ...)`                                       |
| INT, BIGINT                | Poore numbers                                                                            |
| DECIMAL                    | Exact decimals, **paisa ke liye**                                                        |
| CHAR vs VARCHAR            | Fixed length vs variable length                                                          |
| DATETIME vs TIMESTAMP      | Badi range, jaisa daala vs UTC, 2038 tak, tracking ke liye                               |
| BOOLEAN                    | MySQL me `TINYINT(1)`, 0 ya 1                                                            |
| NULL                       | Value missing / unknown, 0 ya empty string nahi                                          |
| NULL check                 | `IS NULL` / `IS NOT NULL`, `= NULL` nahi                                                 |
| NULL me calculation        | Result NULL                                                                              |
| Aggregates me NULL         | Ignore hote hain (`COUNT(*)` chhodke)                                                    |
| IFNULL / COALESCE          | NULL ki jagah default value                                                              |
| NOT IN aur NULL            | List me NULL ho toh koi row nahi aati                                                    |
