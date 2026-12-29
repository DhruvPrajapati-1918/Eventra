# 08 — Users of the System

## Role model

Eventra has three user-facing roles: attendee, organizer, and administrator. Roles describe what an authenticated account may do inside Eventra. A role does not prove a person’s real-world identity or employment, and it should not be granted solely because someone knows a protected URL. Application views and services enforce permissions on the server. The navigation can reflect the role, but a hidden link is not an authorization control.

| Role | Main goal | Main areas |
|---|---|---|
| Visitor | Discover public events | Home, event list, event details, account registration |
| Attendee | Book and use tickets | Profile, booking history, ticket pages |
| Organizer | Operate owned events | Organizer dashboard, event management, ticket categories, registrations, attendance |
| Administrator | Oversee the platform | Event review, user management, activity information |

## Visitor

A visitor has not signed in. Visitors can read public pages and inspect published event details. They cannot make a booking that requires an account, view personal booking data, use an organizer check-in screen, or enter the administrator dashboard. When an unauthenticated visitor requests a protected page, the expected flow is to sign in and return to the intended destination where supported.

## Attendee

An attendee is the default account role. Attendees can update profile information, create eligible bookings, see booking history, and retrieve digital tickets for confirmed bookings. Booking data belongs to the signed-in user and must not be disclosed to other attendees. Attendees cannot create or change organizer-owned events, inspect another user’s bookings, moderate events, or perform check-ins. If an attendee opens an organizer or administrator route directly, the server should deny access.

## Organizer

An organizer operates an organizer profile and events owned by that profile. The organizer can create or edit events within the workflow, configure ticket categories, inspect registrations and sales information, and verify tickets for the organizer’s own event. Organizer ownership is checked when the server retrieves or changes an event. An organizer cannot use a modified URL to access another organizer’s records. Organizer profile existence and organizer role are related but distinct: a role-gated dashboard can also require the corresponding profile record.

## Administrator

An administrator uses the Eventra administrator dashboard for platform oversight. The available functions include reviewing pending events, managing user role and active status, and inspecting administrative activity. Administrator access is sensitive because it can affect other users and public event visibility. Actions should be validated, recorded where activity logging is implemented, and limited to appropriately authorized accounts.

The custom Eventra admin dashboard is separate from Django’s built-in administration interface. The Eventra role ADMIN is not synonymous with Django is_staff or is_superuser. Operators should not assume that changing one property changes the other.

## Authentication and account recovery

Users sign in with the email and password associated with an existing account. To use another role, the user must sign out of their current account and authenticate as the account assigned that role. Password reset screens exist, but reset email delivery depends on the configured deployment email backend. Passwords must never be written into project documentation, source code, or environment variables as a substitute for the application’s authentication storage.

## Role provisioning and support

An existing account may be assigned an Eventra role through an authorized administrative workflow or a reviewed database migration. Role provisioning should use a confirmed account email, preserve a clear change history where available, and create an organizer profile when required. A deployment message alone does not confirm that a role was assigned. Verify the account’s role in the database or administrator screen and then sign in to the specific dashboard.

## Access review

When reviewing access, verify account identity, account active status, Eventra role, organizer profile, and the ownership of the target event. Test both permitted and denied cases. See RULES.md for authorization constraints and FLOW.md for route-level expected behavior.
