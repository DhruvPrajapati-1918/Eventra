# 10 — UML Diagrams

## Purpose

The diagrams summarize the actors and key domain relationships in Eventra. They are deliberately high-level so readers can understand the system without reading every model field. Exact fields, constraints, and state transitions are defined in SCHEMA.md; route behavior is documented in FLOW.md.

## Use-case diagram

```mermaid
flowchart LR
  Visitor[Visitor] --> Discover[Discover published events]
  Visitor --> Register[Create an account]
  Attendee[Attendee] --> Book[Book available tickets]
  Attendee --> Tickets[View confirmed tickets]
  Organizer[Organizer] --> Manage[Manage owned events and ticket categories]
  Organizer --> Registrations[Review event registrations]
  Organizer --> Checkin[Verify a ticket and record attendance]
  Admin[Administrator] --> Moderate[Review event submissions]
  Admin --> Users[Manage user accounts and roles]
  Admin --> Activity[Review administrative activity]
```

## Actor descriptions

A visitor uses public discovery pages and may start registration. An attendee is an authenticated customer and can access only their own booking and ticket data. An organizer is associated with an organizer profile and operates events they own. An administrator has platform-wide oversight privileges. These actors are application roles, and the server checks them before protected operations.

## Core domain relationships

```mermaid
erDiagram
  USER ||--o| ORGANIZER_PROFILE : has
  USER ||--o{ EVENT : organizes
  EVENT ||--o{ TICKET_TYPE : offers
  USER ||--o{ BOOKING : places
  EVENT ||--o{ BOOKING : receives
  BOOKING ||--o{ TICKET : issues
  BOOKING ||--o| PAYMENT : may_have
  TICKET ||--o| ATTENDANCE_RECORD : checked_in
  EVENT ||--o{ ACTIVITY_LOG : has
```

## Entity relationship notes

A user can have an organizer profile when acting as an organizer. Events reference the organizer responsible for them, giving the application a way to scope organizer operations. An event offers one or more ticket types. A user places bookings, and each booking is tied to an event. A booking can have a payment record when a paid checkout is involved. Confirmed bookings issue individual ticket records; ticket count follows the booked quantity. Attendance records reference ticket use at entry. Activity records document selected administrative operations.

The relationships have practical access implications. A user must not see another user’s bookings just because the booking identifier is guessable. An organizer must not manage an event owned by another organizer. An attendance row must connect to a valid ticket. A payment state and booking state are related but should not be collapsed into one value, because provider confirmation and ticket issuance have separate concerns.

## Booking and payment sequence

```mermaid
sequenceDiagram
  actor A as Attendee
  participant W as Eventra Web App
  participant DB as PostgreSQL
  participant S as Stripe
  A->>W: Submit booking
  W->>DB: Validate inventory and create reservation
  W->>S: Create Checkout session for paid booking
  S-->>A: Show hosted Checkout
  S->>W: Send signed payment webhook
  W->>DB: Confirm payment and booking, issue tickets
  A->>W: Open booking or ticket page
  W->>DB: Load attendee-owned confirmed ticket
```

The sequence illustrates why the return URL is not the payment authority. Stripe webhooks can be delivered more than once, so the processing path must be idempotent. If a payment arrives after a reservation expires, the application needs a defined reconciliation path rather than silently issuing tickets beyond inventory rules.

## Ticket verification sequence

An organizer scans a QR code or enters a ticket reference. The browser submits the identifier to the attendance endpoint. The server resolves the ticket, verifies its state and event ownership, and attempts to record check-in. A successful first scan creates the attendance record; an invalid, already-used, mismatched, or unconfirmed ticket returns an appropriate failure. Concurrent scans must not both succeed as the first check-in.

## Scope of the diagrams

The diagrams omit presentation-only components, database indexes, minor form steps, and third-party infrastructure internals. They describe the current v1 shape and should be updated alongside model or workflow changes. See SCHEMA.md for exact entity attributes and FLOW.md for detailed success, failure, and empty states.
