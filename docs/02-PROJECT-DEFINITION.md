# 02 — Project Definition

## Problem statement

Event details, registration forms, attendee lists, and entry checks are often managed in separate places. Organizers may have to reconcile multiple lists and manually determine whether ticket capacity remains. Attendees can have trouble finding the latest event details or locating the right proof of registration at the venue. Manual checking can also make repeat entry harder to detect. These problems become more visible when several events are being managed at once.

## Project objective

Eventra provides one web workflow for publishing and discovering events, accepting bookings, issuing digital tickets, and recording entry. The objective is to keep event data and ticket status in a central relational database while offering separate screens for attendees, organizers, and administrators. Important decisions such as role authorization, ticket availability, payment confirmation, and QR check-in are made on the server.

## Specific objectives

1. Give visitors a public event catalogue with detail pages and discovery tools.
2. Allow users to create accounts and sign in with email and password.
3. Let organizers create events, configure ticket categories, and review registrations for events they own.
4. Support free registration and paid checkout through Stripe Test Mode.
5. Create digital ticket records and QR identifiers for confirmed bookings.
6. Let authorized organizers validate tickets by QR scan or manual lookup and record attendance safely.
7. Give administrators tools to review event submissions, manage user accounts, and inspect administrative activity.
8. Preserve a clear audit trail through database relationships, status fields, and activity records where implemented.

## Scope of the current release

The current scope includes role-based accounts, public event discovery, organizer event management, ticket inventory and reservations, booking history, payment callbacks, QR ticket views, attendance checks, and administrator moderation. It is built as one Django deployment with PostgreSQL as its deployment database. Page content is rendered with Django templates; HTML, CSS, and browser JavaScript provide the interface.

The project’s payment configuration uses Stripe Test Mode. It must not be represented as accepting real funds. A successful paid booking depends on provider-side confirmation delivered to the webhook endpoint, not only on a redirect in the user’s browser. The scope also includes server-side constraints against overselling and duplicate check-in.

## Exclusions and assumptions

V1 does not include native mobile apps, seat maps, organizer payouts, a generalized multi-tenant SaaS control plane, automatic marketing campaigns, or a production machine-learning service. Hosting assumptions include a reachable Django service, PostgreSQL, HTTPS, and correctly configured environment variables. Uploaded media needs durable storage before a production deployment can promise persistence across service rebuilds. Email-dependent account recovery also depends on deployment email configuration.

## Success measures

A demonstration can be evaluated against observable results: a visitor can find a published event; an attendee can create a booking; available ticket count remains consistent; a confirmed booking has a digital ticket; an organizer can retrieve only owned-event registrations; a valid ticket can be checked in once; and an administrator can moderate events and manage accounts. Error paths should reject unauthorized users, unavailable inventory, invalid QR data, and unverified payment outcomes. These measures focus on workflow correctness rather than page count or visual polish alone.

## Traceability

The PRD defines requirements, FLOW defines user journeys and edge cases, SCHEMA defines the data model, and RULES defines implementation guardrails. This report describes the project boundary; verify individual features against the current code and deployment before describing them as active.
