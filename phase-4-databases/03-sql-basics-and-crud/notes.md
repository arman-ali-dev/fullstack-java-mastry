# SQL Basics and CRUD: Notes

**Topics covered:**

1. INSERT, UPDATE, DELETE
2. SELECT, WHERE and Operators (AND, OR, IN, BETWEEN, LIKE, IS NULL)
3. ORDER BY, LIMIT, OFFSET
4. DISTINCT
5. Aggregate Functions (COUNT, SUM, AVG, MIN, MAX)
6. GROUP BY and HAVING
7. WHERE vs HAVING
8. Logical Order of SQL Execution
9. Common Functions (string, date, numeric, CASE, COALESCE, IFNULL)

---

## 0. Practice ke liye ye table pehle bana lo

Saare examples isi `employees` table pe hain. Workbench me chalao aur khud output dekho.

```sql
CREATE DATABASE IF NOT EXISTS company_db;
USE company_db;

CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    dept VARCHAR(30),
    salary INT,
    city VARCHAR(30),
    joined_on DATE,
    phone VARCHAR(15)
);

INSERT INTO employees (name, dept, salary, city, joined_on, phone) VALUES
('Aman',  'IT',    50000, 'Jaipur', '2022-01-10', '9999999999'),
('Riya',  'HR',    40000, 'Delhi',  '2021-06-15', NULL),
('Karan', 'IT',    60000, 'Jaipur', '2020-03-20', '8888888888'),
('Neha',  'Sales', 45000, 'Mumbai', '2023-02-01', NULL),
('Rahul', 'IT',    50000, 'Delhi',  '2022-09-12', '7777777777'),
('Priya', 'Sales', 55000, 'Jaipur', '2021-11-05', '6666666666'),
('Vikas', 'HR',    NULL,  'Jaipur', '2023-07-18', NULL);
```

Table me ye data hoga:

```
┌────┬───────┬───────┬────────┬────────┬────────────┬────────────┐
│ id │ name  │ dept  │ salary │ city   │ joined_on  │ phone      │
├────┼───────┼───────┼────────┼────────┼────────────┼────────────┤
│ 1  │ Aman  │ IT    │ 50000  │ Jaipur │ 2022-01-10 │ 9999999999 │
│ 2  │ Riya  │ HR    │ 40000  │ Delhi  │ 2021-06-15 │ NULL       │
│ 3  │ Karan │ IT    │ 60000  │ Jaipur │ 2020-03-20 │ 8888888888 │
│ 4  │ Neha  │ Sales │ 45000  │ Mumbai │ 2023-02-01 │ NULL       │
│ 5  │ Rahul │ IT    │ 50000  │ Delhi  │ 2022-09-12 │ 7777777777 │
│ 6  │ Priya │ Sales │ 55000  │ Jaipur │ 2021-11-05 │ 6666666666 │
│ 7  │ Vikas │ HR    │ NULL   │ Jaipur │ 2023-07-18 │ NULL       │
└────┴───────┴───────┴────────┴────────┴────────────┴────────────┘
```

Dhyan do: `Vikas` ki `salary` NULL hai, aur kuch logon ka `phone` NULL hai. Ye jaan-boojh ke hai, taaki NULL ka behavior dikhe.

---

## 1. INSERT, UPDATE, DELETE

Ye teeno **DML** commands hain, jo table ke **data** ko badalte hain. (`SELECT` data ko sirf padhta hai.)

### 1.1 INSERT: naya data daalna

**Column ke naam ke saath (sabse sahi tareeka):**

```sql
INSERT INTO employees (name, dept, salary, city, joined_on)
VALUES ('Sonia', 'IT', 52000, 'Pune', '2024-01-15');
```

`id` aur `phone` humne nahi diye. `id` auto increment se aayegi, aur `phone` NULL rahega.

**Kai rows ek saath:**

```sql
INSERT INTO employees (name, dept, salary, city) VALUES
('Ajay', 'HR', 38000, 'Delhi'),
('Meena', 'Sales', 47000, 'Mumbai');
```

Ek baar me kai rows daalna **zyada tez** hai, alag-alag `INSERT` se.

**Column ke naam ke bina (risky):**

```sql
INSERT INTO employees VALUES (NULL, 'Dev', 'IT', 48000, 'Pune', '2024-02-01', NULL);
```

Isme **saare columns ki value, sahi order me** deni padti hai, `id` ke liye `NULL` dene par auto increment chalta hai. Table ka structure badla toh ye query toot jaayegi, isliye column ke naam ke saath hi likho.

**Ek table se data doosre me copy:**

```sql
INSERT INTO employees_backup (name, dept, salary)
SELECT name, dept, salary FROM employees WHERE dept = 'IT';
```

### INSERT me common errors

| Error                                         | Wajah                                  |
| --------------------------------------------- | -------------------------------------- |
| `1136 Column count doesn't match value count` | Columns aur values ki ginti alag       |
| `1062 Duplicate entry`                        | `PRIMARY KEY` ya `UNIQUE` value repeat |
| `1048 Column cannot be null`                  | `NOT NULL` column me NULL              |
| `1364 Field doesn't have a default value`     | `NOT NULL` column ki value nahi di     |

### 1.2 UPDATE: purana data badalna

```sql
UPDATE employees
SET salary = 55000
WHERE name = 'Aman';
```

**Kai columns ek saath:**

```sql
UPDATE employees
SET salary = 58000, city = 'Pune'
WHERE id = 1;
```

**Purani value se calculate karke:**

```sql
UPDATE employees
SET salary = salary * 1.10      -- 10% hike
WHERE dept = 'IT';
```

### Sabse badi galti: `WHERE` bhool jaana

```sql
UPDATE employees SET salary = 0;
```

Isse **saari rows** ki salary 0 ho jaayegi. `WHERE` na ho toh **har row** badalti hai.

| Safe aadat                | Kaise                                                                              |
| ------------------------- | ---------------------------------------------------------------------------------- |
| **Pehle `SELECT` chalao** | Wahi `WHERE` laga ke `SELECT` karo, dekho kaun si rows aayengi, phir `UPDATE` karo |
| **Primary key se update** | `WHERE id = 1` sabse safe                                                          |
| **Transaction use karo**  | `START TRANSACTION;` ... galat lage toh `ROLLBACK;`, theek lage toh `COMMIT;`      |

**Workbench ka Safe Update mode:** Workbench by default `WHERE` (key column pe) ke bina `UPDATE`/`DELETE` ko rok deta hai, error `1175` ke saath. Ye bachaav ke liye achha hai. Band karna ho toh `SET SQL_SAFE_UPDATES = 0;`, par kaam ke baad wapas `1` kar do.

### 1.3 DELETE: rows hataana

```sql
DELETE FROM employees WHERE id = 7;
```

```sql
DELETE FROM employees WHERE dept = 'HR' AND salary IS NULL;
```

`WHERE` ke bina `DELETE FROM employees;` **saari rows hata deta hai** (table rehti hai).

| Command                   | Kya karta hai                                              |
| ------------------------- | ---------------------------------------------------------- |
| `DELETE FROM t WHERE ...` | Chuni hui rows hataata hai (rollback ho sakta hai)         |
| `DELETE FROM t`           | Saari rows, par auto increment counter **reset nahi** hota |
| `TRUNCATE TABLE t`        | Saari rows, fast, counter **reset**, rollback nahi         |
| `DROP TABLE t`            | Poori table                                                |

**Dhyan:** Agar table ki rows kisi **foreign key** se jud-ti hain, toh `DELETE` parent row ko tab hi hatayega jab ON DELETE rule allow kare (RESTRICT, CASCADE, SET NULL, jo hum ne Keys wale section me dekha).

### CRUD ek nazar me

| Operation  | SQL      | Matlab       |
| ---------- | -------- | ------------ |
| **C**reate | `INSERT` | Naya data    |
| **R**ead   | `SELECT` | Data padhna  |
| **U**pdate | `UPDATE` | Data badalna |
| **D**elete | `DELETE` | Data hataana |

---

## 2. SELECT, WHERE and Operators

### 2.1 SELECT: data padhna

```sql
SELECT * FROM employees;                      -- saare columns, saari rows
SELECT name, salary FROM employees;           -- sirf ye do columns
SELECT name AS employee_name FROM employees;  -- column ko naya naam (alias)
SELECT name, salary * 12 AS yearly_salary FROM employees;   -- calculation
SELECT 2 + 3;                                 -- FROM ke bina bhi chalta hai
```

| Cheez      | Matlab                                                                        |
| ---------- | ----------------------------------------------------------------------------- |
| `*`        | Saare columns. **Real project me bachna chahiye**, sirf zaruri columns maango |
| `AS`       | Alias (naya naam). Result me column ka naam badal jaata hai                   |
| Expression | Columns pe calculation (`salary * 12`)                                        |

### 2.2 WHERE: rows filter karna

`WHERE` batata hai ki **kaun si rows chahiye.**

```sql
SELECT * FROM employees WHERE dept = 'IT';
```

### Comparison operators

| Operator     | Matlab                             |
| ------------ | ---------------------------------- |
| `=`          | Barabar                            |
| `!=` ya `<>` | Barabar nahi                       |
| `>` , `<`    | Bada, chhota                       |
| `>=` , `<=`  | Bada ya barabar, chhota ya barabar |

```sql
SELECT name, salary FROM employees WHERE salary > 50000;
```

```
┌───────┬────────┐
│ name  │ salary │
├───────┼────────┤
│ Karan │ 60000  │
│ Priya │ 55000  │
└───────┴────────┘
```

Vikas (salary NULL) is result me **nahi** aaya, kyunki `NULL > 50000` ka result UNKNOWN hota hai, TRUE nahi.

### Logical operators: AND, OR, NOT

| Operator | Matlab                            |
| -------- | --------------------------------- |
| `AND`    | Dono conditions sach honi chahiye |
| `OR`     | Koi ek sach ho                    |
| `NOT`    | Condition ka ulta                 |

```sql
SELECT name FROM employees WHERE dept = 'IT' AND salary > 50000;   -- Karan
SELECT name FROM employees WHERE dept = 'HR' OR dept = 'Sales';    -- Riya, Neha, Priya, Vikas
SELECT name FROM employees WHERE NOT dept = 'IT';                  -- Riya, Neha, Priya, Vikas
```

### AND aur OR ka order (bahut common galti)

**`AND` ki priority `OR` se zyada hai.** Pehle `AND` chalta hai, phir `OR`.

```sql
SELECT name FROM employees
WHERE city = 'Jaipur' OR city = 'Delhi' AND salary > 50000;
```

Isko aise padha jaata hai: `city = 'Jaipur'` **OR** `(city = 'Delhi' AND salary > 50000)`. Result: Jaipur ke saare log (Aman, Karan, Priya, Vikas).

```sql
SELECT name FROM employees
WHERE (city = 'Jaipur' OR city = 'Delhi') AND salary > 50000;
```

Brackets lagane se pehle city wali condition, phir salary. Result: Karan, Priya.

**Rule:** AND aur OR mix karo toh **hamesha brackets lagao.**

### IN: list me se koi ek

```sql
SELECT name, city FROM employees WHERE city IN ('Jaipur', 'Delhi');
```

Ye `city = 'Jaipur' OR city = 'Delhi'` ka chhota roop hai. `NOT IN` ulta karta hai.

**NOT IN ka jaal:** Agar list me ek bhi NULL hai (jaise subquery se), toh `NOT IN` ka result khaali aata hai. (NULL wale section me dekha tha.)

### BETWEEN: range ke andar (dono end shaamil)

```sql
SELECT name, salary FROM employees WHERE salary BETWEEN 45000 AND 55000;
```

```
┌───────┬────────┐
│ name  │ salary │
├───────┼────────┤
│ Aman  │ 50000  │
│ Neha  │ 45000  │
│ Rahul │ 50000  │
│ Priya │ 55000  │
└───────┴────────┘
```

`BETWEEN 45000 AND 55000` ka matlab `salary >= 45000 AND salary <= 55000`. **Dono limits shaamil hain** (45000 aur 55000 dono aaye). Chhota value pehle likhna zaruri hai.

Dates ke saath bhi chalta hai:

```sql
SELECT name FROM employees WHERE joined_on BETWEEN '2022-01-01' AND '2022-12-31';
```

### LIKE: pattern matching (text)

| Wildcard | Matlab                             |
| -------- | ---------------------------------- |
| `%`      | Koi bhi characters (0, 1 ya zyada) |
| `_`      | **Exactly ek** character           |

```sql
SELECT name FROM employees WHERE name LIKE 'A%';      -- 'A' se shuru: Aman
SELECT name FROM employees WHERE name LIKE '%a';      -- 'a' pe khatam: Riya, Neha, Priya
SELECT name FROM employees WHERE name LIKE '%an%';    -- beech me 'an': Aman, Karan
SELECT name FROM employees WHERE name LIKE '_i%';     -- doosra letter 'i': Riya, Vikas
```

| Pattern  | Matlab                    |
| -------- | ------------------------- |
| `'A%'`   | A se shuru                |
| `'%a'`   | a pe khatam               |
| `'%an%'` | `an` kahin bhi            |
| `'_i%'`  | Pehla koi bhi, doosra `i` |
| `'____'` | Exactly 4 characters      |

**Dhyan:**

- MySQL me `LIKE` aam taur pe **case-insensitive** hota hai (default collation me), `'a%'` aur `'A%'` same.
- `'%abc'` jaisa pattern (shuru me `%`) **index use nahi karta**, isliye badi table pe slow ho sakta hai. `'abc%'` index use kar sakta hai.
- Agar `%` ya `_` ko asli character ki tarah dhundhna ho, toh `\` se escape karo (`LIKE '50\%'`).

### IS NULL / IS NOT NULL

```sql
SELECT name FROM employees WHERE phone IS NULL;        -- Riya, Neha, Vikas
SELECT name FROM employees WHERE phone IS NOT NULL;    -- baaki sab
```

`= NULL` kabhi kaam nahi karta, hamesha `IS NULL`.

### Arithmetic operators

| Operator        | Matlab                      |
| --------------- | --------------------------- |
| `+` `-` `*` `/` | Jodna, ghatana, guna, bhaag |
| `%` ya `MOD()`  | Remainder                   |
| `DIV`           | Integer division            |

`10 / 4` = `2.5000`, aur `10 DIV 4` = `2`.

---

## 3. ORDER BY, LIMIT, OFFSET

### ORDER BY: sorting

```sql
SELECT name, salary FROM employees ORDER BY salary;          -- chhote se bade (ASC, default)
SELECT name, salary FROM employees ORDER BY salary DESC;     -- bade se chhote
```

```
ORDER BY salary DESC
┌───────┬────────┐
│ Karan │ 60000  │
│ Priya │ 55000  │
│ Aman  │ 50000  │
│ Rahul │ 50000  │
│ Neha  │ 45000  │
│ Riya  │ 40000  │
│ Vikas │ NULL   │   ← NULL DESC me sabse last
└───────┴────────┘
```

**NULL ka behavior:** MySQL me NULL ko **sabse chhoti value** maana jaata hai. `ASC` me NULL **sabse pehle**, `DESC` me **sabse last** aata hai.

**Kai columns se sort:**

```sql
SELECT name, dept, salary FROM employees ORDER BY dept ASC, salary DESC;
```

Pehle `dept` se sort, aur same `dept` ke andar `salary` ke hisaab se bade se chhote.

**Position se bhi sort kar sakte hain:** `ORDER BY 2` (SELECT list ka doosra column). Par naam likhna zyada saaf hai.

**Dhyan:** `ORDER BY` ke bina rows ka order **guarantee nahi** hota. Order chahiye toh `ORDER BY` lagao.

### LIMIT: kitni rows chahiye

```sql
SELECT name, salary FROM employees ORDER BY salary DESC LIMIT 3;
```

Top 3 salary wale: Karan (60000), Priya (55000), aur Aman ya Rahul (dono 50000, tie).

**Tie ka dhyan:** Agar do logon ki salary same hai, toh kaun pehle aayega ye pakka nahi. Pakka chahiye toh doosra sort column jodo: `ORDER BY salary DESC, id`.

### OFFSET: kitni rows skip karni hain

```sql
SELECT name, salary FROM employees ORDER BY salary DESC LIMIT 3 OFFSET 3;
```

Pehli 3 rows **skip**, phir agli 3 rows.

**Chhota syntax (dhyan se):** `LIMIT 3, 3` ka matlab `LIMIT 3 OFFSET 3` hai. Isme **pehla number offset hai, doosra count.** Ulta mat samajhna. Zyada saaf `LIMIT 3 OFFSET 3` hai.

### Pagination (page wise data)

Jab app me "Page 1, Page 2" chahiye:

```
OFFSET = (page - 1) * page_size
```

| Page | Page size 3 | Query              |
| ---- | ----------- | ------------------ |
| 1    |             | `LIMIT 3 OFFSET 0` |
| 2    |             | `LIMIT 3 OFFSET 3` |
| 3    |             | `LIMIT 3 OFFSET 6` |

Ye wahi cheez hai jo Spring Data JPA ka `Pageable` andar se karta hai.

**Common use:** "Second highest salary" jaise sawaal me `ORDER BY salary DESC LIMIT 1 OFFSET 1`. (Duplicate salary ka dhyan rakhna padta hai, jo aage ke section me aayega.)

---

## 4. DISTINCT

**`DISTINCT`** result me se **duplicate rows hata deta hai.**

```sql
SELECT city FROM employees;             -- 7 rows (Jaipur 4 baar)
SELECT DISTINCT city FROM employees;    -- 3 rows: Jaipur, Delhi, Mumbai
```

**Kai columns pe DISTINCT:** Ye **combination** ko unique karta hai.

```sql
SELECT DISTINCT dept, city FROM employees;
```

`(IT, Jaipur)` ek hi baar aayega, par `(IT, Delhi)` alag combination hai.

| Baat                                           | Explanation                                        |
| ---------------------------------------------- | -------------------------------------------------- |
| `DISTINCT` poore SELECT list pe lagta hai      | Sirf pehle column pe nahi                          |
| NULL values ko **ek hi value** maana jaata hai | Kai NULL hon toh ek NULL aata hai                  |
| `COUNT(DISTINCT city)`                         | Kitne alag cities hain: `3`                        |
| Slow ho sakta hai                              | Badi table pe duplicate dhundhne me kaam lagta hai |

---

## 5. Aggregate Functions

**Aggregate function** kai rows ko milake **ek value** deta hai.

| Function  | Kaam           |
| --------- | -------------- |
| `COUNT()` | Rows ginta hai |
| `SUM()`   | Jod            |
| `AVG()`   | Average        |
| `MIN()`   | Sabse chhota   |
| `MAX()`   | Sabse bada     |

```sql
SELECT COUNT(*) FROM employees;                -- 7
SELECT SUM(salary) FROM employees;             -- 300000
SELECT AVG(salary) FROM employees;             -- 50000.0000
SELECT MIN(salary), MAX(salary) FROM employees; -- 40000, 60000
```

### COUNT ke teen roop

| Query                  | Result | Matlab                                          |
| ---------------------- | ------ | ----------------------------------------------- |
| `COUNT(*)`             | 7      | **Saari rows**, NULL ho ya na ho                |
| `COUNT(salary)`        | 6      | Sirf wahi rows jahan `salary` **NULL nahi** hai |
| `COUNT(DISTINCT city)` | 3      | Alag-alag non-NULL cities                       |

### NULL ka behavior

Aggregate functions (`COUNT(*)` ko chhodke) **NULL ko ignore** karte hain.

```
salary column: 50000, 40000, 60000, 45000, 50000, 55000, NULL

SUM(salary)  = 300000
AVG(salary)  = 300000 / 6 = 50000     (7 se nahi, 6 se, kyunki NULL ginti me nahi)
```

**Agar NULL ko 0 maan ke average chahiye:**

```sql
SELECT AVG(IFNULL(salary, 0)) FROM employees;     -- 300000 / 7 = 42857.1429
```

### Dhyan rakhne wali baatein

| Baat                                     | Explanation                                                   |
| ---------------------------------------- | ------------------------------------------------------------- |
| **Aggregate bina GROUP BY ke**           | Poori table ka **ek hi row** result deta hai                  |
| **Khaali table / koi row match nahi**    | `COUNT` = 0, par `SUM`, `AVG`, `MIN`, `MAX` = **NULL**        |
| **WHERE me aggregate nahi**              | `WHERE AVG(salary) > 5000` galat hai. Iske liye `HAVING`      |
| **Aggregate aur normal column ek saath** | `SELECT name, MAX(salary)` galat/ambiguous (GROUP BY ke bina) |
| **ROUND** se decimals kam karo           | `ROUND(AVG(salary), 2)`                                       |

**Alias ke saath:**

```sql
SELECT COUNT(*) AS total_employees,
       MAX(salary) AS highest_salary,
       ROUND(AVG(salary), 2) AS average_salary
FROM employees;
```

---

## 6. GROUP BY and HAVING

### GROUP BY: rows ko groups me baantna

Kabhi poori table ka ek number nahi, **har group ka alag number** chahiye (jaise **har department** ki average salary). Iske liye `GROUP BY`.

```sql
SELECT dept, COUNT(*) AS total, SUM(salary) AS total_salary, AVG(salary) AS avg_salary
FROM employees
GROUP BY dept;
```

```
┌───────┬───────┬──────────────┬────────────┐
│ dept  │ total │ total_salary │ avg_salary │
├───────┼───────┼──────────────┼────────────┤
│ IT    │ 3     │ 160000       │ 53333.3333 │
│ HR    │ 2     │ 40000        │ 40000.0000 │
│ Sales │ 2     │ 100000       │ 50000.0000 │
└───────┴───────┴──────────────┴────────────┘
```

### Ye andar se kaise chalta hai

```
Pehle saari rows:                 GROUP BY dept ke baad groups:

Aman  IT    50000                 IT:    Aman 50000, Karan 60000, Rahul 50000
Riya  HR    40000      ───►       HR:    Riya 40000, Vikas NULL
Karan IT    60000                 Sales: Neha 45000, Priya 55000
Neha  Sales 45000
Rahul IT    50000                 Phir har group ke liye COUNT, SUM, AVG
Priya Sales 55000
Vikas HR    NULL
```

HR group me `COUNT(*)` = 2, par `AVG(salary)` = 40000 (sirf Riya ki, Vikas ka NULL ignore).

### Kai columns se group

```sql
SELECT dept, city, COUNT(*) AS total
FROM employees
GROUP BY dept, city;
```

Ab har **(dept, city) combination** ek alag group hai.

### GROUP BY ka sabse zaruri rule

**SELECT me wahi columns aa sakte hain jo ya toh `GROUP BY` me hain, ya aggregate function ke andar hain.**

```sql
SELECT dept, name, COUNT(*) FROM employees GROUP BY dept;
-- ERROR 1055: 'name' isn't in GROUP BY
```

Ek department me kai naam hain, toh MySQL ko pata nahi ki kaun sa naam dikhaye. MySQL ka `ONLY_FULL_GROUP_BY` mode (default) isko rokta hai.

### NULL ka group

Agar group wale column me NULL hai, toh saare NULL **ek alag group** bante hain.

### HAVING: groups ko filter karna

`WHERE` rows ko filter karta hai, **group banne se pehle.** Par jab **group ke result** (jaise average ya count) pe condition lagani ho, toh `HAVING` use hota hai.

```sql
SELECT dept, COUNT(*) AS total
FROM employees
GROUP BY dept
HAVING COUNT(*) > 2;
```

```
┌──────┬───────┐
│ dept │ total │
├──────┼───────┤
│ IT   │ 3     │
└──────┴───────┘
```

```sql
SELECT dept, AVG(salary) AS avg_salary
FROM employees
GROUP BY dept
HAVING AVG(salary) > 45000;
```

```
┌───────┬────────────┐
│ dept  │ avg_salary │
├───────┼────────────┤
│ IT    │ 53333.3333 │
│ Sales │ 50000.0000 │
└───────┴────────────┘
```

HR ka average 40000 hai, isliye wo hat gaya.

### WHERE aur HAVING dono saath me

```sql
SELECT dept, AVG(salary) AS avg_salary
FROM employees
WHERE city = 'Jaipur'
GROUP BY dept
HAVING AVG(salary) > 50000;
```

Kya hota hai:

1. `WHERE city = 'Jaipur'`: pehle sirf Jaipur ki rows (Aman, Karan, Priya, Vikas)
2. `GROUP BY dept`: unke groups (IT, Sales, HR)
3. `HAVING AVG(salary) > 50000`: wo groups jinka average 50000 se zyada

Result: IT (55000), Sales (55000). HR ka average NULL aaya (sirf Vikas, jiski salary NULL), toh wo `HAVING` me nahi aaya.

---

## 7. WHERE vs HAVING

| Point                  | WHERE                                      | HAVING                        |
| ---------------------- | ------------------------------------------ | ----------------------------- |
| **Kab chalta hai**     | Group banne **se pehle**                   | Group banne **ke baad**       |
| **Kispe filter**       | **Individual rows**                        | **Groups** (aggregate result) |
| **Aggregate function** | **Nahi** laga sakte (`WHERE AVG(x)` galat) | **Laga sakte hain**           |
| **GROUP BY ke bina**   | Chalta hai                                 | Aksar GROUP BY ke saath       |
| **Speed**              | Tez (pehle hi rows kam ho jaati hain)      | Group banne ke baad           |

### Ek jaisa sawaal, dono tareeke

"IT department ke groups dikhao":

```sql
-- Behtar: WHERE se pehle hi rows kam
SELECT dept, COUNT(*) FROM employees WHERE dept = 'IT' GROUP BY dept;

-- Kaam karta hai par slow: pehle sab ke groups, phir filter
SELECT dept, COUNT(*) FROM employees GROUP BY dept HAVING dept = 'IT';
```

**Rule:** Jo condition **individual row** pe lag sakti hai, usse **`WHERE`** me rakho. Jo **aggregate** pe lagti hai, usse **`HAVING`** me.

### Yaad rakhne ka tareeka

```
WHERE  → "kaun si rows andar aayengi?"        (group se pehle)
HAVING → "kaun se groups bachenge?"           (group ke baad)
```

---

## 8. Logical Order of SQL Execution

Hum query ek order me **likhte** hain, par database use **doosre order me chalata** hai.

### Likhne ka order

```sql
SELECT   dept, AVG(salary) AS avg_sal
FROM     employees
WHERE    city = 'Jaipur'
GROUP BY dept
HAVING   AVG(salary) > 50000
ORDER BY avg_sal DESC
LIMIT    5;
```

### Chalne ka (logical) order

```
1. FROM          → kaun si table (aur JOIN)
2. WHERE         → rows filter
3. GROUP BY      → groups banao
4. HAVING        → groups filter
5. SELECT        → columns aur expressions (aur alias) nikalo
6. DISTINCT      → duplicates hatao
7. ORDER BY      → sort
8. LIMIT/OFFSET  → rows kaato
```

### Diagram

```
FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
 ①       ②        ③         ④        ⑤         ⑥          ⑦         ⑧
```

### Is order se kya samajh aata hai

| Observation                        | Kyu                                                               |
| ---------------------------------- | ----------------------------------------------------------------- |
| **WHERE me alias nahi chalta**     | `SELECT` baad me chalta hai, toh alias WHERE ke time bana hi nahi |
| **ORDER BY me alias chalta hai**   | `ORDER BY`, `SELECT` ke baad chalta hai                           |
| **WHERE me aggregate nahi**        | WHERE pehle chalta hai, groups tab bane hi nahi                   |
| **HAVING me aggregate chalta hai** | HAVING `GROUP BY` ke baad chalta hai                              |
| **LIMIT sabse last**               | Pehle sort, phir top N                                            |

```sql
-- GALAT: alias WHERE me
SELECT salary * 12 AS yearly FROM employees WHERE yearly > 500000;
-- ERROR 1054: Unknown column 'yearly' in 'where clause'

-- SAHI
SELECT salary * 12 AS yearly FROM employees WHERE salary * 12 > 500000;
-- ya ORDER BY yearly (ye chalega)
```

_(MySQL ek extension ke taur par `GROUP BY` aur `HAVING` me alias allow karta hai, par standard SQL me nahi. WHERE me kabhi nahi.)_

### Likhne ka order yaad rakhne ka tareeka

**S**ELECT **F**ROM **W**HERE **G**ROUP BY **H**AVING **O**RDER BY **L**IMIT

_"Sab Fruits Wale Gaon Hum Ouchhe Laate"_ (kuch bhi, bas yaad rakhne ke liye).

---

## 9. Common Functions

### 9.1 String functions

| Function                     | Kaam                       | Example                          | Result      |
| ---------------------------- | -------------------------- | -------------------------------- | ----------- |
| `CONCAT(a, b, ...)`          | Jodna                      | `CONCAT('Hello', ' ', 'SQL')`    | `Hello SQL` |
| `CONCAT_WS(sep, a, b)`       | Separator se jodna         | `CONCAT_WS('-', 'A', 'B', 'C')`  | `A-B-C`     |
| `UPPER()` / `LOWER()`        | Case badalna               | `UPPER('aman')`                  | `AMAN`      |
| `LENGTH()`                   | Bytes me lambai            | `LENGTH('Aman')`                 | `4`         |
| `CHAR_LENGTH()`              | Characters me lambai       | `CHAR_LENGTH('Aman')`            | `4`         |
| `SUBSTRING(s, start, len)`   | Hissa nikalna (1 se shuru) | `SUBSTRING('Hello World', 1, 5)` | `Hello`     |
| `LEFT(s, n)` / `RIGHT(s, n)` | Shuru/aakhir ke n chars    | `LEFT('Hello', 2)`               | `He`        |
| `TRIM()`                     | Dono taraf ke space hatana | `TRIM('  hi  ')`                 | `hi`        |
| `REPLACE(s, from, to)`       | Badalna                    | `REPLACE('a-b', '-', '+')`       | `a+b`       |
| `LOCATE(sub, s)`             | Position dhundhna          | `LOCATE('lo', 'Hello')`          | `4`         |

```sql
SELECT CONCAT(name, ' (', dept, ')') AS employee FROM employees;
-- Aman (IT), Riya (HR), ...
```

**Dhyan:**

- SQL me string ki position **1 se** shuru hoti hai (0 se nahi).
- `CONCAT` me koi bhi value NULL ho toh poora result **NULL**. Iske liye `CONCAT_WS` (jo NULL skip karta hai) ya `IFNULL` use karo.
- `LENGTH` bytes ginta hai (Hindi ya emoji me zyada aa sakta hai), `CHAR_LENGTH` characters.

### 9.2 Numeric functions

| Function      | Kaam                   | Example             | Result    |
| ------------- | ---------------------- | ------------------- | --------- |
| `ROUND(x, d)` | `d` decimals tak round | `ROUND(3.14159, 2)` | `3.14`    |
| `CEIL(x)`     | Upar ka integer        | `CEIL(4.2)`         | `5`       |
| `FLOOR(x)`    | Neeche ka integer      | `FLOOR(4.8)`        | `4`       |
| `ABS(x)`      | Absolute value         | `ABS(-7)`           | `7`       |
| `MOD(a, b)`   | Remainder              | `MOD(10, 3)`        | `1`       |
| `POWER(a, b)` | Power                  | `POWER(2, 3)`       | `8`       |
| `RAND()`      | Random (0 se 1)        | `RAND()`            | `0.37...` |

```sql
SELECT name, ROUND(salary / 12, 2) AS monthly FROM employees;
```

### 9.3 Date and Time functions

| Function                          | Kaam                    | Example                                           | Result                |
| --------------------------------- | ----------------------- | ------------------------------------------------- | --------------------- |
| `NOW()`                           | Abhi ki date aur time   | `NOW()`                                           | `2026-12-09 10:30:00` |
| `CURDATE()`                       | Aaj ki date             | `CURDATE()`                                       | `2026-12-09`          |
| `CURTIME()`                       | Abhi ka time            | `CURTIME()`                                       | `10:30:00`            |
| `YEAR(d)` / `MONTH(d)` / `DAY(d)` | Hissa nikalna           | `YEAR('2026-12-09')`                              | `2026`                |
| `DAYNAME(d)`                      | Din ka naam             | `DAYNAME('2026-12-09')`                           | `Wednesday`           |
| `DATE_FORMAT(d, fmt)`             | Format badalna          | `DATE_FORMAT('2026-12-09', '%d-%m-%Y')`           | `09-12-2026`          |
| `DATEDIFF(a, b)`                  | Dino ka farak (`a - b`) | `DATEDIFF('2026-12-31', '2026-12-01')`            | `30`                  |
| `DATE_ADD(d, INTERVAL n unit)`    | Date me jodna           | `DATE_ADD('2026-12-09', INTERVAL 7 DAY)`          | `2026-12-16`          |
| `DATE_SUB(d, INTERVAL n unit)`    | Date me se ghatana      | `DATE_SUB('2026-12-09', INTERVAL 1 MONTH)`        | `2026-11-09`          |
| `TIMESTAMPDIFF(unit, a, b)`       | Kisi unit me farak      | `TIMESTAMPDIFF(YEAR, '2020-03-20', '2026-12-09')` | `6`                   |

**Format ke letters (DATE_FORMAT):** `%d` din, `%m` mahina (number), `%M` mahine ka naam, `%Y` 4-digit saal, `%y` 2-digit saal, `%H` ghanta (24 hr), `%i` minute, `%s` second.

```sql
-- 2022 me join hone wale
SELECT name FROM employees WHERE YEAR(joined_on) = 2022;

-- Kitne saal se company me
SELECT name, TIMESTAMPDIFF(YEAR, joined_on, CURDATE()) AS years FROM employees;
```

**Performance ka dhyan:** `WHERE YEAR(joined_on) = 2022` index use nahi karta (column pe function laga hai). Zyada tez tareeka: `WHERE joined_on >= '2022-01-01' AND joined_on < '2023-01-01'`.

### 9.4 CASE: SQL ka if-else

**Searched CASE (sabse common):**

```sql
SELECT name, salary,
       CASE
           WHEN salary IS NULL THEN 'Unknown'
           WHEN salary >= 55000 THEN 'High'
           WHEN salary >= 45000 THEN 'Medium'
           ELSE 'Low'
       END AS level
FROM employees;
```

```
┌───────┬────────┬─────────┐
│ name  │ salary │ level   │
├───────┼────────┼─────────┤
│ Aman  │ 50000  │ Medium  │
│ Riya  │ 40000  │ Low     │
│ Karan │ 60000  │ High    │
│ Neha  │ 45000  │ Medium  │
│ Rahul │ 50000  │ Medium  │
│ Priya │ 55000  │ High    │
│ Vikas │ NULL   │ Unknown │
└───────┴────────┴─────────┘
```

**Simple CASE (ek value ko compare):**

```sql
SELECT name,
       CASE dept
           WHEN 'IT' THEN 'Technology'
           WHEN 'HR' THEN 'Human Resources'
           ELSE dept
       END AS department_name
FROM employees;
```

| Baat                              | Explanation                                           |
| --------------------------------- | ----------------------------------------------------- |
| **Upar se neeche check hota hai** | Pehli sach condition ka result milta hai, baaki skip  |
| **ELSE na ho**                    | Koi condition match na hui toh result **NULL**        |
| **END zaruri hai**                | CASE ko `END` se band karna padta hai                 |
| **Kahan kahan chalta hai**        | `SELECT`, `WHERE`, `ORDER BY`, aur aggregate ke andar |

**CASE aggregate ke andar (conditional count):**

```sql
SELECT
    SUM(CASE WHEN dept = 'IT' THEN 1 ELSE 0 END) AS it_count,
    SUM(CASE WHEN dept = 'HR' THEN 1 ELSE 0 END) AS hr_count
FROM employees;
```

### 9.5 NULL handle karne ke functions

| Function                 | Kaam                              | Example                                         |
| ------------------------ | --------------------------------- | ----------------------------------------------- |
| `IFNULL(x, y)`           | `x` NULL ho toh `y`               | `IFNULL(phone, 'N/A')`                          |
| `COALESCE(a, b, c, ...)` | **Pehli non-NULL** value          | `COALESCE(mobile, phone, 'N/A')`                |
| `NULLIF(a, b)`           | `a = b` ho toh NULL, warna `a`    | `NULLIF(x, 0)` (zero se divide bachane ke liye) |
| `IF(cond, a, b)`         | Condition sach toh `a`, warna `b` | `IF(salary > 50000, 'High', 'Low')`             |

```sql
SELECT name, IFNULL(phone, 'Not provided') AS phone FROM employees;
SELECT name, COALESCE(salary, 0) AS salary FROM employees;
```

**IFNULL vs COALESCE:**

|              | IFNULL              | COALESCE                          |
| ------------ | ------------------- | --------------------------------- |
| Arguments    | Sirf 2              | **Kai** (jitne chahiye)           |
| Standard SQL | MySQL ka            | Standard, doosre databases me bhi |
| Kab use      | Simple NULL replace | Kai fallback values               |

---

## Sabko jodke: ek bada example

**Sawaal:** "Jaipur aur Delhi me, har department me kitne log hain, aur unki average salary kitni hai? Sirf wahi departments dikhao jinme kam se kam 2 log hon, average ke hisaab se bade se chhote, aur top 2 do."

```sql
SELECT   dept,
         COUNT(*)              AS total,
         ROUND(AVG(salary), 2) AS avg_salary
FROM     employees
WHERE    city IN ('Jaipur', 'Delhi')
GROUP BY dept
HAVING   COUNT(*) >= 2
ORDER BY avg_salary DESC
LIMIT    2;
```

Kaise chalega (logical order):

```
1. FROM employees
2. WHERE city IN ('Jaipur', 'Delhi')   → Aman, Riya, Karan, Rahul, Priya, Vikas
3. GROUP BY dept                        → IT (Aman, Karan, Rahul), HR (Riya, Vikas), Sales (Priya)
4. HAVING COUNT(*) >= 2                 → IT (3) aur HR (2) bache, Sales (1) hat gaya
5. SELECT                               → dept, total, avg_salary (IT: 53333.33, HR: 40000)
7. ORDER BY avg_salary DESC             → IT, HR
8. LIMIT 2                              → dono
```

Result:

```
┌──────┬───────┬────────────┐
│ dept │ total │ avg_salary │
├──────┼───────┼────────────┤
│ IT   │ 3     │ 53333.33   │
│ HR   │ 2     │ 40000.00   │
└──────┴───────┴────────────┘
```

---

## Common errors aur galtiyan

| Problem / Error                               | Wajah / Fix                                                            |
| --------------------------------------------- | ---------------------------------------------------------------------- |
| `UPDATE` / `DELETE` ne saari rows badal di    | `WHERE` bhool gaye. Pehle `SELECT` se check karo, transaction use karo |
| Error `1175` (safe update mode)               | Workbench `WHERE` (key ke saath) ke bina update nahi karne deta        |
| `= NULL` se kuch nahi mila                    | `IS NULL` use karo                                                     |
| Error `1055` (not in GROUP BY)                | SELECT ka column GROUP BY me nahi hai ya aggregate me nahi             |
| Error `1054` (unknown column in where clause) | Alias ko WHERE me use kiya. WHERE `SELECT` se pehle chalta hai         |
| `WHERE AVG(salary) > ...` error               | Aggregate WHERE me nahi, `HAVING` me                                   |
| `AND` aur `OR` ka galat result                | AND ki priority zyada hai. Brackets lagao                              |
| `NOT IN` ka result khaali                     | List me NULL hai. `NOT EXISTS` ya `IS NOT NULL` filter                 |
| `BETWEEN 100 AND 50` kuch nahi deta           | Chhota value pehle likho                                               |
| `LIMIT 3, 3` ulta samjha                      | Pehla number **offset**, doosra count                                  |
| Average galat lag raha hai                    | NULL ignore hote hain, `AVG(IFNULL(x, 0))` se 0 maan sakte ho          |
| `CONCAT` ka result NULL                       | Koi ek value NULL thi. `CONCAT_WS` ya `IFNULL`                         |
| `LIKE '%abc'` slow                            | Shuru me `%` index use nahi karta                                      |

---

## Quick Revision (ek line me)

| Topic                      | Ek line me                                                                |
| -------------------------- | ------------------------------------------------------------------------- |
| `INSERT`                   | Naya data. Column ke naam ke saath likho, kai rows ek saath daal sakte ho |
| `UPDATE`                   | Data badalna. **`WHERE` zaroor**, warna saari rows                        |
| `DELETE`                   | Rows hataana. **`WHERE` zaroor**, warna saari rows                        |
| `SELECT`                   | Data padhna. `*` se bacho, sirf zaruri columns                            |
| `WHERE`                    | Rows filter karna (group se pehle)                                        |
| AND / OR                   | AND pehle chalta hai, OR baad me. Brackets lagao                          |
| `IN`                       | List me se koi ek. `NOT IN` + NULL = jaal                                 |
| `BETWEEN`                  | Range, dono end shaamil                                                   |
| `LIKE`                     | `%` (kuch bhi), `_` (ek character)                                        |
| `IS NULL`                  | NULL check karne ka sahi tareeka                                          |
| `ORDER BY`                 | Sort. ASC default. NULL ASC me pehle, DESC me last                        |
| `LIMIT` / `OFFSET`         | Kitni rows / kitni skip. Pagination: `OFFSET = (page-1) * size`           |
| `DISTINCT`                 | Duplicate rows hataata hai (poore SELECT list pe)                         |
| `COUNT(*)` vs `COUNT(col)` | Saari rows vs non-NULL rows                                               |
| Aggregates aur NULL        | `SUM`, `AVG`, `MIN`, `MAX`, `COUNT(col)` NULL ignore karte hain           |
| `GROUP BY`                 | Rows ko groups me baant ke har group ka aggregate                         |
| GROUP BY ka rule           | SELECT me sirf grouped ya aggregate columns                               |
| `HAVING`                   | Groups filter karna (aggregate pe)                                        |
| WHERE vs HAVING            | WHERE: group se pehle, rows. HAVING: group ke baad, aggregate             |
| Execution order            | FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT   |
| Alias                      | WHERE me nahi chalta, ORDER BY me chalta hai                              |
| String functions           | `CONCAT`, `UPPER`, `LOWER`, `SUBSTRING` (1 se shuru), `TRIM`, `REPLACE`   |
| Numeric functions          | `ROUND`, `CEIL`, `FLOOR`, `ABS`, `MOD`                                    |
| Date functions             | `NOW`, `CURDATE`, `YEAR`, `DATE_FORMAT`, `DATEDIFF`, `DATE_ADD`           |
| `CASE`                     | SQL ka if-else, `END` se band, ELSE na ho toh NULL                        |
| `IFNULL` / `COALESCE`      | NULL ki jagah default. COALESCE me kai values                             |
