# 11 — Database Design

## Database approach

Eventra uses a relational database accessed through the Django ORM. PostgreSQL is the hosted target. The design models account identity, event ownership, ticket inventory, bookings, payments, issued tickets, attendance, and selected administrative activity as related records. Explicit relationships make it possible to enforce ownership checks and produce operational reports.

## Main entities

| Entity | Purpose | Important relationships |
|---|---|---|
| User | Account credentials, profile fields, active state, and Eventra role | May have an organizer profile; owns bookings; may organize events |
| Organizer profile | Organization label and contact information | Belongs to a user; associated with events |
| Event | Public details, schedule, capacity, and review/publication state | Belongs to an organizer; offers ticket types |
| Ticket type | Price, quantity, and category for one event | Belongs to an event; selected by bookings |
| Inventory reservation | Temporary hold during booking or checkout | Connects requested inventory with a booking flow and expiry |
| Booking | Attendee’s request and resulting booking state | Belongs to user and event; can have payment and tickets |
| Payment | Provider and transaction status for paid booking | Associated with booking; references provider session/event data |
| Ticket | Individual ticket identifier and use state | Issued for booking; can have attendance record |
| Attendance record | Successful check-in information | References ticket and the checking organizer |
| Activity log | Selected administrator action history | Records actor, action details, and timestamp |

## Relationship and integrity rules

An event must have a clear organizer owner. A ticket type belongs to one event, and a booking associates an attendee with an event and ticket selection. Confirmed booking quantity must agree with individual ticket issuance. Payment records support paid bookings but do not replace booking state. Attendance belongs to a ticket and should represent at most one successful check-in.

The database and transactional service layer work together to protect inventory. A request should not reserve more available tickets than the ticket type can supply. Availability calculations must consider confirmed sales and active reservations. Expired reservations no longer count as held inventory and need cleanup or exclusion from the active calculation. Concurrent requests should be serialized or protected with appropriate database operations so two attendees cannot oversell a final ticket.

## State and reporting

Status fields communicate the lifecycle of events, bookings, payments, and tickets. Event status determines whether an event can be publicly listed or moderated. Booking status distinguishes pending, confirmed, and failed or cancelled paths. Payment status communicates provider progress. Ticket status and attendance data distinguish a valid unused entry from an already checked-in ticket.

These distinctions support dashboard summaries. Counts should use explicit definitions: “registrations” may count bookings or individual tickets; “attendance” should count successful attendance records; “sales” should be computed from relevant successful payment state and currency. Reports should label their unit and state filter to avoid comparing unlike totals.

## Security and privacy

Database access is performed by the server. User-facing queries must scope records to the current user or organizer. Administrative queries require the Eventra admin role. Credentials and secret keys are stored in deployment configuration, not database documentation. Logs should avoid storing sensitive payment details or unnecessary personal information. Retention and deletion decisions must account for bookings, payment reconciliation, and audit needs.

## Schema evolution

Django migrations are the source of truth for database structure changes. A migration should be reviewed for dependencies, backward compatibility, data updates, and rollback behavior. Production migrations run against persistent hosted data, so destructive changes need backup and recovery planning. A green application build does not prove that a data migration affected the intended accounts or rows; verify migration state and resulting data separately.

## References

SCHEMA.md contains detailed fields, indexes, constraints, and documented API contracts. The Django model files under backend/src/apps define the live implementation. TRD.md describes concurrency, database, and deployment requirements.
