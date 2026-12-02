<div align="center">

# 🎟️ Event Management System

### A MySQL database project for event ticket booking, payments & analytics

![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-orange?style=for-the-badge)
![Queries](https://img.shields.io/badge/Queries-30%2B-success?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

</div>

---

## 📖 About the Project

This project models a real-world **event management and ticket booking system**. It covers everything from venues and organizers to attendees, bookings and payments — and includes **30+ SQL queries** that practice everything from basic filtering to advanced window functions.

It's built to demonstrate strong fundamentals in **database design, relationships, joins, aggregation and analytics**.

## 📑 Table of Contents

- [Features](#-features)
- [Database Design](#-database-design)
- [Table Structure](#-table-structure)
- [SQL Concepts Covered](#-sql-concepts-covered)
- [Sample Queries](#-sample-queries)
- [How to Run](#-how-to-run)
- [What I Learned](#-what-i-learned)
- [Author](#-author)

## ✨ Features

- 🏛️ Manage **venues** across multiple cities (Rajkot, Ahmedabad, Surat, Vadodara)
- 🎤 Track **organizers** and the events they host
- 👥 Store **attendee** details with unique phone numbers
- 🎫 Handle **ticket bookings** with statuses — *Confirmed, Pending, Cancelled*
- 💳 Record **payments** with statuses — *Paid, Pending, Refunded*
- 📊 Analyze **revenue, seat availability, demand and booking trends**

## 🧩 Database Design

```mermaid
flowchart LR
    V([🏛️ Venues]) --> E{{🎉 Events}}
    O([🎤 Organizers]) --> E
    E --> T[🎫 Tickets]
    A([👥 Attendees]) --> T
    T --> P[💳 Payments]

    style E fill:#4479A1,color:#fff,stroke:#2d5a7b
    style T fill:#f39c12,color:#fff,stroke:#c77c0a
    style P fill:#27ae60,color:#fff,stroke:#1e8449
```

<sub>🔗 Foreign keys use `ON DELETE CASCADE` and `ON UPDATE CASCADE`.</sub>

## 🗂️ Table Structure

| Table | Key Columns | Purpose |
|-------|-------------|---------|
| 🏛️ `VANUES` | `VANUE_ID`, `VANUE_NAME`, `LOCATION`, `CAPACITY` | Event locations and their capacity |
| 🎤 `ORGANIZERS` | `ORGE_ID`, `ORGE_NAME`, `CAONTACT_EMAIL`, `PHONE_NUMBER` | Companies that organize events |
| 👥 `ATTENDEES` | `ATTENDEE_ID`, `NAME`, `EMAIL`, `PHONE_NUMBER` | People who book tickets |
| 🎉 `EVENTS` | `EVENT_ID`, `EVENT_NAME`, `EVENT_DATE`, `TICKET_PRICE`, `TOTAL_SEATS`, `AVAILABLE_SEATS` | Event details and seat tracking |
| 🎫 `TICKETS` | `TICKET_ID`, `EVENT_ID`, `ATTENDEE_ID`, `BOOKING_DATE`, `STATUS` | Bookings made by attendees |
| 💳 `PAYMENTS` | `PAYMENT_ID`, `TICKET_ID`, `AMOUNT_PAID`, `PAYMENT_STATUS`, `PAYMENT_DATE` | Payment record for each ticket |

## 📚 SQL Concepts Covered

| Category | Concepts |
|----------|----------|
| 🔎 **Filtering & Sorting** | `WHERE`, `ORDER BY`, `LIMIT`, `NOT`, `BETWEEN` |
| 🔗 **Joins** | `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, Full Join using `UNION` |
| 📈 **Aggregation** | `SUM`, `AVG`, `MAX`, `COUNT`, `GROUP BY`, `HAVING` |
| 🧠 **Subqueries** | Filtering results against `AVG()` |
| 📅 **Date Functions** | `CURDATE()`, `DATEDIFF()`, `DATE_SUB()`, `MONTHNAME()`, `DATE_FORMAT()` |
| 🔤 **String Functions** | `UPPER()`, `TRIM()`, `REPLACE()` |
| 🪟 **Window Functions** | `RANK()`, running totals with `COUNT() OVER()` |
| 🔀 **Conditional Logic** | `CASE WHEN ... THEN ... END` |
| 🔐 **Constraints** | `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL` |

## 💡 Sample Queries

**1️⃣ Days remaining until each event**

```sql
SELECT EVENT_NAME, EVENT_DATE,
       DATEDIFF(EVENT_DATE, CURDATE()) AS REMAINING_DAYS
FROM EVENTS;
```

**2️⃣ Rank events by revenue (window function)**

```sql
SELECT EVENT_NAME,
       TICKET_PRICE * (TOTAL_SEATS - AVAILABLE_SEATS) AS REVENUE,
       RANK() OVER (ORDER BY TICKET_PRICE * (TOTAL_SEATS - AVAILABLE_SEATS) DESC) AS `RANK`
FROM EVENTS;
```

**3️⃣ Organizers hosting 3 or more events**

```sql
SELECT O.ORGE_NAME, COUNT(E.ORGANIZER_ID) AS TOTAL_EVENTS
FROM ORGANIZERS AS O
JOIN EVENTS AS E ON E.ORGANIZER_ID = O.ORGE_ID
GROUP BY O.ORGE_NAME
HAVING COUNT(E.ORGANIZER_ID) >= 3;
```

**4️⃣ Categorize events by demand**

```sql
SELECT EVENT_NAME,
  CASE
    WHEN AVAILABLE_SEATS < TOTAL_SEATS * 0.20 THEN 'HIGH DEMAND'
    WHEN AVAILABLE_SEATS BETWEEN TOTAL_SEATS * 0.20 AND TOTAL_SEATS * 0.50 THEN 'MODERATE DEMAND'
    ELSE 'LOW DEMAND'
  END AS DEMAND
FROM EVENTS;
```


## 🎓 What I Learned

- Designing a normalized relational database with proper keys and constraints
- Writing multi-table joins to answer real business questions
- Using aggregate and window functions for revenue and booking analytics
- Handling dates, strings and conditional logic in MySQL
- Preventing duplicate bookings with a `UNIQUE (EVENT_ID, ATTENDEE_ID)` constraint

## 👨‍💻 Author

**Alay Sakhiya**

[![GitHub](https://img.shields.io/badge/GitHub-Alaysakhiya-181717?style=for-the-badge&logo=github)](https://github.com/Alaysakhiya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Alay%20Sakhiya-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alay-sakhiya-952b21412/)

---

<div align="center">

⭐ **If you found this project helpful, please give it a star!** ⭐

</div>