# EventHive Event Booking System

## Project Overview
EventHive is a PostgreSQL database project for an event booking platform.  
It stores users (attendees and organizers), events, and bookings, and answers practical business questions such as which events have never received a booking, which upcoming tech events still have open seats, and how much revenue popular events have earned.

This project demonstrates relational database design (primary keys, foreign keys, check constraints, and relationships) along with four core PostgreSQL reporting queries: multi-table joins, existence checks, filtered sorting, and grouped aggregations.

---

## Design Considerations
- The database consists of three core tables: `users`, `events`, and `bookings`.
- Every table uses an auto-generated integer Primary Key (`id`) and automatic `created_at` and `updated_at` timestamps (`TIMESTAMPTZ`).
- `role` (`attendee` or `organizer`) and booking `status` (`confirmed` or `cancelled`) use `CHECK` constraints instead of ENUM types so allowed values stay flexible.
- `available_seats` is constrained to stay between `0` and `total_seats` inclusive, and `total_seats` must always be greater than `0`.
- `price` and `total_price` use `NUMERIC(10, 2)` with a non-negative check so monetary values keep exact two-decimal precision.
- `bookings.total_price` stores the price snapshot at booking time (`tickets_booked * event.price`), so later event price updates never alter historical booking totals.
- Passwords are stored as secure hashes, never plain text.
- A user can book the same event multiple times, and organizers can only book events run by another organizer.
- Cancelling a booking restores seats and keeps the record in booking history while excluding it from ticket sales and revenue reports.

---

## Database Tables

### Users Table (`users`)
Stores all accounts on EventHive (both attendees and organizers).

Attributes:
- `id` (Primary Key, `INT GENERATED ALWAYS AS IDENTITY`)
- `name` (`VARCHAR(100)`, required)
- `email` (`VARCHAR(255)`, unique, required)
- `password` (`TEXT`, required, hashed)
- `role` (`VARCHAR(20)`, required, default `'attendee'`, `CHECK (role IN ('attendee', 'organizer'))`)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, auto-populated, `updated_at` refreshes on update)

---

### Events Table (`events`)
Stores all events created by organizers. Different events can share the same title.

Attributes:
- `id` (Primary Key, `INT GENERATED ALWAYS AS IDENTITY`)
- `title` (`VARCHAR(200)`, required, not unique)
- `description` (`TEXT`, required)
- `category` (`VARCHAR(100)`, required)
- `date` (`TIMESTAMPTZ`, required, date and time with timezone)
- `location` (`VARCHAR(255)`, required)
- `total_seats` (`INT`, required, `CHECK (total_seats > 0)`)
- `available_seats` (`INT`, required, `CHECK (available_seats >= 0 AND available_seats <= total_seats)`)
- `price` (`NUMERIC(10, 2)`, required, `CHECK (price >= 0)`)
- `organizer_id` (`INT`, Foreign Key referencing `users(id)`, required)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, auto-populated, `updated_at` refreshes on update)

---

### Bookings Table (`bookings`)
Stores every ticket booking made by a user for an event, acting as the junction table between `users` and `events`.

Attributes:
- `id` (Primary Key, `INT GENERATED ALWAYS AS IDENTITY`)
- `event_id` (`INT`, Foreign Key referencing `events(id)`, required)
- `attendee_id` (`INT`, Foreign Key referencing `users(id)`, required)
- `tickets_booked` (`INT`, required, `CHECK (tickets_booked >= 1)`)
- `total_price` (`NUMERIC(10, 2)`, required, `CHECK (total_price >= 0)`, fixed at booking time)
- `status` (`VARCHAR(20)`, required, default `'confirmed'`, `CHECK (status IN ('confirmed', 'cancelled'))`)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, auto-populated, `updated_at` refreshes on update)

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User organizes Events (`users.id -> events.organizer_id`) | 1:N | N:1 | An organizer can run zero or more events. Each event has exactly one organizer. |
| User makes Bookings (`users.id -> bookings.attendee_id`) | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event receives Bookings (`events.id -> bookings.event_id`) | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users <-> Events (Attendance via `bookings`) | M:N | M:N | A user can attend many events and an event can have many attendees. The `bookings` table models this M:N relationship and stores booking details (`tickets_booked`, `total_price`, `status`). The organizer relationship is separate. |

---

## ERD
[EventHive ERD (drawSQL)](https://drawsql.app/teams/ali-akber/diagrams/eventhive-event-booking-system)

---

## queries.sql Explanation

All four PostgreSQL queries are written in `queries.sql` in order, each labeled with a comment (`-- Query 1` to `-- Query 4`).

---

### Query 1: Booking History (`INNER JOIN`)
**Requirement:**  
Return every booking (including cancelled ones) with the attendee name, event ID, event title, tickets booked, original booking total, and status, ordered by booking ID ascending.

**Explanation:**  
`bookings` is joined to `users` on `u.id = b.attendee_id` and to `events` on `e.id = b.event_id` using `INNER JOIN`. Because both foreign keys are required, every booking matches one user and one event. No `WHERE` filter is applied, so both `confirmed` and `cancelled` bookings appear, sorted by `b.id ASC`.

---

### Query 2: Events With No Booking History (`NOT EXISTS`)
**Requirement:**  
Find events that have never received a booking, ordered by event ID ascending.

**Explanation:**  
For each row in `events`, the correlated subquery checks if any row exists in `bookings` where `b.event_id = e.id`. `NOT EXISTS` keeps an event only when zero matching rows exist. An event whose only booking was cancelled still has a row in `bookings`, so it is properly excluded.

---

### Query 3: Available Tech Events (`WHERE`, `AND`, `ORDER BY`)
**Requirement:**  
Find `tech` events with at least one available seat starting on or after `2027-02-01 09:00:00+06`, sorted by start time ascending and then event ID ascending.

**Explanation:**  
Three conditions are combined with `AND`: `e.category = 'tech'`, `e.available_seats > 0`, and `e.date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'`. Using `>=` ensures events starting at the exact cutoff time are included, while sold-out events (`available_seats = 0`) are excluded. Results are ordered by `e.date ASC, e.id ASC`.

---

### Query 4: Ticket Sales and Revenue (`WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`)
**Requirement:**  
Report events with more than two confirmed bookings, showing confirmed booking count, total tickets sold, and confirmed revenue, sorted by highest revenue first and smaller event ID on ties.

**Explanation:**  
`WHERE b.status = 'confirmed'` filters out cancelled bookings before grouping. `GROUP BY e.id, e.title` groups rows per unique event ID so two events sharing the same title stay separate. `HAVING COUNT(b.id) > 2` keeps only events with strictly more than two confirmed bookings. `SUM(b.tickets_booked)` and `SUM(b.total_price)` compute tickets sold and revenue using the historical booking totals. Results are ordered by `revenue DESC, e.id ASC`.

---

## Key Features
- Clean three-table PostgreSQL schema with Primary Keys, Foreign Keys, and `CHECK` constraints
- Separate `1:N` organizer relationship and `M:N` attendance relationship modeled through `bookings`
- Historical price snapshot preserved in `bookings.total_price`
- Verified against the official B8A3 sample dataset (5 users, 7 events, 15 bookings) in PostgreSQL

---

## Viva Video
[EventHive Viva Video (Google Drive)](https://drive.google.com/drive/folders/1hoxjRLXwAIipkTXvZL1Uge6VvKEoJS0K?usp=sharing)

---

## Conclusion
EventHive demonstrates how an event booking platform can be modeled cleanly in PostgreSQL with three related tables, strict data integrity constraints, and accurate analytical SQL queries.
