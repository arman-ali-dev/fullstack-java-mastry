# Views, CTE aur Recursive CTE (MySQL 8) - Notes aur Practice

**Order:** Setup, View, CTE, Recursive CTE (basic), Practice, Jawab.

## 0. Setup (ek baar chalao)

```sql
CREATE DATABASE IF NOT EXISTS practice_cte;
USE practice_cte;

CREATE TABLE customers (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    city VARCHAR(50)
);
CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT,
    amount INT,
    status VARCHAR(20)
);
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(20),
    salary INT,
    manager_id INT
);
INSERT INTO customers VALUES
(1,'Aman','Delhi'), (2,'Bhavna','Mumbai'), (3,'Chirag','Delhi'),
(4,'Divya','Pune'), (5,'Esha','Mumbai');
INSERT INTO orders VALUES
(101,1,500,'PAID'), (102,1,1500,'PAID'), (103,2,700,'PAID'),
(104,2,200,'CANCELLED'), (105,3,3000,'PAID'), (106,NULL,400,'PENDING');
INSERT INTO employees VALUES
(1,'Ravi','IT',90000,NULL), (2,'Sneha','IT',70000,1), (3,'Karan','IT',50000,2),
(4,'Meena','HR',60000,1), (5,'John','HR',40000,4), (6,'Pooja','Sales',55000,1);
```

`employees` me `manager_id` batata hai ki kiska boss kaun hai:

```text
Ravi (1)
├── Sneha (2)
│   └── Karan (3)
├── Meena (4)
│   └── John (5)
└── Pooja (6)
```

---

## 1. View

### Problem

Office me kisi ko employees ki list deni hai, par **salary nahi dikhani**. Aur PAID orders wali lambi query tum project me baar baar likh rahe ho.

### Samjho

Phone me number ko "Mummy" naam se save karte ho, phir har baar number type nahi karte.

**Isi cheez ka asli naam hai View.** Yaani ek `SELECT` query jo database me ek naam se save hai.
(Example sirf samjhane ke liye tha. Aage se hum sirf View bolenge.)

### Banao

```sql
CREATE OR REPLACE VIEW employee_public AS
SELECT id, name, department
FROM employees;

SELECT * FROM employee_public WHERE department = 'HR';
```

Result: Meena aur John. `salary` column is View me hai hi nahi.

| Hissa                    | Matlab                                   |
| ------------------------ | ---------------------------------------- |
| `CREATE OR REPLACE VIEW` | View banao, pehle se ho toh naya rakh do |
| `employee_public`        | View ka naam                             |
| `AS SELECT ...`          | Ye query save hogi                       |

### Andar kya hota hai

View **data store nahi karta**, sirf query. Jab tum View par `SELECT` karte ho, MySQL save ki hui query ko table ke taaze data par chalata hai.

```text
Tumhari query  ->  View ki saved query  ->  asli table  ->  result
```

Isliye:

- Table me data badla toh View me turant dikhega.
- View se query apne aap tez nahi hoti.

### Join wala View

```sql
CREATE OR REPLACE VIEW paid_orders AS
SELECT o.id, c.name, o.amount
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.status = 'PAID';

SELECT name, SUM(amount) AS total
FROM paid_orders
GROUP BY name;
```

Join ek baar likha. Ab `paid_orders` par table ki tarah `WHERE`, `GROUP BY`, `ORDER BY` sab laga sakte ho.

### Kya View se data update hota hai?

**Simple View** (ek table, bina `GROUP BY`, `DISTINCT`, `SUM` jaisi cheezon ke) par `UPDATE` chal jaata hai, aur badlav **asli table** me hota hai. `GROUP BY` wale View par `UPDATE` nahi chalta, kyunki MySQL ko pata nahi ki kaunsi asli row badle. Project me View ko aam taur par sirf padhne ke liye rakho.

### Hatana

```sql
DROP VIEW employee_public;
```

Sirf View hatta hai, table ka data waisa hi rehta hai.

---

## 2. CTE (`WITH` clause)

### Problem

Sawal: jin departments ka average salary company ke average se zyada hai, unke employees dikhao. Ise nested subquery me likhoge toh bracket ke andar bracket ho jayega aur padhna mushkil.

### Samjho

Maths me pehle side me likhte ho "total = ...", phir neeche us `total` ko use karte ho.

**Isi cheez ka asli naam hai CTE** (Common Table Expression). Yaani query ke ek hisse ko upar naam dena aur neeche table ki tarah use karna.
(Example sirf samjhane ke liye tha. Aage se hum sirf CTE bolenge.)

```sql
WITH dept_avg AS (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
)
SELECT e.name, e.department, d.avg_salary
FROM employees e
JOIN dept_avg d ON d.department = e.department
WHERE d.avg_salary > (SELECT AVG(salary) FROM employees);
```

### Step by step

**Step 1:** bracket wali query se `dept_avg` banta hai:

| department | avg_salary |
| ---------- | ---------- |
| HR         | 50000      |
| IT         | 70000      |
| Sales      | 55000      |

**Step 2:** company ka average 60833 hai.

**Step 3:** har employee ke saath uske department ka average juda, phir 60833 se upar wale bache. Sirf IT: Ravi, Sneha, Karan.

### Do CTE ek saath

`WITH` ek hi baar, beech me comma. Neeche wala CTE upar wale ko use kar sakta hai.

```sql
WITH totals AS (
    SELECT customer_id, SUM(amount) AS total
    FROM orders
    WHERE status = 'PAID'
    GROUP BY customer_id
),
big AS (
    SELECT customer_id, total FROM totals WHERE total > 1000
)
SELECT c.name, b.total
FROM big b
JOIN customers c ON c.id = b.customer_id;
```

```text
orders  ->  totals (har customer ka jod)  ->  big (1000 se upar)  ->  naam jodo
```

### View aur CTE

|                     | View                         | CTE                           |
| ------------------- | ---------------------------- | ----------------------------- |
| Kahan rehta hai     | Database me save             | Sirf us ek query me           |
| Doosri query me use | Haan                         | Nahi                          |
| Kab lo              | Wahi query baar baar chahiye | Ek badi query saaf likhni hai |

---

## 3. Recursive CTE (basic idea)

### Problem

Sawal: Ravi ke neeche **saare** log dikhao, seedhe bhi aur unke neeche wale bhi. Ek `JOIN` se sirf ek level milta hai. Levels kitne hain, ye pehle se pata nahi.

### Samjho

Family me pehle dada ko likhte ho, phir unke bachche, phir un bachchon ke bachche, jab tak koi na bache. Har baar pichle step me mile logon se agle dhoondte ho.

**Isi cheez ka asli naam hai Recursive CTE.** Yaani aisa CTE jo apne hi pichle result ko dobara use karta hai.
(Example sirf samjhane ke liye tha. Aage se hum sirf Recursive CTE bolenge.)

### Pehle sabse simple: 1 se 5 tak

```sql
WITH RECURSIVE nums AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM nums WHERE n < 5
)
SELECT n FROM nums;
```

| Hissa                    | Naam           | Kaam                                  |
| ------------------------ | -------------- | ------------------------------------- |
| `SELECT 1 AS n`          | Anchor         | Shuruaat, ek hi baar chalta hai       |
| `UNION ALL`              |                | Naye rows neeche jodta hai            |
| `SELECT n + 1 FROM nums` | Recursive part | Pichli baar ki row se agli banata hai |
| `WHERE n < 5`            | Rukne ki shart | Iske bina rukega nahi                 |

```text
Anchor      -> 1
Round 1     -> 1 se 2
Round 2     -> 2 se 3
Round 3     -> 3 se 4
Round 4     -> 4 se 5
Round 5     -> 5 < 5 galat, koi row nahi, ruk gaya
```

### Ab employee tree

```sql
WITH RECURSIVE team AS (
    SELECT id, name, 0 AS level
    FROM employees
    WHERE id = 1

    UNION ALL

    SELECT e.id, e.name, t.level + 1
    FROM employees e
    JOIN team t ON e.manager_id = t.id
)
SELECT name, level FROM team ORDER BY level, id;
```

| Round  | Kya mila                                    | level |
| ------ | ------------------------------------------- | ----- |
| Anchor | Ravi                                        | 0     |
| 1      | Sneha, Meena, Pooja (manager Ravi)          | 1     |
| 2      | Karan (manager Sneha), John (manager Meena) | 2     |
| 3      | koi nahi, ruk gaya                          |       |

`e.manager_id = t.id` ka matlab: "wo employee lao jiska manager pichle round me mila tha".

**Yaad rakhne layak:** anchor, `UNION ALL`, recursive part, rukne ki shart. Interview me itna idea kaafi hota hai. Comments ke reply, category ke andar category, aise data me kaam aata hai.

---

## 4. Practice

Sawal order me karo. **Expected** se apna result milao.

### View

**Q1.** `delhi_customers` View banao (`id`, `name`), phir usse saari rows dikhao.
Expected: 1 Aman; 3 Chirag

**Q2.** `it_staff` View banao (`name`, `salary`), phir usse 60000 se zyada wale dikhao.
Expected: Ravi 90000; Sneha 70000

**Q3.** `customer_totals` View banao: har `customer_id` ka `PAID` total. Phir sabse bada total wala dikhao.
Expected: 3 3000

**Q4.** `customer_totals` ko `customers` se join karke `name` aur `total` dikhao.
Expected: Aman 2000; Bhavna 700; Chirag 3000

**Q5.** `emp_manager` View banao jisme employee ka naam aur manager ka naam ho. Manager na ho toh bhi employee aaye.
Expected: Ravi NULL; Sneha Ravi; Karan Sneha; Meena Ravi; John Meena; Pooja Ravi

**Q6.** `emp_manager` se wo employees dikhao jinka manager Ravi hai.
Expected: Sneha; Meena; Pooja

### CTE

**Q7.** CTE `paid` me sirf `PAID` orders rakho, phir 600 se bade dikhao (`id`, `amount`).
Expected: 102 1500; 103 700; 105 3000

**Q8.** CTE se har customer ke orders ki ginti nikalo, phir 2 ya zyada wale (`customer_id`).
Expected: 1; 2

**Q9.** CTE me company ka average salary nikalo, phir usse zyada kamane wale (`name`).
Expected: Ravi; Sneha

**Q10.** CTE se har department ka sabse bada salary nikalo, phir us salary wale ka `name` aur `department`.
Expected: Ravi IT; Meena HR; Pooja Sales

**Q11.** CTE se department wise log gino, phir sabse zyada logon wala department.
Expected: IT 3

**Q12.** CTE `buyers` (jinke orders hain) banao, phir `LEFT JOIN` se wo customers jinka koi order nahi.
Expected: Divya; Esha

**Q13.** Do CTE: pehle har customer ka `PAID` total, phir un totals ka average. Average se zyada kharch wale (`name`).
Expected: Aman; Chirag

**Q14.** CTE se har city ka `PAID` total (`city`, `total`).
Expected: Delhi 5000; Mumbai 700

### Recursive CTE

**Q15.** 1 se 10 tak ke number banao.
Expected: 1; 2; 3; 4; 5; 6; 7; 8; 9; 10

**Q16.** 2 se 10 tak sirf even number banao.
Expected: 2; 4; 6; 8; 10

**Q17.** Sneha (id 2) aur uske neeche wale saare log (`name`).
Expected: Sneha; Karan

**Q18.** John (id 5) se upar saare boss tak ki chain (`name`). Hint: join ulta hoga.
Expected: John; Meena; Ravi

### Final Test (upar dekhe bina)

**Q19.** `cancelled_orders` View banao, usse `id` aur `amount` dikhao.
Expected: 104 200

**Q20.** CTE se wo departments jinka total salary 100000 se zyada hai.
Expected: IT

**Q21.** Recursive CTE se Ravi ke neeche har level par kitne log hain (`level`, `people`).
Expected: 0 1; 1 3; 2 2

---

## 5. Jawab

Query alag ho sakti hai, result sahi hona chahiye.

### View

**Q1.**

```sql
CREATE OR REPLACE VIEW delhi_customers AS
SELECT id, name FROM customers WHERE city = 'Delhi';
SELECT * FROM delhi_customers ORDER BY id;
```

**Q2.**

```sql
CREATE OR REPLACE VIEW it_staff AS
SELECT id, name, salary FROM employees WHERE department = 'IT';
SELECT name, salary FROM it_staff WHERE salary > 60000 ORDER BY id;
```

**Q3.**

```sql
CREATE OR REPLACE VIEW customer_totals AS
SELECT customer_id, SUM(amount) AS total FROM orders WHERE status = 'PAID' GROUP BY customer_id;
SELECT customer_id, total FROM customer_totals ORDER BY total DESC LIMIT 1;
```

**Q4.**

```sql
SELECT c.name, t.total FROM customer_totals t
JOIN customers c ON c.id = t.customer_id ORDER BY c.id;
```

**Q5.**

```sql
CREATE OR REPLACE VIEW emp_manager AS
SELECT e.id, e.name AS employee, m.name AS manager FROM employees e LEFT JOIN employees m ON m.id = e.manager_id;
SELECT employee, manager FROM emp_manager ORDER BY id;
```

**Q6.**

```sql
SELECT employee FROM emp_manager WHERE manager = 'Ravi' ORDER BY id;
```

### CTE

**Q7.**

```sql
WITH paid AS (SELECT id, amount FROM orders WHERE status = 'PAID')
SELECT id, amount FROM paid WHERE amount > 600 ORDER BY id;
```

**Q8.**

```sql
WITH c AS (SELECT customer_id, COUNT(*) AS total FROM orders GROUP BY customer_id)
SELECT customer_id FROM c WHERE total >= 2 ORDER BY customer_id;
```

**Q9.**

```sql
WITH a AS (SELECT AVG(salary) AS avg_salary FROM employees)
SELECT e.name FROM employees e CROSS JOIN a WHERE e.salary > a.avg_salary ORDER BY e.id;
```

**Q10.**

```sql
WITH m AS (SELECT department, MAX(salary) AS top FROM employees GROUP BY department)
SELECT e.name, e.department FROM employees e JOIN m ON m.department = e.department AND e.salary = m.top ORDER BY e.id;
```

**Q11.**

```sql
WITH d AS (SELECT department, COUNT(*) AS total FROM employees GROUP BY department)
SELECT department, total FROM d ORDER BY total DESC LIMIT 1;
```

**Q12.**

```sql
WITH buyers AS (SELECT DISTINCT customer_id FROM orders WHERE customer_id IS NOT NULL)
SELECT c.name FROM customers c LEFT JOIN buyers b ON b.customer_id = c.id
WHERE b.customer_id IS NULL ORDER BY c.id;
```

**Q13.**

```sql
WITH totals AS (SELECT customer_id, SUM(amount) AS total FROM orders WHERE status = 'PAID' GROUP BY customer_id),
av AS (SELECT AVG(total) AS avg_total FROM totals)
SELECT c.name FROM totals t CROSS JOIN av
JOIN customers c ON c.id = t.customer_id WHERE t.total > av.avg_total;
```

**Q14.**

```sql
WITH city_total AS (SELECT c.city, SUM(o.amount) AS total FROM orders o JOIN customers c ON c.id = o.customer_id WHERE o.status = 'PAID' GROUP BY c.city)
SELECT city, total FROM city_total ORDER BY city;
```

### Recursive CTE

**Q15.**

```sql
WITH RECURSIVE n AS (SELECT 1 AS x UNION ALL SELECT x + 1 FROM n WHERE x < 10)
SELECT x FROM n;
```

**Q16.**

```sql
WITH RECURSIVE n AS (SELECT 2 AS x UNION ALL SELECT x + 2 FROM n WHERE x < 10)
SELECT x FROM n;
```

**Q17.**

```sql
WITH RECURSIVE t AS (SELECT id, name FROM employees WHERE id = 2
UNION ALL SELECT e.id, e.name FROM employees e JOIN t ON e.manager_id = t.id)
SELECT name FROM t ORDER BY id;
```

**Q18.**

```sql
WITH RECURSIVE up AS (SELECT id, name, manager_id, 0 AS step FROM employees WHERE id = 5
UNION ALL SELECT e.id, e.name, e.manager_id, u.step + 1 FROM employees e JOIN up u ON e.id = u.manager_id)
SELECT name FROM up ORDER BY step;
```

### Final Test (upar dekhe bina)

**Q19.**

```sql
CREATE OR REPLACE VIEW cancelled_orders AS
SELECT id, amount FROM orders WHERE status = 'CANCELLED';
SELECT * FROM cancelled_orders;
```

**Q20.**

```sql
WITH d AS (SELECT department, SUM(salary) AS total FROM employees GROUP BY department)
SELECT department FROM d WHERE total > 100000 ORDER BY department;
```

**Q21.**

```sql
WITH RECURSIVE t AS (SELECT id, 0 AS level FROM employees WHERE id = 1
UNION ALL SELECT e.id, t.level + 1 FROM employees e JOIN t ON e.manager_id = t.id)
SELECT level, COUNT(*) AS people FROM t GROUP BY level ORDER BY level;
```

---

## Common errors / dikkatein

| Error                                           | Wajah                                                              | Fix                               |
| ----------------------------------------------- | ------------------------------------------------------------------ | --------------------------------- |
| `Table 'delhi_customers' already exists`        | View pehle se bana hai                                             | `CREATE OR REPLACE VIEW`          |
| `Table ... doesn't exist` (CTE ke naam par)     | CTE ko agli query me use kiya                                      | CTE sirf apni query me chalta hai |
| Do CTE me syntax error                          | Doosri baar bhi `WITH` likha                                       | Comma lagao, `WITH` ek hi baar    |
| `Recursive query aborted after 1001 iterations` | Rukne ki shart nahi, ya data me chakkar (A ka boss B, B ka boss A) | `WHERE` shart aur data check karo |
| `target table ... is not updatable`             | `GROUP BY` wale View par `UPDATE`                                  | Asli table update karo            |

## Quick Revision

| Concept       | Matlab                                |
| ------------- | ------------------------------------- |
| View          | Naam se save ki hui query             |
| `DROP VIEW`   | Sirf View hatta hai, data nahi        |
| CTE           | Ek query ke andar naam wala hissa     |
| Do CTE        | Ek `WITH`, beech me comma             |
| Recursive CTE | Anchor + `UNION ALL` + recursive part |
