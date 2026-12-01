<div align="center">

# 🎓 Student Course Management System

### A MySQL Final Project: Schema Design, Joins, Aggregations & Window Functions

![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-F29111?style=for-the-badge&logo=databricks&logoColor=white)
![Tables](https://img.shields.io/badge/Tables-5-2ea44f?style=for-the-badge)
![Queries](https://img.shields.io/badge/Queries-15-blueviolet?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

[![GitHub](https://img.shields.io/badge/GitHub-Alaysakhiya-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Alaysakhiya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Alay%20Sakhiya-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alay-sakhiya-952b21412/)

</div>

---

## 📖 About the Project

This project models a small university in MySQL. It tracks **departments, students, instructors, courses and enrollments**, and answers real-world questions about the data using **15 analytical queries**.

It demonstrates relational database design, foreign key constraints, multi-table joins, aggregation, subqueries, window functions and conditional logic.

---

## 📑 Table of Contents

- [🗂️ Database Schema](#️-database-schema)
- [📋 Tables](#-tables)
- [⚙️ Setup](#️-setup)
- [🔍 Queries](#-queries)
- [💡 Query Examples](#-query-examples)
- [🧠 SQL Concepts Covered](#-sql-concepts-covered)
- [⚠️ Known Issues in the Script](#️-known-issues-in-the-script)
- [👤 Author](#-author)

---

## 🗂️ Database Schema

**Database name:** `FINAL_PROJECT`

```mermaid
erDiagram
    DEPARTMENTS ||--o{ INSTRUCTOR : employs
    DEPARTMENTS ||--o{ COURSES : offers
    COURSES ||--o{ ENROLLMENTS : has
    STUDENTS ||--o{ ENROLLMENTS : makes

    DEPARTMENTS {
        int DEPT_ID PK
        varchar DEP_NAME
    }
    STUDENTS {
        int STUDENT_ID PK
        varchar FIRST_NAME
        varchar LAST_NAME
        varchar EMAIL
        date BIRTH_DATE
        date ENROLL_DATE
    }
    INSTRUCTOR {
        int INSTRUCTOR_ID PK
        varchar FIRST_NAME
        varchar LAST_NAME
        varchar EMAIL
        int DEPT_ID FK
        int SALARY
    }
    COURSES {
        int COURSE_ID PK
        varchar C_NAME
        int DEPT_ID FK
        int CREDITS
    }
    ENROLLMENTS {
        int ENROLL_ID PK
        int STUDENT_ID FK
        int COURSE_ID FK
        date ENROLL_DATE
    }
```

**Relationships**

- 🏛️ One department has many instructors and many courses.
- 📚 One course has many enrollments.
- 🧑‍🎓 One student has many enrollments, which forms a many-to-many link between students and courses.

---

## 📋 Tables

<details>
<summary><b>🏛️ DEPARTMENTS</b></summary>

| Column | Type | Notes |
|---|---|---|
| `DEPT_ID` | INT | 🔑 Primary key |
| `DEP_NAME` | VARCHAR(100) | Department name |

Sample data: Computer Science, Mathematics, Physics, Business Administration, Electronics.

</details>

<details>
<summary><b>🧑‍🎓 STUDENTS</b></summary>

| Column | Type | Notes |
|---|---|---|
| `STUDENT_ID` | INT | 🔑 Primary key |
| `FIRST_NAME` | VARCHAR(100) | |
| `LAST_NAME` | VARCHAR(100) | |
| `EMAIL` | VARCHAR(150) | |
| `BIRTH_DATE` | DATE | |
| `ENROLL_DATE` | DATE | Date the student joined |

</details>

<details>
<summary><b>👨‍🏫 INSTRUCTOR</b></summary>

| Column | Type | Notes |
|---|---|---|
| `INSTRUCTOR_ID` | INT | 🔑 Primary key |
| `FIRST_NAME` | VARCHAR(100) | |
| `LAST_NAME` | VARCHAR(100) | |
| `EMAIL` | VARCHAR(150) | |
| `DEPT_ID` | INT | 🔗 Foreign key to `DEPARTMENTS(DEPT_ID)` |
| `SALARY` | INT | |

</details>

<details>
<summary><b>📚 COURSES</b></summary>

| Column | Type | Notes |
|---|---|---|
| `COURSE_ID` | INT | 🔑 Primary key |
| `C_NAME` | VARCHAR(100) | Course name |
| `DEPT_ID` | INT | 🔗 Foreign key to `DEPARTMENTS(DEPT_ID)` |
| `CREDITS` | INT | |

</details>

<details>
<summary><b>📝 ENROLLMENTS</b></summary>

| Column | Type | Notes |
|---|---|---|
| `ENROLL_ID` | INT | 🔑 Primary key |
| `STUDENT_ID` | INT | 🔗 Foreign key to `STUDENTS(STUDENT_ID)` |
| `COURSE_ID` | INT | 🔗 Foreign key to `COURSES(COURSE_ID)` |
| `ENROLL_DATE` | DATE | |

</details>

---



## 🔍 Queries

| # | 📌 Description | 🏷️ Key Concepts |
|:-:|---|---|
| 2 | Students who enrolled after 2022 | `WHERE`, `YEAR()` |
| 3 | Courses offered by the Mathematics department | `JOIN`, `LIMIT` |
| 4 | Courses with more than 5 enrolled students | `GROUP BY`, `HAVING` |
| 5 | Students enrolled in **both** Introduction to SQL and Data Structures | Subqueries, `IN ... AND` |
| 6 | Students enrolled in **either** of those two courses | Subqueries, `IN ... OR` |
| 7 | Average credits per course | `AVG`, `GROUP BY` |
| 8 | Maximum salary in Computer Science, shown per instructor | `MAX() OVER (PARTITION BY ...)` |
| 9 | Total enrollments per department, including departments with none | Multiple `LEFT JOIN`s |
| 10 | Each student with their enrolled courses | `INNER JOIN`, `ORDER BY` |
| 11 | All students, including those with no enrollments | `LEFT JOIN` |
| 12 | Courses with fewer than 10 enrollments | `GROUP BY`, `HAVING` |
| 13 | Enrollment date alongside the extracted year | `YEAR()` |
| 14 | Instructor full name | `CONCAT` |
| 15 | Enrollments per course with a running total | `SUM(COUNT()) OVER (ORDER BY ...)` |
| 16 | Label students as SENIOR (4+ years) or JUNIOR | `TIMESTAMPDIFF`, `CASE` |

---

## 💡 Query Examples

<details>
<summary><b>👥 Query 5: Students enrolled in both courses</b></summary>

```sql
SELECT Student_ID, First_Name, Last_Name
FROM Students
WHERE Student_ID IN (
    SELECT Student_ID
    FROM Enrollments E
    JOIN Courses C ON E.Course_ID = C.Course_ID
    WHERE C.C_Name = 'Introduction to SQL'
)
AND Student_ID IN (
    SELECT Student_ID
    FROM Enrollments E
    JOIN Courses C ON E.Course_ID = C.Course_ID
    WHERE C.C_Name = 'Data Structures'
);
```

**Output**

| Student_ID | First_Name | Last_Name |
|:-:|---|---|
| 1001 | Aarav | Patel |
| 1006 | Isha | Trivedi |
| 1003 | Rohan | Mehta |
| 1017 | Karan | Dave |

</details>

<details>
<summary><b>📈 Query 15: Running total of enrollments</b></summary>

```sql
SELECT C.COURSE_ID, C.C_NAME, COUNT(E.STUDENT_ID),
       SUM(COUNT(E.STUDENT_ID)) OVER (ORDER BY C.COURSE_ID) AS RUNNING_COUNT
FROM COURSES AS C
JOIN ENROLLMENTS AS E ON E.COURSE_ID = C.COURSE_ID
GROUP BY C.COURSE_ID, C.C_NAME;
```

**Output (first rows)**

| COURSE_ID | C_NAME | Enrollments | Running Count |
|:-:|---|:-:|:-:|
| 1 | Introduction to SQL | 8 | 8 |
| 2 | Data Structures | 7 | 15 |
| 3 | Calculus I | 3 | 18 |
| 4 | Principles of Management | 3 | 21 |

</details>

<details>
<summary><b>🎖️ Query 16: Junior / Senior label</b></summary>

```sql
SELECT STUDENT_ID, FIRST_NAME, LAST_NAME, ENROLL_DATE,
       TIMESTAMPDIFF(YEAR, ENROLL_DATE, CURRENT_DATE()) AS YEAR_DIFFERENCE,
       CASE
           WHEN TIMESTAMPDIFF(YEAR, ENROLL_DATE, CURRENT_DATE()) >= 4 THEN 'SENIOR'
           ELSE 'JUNIOR'
       END AS LABEL
FROM STUDENTS;
```

</details>

---

## 🧠 SQL Concepts Covered

| Category | Concepts |
|---|---|
| 🏗️ **DDL** | `CREATE DATABASE`, `CREATE TABLE`, primary keys, foreign keys |
| ✏️ **DML** | `INSERT INTO` |
| 🔎 **Filtering** | `WHERE`, `IN`, `AND`, `OR` |
| 🔗 **Joins** | `INNER JOIN`, `LEFT JOIN`, multi-table joins |
| 📊 **Aggregation** | `COUNT`, `AVG`, `GROUP BY`, `HAVING` |
| 🧩 **Subqueries** | Nested `SELECT` inside `IN` |
| 🪟 **Window Functions** | `PARTITION BY`, running totals with `OVER (ORDER BY ...)` |
| 📅 **Date Functions** | `YEAR`, `TIMESTAMPDIFF`, `CURRENT_DATE` |
| 🔤 **String Functions** | `CONCAT` |
| 🔀 **Conditional Logic** | `CASE WHEN` |

---




## 👤 Author

<div align="center">

### **Alay Sakhiya**

[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Alaysakhiya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alay-sakhiya-952b21412/)

⭐ If you found this project helpful, consider giving it a star!

</div>