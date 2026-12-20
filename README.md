# EventHive – Database Design & SQL Queries

## Overview

EventHive is an event management database designed to manage users, events, and ticket bookings.

The database allows organizers to create events and users to book tickets. It maintains booking history, tracks available seats, and supports reporting on event bookings and revenue.

This assignment focuses on relational database design, entity relationships, SQL queries, constraints, and database automation using PostgreSQL.

## Database Structure

The database consists of three main tables:

### 1. `users`

Stores information about registered users.

| Column | Data Type | Constraints |
| --- | --- | --- |
| `id` | `INTEGER` | Primary Key, Auto-generated |
| `name` | `VARCHAR(100)` | `NOT NULL` |
| `email` | `VARCHAR(255)` | `UNIQUE`, `NOT NULL` |
| `password` | `VARCHAR(255)` | `NOT NULL` |
| `role` | `VARCHAR(20)` | `DEFAULT 'attendee'`, `CHECK` |
| `created_at` | `TIMESTAMPTZ` | `DEFAULT CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | `DEFAULT CURRENT_TIMESTAMP` |

**User roles:**
- `attendee`
- `organizer`

### 2. `events`

Stores information about events organized by users.

| Column | Data Type | Constraints |
| --- | --- | --- |
| `id` | `INTEGER` | Primary Key, Auto-generated |
| `title` | `VARCHAR(255)` | `NOT NULL` |
| `description` | `TEXT` | `NOT NULL` |
| `category` | `VARCHAR(100)` | `NOT NULL` |
| `date` | `TIMESTAMPTZ` | `NOT NULL` |
| `location` | `VARCHAR(255)` | `NOT NULL` |
| `total_seats` | `INTEGER` | `CHECK > 0` |
| `available_seats` | `INTEGER` | `CHECK` between 0 and `total_seats` |
| `price` | `NUMERIC(10,2)` | `CHECK >= 0` |
| `organizer_id` | `INTEGER` | Foreign Key → `users(id)` |
| `created_at` | `TIMESTAMPTZ` | `DEFAULT CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | `DEFAULT CURRENT_TIMESTAMP` |

### 3. `bookings`

Stores ticket booking information.

| Column | Data Type | Constraints |
| --- | --- | --- |
| `id` | `INTEGER` | Primary Key, Auto-generated |
| `event_id` | `INTEGER` | Foreign Key → `events(id)` |
| `attendee_id` | `INTEGER` | Foreign Key → `users(id)` |
| `tickets_booked` | `INTEGER` | `CHECK >= 1` |
| `total_price` | `NUMERIC(10,2)` | `CHECK >= 0` |
| `status` | `VARCHAR(20)` | `DEFAULT 'confirmed'`, `CHECK` |
| `created_at` | `TIMESTAMPTZ` | `DEFAULT CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | `DEFAULT CURRENT_TIMESTAMP` |

**Booking statuses:**
- `confirmed`
- `cancelled`

## Entity Relationships

The database contains three one-to-many (`1:N`) relationships:

1. **Users → Events:** One organizer can organize multiple events, while each event belongs to one organizer.
2. **Users → Bookings:** One user can make multiple bookings, while each booking belongs to one user.
3. **Events → Bookings:** One event can receive multiple bookings, while each booking belongs to one event.

The `bookings` table acts as a junction table between `users` and `events`, resolving their many-to-many (`M:N`) relationship.

## Database Constraints and Business Rules

The following constraints and rules are implemented in the database design:

- Every table has an auto-generated primary key named `id`.
- All required fields use `NOT NULL`.
- User email addresses must be unique.
- User roles are restricted to `attendee` and `organizer`.
- Event capacity must be positive.
- Available seats must remain between zero and total capacity.
- Event prices cannot be negative.
- Booking quantities must be at least one.
- Booking statuses are restricted to `confirmed` and `cancelled`.
- Foreign keys maintain referential integrity.
- Booking totals preserve the ticket price at the time of booking.
- Cancelled bookings remain in booking history but are excluded from ticket sales and revenue.

## Database Automation

PostgreSQL triggers and functions are used for automation.

### 1. Automatic Timestamp Updates

A trigger function named `update_updated_at()` automatically refreshes the `updated_at` column whenever a record is updated.

It is applied to all three tables:
- `users`
- `events`
- `bookings`

### 2. Available Seats Initialization

The `initialize_available_seats()` function automatically sets `available_seats` equal to `total_seats` before a new event is inserted.

## SQL Queries

Four SQL queries are included in this assignment.

| Query | Description | Concepts Used |
| --- | --- | --- |
| Query 1 | Booking History | `INNER JOIN`, `ORDER BY` |
| Query 2 | Events with No Booking History | `NOT EXISTS`, Subquery |
| Query 3 | Available Tech Events | `WHERE`, `AND`, `ORDER BY` |
| Query 4 | Ticket Sales and Revenue | `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM` |

### Query Details

- **Query 1 – Booking History:** Retrieves all booking records, including cancelled bookings, with attendee and event information.
- **Query 2 – Events with No Booking History:** Identifies events that have never received any booking using `NOT EXISTS`.
- **Query 3 – Available Tech Events:** Finds tech events with available seats starting on or after February 1, 2027, at 09:00 Dhaka time.
- **Query 4 – Ticket Sales and Revenue:** Calculates confirmed booking counts, total tickets sold, and revenue for events with more than two confirmed bookings.

## Project Files

```text
b8a3/
│
├── queries.sql 
└── README.md
