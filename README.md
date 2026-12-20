# EventHive - Database Design and SQL Queries

## Project Overview
EventHive is an event booking system where organizers publish events and users reserve tickets. This repository holds the PostgreSQL database design and four reporting queries built to track full booking history, find events that have never been booked, filter upcoming tech events with open seats, and summarize ticket sales and revenue.

## Design Considerations
A few business rules directly shaped how the three tables were put together:

- The database has three tables: users, bookings and events.
- One Event can be book by more then one users. Also a user is allowed to make multiple bookings for the same event.
- Each booking stores its own total_price at the time of purchase. Changes to an event's ticket price will not affect previously created bookings.
- The available_seats value is restricted to a range between zero and total_seats. An INSERT trigger automatically sets it to the total seat capacity when no value is provided.
- User password are securely stored as hashed values in the password_hash column rather than in plain-text format.
- All three tables include created_at and updated_at columns, which are populated automatically. A common trigger updates the updated_at value whenever a record is modified.
- The database handles booking operations through specific rules. It locks the event record during seat verification, prevents overbooking, prohibits organizers from bookings their own events, restores seats only once when a bookings is cancelled, retains cancelled bookings records, and prevents cancelled bookings from being confirmed again.
- Foreign key relationships use ON DELETE RESTRICT to protect users and events from accidental deletion when booking records are associated with them.
- All SQL reserved keywords are written in uppercase, and short aliases are assigned to tables to make queries cleaner and easier to understand.
- The sample data already reflects the correct remaining seat availability and the final booking prices.

## Table Attributes

### `users`
Stores account information for both attendees and organizers.

| Column | Data Type | Constraints |
|---|---|---|
| `id` | `INTEGER` (`GENERATED ALWAYS AS IDENTITY`) | `PRIMARY KEY`, `NOT NULL` |
| `name` | `VARCHAR(100)` | `NOT NULL` |
| `email` | `VARCHAR(255)` | `UNIQUE`, `NOT NULL` |
| `password` | `VARCHAR(255)` | `NOT NULL` (hashed password) |
| `role` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'attendee'`, `CHECK (role IN ('attendee', 'organizer'))` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` (updated on row change) |

### `events`
Stores event details, seating capacity, ticket price, and the organizer who created it.

| Column | Data Type | Constraints |
|---|---|---|
| `id` | `INTEGER` (`GENERATED ALWAYS AS IDENTITY`) | `PRIMARY KEY`, `NOT NULL` |
| `title` | `VARCHAR(255)` | `NOT NULL` (duplicates allowed) |
| `description` | `TEXT` | `NOT NULL` |
| `category` | `VARCHAR(100)` | `NOT NULL` |
| `date` | `TIMESTAMPTZ` | `NOT NULL` |
| `location` | `VARCHAR(255)` | `NOT NULL` |
| `total_seats` | `INTEGER` | `NOT NULL`, `CHECK (total_seats > 0)` |
| `available_seats` | `INTEGER` | `NOT NULL`, starts equal to `total_seats`, `CHECK (available_seats >= 0 AND available_seats <= total_seats)` |
| `price` | `NUMERIC(10, 2)` | `NOT NULL`, `CHECK (price >= 0)` (2 decimal places; `0.00` allowed) |
| `organizer_id` | `INTEGER` | `FOREIGN KEY -> users(id)`, `NOT NULL` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` (updated on row change) |

### `bookings`
Stores every ticket booking made by a user for an event.

| Column | Data Type | Constraints |
|---|---|---|
| `id` | `INTEGER` (`GENERATED ALWAYS AS IDENTITY`) | `PRIMARY KEY`, `NOT NULL` |
| `event_id` | `INTEGER` | `FOREIGN KEY -> events(id)`, `NOT NULL` |
| `attendee_id` | `INTEGER` | `FOREIGN KEY -> users(id)`, `NOT NULL` (cannot be the event's organizer) |
| `tickets_booked` | `INTEGER` | `NOT NULL`, `CHECK (tickets_booked >= 1)` |
| `total_price` | `NUMERIC(10, 2)` | `NOT NULL`, `CHECK (total_price >= 0)` (saved at booking time) |
| `status` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'confirmed'`, `CHECK (status IN ('confirmed', 'cancelled'))` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` (updated on row change) |

## Table Relationships

| Relationship | Forward | Reverse | How it works |
|---|---|---|---|
| User organizes events | `1:N` | `N:1` | One organizer (`users.id`) can run zero or many events. Each event (`events.organizer_id`) belongs to one organizer. |
| User makes bookings | `1:N` | `N:1` | One user (`users.id`) can place zero or many bookings. Each booking (`bookings.attendee_id`) belongs to one user. |
| Event receives bookings | `1:N` | `N:1` | One event (`events.id`) can have zero or many bookings. Each booking (`bookings.event_id`) is for one event. |

Attendance between users and events is many-to-many (`M:N`): a user can attend several events, and an event can have many attendees. The `bookings` table acts as the junction table that splits this into two `1:N` / `N:1` relationships. The organizer link stays separate on `events.organizer_id` since each event only has one organizer.

## Entity Relationship Diagram (ERD)
The complete diagram with all fields, PostgreSQL data types, keys, constraints, and `1:N` / `N:1` labels on both ends of every connector can be viewed here:

- **drawSQL Image:**<img width="1300" height="1108" alt="drawSQL-image-export-2026-12-19" src="https://github.com/user-attachments/assets/c76b3fd2-d681-451a-993f-3cd2adb990f8" />
- **drawSQL Link:** [View EventHive ERD](https://drawsql.app/teams/noobmaster005/diagrams/eventhive-erd)



## Queries Explanation (`queries.sql`)

### Query 1: INNER JOIN

**Requirement:**
Retrieve a complete list of bookings containing the `booking_id`, `attendee_name`, `event_id`, `event_title`, `tickets_booked`, `total_price` (at the time of purchase), and `status`. Include all records, including cancelled bookings, sorted by `booking_id` in ascending order.

**Explanation:**
The query uses `INNER JOIN` to connect the `bookings` table with `users` on `attendee_id` and `events` on `event_id`. Since foreign key constraints guarantee that every booking points to an existing user and event, `INNER JOIN` returns all valid booking records without dropping any rows. No `WHERE` filter is applied to `status`, so both `confirmed` and `cancelled` bookings appear in the output. Finally, `ORDER BY b.id ASC` sorts the list from the lowest booking ID to the highest.

<img width="1919" height="1079" alt="Query 1 output" src="https://github.com/user-attachments/assets/5d729539-9ca9-4bb3-af27-4af56ff5a6db" />

---

### Query 2: NOT EXISTS

**Requirement:**
Identify all events that have never received a booking. An event with only cancelled bookings still counts as having booking history and should not appear. Display `event_id`, `title`, and `category`, sorted by `event_id` in ascending order.

**Explanation:**
A correlated subquery with `NOT EXISTS` checks whether any row in `bookings` matches `events.id`. Because the subquery does not filter by `status`, an event is excluded even if all of its bookings were cancelled (such as event `106` in the sample data). Only events with zero rows in `bookings` are returned, sorted by `e.id ASC`.

<img width="1919" height="1079" alt="Query 2 output" src="https://github.com/user-attachments/assets/30591c08-ad2b-47c9-9e9e-4a8d38a0e0c0" />

---

### Query 3: WHERE

**Requirement:**
Find events in the `tech` category that have at least one available seat and start on or after `2027-02-01 09:00:00+06` (Dhaka time). Display `event_id`, `title`, `available_seats`, and `price`, sorted by event start time and then `event_id` in ascending order.

**Explanation:**
The `WHERE` clause combines three conditions using `AND`: `e.category = 'tech'` selects tech events, `e.available_seats >= 1` filters out sold-out events, and `e.date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'` includes events starting at or after the exact Dhaka timezone cutoff regardless of when the query is run. `ORDER BY e.date ASC, e.id ASC` arranges the results chronologically and breaks any timestamp ties using the smaller event ID.

<img width="1914" height="1079" alt="Query 3 output" src="https://github.com/user-attachments/assets/a7375da7-c399-48ae-af3c-f689f55d12b6" />

---

### Query 4: GROUP BY and HAVING

**Requirement:**
Generate a report of events with more than two confirmed bookings. Display `event_id`, `title`, `confirmed_bookings`, `tickets_sold`, and `revenue` (from confirmed bookings only). Keep events with the same title separate, and sort the results by `revenue` in descending order, using `event_id` in ascending order to break ties.

**Explanation:**
First, `WHERE b.status = 'confirmed'` removes all cancelled bookings before any grouping or aggregation happens. Next, `GROUP BY e.id, e.title` groups the remaining rows by each unique event so separate events sharing the same title—like events `101` and `104` (both named `"SQL Bootcamp"`)—are never merged together. `HAVING COUNT(b.id) > 2` then filters the groups to keep only events with more than two confirmed bookings. `COUNT(b.id)` counts confirmed bookings, `SUM(b.tickets_booked)` totals the tickets sold, and `SUM(b.total_price)` calculates revenue using the stored purchase totals so later ticket price updates do not alter past earnings. Finally, `ORDER BY revenue DESC, e.id ASC` puts the highest-earning events first and breaks ties using the smaller event ID.


<img width="1916" height="1079" alt="image" src="https://github.com/user-attachments/assets/0675d63e-6058-4175-b1f6-ee17a8ce0d5b" />

## Viva Video
- **Video Link:** [Watch Viva Answers](https://drive.google.com/file/d/1gcgyH4XFPbkl2U-hg6rBbif2hO6PMx_7/view?usp=sharing)

## Conclusion
## Conclusion
After completing this EventHive PostgreSQL assignment, I feel much more confident working with PostgreSQL databases. I also learned how to plan and design a database properly before writing queries. Earlier, working with databases took me much more time without a clear design, but following a structured approach has made my workflow faster and much more efficient.
