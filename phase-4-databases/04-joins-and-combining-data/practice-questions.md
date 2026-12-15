## First setup

notes.md ka Section 0.1 chalao. Isse departments, employees, projects, employee_projects ban jaayengi. UNION wale sawaalon ke liye wahi file ke Section 7 ke current_customers aur old_customers, aur CROSS JOIN ke liye sizes aur colors bhi bana lo.

#### Level 1: INNER JOIN

1. Har employee ka naam aur uske department ka naam nikalo.
2. Sirf IT department ke employees ke naam nikalo (join + WHERE).
3. Wo employees nikalo jinki salary 45000 se zyada hai, department ke naam ke saath.
4. Pehle socho: Q1 me kitni rows aayengi? Kaun sa employee aur kaun sa department gayab hoga, aur kyu?
5. Har employee ke saath wo projects nikalo jin par wo kaam kar raha hai (employees, employee_projects, projects).

#### Level 2: LEFT JOIN aur RIGHT JOIN

6. Saare employees nikalo, department ke naam ke saath. Jinka department nahi, unka NULL aaye.
7. Saare departments nikalo, unke employees ke saath. Finance bhi aana chahiye.
8. Wo employees nikalo jo kisi department me nahi hain.
9. Wo departments nikalo jinme koi employee nahi hai.
10. Wo employees nikalo jo kisi project par nahi hain.
11. Pehle ye chalao: INSERT INTO projects (title) VALUES ('Audit'); Phir wo projects nikalo jinpe koi employee nahi hai.
12. Pehle socho, phir chalao. Dono queries me kya farak hai?

```sql
-- A
SELECT d.name, e.name FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id AND e.salary > 50000;

-- B
SELECT d.name, e.name FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id
WHERE e.salary > 50000;
```

13. Q7 ki query ko LEFT JOIN se likho (table ka order badal ke), aur dekho result wahi aaya.

#### Level 3: SELF JOIN

14. Har employee ke saath uske manager ka naam nikalo. Karan ka manager NULL aana chahiye.
15. Wo employees nikalo jo apne manager se zyada kamate hain.
16. Wo saare employees nikalo jinke manager Karan hain.
17. Har manager ke saath ye nikalo ki uske kitne reports (neeche wale) hain.
18. Same department ke employees ke pairs nikalo (a.id < b.id ke saath, taaki ulta pair repeat na ho).
