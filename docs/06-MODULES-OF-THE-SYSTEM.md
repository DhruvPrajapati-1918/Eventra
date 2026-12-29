# 06 — Modules of the System

## Module map

Eventra is implemented as a modular Django application. The modules run in a single service and use a shared relational database, but each module has a primary responsibility. The modular-monolith approach keeps deployment simple while making it easier to locate business rules and related tests.

| Django app | Main responsibility | Typical records or actions |
|---|---|---|
| accounts | Authentication, profile, and role-aware navigation | User registration, login, dashboard routing |
| events | Public event discovery and event detail | Home page, search, filters, published event pages |
| organizers | Organizer-owned event operations | Event forms, ticket categories, registrations, sales |
| ticketing | Inventory reservations and booking lifecycle | Booking request, reservation, ticket pages |
| payments | Stripe checkout and provider events | Checkout session, webhook validation, payment state |
| attendance | Ticket verification and venue entry | QR validation, manual lookup, check-in record |
| dashboard | Platform administration | Event moderation, user management, activity summaries |

## Accounts

The accounts module defines the custom user model and role choices. It handles registration, email-based login, logout, profile pages, and dashboard redirects. A user is an attendee by default unless an allowed registration or administrative workflow assigns another role. Role-gated routes must validate the signed-in user on the server. A user’s role is a security boundary and must not be accepted from an untrusted form field.

## Events and organizers

The events module serves public discovery and event information. It limits public pages to events that are published and meet the relevant visibility rules. The organizers module contains organizer-facing creation and management workflows. It associates event ownership with an organizer profile and should scope every query to the current organizer. Event review status separates submitted events from public listings. Ticket category forms belong to organizer-owned events.

## Ticketing and payments

Ticketing records booking intent and protects inventory through reservations. It supports free bookings and paid bookings that begin checkout. Ticket records are available when the booking reaches the appropriate confirmed state. Inventory changes must account for existing confirmed bookings and active reservations, and operations that could race are handled transactionally.

The payments module creates Stripe Checkout sessions and receives webhook events. It verifies provider signatures and makes repeated delivery safe through event tracking and idempotent processing. Browser redirects are informative only; they cannot be treated as proof that payment succeeded. A payment can be recorded separately from the booking outcome to support reconciliation in late or unusual cases.

## Attendance

The attendance module accepts QR data or a manual identifier, resolves the ticket on the server, checks that it belongs to an event controlled by the organizer, and records a successful check-in. Used, invalid, mismatched, or unconfirmed tickets should produce distinct responses. Atomic validation prevents two concurrent scans from recording the same ticket as a first entry.

## Administrator dashboard

The dashboard module supports platform-wide oversight. Administrators can review pending events, approve or reject submissions, inspect user roles, and review activity information. These capabilities are separate from Django’s built-in /admin/ site. Access is limited to the Eventra administrator role for the custom dashboard; Django staff privileges are a different platform-level property.

## Cross-module data flow

A typical paid booking begins on a public event page, passes through ticketing validation and reservation, calls the payment integration, then returns to ticketing after a signed webhook confirms the result. An organizer check-in begins in an attendance page, looks up a ticket created by ticketing, and records a related attendance row. An administrator review updates event state in the dashboard and affects whether the event appears in public discovery.

## Boundaries and maintenance

Views coordinate requests, forms validate user-submitted fields, and service functions centralize important state changes. Models express relationships and database constraints. Keep changes in the module that owns the behavior; avoid duplicating payment state logic in templates or organizer views. Cross-module changes should update related tests and documentation. The detailed application structure is in TRD.md; exact relationships are in SCHEMA.md.
