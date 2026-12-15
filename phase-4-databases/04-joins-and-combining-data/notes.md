# Joins and Combining Data: Notes

**Topics covered:**

1. INNER JOIN
2. LEFT JOIN and RIGHT JOIN
3. FULL OUTER JOIN (workaround in MySQL)
4. CROSS JOIN
5. SELF JOIN
6. Joining Multiple Tables
7. UNION and UNION ALL
8. INTERSECT and EXCEPT (idea)

---

## 0. Joins ki zarurat kyu padi?

Pichle sections me humne seekha ki data ko **alag-alag tables me todna** chahiye (normalization). Isse duplicate data kam hota hai.

```
Ek hi table me (galat design):                 Alag tables me (sahi design):
┌────┬───────┬─────────────────┐               employees                departments
│ id │ name  │ department_name │               ┌────┬───────┬─────────┐   ┌────┬───────┐
├────┼───────┼─────────────────┤               │ id │ name  │ dept_id │   │ id │ name  │
│ 1  │ Karan │ IT              │               ├────┼───────┼─────────┤   ├────┼───────┤
│ 2  │ Aman  │ IT              │               │ 1  │ Karan │ 1       │   │ 1  │ IT    │
│ 3  │ Rahul │ IT              │               │ 2  │ Aman  │ 1       │   │ 2  │ HR    │
└────┴───────┴─────────────────┘               └────┴───────┴─────────┘   └────┴───────┘
 "IT" baar baar repeat                          "IT" sirf ek baar
```

Par ab sawaal ye hai: **"Har employee ke saath uske department ka naam dikhao."** Naam `employees` me hai, department ka naam `departments` me. Dono tables ko **jodna** padega. Ye kaam **JOIN** karta hai.

> **JOIN** do (ya zyada) tables ki rows ko ek **common column (aksar foreign key)** ke basis par jodke ek result banata hai.

```
employees.dept_id  ═══════►  departments.id      (foreign key se link)
```

---

## 0.1 Practice ke liye tables

Saare examples isi data pe hain. Pehle ye chala lo.

```sql
CREATE DATABASE IF NOT EXISTS company_db;
USE company_db;

DROP TABLE IF EXISTS employee_projects, projects, employees, departments;

CREATE TABLE departments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(30) NOT NULL
);

CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    dept_id INT,
    manager_id INT,
    salary INT,
    FOREIGN KEY (dept_id) REFERENCES departments(id),
    FOREIGN KEY (manager_id) REFERENCES employees(id)
);

CREATE TABLE projects (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(50) NOT NULL
);

CREATE TABLE employee_projects (
    emp_id INT,
    project_id INT,
    PRIMARY KEY (emp_id, project_id),
    FOREIGN KEY (emp_id) REFERENCES employees(id),
    FOREIGN KEY (project_id) REFERENCES projects(id)
);

INSERT INTO departments (name) VALUES ('IT'), ('HR'), ('Sales'), ('Finance');

INSERT INTO employees (name, dept_id, manager_id, salary) VALUES
('Karan', 1,    NULL, 60000),
('Aman',  1,    1,    50000),
('Rahul', 1,    1,    50000),
('Riya',  2,    1,    40000),
('Neha',  3,    1,    45000),
('Priya', 3,    5,    55000),
('Vikas', NULL, 2,    40000);

INSERT INTO projects (title) VALUES ('Website'), ('Payroll'), ('CRM');

INSERT INTO employee_projects VALUES (1,1), (2,1), (2,3), (4,2), (5,3), (6,3), (7,1);
```

**Data aisa dikhega:**

```
departments            employees
┌────┬─────────┐       ┌────┬───────┬─────────┬────────────┬────────┐
│ id │ name    │       │ id │ name  │ dept_id │ manager_id │ salary │
├────┼─────────┤       ├────┼───────┼─────────┼────────────┼────────┤
│ 1  │ IT      │       │ 1  │ Karan │ 1       │ NULL       │ 60000  │
│ 2  │ HR      │       │ 2  │ Aman  │ 1       │ 1          │ 50000  │
│ 3  │ Sales   │       │ 3  │ Rahul │ 1       │ 1          │ 50000  │
│ 4  │ Finance │       │ 4  │ Riya  │ 2       │ 1          │ 40000  │
└────┴─────────┘       │ 5  │ Neha  │ 3       │ 1          │ 45000  │
                       │ 6  │ Priya │ 3       │ 5          │ 55000  │
                       │ 7  │ Vikas │ NULL    │ 2          │ 40000  │
                       └────┴───────┴─────────┴────────────┴────────┘
```

**Jaan-boojh ke rakhi hui khaasiyatein:**

- **Vikas** ka `dept_id` NULL hai (kisi department me nahi).
- **Finance** department me koi employee nahi hai.
- **Karan** ka `manager_id` NULL hai (wo sabse upar hai).

Inhi se INNER, LEFT, RIGHT ka fark dikhega.

---

## 1. INNER JOIN

**INNER JOIN** sirf wahi rows deta hai jinki **dono tables me match mile.** Jisme match nahi, wo row result se **gayab**.

### Syntax

```sql
SELECT columns
FROM table1
INNER JOIN table2
    ON table1.column = table2.column;
```

(`INNER` likhna zaruri nahi, sirf `JOIN` bhi INNER JOIN hi hota hai.)

### Example

```sql
SELECT e.name AS employee, d.name AS department
FROM employees e
INNER JOIN departments d
    ON e.dept_id = d.id;
```

```
┌──────────┬────────────┐
│ employee │ department │
├──────────┼────────────┤
│ Karan    │ IT         │
│ Aman     │ IT         │
│ Rahul    │ IT         │
│ Riya     │ HR         │
│ Neha     │ Sales      │
│ Priya    │ Sales      │
└──────────┴────────────┘
```

**Kya gayab hai?**

- **Vikas** (uska `dept_id` NULL hai, kisi department se match nahi)
- **Finance** (us department me koi employee nahi)

### Venn diagram

```
   employees          departments
  ┌─────────┐        ┌─────────┐
  │    ┌────┴────────┴────┐    │
  │    │   ▓▓▓▓▓▓▓▓▓▓▓▓   │    │      ▓ = INNER JOIN (sirf beech ka hissa,
  │    └────┬────────┬────┘    │          jahan dono me match hai)
  └─────────┘        └─────────┘
```

### Kaise kaam karta hai (soch)

```
employees ki har row ke liye:
   dept_id ki value dekho
   departments me us id wali row dhundho
   mili?   → dono ko jodke result me daalo
   nahi?   → us row ko chhod do
```

### Table aliases (e, d)

`employees e` me `e` ek **chhota naam (alias)** hai. Query chhoti aur saaf ho jaati hai. Joins me aliases lagana lagbhag zaruri hai.

### Ambiguous column error

Dono tables me `id` aur `name` columns hain. Table ka naam (ya alias) lagaye bina likhoge toh error:

```sql
SELECT id, name FROM employees e JOIN departments d ON e.dept_id = d.id;
-- ERROR 1052: Column 'id' in field list is ambiguous
```

**Fix:** `e.id`, `d.name` jaisa likho.

### ON ke alag tareeke

**USING** (jab dono tables me column ka naam same ho):

```sql
-- agar dono me column ka naam dept_id hota
SELECT * FROM employees JOIN departments USING (dept_id);
```

Result me wo column ek hi baar aata hai.

**NATURAL JOIN:** Same naam ke saare columns pe apne aap join karta hai. **Iska use mat karo**, kyunki table me naya column aate hi query ka matlab badal sakta hai.

**Purana (comma) syntax:**

```sql
SELECT e.name, d.name
FROM employees e, departments d
WHERE e.dept_id = d.id;
```

Ye INNER JOIN jaisa hi hai, par agar `WHERE` condition bhool gaye toh **har row ka har row se milan** (cartesian product) ban jaata hai. Naye code me `JOIN ... ON` hi likho.

### INNER JOIN me ON aur WHERE ek jaise hain

```sql
SELECT e.name, d.name
FROM employees e
JOIN departments d ON e.dept_id = d.id
WHERE e.salary > 50000;
```

Extra filter ke liye `WHERE` hi lagao. (LEFT JOIN me ON aur WHERE ka fark bahut zaruri hai, wo aage aayega.)

---

## 2. LEFT JOIN and RIGHT JOIN

### LEFT JOIN (LEFT OUTER JOIN)

**LEFT JOIN** **left (pehli) table ki saari rows** deta hai, aur right table me jahan match mile wahan uska data. **Match na mile toh right table ke columns NULL aate hain.**

```sql
SELECT e.name AS employee, d.name AS department
FROM employees e
LEFT JOIN departments d
    ON e.dept_id = d.id;
```

```
┌──────────┬────────────┐
│ employee │ department │
├──────────┼────────────┤
│ Karan    │ IT         │
│ Aman     │ IT         │
│ Rahul    │ IT         │
│ Riya     │ HR         │
│ Neha     │ Sales      │
│ Priya    │ Sales      │
│ Vikas    │ NULL       │   ← match nahi mila, department ki jagah NULL
└──────────┴────────────┘
```

**Saare employees aaye** (Vikas bhi), chahe department ho ya na ho.

```
   employees          departments
  ┌─────────┐        ┌─────────┐
  │▓▓▓▓┌────┴────────┴────┐    │
  │▓▓▓▓│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│    │     ▓ = LEFT JOIN (poori left table + beech ka hissa)
  │▓▓▓▓└────┬────────┬────┘    │
  └─────────┘        └─────────┘
```

### RIGHT JOIN (RIGHT OUTER JOIN)

**RIGHT JOIN** **right (doosri) table ki saari rows** deta hai, aur left table me jahan match mile wahan ka data. Match na mile toh left ke columns NULL.

```sql
SELECT e.name AS employee, d.name AS department
FROM employees e
RIGHT JOIN departments d
    ON e.dept_id = d.id;
```

```
┌──────────┬────────────┐
│ employee │ department │
├──────────┼────────────┤
│ Karan    │ IT         │
│ Aman     │ IT         │
│ Rahul    │ IT         │
│ Riya     │ HR         │
│ Neha     │ Sales      │
│ Priya    │ Sales      │
│ NULL     │ Finance    │   ← Finance me koi employee nahi, employee NULL
└──────────┴────────────┘
```

**Saare departments aaye** (Finance bhi). Vikas nahi aaya, kyunki wo left table (employees) ki row hai jiska match nahi mila.

```
   employees          departments
  ┌─────────┐        ┌─────────┐
  │    ┌────┴────────┴────┐▓▓▓▓│
  │    │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│▓▓▓▓│     ▓ = RIGHT JOIN (poori right table + beech ka hissa)
  │    └────┬────────┬────┘▓▓▓▓│
  └─────────┘        └─────────┘
```

### LEFT aur RIGHT ek hi cheez hain

`A RIGHT JOIN B` aur `B LEFT JOIN A` **same result** dete hain. Isliye zyada tar log **sirf LEFT JOIN** use karte hain (table ka order badal ke).

```sql
-- Ye dono same hain
FROM employees e RIGHT JOIN departments d ON e.dept_id = d.id
FROM departments d LEFT JOIN employees e ON e.dept_id = d.id
```

### Table ka order kaise yaad rakho

```
FROM   A   LEFT JOIN   B
       ↑                ↑
   "left table"     "right table"
   (isme se SAARI    (isme se sirf
    rows aayengi)     match wali)
```

### LEFT JOIN ka sabse kaam ka use: "jinka match NAHI hai" (anti join)

**Sawaal: Kaun se employees kisi department me nahi hain?**

```sql
SELECT e.name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id
WHERE d.id IS NULL;
```

Result: **Vikas**

**Sawaal: Kaun se departments khaali hain (koi employee nahi)?**

```sql
SELECT d.name
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id
WHERE e.id IS NULL;
```

Result: **Finance**

**Kaise kaam karta hai:** LEFT JOIN match na milne par right table ke columns ko NULL kar deta hai. `WHERE right.id IS NULL` laga ke hum **wahi rows chhaant lete hain jinka match nahi mila.**

Ye pattern interview me bahut poochha jaata hai ("jis customer ne kabhi order nahi kiya", "jis product ki kabhi sale nahi hui").

### LEFT JOIN + GROUP BY: "zero" bhi dikhana

**Sawaal: Har department me kitne employees hain (jisme 0 wale bhi)?**

```sql
SELECT d.name, COUNT(e.id) AS total
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id
GROUP BY d.name;
```

```
┌─────────┬───────┐
│ name    │ total │
├─────────┼───────┤
│ IT      │ 3     │
│ HR      │ 1     │
│ Sales   │ 2     │
│ Finance │ 0     │   ← INNER JOIN me ye row aati hi nahi
└─────────┴───────┘
```

**Bahut zaruri dhyan:** `COUNT(e.id)` likha, `COUNT(*)` nahi. `COUNT(*)` Finance ke liye **1** dikhata (kyunki LEFT JOIN ne Finance ki ek row banayi hai, jisme employee NULL hai). `COUNT(e.id)` NULL ko nahi ginta, toh **0** aata hai.

### ON vs WHERE ka fark (LEFT JOIN me)

Ye sabse common galti hai. Dono me filter lagana alag cheez hai.

**ON me condition:**

```sql
SELECT d.name AS department, e.name AS employee
FROM departments d
LEFT JOIN employees e
    ON e.dept_id = d.id AND e.salary > 50000;
```

```
┌────────────┬──────────┐
│ department │ employee │
├────────────┼──────────┤
│ IT         │ Karan    │
│ HR         │ NULL     │   ← department aaya, par koi employee salary > 50000 nahi
│ Sales      │ Priya    │
│ Finance    │ NULL     │
└────────────┴──────────┘
```

Saare departments aaye. Filter **join ke dauraan** laga (match hone ki shart ka hissa).

**WHERE me condition:**

```sql
SELECT d.name AS department, e.name AS employee
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id
WHERE e.salary > 50000;
```

```
┌────────────┬──────────┐
│ department │ employee │
├────────────┼──────────┤
│ IT         │ Karan    │
│ Sales      │ Priya    │
└────────────┴──────────┘
```

HR aur Finance **gayab**. Kyunki join ke baad un rows ka `e.salary` NULL tha, aur `NULL > 50000` sach nahi hota, toh `WHERE` ne unhe hata diya. Matlab LEFT JOIN **INNER JOIN jaisa ban gaya.**

| Filter kahan   | Matlab                                                              |
| -------------- | ------------------------------------------------------------------- |
| **`ON` me**    | "Match hone ki shart" me. Left table ki saari rows bachi rehti hain |
| **`WHERE` me** | Join ke **baad** ka filter. NULL wali rows hat sakti hain           |

**Rule:** LEFT JOIN me **right table pe filter** lagana ho aur left ki saari rows chahiye, toh condition **`ON` me** rakho.

---

## 3. FULL OUTER JOIN (workaround in MySQL)

**FULL OUTER JOIN** dono tables ki **saari rows** deta hai. Jahan match mile wahan jodke, jahan na mile wahan doosri taraf NULL.

```
   employees          departments
  ┌─────────┐        ┌─────────┐
  │▓▓▓▓┌────┴────────┴────┐▓▓▓▓│
  │▓▓▓▓│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│▓▓▓▓│     ▓ = FULL OUTER JOIN (dono ki poori rows)
  │▓▓▓▓└────┬────────┬────┘▓▓▓▓│
  └─────────┘        └─────────┘
```

### Problem: MySQL me FULL OUTER JOIN nahi hota

PostgreSQL, SQL Server, Oracle me `FULL OUTER JOIN` likh sakte hain. **MySQL me ye keyword hai hi nahi.**

### Workaround: LEFT JOIN + RIGHT JOIN ko UNION karo

```sql
SELECT e.name AS employee, d.name AS department
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id

UNION

SELECT e.name AS employee, d.name AS department
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.id;
```

```
┌──────────┬────────────┐
│ employee │ department │
├──────────┼────────────┤
│ Karan    │ IT         │
│ Aman     │ IT         │
│ Rahul    │ IT         │
│ Riya     │ HR         │
│ Neha     │ Sales      │
│ Priya    │ Sales      │
│ Vikas    │ NULL       │   ← sirf LEFT JOIN se aaya
│ NULL     │ Finance    │   ← sirf RIGHT JOIN se aaya
└──────────┴────────────┘
```

**Kaise kaam karta hai:**

```
LEFT JOIN  → matched rows + left ki unmatched rows (Vikas)
RIGHT JOIN → matched rows + right ki unmatched rows (Finance)
UNION      → dono ko jodta hai aur DUPLICATE (matched rows jo dono me thi) hata deta hai
```

### Behtar tareeka (duplicate ke jhanjhat ke bina)

`UNION` duplicate rows hataata hai, par agar asli data me hi do ek jaisi rows ho sakti hain, toh wo bhi hat jaayengi. Isliye zyada safe:

```sql
SELECT e.name AS employee, d.name AS department
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id

UNION ALL

SELECT e.name, d.name
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.id
WHERE e.id IS NULL;
```

Pehla part: LEFT JOIN ki saari rows. Doosra part: **sirf right table ki unmatched rows** (`WHERE e.id IS NULL`). Dono ko `UNION ALL` se jodo. Koi duplicate hota hi nahi.

|                     | Tareeka 1 (`UNION`)            | Tareeka 2 (`UNION ALL` + `IS NULL`) |
| ------------------- | ------------------------------ | ----------------------------------- |
| Simple              | Haan                           | Thoda lamba                         |
| Asli duplicate rows | Kho sakti hain                 | Bachti hain                         |
| Speed               | Kam (duplicate hatane me kaam) | Zyada                               |

---

## 4. CROSS JOIN

**CROSS JOIN** do tables ki **har row ka har row se milan** banata hai. Isme `ON` condition nahi hoti. Isse **Cartesian product** kehte hain.

```
Rows ki ginti = table1 ki rows × table2 ki rows
```

### Example

Ek kapde ki dukaan: sizes aur colors ke saare combinations.

```sql
CREATE TABLE sizes (size VARCHAR(5));
CREATE TABLE colors (color VARCHAR(10));
INSERT INTO sizes VALUES ('S'), ('M');
INSERT INTO colors VALUES ('Red'), ('Blue'), ('Green');

SELECT s.size, c.color
FROM sizes s
CROSS JOIN colors c;
```

```
sizes     colors                 Result (2 × 3 = 6 rows)
┌──────┐  ┌───────┐              ┌──────┬───────┐
│ S    │  │ Red   │              │ S    │ Red   │
│ M    │  │ Blue  │     ───►     │ S    │ Blue  │
└──────┘  │ Green │              │ S    │ Green │
          └───────┘              │ M    │ Red   │
                                 │ M    │ Blue  │
                                 │ M    │ Green │
                                 └──────┴───────┘
```

### Kab use hota hai

| Use                            | Example                              |
| ------------------------------ | ------------------------------------ |
| **Saare combinations** banana  | Size × Color, Date × Product ka grid |
| Test data banana               | Kai tables ke combinations           |
| Calendar ya report ka skeleton | Har din × har department             |

### Khatra: galti se CROSS JOIN ban jaana

| Galti                                          | Kya hota hai                                                         |
| ---------------------------------------------- | -------------------------------------------------------------------- |
| `FROM a, b` (comma) me `WHERE` bhool gaye      | Cartesian product                                                    |
| MySQL me `JOIN` ke baad `ON` likhna bhool gaye | MySQL isko **chup-chaap CROSS JOIN maan leta hai** (error nahi deta) |

10,000 × 10,000 rows ka cross join = **10 crore rows**. Server hang ho sakta hai. Isliye join likhte waqt `ON` check karo.

---

## 5. SELF JOIN

**SELF JOIN** me ek table ko **apne aap se hi join** karte hain. Iske liye table ko do alag alias (naam) dene padte hain, jaise wo do alag tables ho.

### Kab chahiye

Jab table ki ek row ka **doosri row se relation** ho. Sabse common: **employee aur uska manager** (dono `employees` table me hain).

```
employees
┌────┬───────┬────────────┐
│ id │ name  │ manager_id │
├────┼───────┼────────────┤
│ 1  │ Karan │ NULL       │
│ 2  │ Aman  │ 1          │ ──► manager_id = 1 matlab Karan
│ 6  │ Priya │ 5          │ ──► manager_id = 5 matlab Neha
└────┴───────┴────────────┘
```

Manager ka naam bhi isi table me hai (`id` ke roop me). Isliye table ko apne aap se jodte hain.

### Example: har employee aur uska manager

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.id;
```

```
┌──────────┬─────────┐
│ employee │ manager │
├──────────┼─────────┤
│ Karan    │ NULL    │   ← Karan ka koi manager nahi
│ Aman     │ Karan   │
│ Rahul    │ Karan   │
│ Riya     │ Karan   │
│ Neha     │ Karan   │
│ Priya    │ Neha    │
│ Vikas    │ Aman    │
└──────────┴─────────┘
```

**Soch:**

```
e (employee ki copy)   m (manager ki copy)
e.manager_id  ───────► m.id
```

`e` aur `m` ek hi table ki **do kalpanik copies** hain.

**LEFT JOIN kyu?** Agar INNER JOIN lagate toh Karan (manager NULL) result se gayab ho jaata.

### Classic interview sawaal: jo apne manager se zyada kamaata hai

```sql
SELECT e.name AS employee, e.salary, m.name AS manager, m.salary AS manager_salary
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

```
┌──────────┬────────┬─────────┬────────────────┐
│ employee │ salary │ manager │ manager_salary │
├──────────┼────────┼─────────┼────────────────┤
│ Priya    │ 55000  │ Neha    │ 45000          │
└──────────┴────────┴─────────┴────────────────┘
```

### Doosra use: same department ke pairs

```sql
SELECT a.name AS emp1, b.name AS emp2, a.dept_id
FROM employees a
JOIN employees b
    ON a.dept_id = b.dept_id
   AND a.id < b.id;
```

```
┌───────┬───────┬─────────┐
│ emp1  │ emp2  │ dept_id │
├───────┼───────┼─────────┤
│ Karan │ Aman  │ 1       │
│ Karan │ Rahul │ 1       │
│ Aman  │ Rahul │ 1       │
│ Neha  │ Priya │ 3       │
└───────┴───────┴─────────┘
```

`a.id < b.id` isliye lagaya, taaki (Karan, Aman) aur (Aman, Karan) dono na aaye, aur koi apne aap ke saath na jude.

### Self join ke baare me dhyan

| Baat                 | Explanation                                                                                        |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| **Alias zaruri hai** | Warna MySQL ko pata nahi chalega kaun sa `employees` kaun sa                                       |
| **Hierarchy**        | Employee-manager, category-subcategory jaise tree structure me use hota hai                        |
| **Kitne levels**     | Self join sirf ek level deta hai. Poora tree (manager ka manager...) ke liye recursive CTE chahiye |

---

## 6. Joining Multiple Tables

Zyada tar real queries me **2 se zyada tables** jud-ti hain. Bas ek ke baad ek `JOIN` lagate jao.

### Example: kaun sa employee kaun se project pe, aur kis department me

Teen tables ka link:

```
employees ──► employee_projects ──► projects
    │
    └──► departments
```

```sql
SELECT e.name AS employee,
       p.title AS project,
       d.name AS department
FROM employees e
JOIN employee_projects ep ON e.id = ep.emp_id
JOIN projects p           ON p.id = ep.project_id
JOIN departments d        ON d.id = e.dept_id;
```

```
┌──────────┬─────────┬────────────┐
│ employee │ project │ department │
├──────────┼─────────┼────────────┤
│ Karan    │ Website │ IT         │
│ Aman     │ Website │ IT         │
│ Aman     │ CRM     │ IT         │
│ Riya     │ Payroll │ HR         │
│ Neha     │ CRM     │ Sales      │
│ Priya    │ CRM     │ Sales      │
└──────────┴─────────┴────────────┘
```

**Vikas** (jo Website pe hai) gayab hai, kyunki uska department NULL hai aur last wala `INNER JOIN departments` use hata deta hai.

### Vikas ko bachane ke liye: LEFT JOIN

```sql
SELECT e.name AS employee,
       p.title AS project,
       d.name AS department
FROM employees e
JOIN employee_projects ep ON e.id = ep.emp_id
JOIN projects p           ON p.id = ep.project_id
LEFT JOIN departments d   ON d.id = e.dept_id;
```

Ab Vikas bhi aayega (department NULL ke saath).

### Join ke kaam karne ka tareeka

```
employees  JOIN  employee_projects   →  pehla result (emp + unke project ids)
           ↓
     (pehla result)  JOIN  projects  →  project ke naam jude
           ↓
     (doosra result)  JOIN  departments → department ke naam jude
```

Har join **pichle result** ko lekar agli table se jodta hai.

### Many-to-many ka join

`employee_projects` ek **join table** hai (Keys wale section me padha tha). Employee aur Project ke beech seedha link nahi hai, **beech ki table se hoke** jaate hain. Isliye 3 tables ka join zaruri hai.

### Join karne ka tarika (soch)

1. **Pehle batao kya chahiye** (output ke columns, kis table me hain).
2. Un tables ke beech ka **raasta** dhundo (foreign keys se).
3. Har link ke liye ek `JOIN ... ON`.
4. **Zarurat ho toh LEFT JOIN** (jahan data missing ho sakta hai).
5. Phir `WHERE`, `GROUP BY`, `ORDER BY`.

### Joins ke saath GROUP BY

**Sawaal: Har project pe kitne employees hain?**

```sql
SELECT p.title, COUNT(ep.emp_id) AS team_size
FROM projects p
LEFT JOIN employee_projects ep ON ep.project_id = p.id
GROUP BY p.title;
```

```
┌─────────┬───────────┐
│ title   │ team_size │
├─────────┼───────────┤
│ Website │ 3         │
│ Payroll │ 1         │
│ CRM     │ 3         │
└─────────┴───────────┘
```

### Join ke baare me zaruri baatein

| Baat                                         | Explanation                                                                       |
| -------------------------------------------- | --------------------------------------------------------------------------------- |
| **One-to-many join rows badha deta hai**     | Ek department ke 3 employees hain toh department ki row result me 3 baar aati hai |
| **Is wajah se aggregate galat ho sakta hai** | Department ki `budget` ko join ke baad `SUM` karoge toh wo 3 guna ho jaayegi      |
| **INNER aur LEFT mix karne par dhyan**       | Beech me ek INNER JOIN, pehle ke LEFT JOIN ki NULL rows ko hata sakta hai         |
| **NULL kabhi match nahi karta**              | `NULL = NULL` sach nahi hota, isliye NULL key wali rows INNER JOIN me nahi aati   |
| **Join columns par index**                   | Foreign key par index (MySQL khud banata hai) join ko tez rakhta hai              |
| **Alias aur column naam**                    | Kai tables me same column naam ho toh alias lagao                                 |

### Performance ka chhota idea

| Tip                               | Kyu                                                |
| --------------------------------- | -------------------------------------------------- |
| Sirf zaruri columns `SELECT` karo | `SELECT *` kai tables ke saath bhaari ho jaata hai |
| Join columns par index ho         | Warna badi table pe slow                           |
| `WHERE` se pehle rows kam karo    | Kam rows join karni padengi                        |
| `EXPLAIN` se plan dekho           | (Indexes wale section me aayega)                   |

---

## 7. UNION and UNION ALL

**JOIN** tables ko **side by side (columns badha ke)** jodta hai. **UNION** do queries ke results ko **upar-neeche (rows badha ke)** jodta hai.

```
JOIN:                                    UNION:
┌─────┬─────┐   ┌─────┬─────┐            ┌─────┬─────┐
│ A1  │ A2  │ + │ B1  │ B2  │            │ A1  │ A2  │
└─────┴─────┘   └─────┴─────┘            ├─────┼─────┤
   ↓                                     │ B1  │ B2  │   ← rows neeche jud gayi
┌─────┬─────┬─────┬─────┐                └─────┴─────┘
│ A1  │ A2  │ B1  │ B2  │
└─────┴─────┴─────┴─────┘
 (columns badhe)                          (rows badhi)
```

### Example setup

Do customer tables (purane aur naye), jinme kuch overlap hai.

```sql
CREATE TABLE current_customers (name VARCHAR(30), city VARCHAR(30));
CREATE TABLE old_customers     (name VARCHAR(30), city VARCHAR(30));

INSERT INTO current_customers VALUES
('Aman', 'Jaipur'), ('Riya', 'Delhi'), ('Neha', 'Mumbai');

INSERT INTO old_customers VALUES
('Riya', 'Delhi'), ('Karan', 'Jaipur'), ('Neha', 'Mumbai');
```

```
current_customers          old_customers
┌───────┬────────┐         ┌───────┬────────┐
│ Aman  │ Jaipur │         │ Riya  │ Delhi  │   ← Riya aur Neha dono me hain
│ Riya  │ Delhi  │         │ Karan │ Jaipur │
│ Neha  │ Mumbai │         │ Neha  │ Mumbai │
└───────┴────────┘         └───────┴────────┘
```

### UNION: jodta hai aur duplicate hata deta hai

```sql
SELECT name, city FROM current_customers
UNION
SELECT name, city FROM old_customers;
```

```
┌───────┬────────┐
│ Aman  │ Jaipur │
│ Riya  │ Delhi  │   ← ek hi baar (duplicate hata diya)
│ Neha  │ Mumbai │   ← ek hi baar
│ Karan │ Jaipur │
└───────┴────────┘
4 rows
```

### UNION ALL: jodta hai, duplicate rakhta hai

```sql
SELECT name, city FROM current_customers
UNION ALL
SELECT name, city FROM old_customers;
```

```
┌───────┬────────┐
│ Aman  │ Jaipur │
│ Riya  │ Delhi  │
│ Neha  │ Mumbai │
│ Riya  │ Delhi  │   ← duplicate bhi aaya
│ Karan │ Jaipur │
│ Neha  │ Mumbai │   ← duplicate bhi aaya
└───────┴────────┘
6 rows
```

### UNION vs UNION ALL

|                  | UNION                               | UNION ALL                                              |
| ---------------- | ----------------------------------- | ------------------------------------------------------ |
| **Duplicates**   | **Hata deta hai**                   | **Rakhta hai**                                         |
| **Speed**        | Dheema (duplicate dhundhne ka kaam) | **Tez**                                                |
| **Kab use karo** | Unique list chahiye                 | Saari rows chahiye, ya pata hai ki duplicate nahi hain |
| **Default?**     | Haan (sirf `UNION` likhne par)      | Nahi, `ALL` likhna padta hai                           |

**Rule:** Jab duplicate hatane ki zarurat na ho toh **`UNION ALL`** use karo, kyunki wo tez hai.

### UNION ke rules

| Rule                              | Explanation                                                         |
| --------------------------------- | ------------------------------------------------------------------- |
| **Columns ki ginti same**         | Dono queries me barabar columns                                     |
| **Data types compatible**         | Position ke hisaab se type milte hone chahiye (name ke saamne name) |
| **Column ka naam pehli query se** | Result me naam pehli `SELECT` ke columns ka aata hai                |
| **Position se match**             | Naam se nahi, **position** se columns jude jaate hain               |
| **ORDER BY sabse last me**        | Poore result pe lagta hai                                           |

```sql
SELECT name, city FROM current_customers
UNION
SELECT name, city FROM old_customers
ORDER BY name;          -- poore union ke result ko sort
```

**Galti:**

```sql
SELECT name, city FROM current_customers
UNION
SELECT name FROM old_customers;
-- ERROR 1222: The used SELECT statements have a different number of columns
```

### UNION ka common use

| Use                             | Example                                                               |
| ------------------------------- | --------------------------------------------------------------------- |
| Alag tables ka data ek list me  | Current aur archived orders                                           |
| Alag conditions ka result jodna | Ek query me "high salary" aur doosri me "recent joiners"              |
| **FULL OUTER JOIN workaround**  | LEFT JOIN `UNION` RIGHT JOIN                                          |
| Label ke saath jodna            | `SELECT name, 'Current' AS type ... UNION ALL SELECT name, 'Old' ...` |

```sql
SELECT name, city, 'Current' AS status FROM current_customers
UNION ALL
SELECT name, city, 'Old'     AS status FROM old_customers;
```

### JOIN vs UNION

|                    | JOIN                       | UNION                                    |
| ------------------ | -------------------------- | ---------------------------------------- |
| Kaise jodta hai    | **Columns** (side by side) | **Rows** (upar-neeche)                   |
| Condition          | `ON` se match              | Koi condition nahi                       |
| Tables ka relation | Foreign key jaisa link     | Koi link zaruri nahi, bas same structure |
| Result             | Zyada columns              | Zyada rows                               |

---

## 8. INTERSECT and EXCEPT (idea)

Ye do operators bhi **do queries ke results** pe kaam karte hain (UNION ke jaise).

| Operator    | Kya deta hai                                 | Venn                 |
| ----------- | -------------------------------------------- | -------------------- |
| `INTERSECT` | **Dono** results me common rows              | Beech ka hissa       |
| `EXCEPT`    | **Pehle** result me hain, **doosre me nahi** | Pehle ka bacha hissa |

```
A = current_customers        B = old_customers

UNION      →  A + B (sab, duplicate hata ke)
INTERSECT  →  A aur B dono me jo hai
EXCEPT     →  A me hai par B me nahi
```

### Example

```sql
-- Dono me jo customers hain
SELECT name, city FROM current_customers
INTERSECT
SELECT name, city FROM old_customers;
```

```
┌──────┬────────┐
│ Riya │ Delhi  │
│ Neha │ Mumbai │
└──────┴────────┘
```

```sql
-- Current me hain, par old me nahi (naye customers)
SELECT name, city FROM current_customers
EXCEPT
SELECT name, city FROM old_customers;
```

```
┌──────┬────────┐
│ Aman │ Jaipur │
└──────┴────────┘
```

### MySQL version ka dhyan

| MySQL version                 | Status                                 |
| ----------------------------- | -------------------------------------- |
| **8.0.31 aur uske baad**      | `INTERSECT` aur `EXCEPT` **supported** |
| Isse purane (5.7, 8.0.30 tak) | **Supported nahi**, workaround chahiye |

Apna version: `SELECT VERSION();`

### Workaround (purane MySQL ya doosre tareeke)

**INTERSECT ka workaround:** INNER JOIN ya `IN`

```sql
SELECT DISTINCT c.name, c.city
FROM current_customers c
JOIN old_customers o ON c.name = o.name AND c.city = o.city;
```

**EXCEPT ka workaround:** LEFT JOIN + `IS NULL` ya `NOT EXISTS`

```sql
SELECT c.name, c.city
FROM current_customers c
LEFT JOIN old_customers o ON c.name = o.name AND c.city = o.city
WHERE o.name IS NULL;
```

```sql
SELECT c.name, c.city
FROM current_customers c
WHERE NOT EXISTS (
    SELECT 1 FROM old_customers o
    WHERE o.name = c.name AND o.city = c.city
);
```

### INTERSECT / EXCEPT ke rules

| Rule                                            | Explanation                                                    |
| ----------------------------------------------- | -------------------------------------------------------------- |
| UNION jaise **columns ki ginti aur types** same |                                                                |
| Default me **duplicate hatate hain**            | `INTERSECT ALL`, `EXCEPT ALL` bhi hote hain (naye versions me) |
| **NULL ko barabar maante hain**                 | Ye `=` se alag hai (set operations me NULL = NULL)             |

### Set operations ek saath

| Operator    | Result                     |
| ----------- | -------------------------- |
| `UNION`     | A ya B (duplicate hata ke) |
| `UNION ALL` | A aur B ki saari rows      |
| `INTERSECT` | Sirf dono me common        |
| `EXCEPT`    | A me hai, B me nahi        |

---

## Saare joins ek nazar me

```
        A (left)        B (right)

INNER JOIN      →  sirf A ∩ B (dono me match)
LEFT JOIN       →  poora A + B se match
RIGHT JOIN      →  poora B + A se match
FULL OUTER JOIN →  poora A + poora B      (MySQL me UNION se)
CROSS JOIN      →  A ki har row × B ki har row
SELF JOIN       →  table ka khud se join (A aur A)
```

| Join                | Kaun si rows aati hain    | Match na mile toh               |
| ------------------- | ------------------------- | ------------------------------- |
| **INNER JOIN**      | Sirf matching             | Row hat jaati hai               |
| **LEFT JOIN**       | Left ki saari + matching  | Right ke columns NULL           |
| **RIGHT JOIN**      | Right ki saari + matching | Left ke columns NULL            |
| **FULL OUTER JOIN** | Dono ki saari             | Doosri taraf NULL               |
| **CROSS JOIN**      | Har combination           | Condition nahi hoti             |
| **SELF JOIN**       | Table ka khud se          | Alias ke saath kisi bhi type ka |

### Kaunsa join kab

| Sawaal                                             | Join                                     |
| -------------------------------------------------- | ---------------------------------------- |
| "Employees aur unke departments" (sirf jinke hain) | INNER JOIN                               |
| "Saare employees, department ho ya na ho"          | LEFT JOIN                                |
| "Jinka koi match nahi (jaise bina department ke)"  | LEFT JOIN + `IS NULL`                    |
| "Har department me kitne (0 wale bhi)"             | LEFT JOIN + `COUNT(right.id)` + GROUP BY |
| "Saare combinations"                               | CROSS JOIN                               |
| "Employee aur uska manager"                        | SELF JOIN                                |
| "Dono me jo hai / ek me hai doosre me nahi"        | INTERSECT / EXCEPT (ya JOIN / LEFT JOIN) |
| "Do alag tables ki list ek me"                     | UNION / UNION ALL                        |

---

## Spring Boot / JPA se link

| SQL                    | JPA / JPQL                                                      |
| ---------------------- | --------------------------------------------------------------- |
| `INNER JOIN`           | `JOIN` (JPQL me `SELECT e FROM Employee e JOIN e.department d`) |
| `LEFT JOIN`            | `LEFT JOIN`                                                     |
| **N+1 problem ka fix** | `JOIN FETCH` (ek hi query me parent aur child laata hai)        |
| Self join              | Entity ka khud pe `@ManyToOne` (manager)                        |

Isliye SQL joins samajhna JPA me N+1 problem aur `JOIN FETCH` samajhne ke liye bhi zaruri hai.

---

## Common galtiyan aur errors

| Problem / Error                                 | Wajah / Fix                                                                 |
| ----------------------------------------------- | --------------------------------------------------------------------------- |
| Error `1052` Column is ambiguous                | Dono tables me same naam ka column. `e.id`, `d.name` jaisa likho            |
| LEFT JOIN ka result INNER JOIN jaisa            | Right table ka filter `WHERE` me lagaya. Use `ON` me rakho                  |
| Department me 0 employees wala row nahi aa raha | INNER JOIN use kiya. LEFT JOIN lagao                                        |
| 0 ki jagah 1 count aa raha hai                  | `COUNT(*)` lagaya. `COUNT(right_table.id)` lagao                            |
| Rows bahut zyada aa gayi (explode)              | `ON` condition galat/bhool gaye (CROSS JOIN ban gaya), ya many-to-many join |
| Aggregate ka number double/triple               | One-to-many join ne rows badha di. `DISTINCT` ya subquery use karo          |
| NULL wali row join me nahi aa rahi              | `NULL = NULL` sach nahi hota. LEFT JOIN lagao                               |
| Error `1222` (UNION)                            | Dono SELECT me columns ki ginti alag                                        |
| `FULL OUTER JOIN` syntax error                  | MySQL me nahi hai. `LEFT JOIN UNION RIGHT JOIN`                             |
| `INTERSECT` / `EXCEPT` syntax error             | MySQL 8.0.31 se pehle ka version. Workaround use karo                       |
| Self join me "Not unique table/alias"           | Dono copies ko alag alias do (`e`, `m`)                                     |
| Join bahut slow                                 | Join column par index nahi, ya `SELECT *`, ya bahut badi tables             |

---

## Quick Revision (ek line me)

| Topic                      | Ek line me                                                               |
| -------------------------- | ------------------------------------------------------------------------ |
| JOIN                       | Do tables ko common column (aksar foreign key) se jodta hai              |
| Join kyu                   | Normalization ke baad data alag tables me hota hai                       |
| INNER JOIN                 | Sirf matching rows, jiska match nahi wo hat jaata hai                    |
| LEFT JOIN                  | Left ki saari rows + right se match, na mile toh NULL                    |
| RIGHT JOIN                 | Right ki saari rows + left se match, na mile toh NULL                    |
| LEFT vs RIGHT              | Table ka order badlo toh same. Zyada tar LEFT hi use hota hai            |
| Anti join                  | `LEFT JOIN ... WHERE right.id IS NULL` (jinka match nahi)                |
| LEFT JOIN + COUNT          | `COUNT(right.col)` likho, `COUNT(*)` nahi, taaki 0 aaye                  |
| ON vs WHERE (LEFT JOIN)    | Right table ka filter `ON` me, warna LEFT JOIN INNER ban jaata hai       |
| FULL OUTER JOIN            | MySQL me nahi. `LEFT JOIN UNION RIGHT JOIN`                              |
| CROSS JOIN                 | Har row ka har row se milan (m × n), `ON` nahi hota                      |
| SELF JOIN                  | Table ko apne aap se join, do alias ke saath (employee aur manager)      |
| Multiple tables            | Ek ke baad ek `JOIN ... ON` lagao, har link ek `ON`                      |
| Many-to-many join          | Beech ki join table se hoke 3 tables ka join                             |
| Join aur rows              | One-to-many join rows badha deta hai, aggregate dhyan se                 |
| UNION                      | Do queries ki rows upar-neeche jodta hai, **duplicate hata deta hai**    |
| UNION ALL                  | Duplicate **rakhta hai**, tez hai                                        |
| UNION ke rules             | Columns ki ginti aur types same, naam pehli query se, `ORDER BY` last me |
| INTERSECT                  | Dono results me common rows                                              |
| EXCEPT                     | Pehle me hai, doosre me nahi                                             |
| INTERSECT / EXCEPT version | MySQL 8.0.31+ me. Purane me JOIN / `NOT EXISTS` workaround               |
| JOIN vs UNION              | JOIN columns badhata hai, UNION rows badhata hai                         |
| JPA me                     | `JOIN FETCH` se N+1 problem ka fix                                       |
