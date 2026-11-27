<h1 align="center">🗄️ SQL Practice Project</h1>
<h3 align="center">Customers, Orders & Employees Analysis with MySQL</h3>

<p align="center">
  <img src="https://img.shields.io/badge/MySQL-8.0+-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Queries-17-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
</p>

<p align="center">
  A hands-on SQL project that answers real business questions on a small e-commerce and HR database, using joins, subqueries, window functions and more.
</p>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Database Design](#-database-design)
- [Key Insights](#-key-insights)
- [Skills Demonstrated](#-skills-demonstrated)
- [Queries](#-queries)
- [What I Learned](#-what-i-learned)
- [Author](#-author)

---

## 🎯 Overview

This project uses a MySQL database named `PROJECT_2` with three tables. I wrote **17 queries** that go from basic joins to running totals and ranking, each answering a practical question like *"Which customers never ordered?"* or *"Who earns above the average salary?"*

| Table | Rows | Description |
|-------|:----:|-------------|
| `CUSTOMER` | 10 | Customer details and registration date |
| `ORDERS` | 15 | Orders placed between Feb and Apr 2025 |
| `EMPLOYEES` | 10 | Name, department, hire date and salary |

---

## 🧩 Database Design

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDERS : places
    CUSTOMER {
        int CUSTOMER_ID PK
        varchar FIRST_NAME
        varchar LAST_NAME
        varchar EMAIL
        date REG_DATE
    }
    ORDERS {
        int ORDER_ID PK
        int CUSTOMER_ID FK
        date ORDER_DATE
        float TOTAL_AMOUNT
    }
    EMPLOYEES {
        int EMP_ID PK
        varchar FIRST_NAME
        varchar LAST_NAME
        varchar DEPARTMENT
        date HIRE_DATE
        float SALARY
    }
```

> `EMPLOYEES` is a standalone table, used for salary and string-function practice.

---

## 📈 Key Insights

| Insight | Result |
|---------|--------|
| 💰 Total revenue (15 orders) | **₹3,76,000** |
| 🧾 Average order value | **≈ ₹25,067** |
| 🏆 Highest single order | **₹45,000** (Sneha Joshi) |
| 📦 Orders above the average | **7 of 15** |
| 😴 Customers who never ordered | **2** (Arjun Singh, Riya Trivedi) |
| 👔 Average employee salary | **₹50,800** |
| 💼 Employees above average salary | **5 of 10** |

---

## 🛠️ Skills Demonstrated

| Category | Concepts |
|----------|----------|
| 🔗 **Joins** | `INNER`, `LEFT`, `RIGHT`, `FULL` (via `UNION`) |
| 🧠 **Subqueries** | Filtering against `AVG()` |
| 📅 **Date functions** | `YEAR()`, `MONTH()`, `CURRENT_DATE()`, `DATEDIFF()`, `DATE_FORMAT()` |
| 🔤 **String functions** | `CONCAT()`, `UPPER()`, `LOWER()`, `TRIM()` |
| 📊 **Window functions** | `SUM() OVER()`, `RANK()` |
| 🎯 **Conditional logic** | `CASE WHEN` |
| ✏️ **DML** | `INSERT`, `UPDATE` |

---

## 🔍 Queries

Click a section to expand it.

<details>
<summary><b>🔗 Joins (Queries 1 to 4)</b></summary>

<br>

**1. INNER JOIN:** customers with their orders. Returns 15 rows.
```sql
SELECT C.CUSTOMER_ID, C.FIRST_NAME, C.LAST_NAME, O.ORDER_ID, O.ORDER_DATE, O.TOTAL_AMOUNT
FROM CUSTOMER AS C
INNER JOIN ORDERS AS O ON C.CUSTOMER_ID = O.CUSTOMER_ID;
```

**2. LEFT JOIN:** all customers, even those without orders. Returns 17 rows.
```sql
SELECT C.CUSTOMER_ID, C.FIRST_NAME, C.LAST_NAME, O.ORDER_ID, O.ORDER_DATE, O.TOTAL_AMOUNT
FROM CUSTOMER AS C
LEFT JOIN ORDERS AS O ON C.CUSTOMER_ID = O.CUSTOMER_ID;
```
| CUSTOMER_ID | FIRST_NAME | LAST_NAME | ORDER_ID | ORDER_DATE | TOTAL_AMOUNT |
|:-:|---|---|:-:|---|:-:|
| 8 | Pooja | Desai | 111 | 2025-04-01 | 19000 |
| 9 | Arjun | Singh | NULL | NULL | NULL |
| 10 | Riya | Trivedi | NULL | NULL | NULL |

💡 `NULL` rows show customers who have never placed an order.

**3. RIGHT JOIN:** all orders with customer details. Returns 15 rows.
```sql
SELECT C.CUSTOMER_ID, C.FIRST_NAME, C.LAST_NAME, O.ORDER_ID, O.ORDER_DATE, O.TOTAL_AMOUNT
FROM CUSTOMER AS C
RIGHT JOIN ORDERS AS O ON C.CUSTOMER_ID = O.CUSTOMER_ID;
```

**4. FULL JOIN:** everything from both tables, emulated with `UNION` because MySQL has no `FULL JOIN`. Returns 17 rows.
```sql
SELECT C.CUSTOMER_ID, C.FIRST_NAME, C.LAST_NAME, O.ORDER_ID, O.ORDER_DATE, O.TOTAL_AMOUNT
FROM CUSTOMER AS C LEFT JOIN ORDERS AS O ON C.CUSTOMER_ID = O.CUSTOMER_ID
UNION
SELECT C.CUSTOMER_ID, C.FIRST_NAME, C.LAST_NAME, O.ORDER_ID, O.ORDER_DATE, O.TOTAL_AMOUNT
FROM CUSTOMER AS C RIGHT JOIN ORDERS AS O ON C.CUSTOMER_ID = O.CUSTOMER_ID;
```

</details>

<details>
<summary><b>🧠 Subqueries (Queries 5 and 6)</b></summary>

<br>

**5. Which orders are above the average order value?**
```sql
SELECT C.FIRST_NAME, C.LAST_NAME, C.EMAIL, O.TOTAL_AMOUNT
FROM ORDERS AS O
JOIN CUSTOMER AS C ON C.CUSTOMER_ID = O.CUSTOMER_ID
WHERE O.TOTAL_AMOUNT > (SELECT AVG(TOTAL_AMOUNT) FROM ORDERS);
```
| FIRST_NAME | LAST_NAME | EMAIL | TOTAL_AMOUNT |
|---|---|---|:-:|
| Neha | Shah | neha@gmail.com | 35000 |
| Priya | Patel | priya@gmail.com | 30000 |
| Sneha | Joshi | sneha@gmail.com | 45000 |
| Amit | Verma | amit@gmail.com | 28000 |
| Neha | Shah | neha@gmail.com | 32000 |
| Sneha | Joshi | sneha@gmail.com | 27000 |
| Vikas | Reddy | vikas@gmail.com | 38000 |

**6. Which employees earn more than the average salary?**
```sql
SELECT * FROM EMPLOYEES
WHERE SALARY > (SELECT AVG(SALARY) FROM EMPLOYEES);
```
| EMP_ID | FIRST_NAME | LAST_NAME | DEPARTMENT | SALARY |
|:-:|---|---|---|:-:|
| 1001 | Aarav | Sharma | IT | 55000 |
| 1003 | Rohan | Mehta | Finance | 65000 |
| 1007 | Kabir | Desai | IT | 75000 |
| 1008 | Diya | Reddy | Finance | 58000 |
| 1010 | Kiara | Trivedi | Sales | 52000 |

</details>

<details>
<summary><b>📅 Date Functions (Queries 7 to 9)</b></summary>

<br>

**7. Extract year and month from each order**
```sql
SELECT YEAR(ORDER_DATE) AS YEAR, MONTH(ORDER_DATE) AS MONTH FROM ORDERS;
```

**8. How many days ago was each order placed?**
```sql
SELECT ORDER_DATE, CURRENT_DATE(), DATEDIFF(CURRENT_DATE(), ORDER_DATE) AS DAY_DIFFERENCE
FROM ORDERS;
```

**9. Show dates in a friendly format**
```sql
SELECT ORDER_DATE, DATE_FORMAT(ORDER_DATE, '%D-%M-%Y') AS FORMATTED FROM ORDERS;
```
| ORDER_DATE | FORMATTED |
|---|---|
| 2025-02-01 | 1st-February-2025 |
| 2025-02-05 | 5th-February-2025 |
| 2025-03-10 | 10th-March-2025 |

</details>

<details>
<summary><b>🔤 String Functions and UPDATE (Queries 10 to 13)</b></summary>

<br>

**10. Combine first and last name**
```sql
SELECT FIRST_NAME, LAST_NAME, CONCAT(FIRST_NAME, LAST_NAME) AS "FULL NAME" FROM EMPLOYEES;
```
> 💡 Use `CONCAT(FIRST_NAME, ' ', LAST_NAME)` to add a space between the names.

**11. Update an employee's name**
```sql
UPDATE EMPLOYEES SET FIRST_NAME = 'KESHAV' WHERE FIRST_NAME = 'KIARA';
```

**12. Convert case**
```sql
SELECT UPPER(FIRST_NAME), LOWER(LAST_NAME) FROM CUSTOMER;
```

**13. Remove extra spaces from emails**
```sql
SELECT TRIM(EMAIL) FROM CUSTOMER;
```

</details>

<details>
<summary><b>📊 Window Functions (Queries 14 and 15)</b></summary>

<br>

**14. Running total of sales over time**
```sql
SELECT ORDER_DATE, TOTAL_AMOUNT,
       SUM(TOTAL_AMOUNT) OVER (ORDER BY ORDER_DATE) AS RUNNING_TOTAL
FROM ORDERS;
```
| ORDER_DATE | TOTAL_AMOUNT | RUNNING_TOTAL |
|---|:-:|:-:|
| 2025-02-01 | 15000 | 15000 |
| 2025-02-05 | 25000 | 40000 |
| 2025-02-10 | 12000 | 52000 |
| ... | ... | ... |
| 2025-04-20 | 38000 | **376000** |

**15. Rank orders from highest to lowest**
```sql
SELECT TOTAL_AMOUNT, RANK() OVER (ORDER BY TOTAL_AMOUNT DESC) AS `RANK` FROM ORDERS;
```
The top order is ₹45,000 (rank 1) and the smallest is ₹12,000 (rank 15).

</details>

<details>
<summary><b>🎯 CASE Statements (Queries 16 and 17)</b></summary>

<br>

**16. Assign a discount tier to each order**
```sql
SELECT ORDER_ID, TOTAL_AMOUNT,
CASE
    WHEN TOTAL_AMOUNT >= 10000 THEN '10%'
    WHEN TOTAL_AMOUNT >= 5000  THEN '5%'
    WHEN TOTAL_AMOUNT >= 2000  THEN '2.5%'
    ELSE 'NONE'
END AS DISCOUNT
FROM ORDERS;
```

**17. Classify employees by salary level**
```sql
SELECT EMP_ID, FIRST_NAME, LAST_NAME, SALARY,
CASE
    WHEN SALARY >= 60000 THEN 'HIGH'
    WHEN SALARY >= 45000 THEN 'MEDIUM'
    ELSE 'LOW'
END AS SALARY_LEVEL
FROM EMPLOYEES;
```
| Level | Employees |
|---|---|
| 🟢 HIGH | Rohan, Kabir |
| 🟡 MEDIUM | Aarav, Ananya, Diya, Keshav |
| 🔴 LOW | Isha, Dev, Meera, Yash |

</details>

---

## 💡 What I Learned

- `LEFT JOIN` is the easiest way to find records with no match, such as inactive customers.
- Subqueries let you compare each row against an aggregate like the average.
- Window functions give running totals and rankings without collapsing rows like `GROUP BY` does.
- `CASE WHEN` turns raw numbers into readable categories.
- MySQL has no `FULL JOIN`, but `LEFT JOIN` plus `RIGHT JOIN` with `UNION` does the same job.

---

## 👤 Author

**Alay Sakhiya**

[![GitHub](https://img.shields.io/badge/GitHub-Alaysakhiya-181717?style=flat&logo=github&logoColor=white)](https://github.com/Alaysakhiya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Alay%20Sakhiya-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alay-sakhiya-952b21412/)

⭐ If you found this project helpful, give it a star!