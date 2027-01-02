# Subqueries aur IN vs EXISTS (MySQL 8) - Notes aur Practice

**Aaj ka order:** Setup, Scalar, Column, Correlated, IN vs EXISTS, Table subquery, Final Test.

**Har section me:** pehle samjho, examples khud chalao, phir usi section ke sawal karo. Jawab file ke end me hain. Pehle khud likho, atko toh 5 minute socho, phir jawab dekho.

## 0. Setup (ek baar chalao)

```sql
CREATE DATABASE IF NOT EXISTS practice_subquery;
USE practice_subquery;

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
    salary INT
);
INSERT INTO customers VALUES
(1,'Aman','Delhi'), (2,'Bhavna','Mumbai'), (3,'Chirag','Delhi'),
(4,'Divya','Pune'), (5,'Esha','Mumbai');
INSERT INTO orders VALUES
(101,1,500,'PAID'), (102,1,1500,'PAID'), (103,2,700,'PAID'),
(104,2,200,'CANCELLED'), (105,3,3000,'PAID'), (106,NULL,400,'PENDING');
INSERT INTO employees VALUES
(1,'Ravi','IT',90000), (2,'Sneha','IT',70000), (3,'Karan','IT',50000),
(4,'Meena','HR',60000), (5,'John','HR',40000), (6,'Pooja','Sales',55000);
```

Teeno tables aise dikhte hain:

**customers**

| id | name | city |
|---|---|---|
| 1 | Aman | Delhi |
| 2 | Bhavna | Mumbai |
| 3 | Chirag | Delhi |
| 4 | Divya | Pune |
| 5 | Esha | Mumbai |

**orders**

| id | customer_id | amount | status |
|---|---|---|---|
| 101 | 1 | 500 | PAID |
| 102 | 1 | 1500 | PAID |
| 103 | 2 | 700 | PAID |
| 104 | 2 | 200 | CANCELLED |
| 105 | 3 | 3000 | PAID |
| 106 | NULL | 400 | PENDING |

**employees**

| id | name | department | salary |
|---|---|---|---|
| 1 | Ravi | IT | 90000 |
| 2 | Sneha | IT | 70000 |
| 3 | Karan | IT | 50000 |
| 4 | Meena | HR | 60000 |
| 5 | John | HR | 40000 |
| 6 | Pooja | Sales | 55000 |

---

## Subquery hoti kya hai

### Problem

Sawal: sabse mehenga order kaunsa hai, average se zyada wale orders kaunse hain?

Dusre sawal me pehle average pata hona chahiye. Tum do query chalaoge:

```sql
SELECT AVG(amount) FROM orders;             -- 1050
SELECT * FROM orders WHERE amount > 1050;
```

Dikkat: `1050` tumne haath se likha. Naya order aate hi average badal jayega aur query galat ho jayegi.

### Samjho

Dost poochhe "kya tum class ke average se lambe ho?" toh pehle tum average nikaloge, phir apni height compare karoge. Ek sawal ke andar doosra sawal.

**Isi cheez ka asli naam hai Subquery.** Yaani ek query ke andar bracket me doosri query.
(Example sirf samjhane ke liye tha. Aage se hum sirf Subquery bolenge.)

Andar wali ko **inner query**, bahar wali ko **outer query** kehte hain.

---

## 1. Scalar Subquery

**Scalar** matlab inner query **ek hi value** deti hai: ek row, ek column.

```sql
SELECT id, amount
FROM orders
WHERE amount > (SELECT AVG(amount) FROM orders);
```

MySQL isko aise sochta hai:

```text
Step 1: inner query   ->  AVG(amount) = 1050
Step 2: outer query   ->  WHERE amount > 1050
Result: 102 (1500), 105 (3000)
```

Ek value hai, isliye `=`, `>`, `<`, `>=`, `<=` laga sakte ho.

**`SELECT` me bhi likh sakte ho:**

```sql
SELECT id, amount,
       amount - (SELECT AVG(amount) FROM orders) AS difference
FROM orders;
```

Har order average se kitna upar ya neeche hai, ye dikhega.

**Dhyan:** inner query ne ek se zyada row di toh MySQL error dega: `Subquery returns more than 1 row`.

---

## 2. Column Subquery (IN, NOT IN)

Inner query **ek column ki kai values** deti hai, yaani ek **list**.

Sawal: un customers ke naam jinhone kam se kam ek order kiya hai.

```sql
SELECT name
FROM customers
WHERE id IN (SELECT customer_id FROM orders);
```

```text
Step 1: inner query  ->  list (1, 1, 2, 2, 3, NULL)
Step 2: outer query  ->  har customer ke liye: kya meri id list me hai?
        Aman 1 haan, Bhavna 2 haan, Chirag 3 haan, Divya 4 nahi, Esha 5 nahi
Result: Aman, Bhavna, Chirag
```

List me 1 do baar hai, phir bhi Aman ek hi baar aaya. Outer query `customers` ki rows par chalti hai, har customer ek hi row hai.

List ke saath `=` nahi chalta, `IN` chahiye.

### NOT IN aur NULL ka jaal

Sawal: jinhone koi order nahi kiya. Seedha lagta hai:

```sql
SELECT name FROM customers
WHERE id NOT IN (SELECT customer_id FROM orders);
```

Result: **kuch nahi aata.** Jabki Divya aur Esha ne order nahi kiya.

Wajah: list me `NULL` hai (order 106). `NULL` matlab "pata nahi".

```text
4 NOT IN (1, 2, 3, NULL)
= 4 != 1  (sach)
  4 != 2  (sach)
  4 != 3  (sach)
  4 != NULL  (pata nahi)
Poora jawab: pata nahi  ->  row nahi aati
```

**Fix:** `NULL` ko list se bahar rakho.

```sql
SELECT name FROM customers
WHERE id NOT IN (SELECT customer_id FROM orders WHERE customer_id IS NOT NULL);
```

Result: Divya, Esha.

---

## 3. Correlated Subquery

### Problem

Sawal: wo employees jinki salary **apne department** ke average se zyada hai.

Ek hi average se kaam nahi chalega. IT ka average alag, HR ka alag.

### Samjho

Teacher har student ko uske **apne section** ke average se compare karta hai. Student badla, section badla, toh average bhi dobara dekhna padta hai.

**Isi cheez ka asli naam hai Correlated Subquery.** Yaani inner query jo outer query ki **current row** ki value use karti hai.
(Example sirf samjhane ke liye tha. Aage se hum sirf Correlated Subquery bolenge.)

```sql
SELECT e.name, e.department, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(x.salary)
    FROM employees x
    WHERE x.department = e.department
);
```

`e` bahar wali row hai, `x` andar wali. `x.department = e.department` hi dono ko jodta hai.

**Row by row dekho:**

| Bahar wali row | Inner query kya nikalti hai | Check | Result me? |
|---|---|---|---|
| Ravi IT 90000 | IT avg 70000 | 90000 > 70000 | haan |
| Sneha IT 70000 | IT avg 70000 | 70000 > 70000 | nahi |
| Karan IT 50000 | IT avg 70000 | 50000 > 70000 | nahi |
| Meena HR 60000 | HR avg 50000 | 60000 > 50000 | haan |
| John HR 40000 | HR avg 50000 | 40000 > 50000 | nahi |
| Pooja Sales 55000 | Sales avg 55000 | 55000 > 55000 | nahi |

Result: Ravi, Meena.

### Pehchaan

Inner query ko akela select karke chalao. Chal gayi toh normal subquery. Error aaya ki `e.department` nahi mila, toh Correlated.

### Likhne ka tareeka (har sawal me yahi lagao)

1. Pehle outer query likho: kaunsi rows dikhani hain.
2. Socho: ek row ko compare karne ke liye kya nikalna hai.
3. Inner query likho aur `WHERE` me use outer row se jodo.
4. Dono tables ko alag alias do.

### Doosra example: har group ka sabse bada

Har department me sabse zyada salary wala:

```sql
SELECT e.name, e.department, e.salary
FROM employees e
WHERE e.salary = (
    SELECT MAX(x.salary) FROM employees x WHERE x.department = e.department
);
```

Result: Ravi (IT), Meena (HR), Pooja (Sales).

### `SELECT` me Correlated Subquery

```sql
SELECT c.name,
       (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.id) AS order_count
FROM customers c;
```

Aman 2, Bhavna 2, Chirag 1, Divya 0, Esha 0. Har customer ke liye ginti alag se hui.

---

## 4. IN vs EXISTS

`EXISTS` ye dekhta hai ki inner query se **koi bhi row aayi ya nahi**. Value se matlab nahi, isliye `SELECT 1` likhte hain.

```sql
SELECT c.name
FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.id
);
```

| Customer | Uske orders mile? | Result me? |
|---|---|---|
| Aman | haan (101 milte hi ruk gaya) | haan |
| Bhavna | haan | haan |
| Chirag | haan | haan |
| Divya | nahi | nahi |
| Esha | nahi | nahi |

Ulta chahiye toh `NOT EXISTS`. Yahan `NULL` wala jaal **nahi** hota, kyunki `NULL` wali row kisi customer se match hi nahi karti.

```sql
SELECT c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.id
);
```

Result: Divya, Esha.

| | `IN` | `EXISTS` |
|---|---|---|
| Kya check karta hai | Value list me hai ya nahi | Matching row hai ya nahi |
| Inner query | Aam taur par akeli chal jaati hai | Aam taur par Correlated |
| `NOT` ke saath `NULL` | `NOT IN` khali result de sakta hai | `NOT EXISTS` safe |
| Kab likho | Chhoti seedhi list | "Koi hai kya" wala sawal, khaas kar `NOT` ke saath |

**Speed:** MySQL 8 kai baar `IN` aur `EXISTS` dono ko andar se ek jaisa chalata hai. Isliye "`EXISTS` hamesha tez hai" mat bolna.

---

## 5. Table Subquery (sirf pehchaan)

Inner query `FROM` me likhi jaati hai aur ek temporary table jaisi banti hai. Alias dena zaroori hai.

```sql
SELECT t.customer_id, t.total
FROM (
    SELECT customer_id, SUM(amount) AS total
    FROM orders
    GROUP BY customer_id
) t
WHERE t.total > 1000;
```

Result: customer 1 (2000), customer 3 (3000). Yahi kaam CTE se zyada saaf hota hai.

---

## 6. Practice

Har sawal ke neeche **Expected** likha hai. Apni query ka result usse milao.

### Scalar

**Q1.** Sabse zyada `amount` wala order dikhao.
Expected: 105 3000

**Q2.** Wo employees jinki salary company ke average se kam hai (`name`, `salary`).
Expected: Karan 50000; Meena 60000; John 40000; Pooja 55000

**Q3.** Order 103 se mehenge orders (`id`, `amount`).
Expected: 102 1500; 105 3000

**Q4.** Doosri sabse badi salary (sirf number).
Expected: 70000

### Column

**Q5.** Delhi wale customers ke orders (`id`, `amount`).
Expected: 101 500; 102 1500; 105 3000

**Q6.** Jin customers ka koi `PAID` order 600 se bada hai, unke `name`.
Expected: Aman; Bhavna; Chirag

**Q7.** Jin customers ka koi `CANCELLED` order hai, unke `name`.
Expected: Bhavna

**Q8.** Jin customers ne koi order nahi kiya, `NOT IN` se.
Expected: Divya; Esha

**Q9.** Jin customers ka koi `PAID` order nahi hai, `NOT IN` se.
Expected: Divya; Esha

**Q10.** Un departments ke employees jahan kisi ki salary 80000 se zyada hai (`name`).
Expected: Ravi; Sneha; Karan

### Correlated

**Q11.** Wo orders jo apne hi customer ke average order se bade hain (`id`, `amount`).
Expected: 102 1500; 103 700

**Q12.** Wo employees jinki salary apne department ke average se kam hai (`name`).
Expected: Karan; John

**Q13.** Har department me sabse kam salary wala (`name`, `department`).
Expected: Karan IT; John HR; Pooja Sales

**Q14.** Har customer ka sabse bada order (`customer_id`, `id`, `amount`).
Expected: 1 102 1500; 2 103 700; 3 105 3000

**Q15.** Har customer ka pehla order, sabse chhoti `id` wala (`customer_id`, `id`).
Expected: 1 101; 2 103; 3 105

**Q16.** Har employee ke saath uske department me kitne log hain (`name`, `team_size`).
Expected: Ravi 3; Sneha 3; Karan 3; Meena 2; John 2; Pooja 1

**Q17.** Har customer ke saath uska total `PAID` kharcha, na ho toh 0.
Expected: Aman 2000; Bhavna 700; Chirag 3000; Divya 0; Esha 0

**Q18.** Wo customers jinke 2 ya zyada orders hain (`name`).
Expected: Aman; Bhavna

**Q19.** Har employee ke liye gino ki uske department me kitne log usse zyada kamate hain (`name`, `above_me`).
Expected: Ravi 0; Sneha 1; Karan 2; Meena 0; John 1; Pooja 0

**Q20.** Har department ke top 2 kamane wale (`name`). Hint: pichla sawal.
Expected: Ravi; Sneha; Meena; John; Pooja

### IN vs EXISTS

**Q21.** `EXISTS` se: jin customers ka koi `PAID` order hai.
Expected: Aman; Bhavna; Chirag

**Q22.** Wahi sawal `IN` se likho. Result same aana chahiye.
Expected: Aman; Bhavna; Chirag

**Q23.** `NOT EXISTS` se: jin customers ka koi `PAID` order nahi hai.
Expected: Divya; Esha

**Q24.** `EXISTS` se: jin customers ka 1000 se bada order hai.
Expected: Aman; Chirag

**Q25.** Wo cities jahan kam se kam ek customer ne order nahi kiya. `NOT EXISTS` aur `DISTINCT`.
Expected: Mumbai; Pune

**Q26.** Wo employees jinse zyada salary wala unke department me koi nahi. `NOT EXISTS` se.
Expected: Ravi; Meena; Pooja

### Final Test (bina upar dekhe)

**Q27.** Average order amount se chhote `PAID` orders (`id`).
Expected: 101; 103

**Q28.** Mumbai ke wo customers jinhone order kiya hai (`name`).
Expected: Bhavna

**Q29.** IT department ke average se zyada kamane wale, kisi bhi department se (`name`).
Expected: Ravi

**Q30.** Wo departments jinka average, company ke average se zyada hai.
Expected: IT

---

## 7. Jawab

Tumhari query alag ho sakti hai. Result sahi hai toh theek hai.

### Scalar

**Q1.**
```sql
SELECT id, amount
FROM orders
WHERE amount = (SELECT MAX(amount)
FROM orders);
```

**Q2.**
```sql
SELECT name, salary
FROM employees
WHERE salary < (SELECT AVG(salary)
FROM employees)
ORDER BY id;
```

**Q3.**
```sql
SELECT id, amount
FROM orders
WHERE amount > (SELECT amount
FROM orders
WHERE id = 103)
ORDER BY id;
```

**Q4.**
```sql
SELECT MAX(salary)
FROM employees
WHERE salary < (SELECT MAX(salary)
FROM employees);
```

### Column

**Q5.**
```sql
SELECT id, amount
FROM orders
WHERE customer_id IN (SELECT id
FROM customers
WHERE city = 'Delhi')
ORDER BY id;
```

**Q6.**
```sql
SELECT name
FROM customers
WHERE id IN (SELECT customer_id
FROM orders
WHERE status = 'PAID' AND amount > 600)
ORDER BY id;
```

**Q7.**
```sql
SELECT name
FROM customers
WHERE id IN (SELECT customer_id
FROM orders
WHERE status = 'CANCELLED');
```

**Q8.**
```sql
SELECT name
FROM customers
WHERE id NOT IN (SELECT customer_id
FROM orders
WHERE customer_id IS NOT NULL)
ORDER BY id;
```

**Q9.**
```sql
SELECT name
FROM customers
WHERE id NOT IN (SELECT customer_id
FROM orders
WHERE status = 'PAID' AND customer_id IS NOT NULL)
ORDER BY id;
```

**Q10.**
```sql
SELECT name
FROM employees
WHERE department IN (SELECT department
FROM employees
WHERE salary > 80000)
ORDER BY id;
```

### Correlated

**Q11.**
```sql
SELECT o.id, o.amount
FROM orders o
WHERE o.amount > (SELECT AVG(x.amount)
FROM orders x
WHERE x.customer_id = o.customer_id)
ORDER BY o.id;
```

**Q12.**
```sql
SELECT e.name
FROM employees e
WHERE e.salary < (SELECT AVG(x.salary)
FROM employees x
WHERE x.department = e.department)
ORDER BY e.id;
```

**Q13.**
```sql
SELECT e.name, e.department
FROM employees e
WHERE e.salary = (SELECT MIN(x.salary)
FROM employees x
WHERE x.department = e.department)
ORDER BY e.id;
```

**Q14.**
```sql
SELECT o.customer_id, o.id, o.amount
FROM orders o
WHERE o.amount = (SELECT MAX(x.amount)
FROM orders x
WHERE x.customer_id = o.customer_id)
ORDER BY o.customer_id;
```

**Q15.**
```sql
SELECT o.customer_id, o.id
FROM orders o
WHERE o.id = (SELECT MIN(x.id)
FROM orders x
WHERE x.customer_id = o.customer_id)
ORDER BY o.customer_id;
```

**Q16.**
```sql
SELECT e.name, (SELECT COUNT(*)
FROM employees x
WHERE x.department = e.department) AS team_size
FROM employees e
ORDER BY e.id;
```

**Q17.**
```sql
SELECT c.name, (SELECT COALESCE(SUM(o.amount), 0)
FROM orders o
WHERE o.customer_id = c.id AND o.status = 'PAID') AS total
FROM customers c
ORDER BY c.id;
```

**Q18.**
```sql
SELECT c.name
FROM customers c
WHERE (SELECT COUNT(*)
FROM orders o
WHERE o.customer_id = c.id) >= 2
ORDER BY c.id;
```

**Q19.**
```sql
SELECT e.name, (SELECT COUNT(*)
FROM employees x
WHERE x.department = e.department AND x.salary > e.salary) AS above_me
FROM employees e
ORDER BY e.id;
```

**Q20.**
```sql
SELECT e.name
FROM employees e
WHERE (SELECT COUNT(*)
FROM employees x
WHERE x.department = e.department AND x.salary > e.salary) < 2
ORDER BY e.id;
```

### IN vs EXISTS

**Q21.**
```sql
SELECT c.name
FROM customers c
WHERE EXISTS (SELECT 1
FROM orders o
WHERE o.customer_id = c.id AND o.status = 'PAID')
ORDER BY c.id;
```

**Q22.**
```sql
SELECT name
FROM customers
WHERE id IN (SELECT customer_id
FROM orders
WHERE status = 'PAID')
ORDER BY id;
```

**Q23.**
```sql
SELECT c.name
FROM customers c
WHERE NOT EXISTS (SELECT 1
FROM orders o
WHERE o.customer_id = c.id AND o.status = 'PAID')
ORDER BY c.id;
```

**Q24.**
```sql
SELECT c.name
FROM customers c
WHERE EXISTS (SELECT 1
FROM orders o
WHERE o.customer_id = c.id AND o.amount > 1000)
ORDER BY c.id;
```

**Q25.**
```sql
SELECT DISTINCT c.city
FROM customers c
WHERE NOT EXISTS (SELECT 1
FROM orders o
WHERE o.customer_id = c.id)
ORDER BY c.city;
```

**Q26.**
```sql
SELECT e.name
FROM employees e
WHERE NOT EXISTS (SELECT 1
FROM employees x
WHERE x.department = e.department AND x.salary > e.salary)
ORDER BY e.id;
```

### Final Test (bina upar dekhe)

**Q27.**
```sql
SELECT id
FROM orders
WHERE status = 'PAID' AND amount < (SELECT AVG(amount)
FROM orders)
ORDER BY id;
```

**Q28.**
```sql
SELECT c.name
FROM customers c
WHERE c.city = 'Mumbai' AND EXISTS (SELECT 1
FROM orders o
WHERE o.customer_id = c.id);
```

**Q29.**
```sql
SELECT name
FROM employees
WHERE salary > (SELECT AVG(salary)
FROM employees
WHERE department = 'IT')
ORDER BY id;
```

**Q30.**
```sql
SELECT department
FROM employees
GROUP BY department
HAVING AVG(salary) > (SELECT AVG(salary)
FROM employees);
```

---

## Common errors / dikkatein

| Error | Wajah | Fix |
|---|---|---|
| `Subquery returns more than 1 row` | `=` ke saath list aa gayi | `IN` lagao ya `MAX` / `MIN` use karo |
| `NOT IN` khali result | List me `NULL` | `IS NOT NULL` lagao ya `NOT EXISTS` |
| Correlated me galat result | Inner aur outer me alias same ya join condition bhool gaye | Alag alias do, condition likho |
| `Every derived table must have its own alias` | `FROM (...)` ke baad naam nahi | `) t` likho |
| `Unknown column` | Alias galat | Dekho column kis alias ka hai |

## Quick Revision

| Concept | Matlab |
|---|---|
| Scalar | Inner query ek value |
| Column | Inner query ek list, `IN` |
| Correlated | Inner query bahar ki current row use kare |
| `EXISTS` | Koi matching row hai kya |
| `NOT IN` | `NULL` se bacho |
| Table subquery | `FROM` me query, alias zaroori |

