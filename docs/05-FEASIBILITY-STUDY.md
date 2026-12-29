# 05 — Feasibility Study

## Purpose and evaluation method

This study considers whether the current Eventra project can be implemented and demonstrated with the available stack, operating model, and project scope. It separates current capability from deployment assumptions. Feasibility is not a claim that every production requirement has already been solved; a hosted service must still be checked for configuration, persistence, access, and recovery.

## Technical feasibility

The application uses Django, PostgreSQL, and established packages for the web server, image processing, QR generation, and payment handoff. Django authentication and server-side permission checks fit the role-based system. Relational tables and transactions are suitable for representing ticket inventory, booking, payments, tickets, and attendance. Signed webhook handling offers a defined path for accepting payment-provider outcomes.

The technical scope is achievable as a modular monolith: the modules can share a database and deployment while maintaining clear responsibilities. The repository has migrations, application-level services, tests, templates, and deployment configuration. Technical risks remain around database connectivity, transaction behavior under concurrency, email delivery, durable uploads, camera support across browsers, and consistency between local configuration and Render. Payment integration must be verified with Stripe test events. Production payments would require a separate security, reconciliation, refund, and compliance review.

## Operational feasibility

Attendees can use standard web browsers to discover events and access bookings. Organizers can manage events and check in tickets through the browser. QR scanning needs camera permission and a suitable device; manual ticket lookup provides a fallback. Administrators can review event submissions and manage user accounts through protected dashboard pages.

The role model is operationally straightforward but requires correct account assignment. Users need to sign in with an account whose Eventra role matches the page they need. A service being live does not automatically grant a user organizer or admin access. Role migrations or an authorized admin action must update the database, and dashboards should be verified with the corresponding accounts. Support and onboarding instructions should explain this to avoid mistaking a 403 response for a deployment outage.

## Economic feasibility

The application is based on open-source software and can be hosted using a low-cost web service and managed PostgreSQL. Actual recurring costs depend on provider plan, database size, traffic, durable media storage, backup retention, and operational support. Stripe Test Mode does not transfer real funds. A live commerce deployment may introduce payment processing fees and additional operational requirements. Storage and email services may add costs even if application hosting remains inexpensive.

## Schedule and resource feasibility

The existing architecture and requirements are documented, which reduces initial discovery work. Development can proceed in phases: account and role foundations, event management, ticket inventory, booking, payment callbacks, ticket generation, check-in, dashboards, and release verification. Small changes should include relevant validation and tests. Release time must include migration review, environment setup, and end-to-end smoke checks rather than ending at a green build log.

## Constraints and dependencies

The system depends on network access, a configured relational database, valid secrets, HTTPS in hosted environments, and an available payment provider for paid test flows. Email-based password recovery depends on a configured email backend. Uploaded media needs durable storage to remain available after service rebuilds. Availability and performance are bounded by the chosen hosting plan. Public or demonstration data should be limited to appropriate test data.

## Risk summary

| Risk | Effect | Practical response |
|---|---|---|
| Missing or stale environment values | Login, database, or payment behavior can fail | Review config in the host dashboard and redeploy |
| Role not assigned to an account | Organizer or admin route returns 403 | Verify account role and organizer profile |
| Ephemeral media storage | Uploaded banners can disappear after rebuild | Add a durable media service before production use |
| Duplicate or delayed payment events | Booking state may not match payment state | Keep webhook signatures, idempotency, and reconciliation |
| Camera unavailable | QR scan cannot start | Provide manual lookup and clear permission guidance |
| Insufficient backup process | Data recovery may be impossible | Define and test database backups before production |

## Conclusion

Eventra is technically and operationally feasible as a campus-event demonstration and a controlled web application. Economic feasibility depends on hosting and storage choices. The largest readiness gaps for production are durable media, verified operations and backups, fully configured email, and a reviewed live-payment process.
