# 01 — Introduction

## Project background

Eventra is a web application for discovering events, reserving or purchasing tickets, issuing digital tickets, and managing entry. It is designed around campus and community events where organizers need one place to publish event information, track registrations, and verify attendees. Attendees can browse published events and keep confirmed bookings and tickets together. Administrators provide platform oversight by reviewing submitted events and managing accounts.

Event information is often shared across posters, social posts, registration forms, spreadsheets, and chat groups. That arrangement can make it difficult to keep details consistent, see how many places remain, or identify whether a ticket has already been used. Eventra brings the main event lifecycle into a single application: an organizer prepares an event, the platform reviews it, an attendee books a ticket, and an authorized organizer checks that ticket at entry.

## Project purpose

The project demonstrates how a role-based event platform can support a complete, auditable workflow with server-side validation. It combines public discovery pages with authenticated attendee, organizer, and administrator functions. Eventra is a modular Django application rather than a collection of separate frontend and backend services. Django handles URL routing, authentication, forms, business rules, database access, and server-rendered pages. Browser JavaScript enhances selected interactions such as QR scanning, while the server remains responsible for the final verification decision.

The current implementation includes free bookings and Stripe Checkout in Test Mode. A paid booking is not complete merely because a browser returns to the site; the application relies on signed provider webhook events to confirm payment and issue tickets. This distinction makes the payment and inventory workflow safer to demonstrate and documents an important production integration boundary.

## Project audience

The main users are attendees, event organizers, and administrators. Attendees use the public event catalogue and their account pages. Organizers manage events they own, configure ticket categories, inspect registrations and sales, and check tickets in. Administrators moderate events and manage platform user roles. Each role has different permissions; hiding a link in the interface is not sufficient access control. Protected views check the signed-in user’s role on the server.

## Project boundaries

Eventra’s current release demonstrates campus-oriented event operations in a responsive web experience. It is not a native mobile application, general-purpose social network, or live payment product. Stripe is configured for test transactions. Durable media storage, broad multi-institution tenancy, organizer payout processing, advanced seat selection, automated notification campaigns, and planned machine-learning work are outside the implemented v1 scope. These boundaries prevent a report from overstating what a local or hosted demonstration proves.

## How to read the report

The numbered documents summarize project definition, feasibility, modules, features, users, architecture, data design, interface, and management reporting. The Product Requirements Document and user flows explain expected behavior; the technical requirements, schema, and rules provide technical and integrity details. The GUI screen references show target page layouts. Source code is the evidence for implemented behavior, and deployment configuration must be checked separately for hosted settings.

## Expected value

For an attendee, the application reduces the effort of finding an event and retrieving a ticket. For an organizer, it centralizes event information, ticket inventory, registration lists, and check-in records. For an administrator, it supplies moderation and account-management tools. Together these capabilities make it possible to demonstrate a complete event journey and discuss how authentication, transactions, payment callbacks, and access control affect a real web system.
