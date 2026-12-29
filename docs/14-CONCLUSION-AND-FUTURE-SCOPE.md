# 14 — Conclusion and Future Scope

## Conclusion

Eventra brings event discovery, booking, digital tickets, and venue check-in together in a role-based Django application. Its modular structure separates accounts, events, organizer operations, ticketing, payments, attendance, and administration while keeping a single deployable service. The project has documented requirements, user flows, database design, visual references, and operational rules that make the implementation easier to review and extend.

The application addresses practical coordination problems for campus and community events. Attendees can find public events and access their bookings. Organizers can manage owned events, ticket categories, registrations, and check-ins. Administrators can review event submissions and manage accounts. The system uses database relationships and server-side permission checks to protect important operations.

A key design result is that ticket and payment states remain distinct. Inventory can be reserved while a payment is pending, a signed provider webhook confirms a paid checkout, and ticket verification records entry separately. This is more reliable than treating a successful page redirect as proof of payment or treating a QR image as proof that a ticket is valid.

## Achievements and evidence

The repository includes a Django project and deployment configuration, relational models and migrations, role-aware views, templates for the main user areas, Stripe Test Mode integration, QR ticket workflows, attendance checks, administrator moderation, and project documentation. These artifacts support a demonstration of the intended workflow. They do not by themselves prove that each hosted environment variable is configured, every user role is assigned, every provider callback succeeds, or persistent media and backups are available.

Evaluation should include a walk-through with representative accounts: browse an event, create a booking, confirm a paid test transaction if payment configuration is available, retrieve the ticket, check it in once, attempt a second scan, and inspect organizer and administrator views. Access-denied cases should also be exercised. A deployment is ready for a presentation only after the required accounts, test data, environment values, and routes have been verified.

## Current limitations

Stripe is in Test Mode, so the platform does not process real charges. Uploaded event media does not have durable object storage configured in the current deployment manifest. Email-dependent password recovery requires a working email backend. Reports are dashboard summaries rather than scheduled business-intelligence exports. Hosting plan, database backup, monitoring, and recovery details must be reviewed before claiming production readiness.

## Future scope

Future work can be prioritized in stages:

1. **Operational readiness:** configure durable media storage, database backups, health checks, monitoring, and a tested recovery procedure.
2. **Account support:** configure and verify transactional email, including password recovery and clear account onboarding.
3. **Reporting:** define metric semantics and add permission-checked CSV exports, date filters, and payment reconciliation summaries.
4. **Event operations:** consider waitlists, richer capacity controls, refund workflows, and organizer settlement only after business rules are specified.
5. **Accessibility and mobile use:** continue testing keyboard navigation, screen readers, narrow layouts, and scanner device compatibility.
6. **Institution growth:** add institution separation or multiple organization support only with explicit tenant isolation rules.
7. **Machine learning:** evaluate a recommendation feature only after reliable event interaction data, privacy rules, and a measurable product goal exist.

## Closing statement

Eventra provides a coherent base for demonstrating digital event operations and the engineering concerns behind them: access control, relational data, concurrency, payments, and entry verification. Its next release decisions should be guided by user needs and operational evidence rather than by features that are only present in a design document.

The project certificate is omitted because it is provided by the guide after approval. Future-scope items listed here are proposals, not claims about current implementation.
