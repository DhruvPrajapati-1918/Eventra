# 09 — Architecture Diagram

## Architecture overview

Eventra is a modular monolith. A single Django application handles browser requests, renders HTML, applies business rules, and accesses the relational database. External Stripe services support hosted payment checkout and webhook delivery. This design keeps deployment and local development relatively simple while maintaining application boundaries in Django apps.

## Component diagram

```mermaid
flowchart TB
  Browser[Attendee, organizer, or administrator browser]
  Routes[Django URL routing and middleware]
  Views[Views, forms, and application services]
  Apps[Accounts, events, organizers, ticketing, payments, attendance, dashboard]
  DB[(PostgreSQL)]
  Stripe[Stripe Checkout and signed webhooks]
  Static[Templates, CSS, JavaScript, and event media]
  Browser --> Routes
  Routes --> Views
  Views --> Apps
  Apps --> DB
  Apps <--> Stripe
  Routes --> Static
```

## Request path

A browser sends an HTTP request to the Django service. Django middleware handles cross-cutting concerns such as sessions, authentication, CSRF, and security headers. URL configuration selects the owning app’s view. The view validates the request and the current user’s authorization, then uses a form or service function for domain behavior. The ORM reads or writes related records. Django returns a rendered template or a redirect. Static CSS, JavaScript, and media references support the rendered page.

## Representative workflows

### Public discovery

The visitor requests the home or event-list route. Event views query events eligible for public display, apply supported search or category filters, and render event cards. A detail view must not expose a draft or unapproved event through a direct identifier route.

### Booking and payment

An attendee submits a booking request. Ticketing validates the event and ticket category, checks availability, and records an inventory reservation within the applicable transaction. For a paid booking, the payment module requests a Stripe Checkout session. The browser is sent to Stripe and later returns to Eventra. The application still waits for a signed provider webhook before treating payment as confirmed and issuing the associated ticket records. Free bookings can follow a confirmation path without an external payment.

### Check-in

An organizer opens the scanner or manual lookup view. Browser camera access may provide a QR token, but the request sends that token to the server. Attendance logic checks ticket state and event ownership, then records a successful check-in. A camera error does not bypass server authorization; manual lookup is a supported alternative.

## Application boundaries

The accounts app owns identity and role information. Events owns public event data. Organizers owns organizer-facing event workflows and ownership-aware queries. Ticketing owns reservations, bookings, and ticket access. Payments owns provider integration and payment events. Attendance owns verification and check-in records. Dashboard owns platform-level administrative operations. Apps share Django settings and database transactions; they are not independent microservices.

## Deployment components

The Render web service runs the Django WSGI application with Gunicorn. Static files are collected during build and served using WhiteNoise. PostgreSQL is configured through deployment environment values. Stripe keys and webhook secrets are deployment configuration, not repository content. The deployment process runs migrations, so a successful build can change the database before the web process starts.

## Reliability and security boundaries

The browser is not trusted to set ticket price, user role, payment result, or check-in outcome. The server validates all state-changing requests. Database transactions protect critical inventory and attendance operations. Webhook signatures validate provider messages, and idempotency makes repeated notifications safe. HTTPS is expected for hosted authentication, scanner camera access, and payment callbacks.

## Architecture references

The module responsibilities are summarized in 06 — Modules. Detailed request journeys and failure states appear in FLOW.md. Use TRD.md for deployment requirements and SCHEMA.md for database relationships.

