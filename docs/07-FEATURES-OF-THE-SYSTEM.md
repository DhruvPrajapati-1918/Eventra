# 07 — Features of the System

## Feature summary

Eventra supports the core sequence from event discovery to venue entry. Its features are organized around user roles, but important state and validation rules are shared by the whole application. This section describes user-visible behavior and its operational result.

## Account and access features

Users can register, log in with email and password, log out, and manage basic profile details. Password reset pages are included in the application; successful delivery depends on email settings in the environment. Each account has one Eventra role: attendee, organizer, or administrator. Registration for organizer use and assignment by administration are separate from simply visiting an organizer URL. Protected views verify roles on the server and return an access-denied response to accounts without required permission.

## Event discovery

Visitors can view published events through the home and event-list pages. Event cards and detail pages surface event descriptions, schedule, location, category, poster, and ticket information where available. Search and category filters narrow the list. Only eligible public events belong in discovery. Draft and pending-review events are not public simply because a user knows their URL.

## Event and ticket management

Organizers can create events, edit owned events, and configure ticket categories. Event data includes facts needed by attendees and operations, such as title, description, schedule, venue, capacity, category, and artwork. Event review state controls publication. Ticket categories carry a price and quantity limit. Organizer access must remain restricted to the owner’s events, including registrations and attendance information.

## Booking, payments, and inventory

An attendee can request available tickets for an event. Free bookings can be confirmed without a Stripe charge. Paid booking begins a Stripe Checkout session in Test Mode. Inventory reservation prevents simultaneous requests from overselling the same category; reservations have an expiry. A payment provider’s signed webhook is the trusted confirmation channel. A redirect to the application alone does not issue a valid ticket. Duplicate webhook delivery should not create duplicate tickets or charge state transitions.

## Digital tickets and entry

Confirmed bookings expose digital ticket pages and QR codes. The QR code is a lookup token; the server checks the corresponding ticket and its state. Organizers can scan a code or enter a ticket reference manually. The system checks event ownership and ticket validity before recording attendance. An already-used ticket should not count as a second successful check-in. This provides a repeatable entry workflow and a record for attendance reporting.

## Administration and reporting

Administrators can see platform summaries, review pending events, manage user roles and active status, and review activity logs. Organizers can inspect registrations, sales summaries, and attendance for their events. These views provide operational reporting in the application. They are not a scheduled export service or a warehouse-backed analytics product.

## Quality attributes

The system uses responsive browser pages and standard form interactions. It aims to keep server-side rules authoritative, provide visible success and error messages, and preserve database relationships between users, events, bookings, tickets, payments, and attendance. Relevant requirements include authorization, transaction safety, webhook verification, and duplicate prevention.

## Feature boundaries

V1 does not provide live payment processing, organizer payout management, seats, automated notification campaigns, community feeds, or a deployed ML recommendation system. Uploaded media durability depends on deployment storage configuration. A feature being present in a design reference or specification does not prove that it is configured on a hosted service; confirm the implementation and environment separately.

## Acceptance examples

A complete demonstration should show a published event becoming discoverable, a valid booking being stored, the correct ticket appearing after confirmation, a first authorized check-in succeeding, and a repeat check-in being rejected. An attendee should not see organizer tools, and an organizer should not manage another organizer’s records. Refer to FLOW.md for the full journeys and failure cases.
