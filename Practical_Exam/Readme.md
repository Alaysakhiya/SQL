# Event Ticket Booking System (MySQL)

A relational database project for managing events, venues, organizers, attendees, ticket bookings, and payments. It includes the schema, sample data, and a set of practice queries covering joins, aggregation, filtering, constraints, and set operations.

---

## Table of Contents

- [Overview](#overview)
- [Database Schema](#database-schema)
- [Entity Relationships](#entity-relationships)
- [Setup](#setup)
- [Query Reference](#query-reference)
- [Known Issues & Suggestions](#known-issues--suggestions)
- [Tech Stack](#tech-stack)

---

## Overview

The database models a simple event ticketing workflow:

1. **Organizers** host **Events** at **Venues**.
2. **Attendees** book **Tickets** for events.
3. Each ticket has a **Payment** record (Paid, Pending, or Refunded).

All foreign keys use `ON DELETE CASCADE` and `ON UPDATE CASCADE`.

---

## Database Schema

### `VANUES`
| Column | Type | Notes |
|---|---|---|
| `VANUE_ID` | INT | Primary key |
| `VANUE_NAME` | VARCHAR(100) | |
| `LOCATION` | VARCHAR(200) | |
| `CAPACITY` | INT | NOT NULL |

### `ORGANIZERS`
| Column | Type | Notes |
|---|---|---|
| `ORGE_ID` | INT | Primary key |
| `ORGE_NAME` | VARCHAR(100) | |
| `CAONTACT_EMAIL` | VARCHAR(150) | |
| `PHONE_NUMBER` | VARCHAR(50) | UNIQUE |

### `ATTENDEES`
| Column | Type | Notes |
|---|---|---|
| `ATTENDEE_ID` | INT | Primary key |
| `NAME` | VARCHAR(100) | |
| `EMAIL` | VARCHAR(150) | |
| `PHONE_NUMBER` | VARCHAR(20) | UNIQUE |

### `EVENTS`
| Column | Type | Notes |
|---|---|---|
| `EVENT_ID` | INT | Primary key |
| `EVENT_NAME` | VARCHAR(100) | |
| `EVENT_DATE` | DATE | |
| `VANUE_ID` | INT | FK → `VANUES(VANUE_ID)` |
| `ORGANIZER_ID` | INT | FK → `ORGANIZERS(ORGE_ID)` |
| `TICKET_PRICE` | FLOAT | |
| `TOTAL_SEATS` | INT | |
| `AVAILABLE_SEATS` | INT | |

### `TICKETS`
| Column | Type | Notes |
|---|---|---|
| `TICKET_ID` | INT | Primary key |
| `EVENT_ID` | INT | FK → `EVENTS(EVENT_ID)` |
| `ATTENDEE_ID` | INT | FK → `ATTENDEES(ATTENDEE_ID)` |
| `BOOKING_DATE` | DATE | |
| `STATUS` | VARCHAR(20) | Confirmed / Pending / Cancelled |

A `UNIQUE (EVENT_ID, ATTENDEE_ID)` constraint (`UQ_ATTENDEE_EVENT`) is added later so an attendee cannot book the same event twice.

### `PAYMENTS`
| Column | Type | Notes |
|---|---|---|
| `PAYMENT_ID` | INT | Primary key |
| `TICKET_ID` | INT | FK → `TICKETS(TICKET_ID)` |
| `AMOUNT_PAID` | FLOAT | |
| `PAYMENT_STATUS` | VARCHAR(20) | Paid / Pending / Refunded |
| `PAYMENT_DATE` | DATE | |

---

## Entity Relationships

```mermaid
erDiagram
    VANUES     ||--o{ EVENTS    : hosts
    ORGANIZERS ||--o{ EVENTS    : organizes
    EVENTS     ||--o{ TICKETS   : has
    ATTENDEES  ||--o{ TICKETS   : books
    TICKETS    ||--o{ PAYMENTS  : "paid by"
```

---

## Setup

1. Make sure MySQL (or MariaDB) is installed and running.
2. Create and select a database:
   ```sql
   CREATE DATABASE event_management;
   USE event_management;
   ```
3. Run the `CREATE TABLE` statements in this order (parents before children):
   `VANUES` → `ORGANIZERS` → `ATTENDEES` → `EVENTS` → `TICKETS` → `PAYMENTS`
4. Run the `INSERT` statements in the same order.
5. Run the queries from the sections below.

> The sample data covers 4 venues, 3 organizers, 10 attendees, 5 events, 10 tickets, and 10 payments. The query outputs in this project also show extra rows (for example events 6–12 and attendees 11–15), so additional inserts were evidently run afterwards.

---

## Query Reference

### Section 2 – Filtering & Date Functions
| # | Description |
|---|---|
| 2.1 | Upcoming events held at venues in **Adajan, Surat** (joins `EVENTS` and `VANUES`, uses `CURRENT_DATE()`) |
| 2.2 | Calculates a revenue figure per event (`TICKET_PRICE * AVAILABLE_SEATS`) |
| 2.3 | Attendees who booked a ticket in the **last 7 days** (`DATE_SUB`) |

### Section 3 – Conditions & Logical Operators
| # | Description |
|---|---|
| 3.1 | December events where more than half the seats are still available (`MONTHNAME`) |
| 3.2 | Attendees whose payment is pending **or** whose booking is confirmed (three-table join) |
| 3.3 | All events that still have available seats (`NOT AVAILABLE_SEATS = 0`) |

### Section 4 – Sorting, Grouping & Calculations
| # | Description |
|---|---|
| 4.1 | Events with price and date, sorted by date ascending |
| 4.2 | Number of tickets booked per event (`GROUP BY`) |
| 4.3 | Revenue per event using seats sold: `TICKET_PRICE * (TOTAL_SEATS - AVAILABLE_SEATS)` |

### Section 5 – Aggregate Functions
| # | Description |
|---|---|
| 5.1 | Total revenue across all events (`SUM`) |
| 5.2 | Event with the highest number of attendees (`MAX`) |
| 5.3 | Average ticket price (`AVG`) → **925** |

### Section 6 – Constraints
| # | Description |
|---|---|
| 6.1 | Adds `UNIQUE (EVENT_ID, ATTENDEE_ID)` to `TICKETS` to prevent duplicate bookings |

### Section 7 – Joins & Set Operations
| # | Description |
|---|---|
| 7.1 | `INNER JOIN` listing every event with its venue name and location |
| 7.2 | `LEFT JOIN` listing attendees with pending ticket status |
| 7.3 | `RIGHT JOIN` between events and tickets with pending status |
| 7.4 | Emulated `FULL OUTER JOIN` using `LEFT JOIN` + `UNION` + `RIGHT JOIN` for pending attendees |

### Section 8
Placeholder – no query written yet.

---

## Known Issues & Suggestions

These are small fixes that would make the project more correct and easier to maintain.

**Schema**
- Typos in names: `VANUES` / `VANUE_ID` / `VANUE_NAME` should be `VENUES` / `VENUE_ID` / `VENUE_NAME`, and `CAONTACT_EMAIL` should be `CONTACT_EMAIL`.
- Consider `DECIMAL(10,2)` instead of `FLOAT` for `TICKET_PRICE` and `AMOUNT_PAID` to avoid rounding errors with money.
- `EMAIL` in `ATTENDEES` and `CAONTACT_EMAIL` in `ORGANIZERS` could be made `UNIQUE`.

**Queries**
- **2.2** – The column is labelled "TOTAL REVENUE" but multiplies price by *available* seats, which is unsold inventory. Use `TOTAL_SEATS - AVAILABLE_SEATS` for revenue (as in 4.3).
- **3.2** – The result shows `SUCCESS` and uppercase statuses, but the stored values are `Paid` and `Confirmed`. Make sure the output matches the data actually in the tables. Also, the `OR` condition pulls in confirmed bookings as well as pending payments; use `AND` if you only want confirmed bookings with pending payments.
- **5.2** – `GROUP BY EVENT_NAME ... LIMIT 1` with no `ORDER BY` returns an arbitrary row. Use:
  ```sql
  SELECT EVENT_NAME, (TOTAL_SEATS - AVAILABLE_SEATS) AS TOTAL_ATTENDEES
  FROM EVENTS
  ORDER BY TOTAL_ATTENDEES DESC
  LIMIT 1;
  ```
- **7.3** – The join condition `E.EVENT_ID = T.TICKET_ID` compares an event ID to a ticket ID, which is why the output contains `NULL` rows. It should be `E.EVENT_ID = T.EVENT_ID`.
- **7.4** – Since the `WHERE T.STATUS = "PENDING"` filter is applied to both sides, the `LEFT JOIN` effectively behaves as an `INNER JOIN`. A true full outer join would need the filter handled differently.
- **Seat counts** – `AVAILABLE_SEATS` is stored manually and can drift from the tickets actually booked. A trigger or a computed query would keep it consistent.

---

## Tech Stack

- **Database:** MySQL / MariaDB
- **Language:** SQL (DDL, DML, DQL)
- **Concepts covered:** Primary & foreign keys, cascading actions, unique constraints, `INNER` / `LEFT` / `RIGHT` joins, `UNION`, aggregates (`SUM`, `AVG`, `MAX`, `COUNT`), `GROUP BY`, date functions