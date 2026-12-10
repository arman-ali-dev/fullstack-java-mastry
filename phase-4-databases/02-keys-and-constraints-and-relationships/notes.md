# Keys, Constraints and Relationships: Notes

**Topics covered:**

1. Primary Key and Composite Key
2. Foreign Key
3. Candidate, Alternate and Surrogate Keys
4. Constraints (NOT NULL, UNIQUE, DEFAULT, CHECK, AUTO_INCREMENT)
5. Cascading Rules (ON DELETE, ON UPDATE)
6. One-to-One, One-to-Many, Many-to-Many (join table)

---

## 0. Ye sab kyu chahiye?

Agar table me koi rule hi na ho, toh galat data aa jaata hai:

```
students table
┌────┬────────┬─────────┐
│ id │ name   │ email   │
├────┼────────┼─────────┤
│ 1  │ Aditya │ a@x.com │
│ 1  │ Rahul  │ a@x.com │   ← id repeat, email repeat
│ NULL │ NULL │ abc     │   ← id aur name khaali
└────┴────────┴─────────┘
```

**Keys** rows ko pehchaante hain aur tables ko jodte hain. **Constraints** rules hain jo galat data ko andar aane se rokte hain.

---

## 1. Primary Key and Composite Key

### Primary Key (PK)

**Primary key** wo column hai jo table ki **har row ko uniquely pehchaanta hai.**

| Rule                    | Matlab                                                               |
| ----------------------- | -------------------------------------------------------------------- |
| **Unique**              | Do rows me same value nahi                                           |
| **NOT NULL**            | Khaali (NULL) nahi ho sakta                                          |
| **Ek table me ek hi**   | Ek table me sirf ek primary key (par wo kai columns ki ho sakti hai) |
| **Kam badalna chahiye** | Value baar baar change nahi honi chahiye                             |

### Real life example

**Aadhaar number ya roll number:** Har insaan/student ka alag hota hai, isse hum bina confusion ke kisi ko pehchaan sakte hain. Naam nahi chalega, kyunki do logon ka naam same ho sakta hai.

### Syntax

**Column level:**

```sql
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(50)
);
```

**Table level (end me alag se):**

```sql
CREATE TABLE students (
    id INT,
    name VARCHAR(50),
    PRIMARY KEY (id)
);
```

**Baad me ALTER se:**

```sql
ALTER TABLE students ADD PRIMARY KEY (id);
```

### Primary key daalne ke baad kya hota hai

```sql
INSERT INTO students VALUES (1, 'Aditya');
INSERT INTO students VALUES (1, 'Rahul');   -- ERROR: Duplicate entry '1' for key 'PRIMARY'
INSERT INTO students VALUES (NULL, 'Priya'); -- ERROR: Column 'id' cannot be null
```

_(InnoDB me primary key par automatically ek index banta hai, jisse us column se search bahut tez hoti hai.)_

### Composite Key (Composite Primary Key)

**Composite key** me **do ya zyada columns milke** primary key banate hain. **Akele ek column unique nahi hota, par unka combination unique hota hai.**

### Example

Ek `enrollments` table: kaun sa student kaun sa course le raha hai.

```
┌────────────┬───────────┬─────────────┐
│ student_id │ course_id │ enrolled_on │
├────────────┼───────────┼─────────────┤
│ 1          │ 101       │ 2026-01-10  │
│ 1          │ 102       │ 2026-01-12  │   ← student_id 1 repeat (theek hai)
│ 2          │ 101       │ 2026-01-11  │   ← course_id 101 repeat (theek hai)
│ 1          │ 101       │ ...         │   ← GALAT: (1, 101) pehle aa chuka
└────────────┴───────────┴─────────────┘
```

Ek student kai courses le sakta hai (`student_id` repeat hoga), ek course me kai students ho sakte hain (`course_id` repeat hoga). Par **ek student ek course me sirf ek baar** enroll ho sakta hai, yani **`(student_id, course_id)` ka jodi unique hai.**

```sql
CREATE TABLE enrollments (
    student_id INT,
    course_id INT,
    enrolled_on DATE,
    PRIMARY KEY (student_id, course_id)
);
```

### Primary Key vs Composite Key

|                   | Primary Key               | Composite Key                     |
| ----------------- | ------------------------- | --------------------------------- |
| Columns           | **Ek** column (ya kai)    | **Do ya zyada** columns milke     |
| Uniqueness        | Us column ki value unique | Columns ka **combination** unique |
| Individual column | Unique hona zaruri        | Akele unique **nahi** hona zaruri |
| Kab use hota hai  | Normal tables             | Join tables (many-to-many)        |

_(Composite key bhi ek primary key hi hai, bas usme kai columns hote hain.)_

---

## 2. Foreign Key

### Foreign Key (FK) kya hai?

**Foreign key** ek table ka wo column hai jo **doosre table ki primary key ko refer karta hai.** Isse do tables **jud jaate hain** (relationship banti hai).

### Example

```
departments (parent table)              students (child table)
┌────┬─────────────┐                    ┌────┬────────┬───────────────┐
│ id │ name        │                    │ id │ name   │ department_id │ ← Foreign Key
├────┼─────────────┤                    ├────┼────────┼───────────────┤
│ 1  │ Computer    │ ◄───────────────── │ 1  │ Aditya │ 1             │
│ 2  │ Mechanical  │ ◄───────────────── │ 2  │ Rahul  │ 2             │
│ 3  │ Civil       │                    │ 3  │ Priya  │ 1             │
└────┴─────────────┘                    └────┴────────┴───────────────┘
   (Primary Key: id)                       (department_id, departments.id ko refer karta hai)
```

| Term                  | Matlab                                                   |
| --------------------- | -------------------------------------------------------- |
| **Parent table**      | Jis table ko refer kiya ja raha hai (`departments`)      |
| **Child table**       | Jis table me foreign key hai (`students`)                |
| **Referenced column** | Parent ka column (`departments.id`, usually primary key) |

### Syntax

```sql
CREATE TABLE departments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL
);

CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES departments(id)
);
```

**Naam ke saath (achhi aadat):**

```sql
CONSTRAINT fk_student_department
    FOREIGN KEY (department_id) REFERENCES departments(id)
```

**Baad me ALTER se:**

```sql
ALTER TABLE students
ADD CONSTRAINT fk_student_department
FOREIGN KEY (department_id) REFERENCES departments(id);
```

### Foreign key kya rule lagati hai (referential integrity)

```sql
INSERT INTO departments (name) VALUES ('Computer');     -- id = 1

INSERT INTO students (name, department_id) VALUES ('Aditya', 1);    -- OK
INSERT INTO students (name, department_id) VALUES ('Rahul', 99);    -- ERROR: department 99 hai hi nahi
INSERT INTO students (name, department_id) VALUES ('Priya', NULL);  -- OK (FK me NULL chalta hai, agar column nullable ho)

DELETE FROM departments WHERE id = 1;   -- ERROR: Aditya is department me hai
```

| Rule                                               | Matlab                                                               |
| -------------------------------------------------- | -------------------------------------------------------------------- |
| **Child me wahi value** jo parent me exist kare    | Department 99 nahi hai toh student use nahi le sakta                 |
| **FK me NULL** allowed (agar column NOT NULL nahi) | "Abhi koi department nahi"                                           |
| **Parent row delete/update**                       | Jab tak child rows us par depend karti hain, by default rok deta hai |

Isko **referential integrity** kehte hain: tables ke beech ka link kabhi toot-ta nahi.

### Dhyan rakhne wali baatein

| Baat                    | Explanation                                                               |
| ----------------------- | ------------------------------------------------------------------------- |
| **Data type match**     | FK aur referenced column ka type same hona chahiye (`INT` ke saath `INT`) |
| **Parent pehle banao**  | Child table banane se pehle parent table exist karni chahiye              |
| **Drop me ulta order**  | Pehle child table drop, phir parent                                       |
| **InnoDB zaruri**       | Foreign keys sirf InnoDB engine me chalti hain (MySQL ka default)         |
| **FK column par index** | MySQL FK column par apne aap index bana deta hai                          |
| **Referenced column**   | Aksar primary key, ya kam se kam unique                                   |

### Self-referencing foreign key

Ek table ki FK usi table ki primary key ko refer kar sakti hai.

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50),
    manager_id INT,
    FOREIGN KEY (manager_id) REFERENCES employees(id)
);
```

Manager bhi ek employee hi hai. (Isse baad me SELF JOIN se query karte hain.)

### Primary Key vs Foreign Key

|             | Primary Key                     | Foreign Key                                |
| ----------- | ------------------------------- | ------------------------------------------ |
| Kaam        | Apni table ki row ko pehchaanna | Doosri table se jodna                      |
| Unique?     | Haan                            | Nahi (kai rows me same value ho sakti hai) |
| NULL?       | Nahi                            | Haan (allowed)                             |
| Ek table me | Sirf ek                         | Kai ho sakti hain                          |

---

## 3. Candidate, Alternate and Surrogate Keys

Ek table me kai columns row ko pehchaan sakte hain. Unke alag alag naam hain.

### Ek example table

```
users
┌────┬─────────────────┬────────────┬───────────┬────────┐
│ id │ email           │ phone      │ aadhaar   │ name   │
├────┼─────────────────┼────────────┼───────────┼────────┤
│ 1  │ a@x.com         │ 9999999999 │ 1111-2222 │ Aditya │
│ 2  │ r@x.com         │ 8888888888 │ 3333-4444 │ Rahul  │
└────┴─────────────────┴────────────┴───────────┴────────┘
```

### Super Key (naam ke liye)

Columns ka **koi bhi set** jo row ko uniquely pehchaan sake. `(id)`, `(email)`, `(id, name)`, `(email, phone)` sab super keys hain, kyunki unme unique pehchaan hai (extra columns ke saath bhi).

### Candidate Key

**Candidate key** wo **minimal** column (ya columns ka set) hai jo row ko uniquely pehchaan sake. **Minimal** ka matlab: isme se koi column hata do toh uniqueness toot jaaye.

| Column       | Candidate key? | Kyu                                                        |
| ------------ | -------------- | ---------------------------------------------------------- |
| `id`         | Haan           | Unique, minimal                                            |
| `email`      | Haan           | Unique, minimal                                            |
| `phone`      | Haan           | Unique, minimal                                            |
| `aadhaar`    | Haan           | Unique, minimal                                            |
| `name`       | Nahi           | Do logon ka naam same ho sakta hai                         |
| `(id, name)` | Nahi           | `name` hatane par bhi `id` unique hai, toh ye minimal nahi |

Yaani `id`, `email`, `phone`, `aadhaar`, ye sab **candidate keys** hain. Inme se ek ko hum primary key chunte hain.

### Primary Key

Candidate keys me se **jo ek hum chunte hain**, wo primary key.

```
Candidate keys:  id, email, phone, aadhaar
Primary key:     id   (humne chuna)
```

### Alternate Key

**Jo candidate keys primary key nahi bani, wo alternate keys hain.** Ye bhi unique pehchaan ke layak hain, bas humne unhe primary nahi chuna.

```
Alternate keys:  email, phone, aadhaar
```

Inhe SQL me aksar **`UNIQUE` (aur `NOT NULL`)** constraint se implement karte hain:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(15) UNIQUE,
    aadhaar VARCHAR(12) UNIQUE,
    name VARCHAR(50)
);
```

### Surrogate Key

**Surrogate key** ek **banaavti (artificial) key** hai, jiska **real world me koi matlab nahi** hota. Ye sirf pehchaan ke liye banayi jaati hai. Jaise `AUTO_INCREMENT` id ya UUID.

### Natural Key

**Natural key** wo key hai jo **asli data se** aati hai aur jiska real world me matlab hota hai (email, aadhaar, PAN, ISBN).

### Surrogate vs Natural

|                  | Natural Key                      | Surrogate Key                 |
| ---------------- | -------------------------------- | ----------------------------- |
| Source           | Real data (email, aadhaar)       | System ka banaya (1, 2, 3...) |
| Matlab           | Real world ka matlab hai         | Koi matlab nahi               |
| Badal sakti hai? | Haan (email badal jaata hai)     | Nahi badalti                  |
| Size             | Bada ho sakta hai (string)       | Chhota (INT)                  |
| Privacy          | Sensitive ho sakta hai (aadhaar) | Safe                          |
| Joins aur FK     | Slow, bhaari                     | Fast, halka                   |

### Real projects me kya karte hain

Zyada tar tables me **surrogate key (auto increment `id`)** ko primary key banate hain, aur `email` jaise natural keys par **`UNIQUE` constraint** lagate hain. Isse:

- Primary key kabhi change nahi hoti
- Foreign keys chhoti aur fast rehti hain
- Email jaisi business uniqueness bhi surakshit rehti hai

### Saari keys ek nazar me

| Key               | Matlab                                     | Example                   |
| ----------------- | ------------------------------------------ | ------------------------- |
| **Super Key**     | Koi bhi set jo row ko unique pehchaane     | `(id, name)`              |
| **Candidate Key** | Minimal super key                          | `id`, `email`, `phone`    |
| **Primary Key**   | Chuni hui candidate key (unique, not null) | `id`                      |
| **Alternate Key** | Candidate jo primary nahi bani             | `email`, `phone`          |
| **Composite Key** | Kai columns milke key                      | `(student_id, course_id)` |
| **Foreign Key**   | Doosri table ki PK ko refer karta hai      | `department_id`           |
| **Surrogate Key** | Banaavti key, koi business matlab nahi     | auto increment `id`       |
| **Natural Key**   | Real data se aayi key                      | `email`, `aadhaar`        |

### Primary Key vs Unique Key

|                   | Primary Key                      | Unique Key                                      |
| ----------------- | -------------------------------- | ----------------------------------------------- |
| Ek table me kitne | **Ek**                           | **Kai**                                         |
| NULL              | **Allowed nahi**                 | **Allowed** (MySQL me kai NULL bhi chalte hain) |
| Index             | Automatic (clustered, InnoDB me) | Automatic (unique index)                        |
| Maksad            | Row ki main pehchaan             | Doosri columns me duplicate rokna               |

---

## 4. Constraints

**Constraint** ek **rule** hai jo column ya table pe lagta hai aur **galat data ko andar aane se rokta hai.** Isse data **sahi (integrity)** rehta hai.

```
Data ──► Constraint check ──► sahi hai?  ── Haan ──► table me jaata hai
                                  │
                                  └─ Nahi ──► ERROR, data reject
```

### Constraints ki list

| Constraint       | Kaam                                    |
| ---------------- | --------------------------------------- |
| `NOT NULL`       | Column khaali nahi ho sakta             |
| `UNIQUE`         | Value repeat nahi ho sakti              |
| `DEFAULT`        | Value na do toh default value lagti hai |
| `CHECK`          | Value ek condition poori kare           |
| `AUTO_INCREMENT` | Number apne aap badhta hai              |
| `PRIMARY KEY`    | NOT NULL + UNIQUE, row ki pehchaan      |
| `FOREIGN KEY`    | Doosri table se link                    |

### 4.1 NOT NULL

Column me **NULL (khaali) allow nahi.**

```sql
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL
);

INSERT INTO students (id) VALUES (1);
-- ERROR 1364: Field 'name' doesn't have a default value
INSERT INTO students (id, name) VALUES (2, NULL);
-- ERROR 1048: Column 'name' cannot be null
```

Jo cheez **hamesha honi chahiye** (name, email), usse `NOT NULL` banao.

### 4.2 UNIQUE

Column me **value duplicate nahi** ho sakti.

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE
);

INSERT INTO users VALUES (1, 'a@x.com');
INSERT INTO users VALUES (2, 'a@x.com');
-- ERROR 1062: Duplicate entry 'a@x.com' for key 'users.email'
```

**Dhyan:** `UNIQUE` column me **kai NULL** allowed hain (kyunki har NULL ko alag maana jaata hai).

**Composite unique** (kai columns ka combination unique):

```sql
UNIQUE (first_name, last_name)
```

### 4.3 DEFAULT

Value **na dene** par ek **default value** lagti hai.

```sql
CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    status VARCHAR(20) DEFAULT 'PENDING',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO orders () VALUES ();
-- status = 'PENDING', created_at = abhi ka time
```

**Dhyan:** Agar tum `NULL` **explicitly** daalte ho (aur column nullable hai), toh default nahi lagta, NULL hi jaata hai. Default tab lagta hai jab column ko insert me **mention hi na karo** (ya `DEFAULT` keyword likho).

### 4.4 CHECK

Value ek **condition poori kare**, tabhi allow.

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    age INT CHECK (age >= 18 AND age <= 65),
    salary DECIMAL(10,2) CHECK (salary > 0)
);

INSERT INTO employees VALUES (1, 15, 5000);
-- ERROR 3819: Check constraint 'employees_chk_1' is violated.
```

**Naam ke saath:**

```sql
CONSTRAINT chk_age CHECK (age >= 18)
```

**Important:** `CHECK` constraint **MySQL 8.0.16 se pehle sirf likha jaata tha par enforce nahi hota tha** (ignore ho jaata tha). Ab MySQL 8.0.16 aur uske baad ke versions me ye sahi se kaam karta hai.

### 4.5 AUTO_INCREMENT

Naye row par number **apne aap 1 se badhta** hai.

```sql
CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50)
);

INSERT INTO students (name) VALUES ('Aditya');   -- id = 1
INSERT INTO students (name) VALUES ('Rahul');    -- id = 2
INSERT INTO students (name) VALUES ('Priya');    -- id = 3
```

| Rule / baat                                       | Matlab                                                |
| ------------------------------------------------- | ----------------------------------------------------- |
| **Ek table me ek hi** `AUTO_INCREMENT` column     | Aur wo **key** honi chahiye (usually primary key)     |
| **Integer type** pe                               | `INT`, `BIGINT` jaise                                 |
| **Row delete** karne par number wapas nahi aata   | id 3 delete hua toh agla id 4 hi hoga, 3 nahi         |
| **Gaps** ho sakte hain                            | Failed insert ya delete se numbers skip ho sakte hain |
| **TRUNCATE** karne par counter **reset** hota hai | Phir se 1 se shuru                                    |
| **Last id** pata karna                            | `SELECT LAST_INSERT_ID();`                            |
| **Shuru ki value badalna**                        | `ALTER TABLE students AUTO_INCREMENT = 1000;`         |

### Constraints ko baad me add/hataana

```sql
-- Add karna
ALTER TABLE users ADD CONSTRAINT uq_email UNIQUE (email);
ALTER TABLE employees ADD CONSTRAINT chk_age CHECK (age >= 18);
ALTER TABLE students MODIFY name VARCHAR(50) NOT NULL;
ALTER TABLE students ALTER COLUMN city SET DEFAULT 'Jaipur';

-- Hataana
ALTER TABLE users DROP INDEX uq_email;          -- UNIQUE
ALTER TABLE employees DROP CHECK chk_age;       -- CHECK
ALTER TABLE students DROP FOREIGN KEY fk_student_department;   -- FOREIGN KEY
ALTER TABLE students DROP PRIMARY KEY;          -- PRIMARY KEY
ALTER TABLE students ALTER COLUMN city DROP DEFAULT;           -- DEFAULT
```

### Constraints ka poora example

```sql
CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    age INT CHECK (age >= 5),
    city VARCHAR(50) DEFAULT 'Jaipur',
    department_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_student_department
        FOREIGN KEY (department_id) REFERENCES departments(id)
);
```

### Constraints ke faayde

| Faayda                     | Matlab                                                           |
| -------------------------- | ---------------------------------------------------------------- |
| **Data integrity**         | Galat data database me jaata hi nahi                             |
| **App ki bhool se bachav** | Application me validation chhoot bhi jaaye toh database rok dega |
| **Documentation**          | Table dekh ke rules samajh aate hain                             |
| **Performance**            | Unique aur primary key par index apne aap banta hai              |

**Dhyan:** Validation sirf application me mat rakho (jaise Spring ka `@NotNull`). **Database constraints bhi lagao**, kyunki data kai jagah se aa sakta hai (doosri app, manual query).

---

## 5. Cascading Rules (ON DELETE, ON UPDATE)

### Problem

Foreign key ke saath ek sawaal aata hai: **parent row delete ya update ho toh child rows ka kya ho?**

```
departments:  id = 1 (Computer)
students:     Aditya (department_id = 1), Priya (department_id = 1)

DELETE FROM departments WHERE id = 1;     ← ab Aditya aur Priya ka kya?
```

Iska jawab **referential actions** (ON DELETE / ON UPDATE rules) dete hain.

### Syntax

```sql
FOREIGN KEY (department_id) REFERENCES departments(id)
    ON DELETE CASCADE
    ON UPDATE CASCADE
```

### Options

| Option          | Parent delete/update hone par child ka kya hoga                       |
| --------------- | --------------------------------------------------------------------- |
| **RESTRICT**    | Parent delete/update **rok do** (error). **Default** jaisa behaviour  |
| **NO ACTION**   | MySQL me **RESTRICT jaisa hi** hai                                    |
| **CASCADE**     | Child rows bhi **apne aap delete / update** ho jaayein                |
| **SET NULL**    | Child ka FK column **NULL** ho jaaye (column nullable hona zaruri)    |
| **SET DEFAULT** | Default value set (MySQL ke InnoDB me **support nahi**, use mat karo) |

### Har option example ke saath

Setup:

```
departments: (1, Computer)
students:    (1, Aditya, dept 1), (2, Priya, dept 1)
```

**RESTRICT (default):**

```sql
DELETE FROM departments WHERE id = 1;
-- ERROR 1451: Cannot delete or update a parent row: a foreign key constraint fails
```

Students ab bhi department me hain, isliye delete nahi hota.

**ON DELETE CASCADE:**

```sql
DELETE FROM departments WHERE id = 1;
-- department delete hua, AUR uske saare students bhi delete ho gaye
```

Parent gaya toh child bhi gaye.

**ON DELETE SET NULL:**

```sql
DELETE FROM departments WHERE id = 1;
-- department delete hua, students bache, par unka department_id = NULL
```

**ON UPDATE CASCADE:**

```sql
UPDATE departments SET id = 10 WHERE id = 1;
-- students ka department_id bhi apne aap 10 ho gaya
```

(Primary key kam hi badalti hai, isliye `ON UPDATE CASCADE` kam kaam aata hai.)

### Kab kaunsa use karein

| Situation                                                 | Option     | Example                                           |
| --------------------------------------------------------- | ---------- | ------------------------------------------------- |
| Child parent ke bina **meaningless** hai                  | `CASCADE`  | Order delete → uske order items bhi delete        |
| Child parent ke bina **reh sakta hai**                    | `SET NULL` | Department delete → students bina department ke   |
| Parent delete **hona hi nahi chahiye** jab tak child hain | `RESTRICT` | Customer jiske orders hain use delete na karne do |

### Dhyan rakhne wali baatein

| Baat                                        | Explanation                                                            |
| ------------------------------------------- | ---------------------------------------------------------------------- |
| **`CASCADE DELETE` khatarnak ho sakta hai** | Ek delete se poori chain ka data ud sakta hai. Soch samajh ke lagao    |
| **`SET NULL` ke liye column nullable ho**   | `NOT NULL` column pe `SET NULL` nahi chalega                           |
| **Default RESTRICT hai**                    | Kuch na likho toh delete ruk jaata hai                                 |
| **Soft delete**                             | Bahut systems me data delete nahi karte, `is_deleted` flag lagate hain |

### Database cascade vs JPA cascade

Spring Boot (JPA) me bhi `cascade = CascadeType.REMOVE` hota hai. Dono alag hain:

|                    | Database (`ON DELETE CASCADE`) | JPA (`CascadeType.REMOVE`)  |
| ------------------ | ------------------------------ | --------------------------- |
| Kaun karta hai     | **Database** khud              | **Hibernate (application)** |
| Kahan define       | Table ke foreign key me        | Entity ke annotation me     |
| Application bypass | Raw SQL se bhi kaam karta hai  | Sirf JPA ke through         |

---

## 6. One-to-One, One-to-Many, Many-to-Many (join table)

Tables ke beech **kitne rows kitne rows se jude hain**, isse **cardinality / relationship type** kehte hain.

```
One-to-One      1 ──── 1
One-to-Many     1 ──── ∞
Many-to-Many    ∞ ──── ∞
```

### 6.1 One-to-One (1:1)

**Ek row doosri table ki sirf ek row se juda hai.**

**Example:** Ek user ka ek hi profile, aur ek profile ek hi user ka.

```
users                          user_profiles
┌────┬────────┐                ┌────┬─────────┬──────────┬─────────┐
│ id │ name   │                │ id │ user_id │ bio      │ address │
├────┼────────┤                ├────┼─────────┼──────────┼─────────┤
│ 1  │ Aditya │ ◄───────────── │ 1  │ 1       │ Java dev │ Jaipur  │
│ 2  │ Rahul  │ ◄───────────── │ 2  │ 2       │ ...      │ Delhi   │
└────┴────────┘                └────┴─────────┴──────────┴─────────┘
```

**Kaise banate hain:** Ek table me **foreign key** rakho, aur us par **`UNIQUE`** lagao, taaki ek user ke do profiles na ban sakein.

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL
);

CREATE TABLE user_profiles (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL UNIQUE,        -- UNIQUE hi ise one-to-one banata hai
    bio VARCHAR(200),
    address VARCHAR(100),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

**Alternate tareeka (shared primary key):** `user_profiles` ki primary key hi `user_id` ho (`user_id INT PRIMARY KEY` + FK).

**Kab use karein:** Table bahut badi ho rahi ho aur kuch columns kam use hote hon (alag kar do), ya sensitive data alag rakhna ho.

### 6.2 One-to-Many (1:N)

**Ek parent row ki kai child rows ho sakti hain, par har child ek hi parent ki.**

**Example:** Ek department me kai students, par ek student ek hi department me.

```
departments                     students
┌────┬────────────┐             ┌────┬────────┬───────────────┐
│ id │ name       │             │ id │ name   │ department_id │
├────┼────────────┤             ├────┼────────┼───────────────┤
│ 1  │ Computer   │ ◄─────────  │ 1  │ Aditya │ 1             │
│    │            │ ◄─────────  │ 2  │ Priya  │ 1             │
│ 2  │ Mechanical │ ◄─────────  │ 3  │ Rahul  │ 2             │
└────┴────────────┘             └────┴────────┴───────────────┘
        (One)                              (Many)
```

**Kaise banate hain:** **"Many" wali table me foreign key** rakho.

```sql
CREATE TABLE departments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL
);

CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES departments(id)
);
```

**Yaad rakhne ka rule:** Foreign key hamesha **"many" side** me hoti hai.

**Doosre examples:** Customer → Orders, Author → Books, Post → Comments.

### 6.3 Many-to-Many (M:N)

**Ek row doosri table ki kai rows se jud sakti hai, aur doosri table ki ek row bhi pehli table ki kai rows se.**

**Example:** Ek student kai courses le sakta hai, aur ek course me kai students ho sakte hain.

```
students                  courses
┌────┬────────┐           ┌────┬────────┐
│ 1  │ Aditya │           │ 101│ Java   │
│ 2  │ Rahul  │           │ 102│ SQL    │
└────┴────────┘           └────┴────────┘
     Aditya → Java, SQL
     Rahul  → Java
     Java   → Aditya, Rahul
```

### Problem: seedha ek table me FK nahi ban sakti

Agar `students` me `course_id` column rakho, toh ek student ka ek hi course store hoga. Agar kai course ids ek column me rakho (`"101,102"`), toh ye database ke rules ke khilaf hai.

### Solution: Join Table (junction / bridge table)

**Teesri table** banao jo dono tables ko jodti hai. Isme **dono tables ki foreign keys** hoti hain.

```
students            enrollments (JOIN TABLE)            courses
┌────┬────────┐     ┌────────────┬───────────┐          ┌─────┬────────┐
│ 1  │ Aditya │ ◄── │ student_id │ course_id │ ──────►  │ 101 │ Java   │
│ 2  │ Rahul  │ ◄── │ 1          │ 101       │ ──────►  │ 102 │ SQL    │
└────┴────────┘     │ 1          │ 102       │          └─────┴────────┘
                    │ 2          │ 101       │
                    └────────────┴───────────┘
```

Many-to-many ko **do one-to-many relationships me tod diya:**

- `students` → `enrollments` (one-to-many)
- `courses` → `enrollments` (one-to-many)

```sql
CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL
);

CREATE TABLE courses (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(100) NOT NULL
);

CREATE TABLE enrollments (
    student_id INT,
    course_id INT,
    enrolled_on DATE DEFAULT (CURRENT_DATE),
    PRIMARY KEY (student_id, course_id),               -- composite key
    FOREIGN KEY (student_id) REFERENCES students(id) ON DELETE CASCADE,
    FOREIGN KEY (course_id)  REFERENCES courses(id)  ON DELETE CASCADE
);
```

### Join table ki khaas baatein

| Baat                  | Explanation                                                                           |
| --------------------- | ------------------------------------------------------------------------------------- |
| **Primary key**       | Aksar **composite key** `(student_id, course_id)`, jo duplicate enrollment rokti hai  |
| **Do foreign keys**   | Dono tables ki                                                                        |
| **Extra columns**     | Join table me relationship ki extra jaankari rakh sakte hain (`enrolled_on`, `grade`) |
| **Naam**              | `student_courses`, `enrollments`, `user_roles`                                        |
| **ON DELETE CASCADE** | Student ya course delete ho toh uski enrollment bhi hat jaaye                         |

### Join table ka data dekhna (jisse samajh aaye)

```sql
SELECT s.name, c.title
FROM students s
JOIN enrollments e ON s.id = e.student_id
JOIN courses c ON c.id = e.course_id;
```

```
┌────────┬────────┐
│ name   │ title  │
├────────┼────────┤
│ Aditya │ Java   │
│ Aditya │ SQL    │
│ Rahul  │ Java   │
└────────┴────────┘
```

_(`JOIN` ki detail Joins wale section me aayegi.)_

**Doosre examples:** Users ↔ Roles (`user_roles`), Products ↔ Orders (`order_items`), Movies ↔ Actors.

### Teeno relationships ek table me

| Relationship     | FK kahan                              | Extra                 | Example               |
| ---------------- | ------------------------------------- | --------------------- | --------------------- |
| **One-to-One**   | Kisi ek table me, **UNIQUE** ke saath | FK pe `UNIQUE`        | User ↔ Profile        |
| **One-to-Many**  | **"Many" side** me                    | Koi nahi              | Department → Students |
| **Many-to-Many** | **Teesri join table** me (dono ki FK) | Composite primary key | Students ↔ Courses    |

### Spring Boot / JPA se mapping (aage kaam aayega)

| Database relationship | JPA annotation                              |
| --------------------- | ------------------------------------------- |
| One-to-One            | `@OneToOne` + `@JoinColumn`                 |
| One-to-Many           | `@OneToMany(mappedBy = ...)`                |
| Many-to-One           | `@ManyToOne` + `@JoinColumn` (FK wali side) |
| Many-to-Many          | `@ManyToMany` + `@JoinTable`                |

JPA me `@JoinColumn` wahi **foreign key column** hai jo database me hai, aur `@JoinTable` wahi **join table**. Isliye database ka ye section samajh liya toh JPA relationships bahut aasan ho jaate hain.

---

## Poora example schema (sab jodke)

```sql
CREATE DATABASE IF NOT EXISTS college_db;
USE college_db;

CREATE TABLE departments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    age INT CHECK (age >= 5),
    city VARCHAR(50) DEFAULT 'Jaipur',
    department_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_student_dept FOREIGN KEY (department_id)
        REFERENCES departments(id) ON DELETE SET NULL
);

CREATE TABLE student_profiles (
    id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT NOT NULL UNIQUE,
    bio VARCHAR(200),
    FOREIGN KEY (student_id) REFERENCES students(id) ON DELETE CASCADE
);

CREATE TABLE courses (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(100) NOT NULL,
    fees DECIMAL(10,2) CHECK (fees >= 0)
);

CREATE TABLE enrollments (
    student_id INT,
    course_id INT,
    enrolled_on DATE DEFAULT (CURRENT_DATE),
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(id) ON DELETE CASCADE,
    FOREIGN KEY (course_id)  REFERENCES courses(id)  ON DELETE CASCADE
);
```

Is schema me:

- `departments` → `students`: **One-to-Many**
- `students` ↔ `student_profiles`: **One-to-One**
- `students` ↔ `courses`: **Many-to-Many** (`enrollments` join table ke through)

### Table banane aur hataane ka order

| Kaam               | Order                                                                                                |
| ------------------ | ---------------------------------------------------------------------------------------------------- |
| **Banana**         | Pehle parent (`departments`, `courses`), phir child (`students`), phir join table (`enrollments`)    |
| **Hataana (DROP)** | Ulta: pehle `enrollments`, phir `student_profiles`, `students`, aur last me `departments`, `courses` |

---

## Common errors (MySQL)

| Error                                         | Wajah                                                               |
| --------------------------------------------- | ------------------------------------------------------------------- |
| **1062** Duplicate entry                      | `PRIMARY KEY` ya `UNIQUE` value repeat hui                          |
| **1048** Column cannot be null                | `NOT NULL` column me NULL daala                                     |
| **1364** Field doesn't have a default value   | `NOT NULL` column ki value nahi di aur default bhi nahi             |
| **1452** Cannot add or update a child row     | FK ki value parent me exist nahi karti                              |
| **1451** Cannot delete or update a parent row | Parent row ke child rows abhi bhi hain (RESTRICT)                   |
| **3819** Check constraint is violated         | `CHECK` ki condition poori nahi hui                                 |
| FK banate waqt error                          | Data types match nahi, parent table nahi hai, ya engine InnoDB nahi |

---

## Quick Revision (ek line me)

| Topic                 | Ek line me                                                          |
| --------------------- | ------------------------------------------------------------------- |
| Primary Key           | Row ki unique pehchaan: unique + NOT NULL, ek table me ek           |
| Composite Key         | Kai columns milke primary key, combination unique                   |
| Foreign Key           | Doosri table ki primary key ko refer karta hai, tables ko jodta hai |
| Referential integrity | Child me wahi value jo parent me ho                                 |
| Parent / Child table  | Parent: jise refer kiya, Child: jisme FK hai                        |
| Candidate Key         | Minimal column(s) jo row ko unique pehchaane                        |
| Alternate Key         | Candidate jo primary nahi bani (aksar UNIQUE)                       |
| Surrogate Key         | Banaavti key (auto increment id), koi business matlab nahi          |
| Natural Key           | Real data se (email, aadhaar)                                       |
| Primary vs Unique     | PK: ek, NULL nahi. UNIQUE: kai, NULL allowed                        |
| NOT NULL              | Khaali nahi chalega                                                 |
| UNIQUE                | Duplicate nahi chalega (kai NULL chalte hain)                       |
| DEFAULT               | Value na do toh default lagti hai                                   |
| CHECK                 | Condition poori karni padegi (MySQL 8.0.16+ me enforce)             |
| AUTO_INCREMENT        | Number apne aap badhta hai, ek table me ek, key honi chahiye        |
| RESTRICT / NO ACTION  | Parent delete rok do (default)                                      |
| CASCADE               | Parent ke saath child bhi delete/update                             |
| SET NULL              | Child ka FK NULL (column nullable ho)                               |
| One-to-One            | FK + UNIQUE                                                         |
| One-to-Many           | FK "many" side me                                                   |
| Many-to-Many          | Join table (dono ki FK, composite PK)                               |
| Table banana          | Pehle parent, phir child. Hataana: pehle child, phir parent         |
